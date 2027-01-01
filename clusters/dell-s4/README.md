# Dell PowerStore GitOps-managed VM failover (VIRTDR-292, VIRTDR-294, VIRTDR-484, VIRTDR-485)

GitOps-managed VM workloads for DR failover testing on Dell PowerStore VSAs:
a RHEL 9 + PostgreSQL VM (VIRTDR-292), a Windows Server 2022 + SQL Server
2022 Express VM (VIRTDR-294), a two-VM multi-application group (VIRTDR-484,
VIRTDR-485) and a managed Windows + RHEL pair (Parasol, namespace
`parasol-mgd`), each with its own ApplicationSet, DR Placement and DRPC. All
workload disks live on the group StorageClass and are protected as volume
groups.

## Structure

```
clusters/dell-s4/
  workloads/           VM manifests deployed by ArgoCD to the target spoke
    datavolumes.yaml   rootdisk (35Gi, cloned from RHEL 9 DataSource) + datadisk (20Gi, blank)
    virtualmachine.yaml  hammerdb-rhel9 VM (2 vCPU, 8Gi RAM)
    service.yaml       SSH service for HammerDB bootstrap
  hub-gitops/          Hub GitOps registration (applied to the hub cluster)
    gitopscluster.yaml   GitOpsCluster + registration Placement with tolerations
  hub-dr/              Hub-side DR resources (applied to the hub cluster)
    placement.yaml       DR Placement (scheduling disabled, controlled by DRPC)
    applicationset.yaml  Pull-model ApplicationSet using the DR Placement decisions
    drpc.yaml            Managed-application DRPC with dr-policy-15m (15-min RPO)
  workloads-win/       Windows VM manifests deployed by ArgoCD to the target spoke
    datavolumes.yaml   rootdisk (45Gi, cloned from the spoke-0 Windows golden PVC) + datadisk (10Gi, blank)
    virtualmachine.yaml  windows-hammerdb VM (2 vCPU, 8Gi RAM, UEFI, Hyper-V enlightenments)
    service.yaml       SSH service for HammerDB bootstrap + RDP NodePort 30390
  hub-dr-win/          Hub-side DR resources for the Windows workload
    placement.yaml       DR Placement dell-win-placement
    applicationset.yaml  Pull-model ApplicationSet dell-win-workload (namespace gitops-vms-win)
    drpc.yaml            Managed-application DRPC dell-win-drpc with dr-policy-15m
  workloads-multi/     Two-VM group fixture for VIRTDR-484/485 (namespace gitops-vms-multi)
    datavolumes.yaml   four group-replicated disks (rootdisk cloned from the RHEL 9 DataSource, datadisk blank)
    virtualmachine-a.yaml  hammerdb-multi-a VM
    virtualmachine-b.yaml  hammerdb-multi-b VM
  hub-dr-multi/        Hub-side DR resources for the multi-VM fixture
    placement.yaml       DR Placement dell-vm-multi-placement
    applicationset.yaml  Pull-model ApplicationSet dell-vm-multi-workload (namespace gitops-vms-multi)
    drpc.yaml            Managed-application DRPC dell-vm-multi-placement-drpc with dr-policy-15m
  workloads-parasol/   Managed Windows + RHEL pair (namespace parasol-mgd)
    datavolumes.yaml   parasol-rhel rootdisk, parasol-win rootdisk and parasol-win sqldata disks
    virtualmachine.yaml  windows2k22-mssql-001 VM
    service.yaml       SSH service
  hub-dr-parasol/      Hub-side DR resources for the Parasol fixture
    placement.yaml       DR Placement parasol-placement
    applicationset.yaml  Pull-model ApplicationSet parasol-workload (namespace parasol-mgd)
    drpc.yaml            Managed-application DRPC parasol-placement-drpc with dr-policy-15m
  spoke-rbac/          Applied to both managed clusters
    clusterrolebinding.yaml  cluster-admin for the spoke ArgoCD application controller
```

All hub objects live in `openshift-gitops`. The ApplicationSet generator only
reads PlacementDecisions from the ArgoCD namespace, and Ramen requires the
DRPC and its Placement to share a namespace.

The workload path intentionally has no Namespace manifest. ArgoCD creates the
workload namespace through `CreateNamespace=true` (e.g. `gitops-vms`,
`gitops-vms-multi`, `gitops-vms-win`, `parasol-mgd`) and never deletes it. If
the namespace were an ArgoCD-managed resource, failover would prune it on the
source cluster, deleting the VRG before it reaches Secondary and leaving the
DRPC stuck in `Cleaning Up`.

## Volume-group fixtures (all managed fixtures)

- Every protected DataVolume must carry
  `ramendr.openshift.io/consistency-group: <groupreplicationid>` matching the
  `VolumeGroupReplicationClass` in use. CDI copies DataVolume labels onto the
  PVC it creates. Ramen only forms a `VolumeGroupReplication` when the PVCs
  carry the label. Without it the disks replicate as separate per-PVC
  `VolumeReplication` objects and the group StorageClass cannot deliver a
  group.
- The current value is `4251c970ec7af885d6ec79c1d2c40661`, the
  `groupreplicationid` of `powerstore-vgrc-15m` on both spokes. Read it from
  each spoke rather than copying it:

  `oc get volumegroupreplicationclass powerstore-vgrc-15m -o jsonpath='{.metadata.labels.ramendr\.openshift\.io/groupreplicationid}'`

- Hand-labeling a live PVC works for that claim only. A claim recreated from
  an unlabeled DataVolume loses the label and silently falls back to
  per-PVC replication.
- For PVCs not created by CDI, put the label on the PVC manifest itself.
- After protection is established, verify on the cluster holding the PVCs
  that a `VolumeGroupReplication` exists in the workload namespace and no
  per-PVC `VolumeReplication` exists for those disks.
- The managed DRPC does not need `app-namespace` in Git: the Ramen hub
  operator derives it from the destination namespace of the ApplicationSet
  whose clusterDecisionResource generator references the Placement and writes
  it on the DRPC. An explicit annotation is kept rather than re-derived, so
  if you set one it must equal the ApplicationSet destination namespace.
- A DataVolume source cannot change after the disk is created. Every
  ApplicationSet here ignores `/spec/source` and `/spec/sourceRef` on
  DataVolumes and sets `RespectIgnoreDifferences=true`, so a live disk that
  was made from something else stays `Synced` while a new deployment uses the
  source in Git. Keep each source on something that exists on a fresh cluster:
  the `rhel9` DataSource, the Windows golden PVC or a blank disk. Never use a
  claim left over from a disk migration, because a new deployment waits for it
  forever.
- When adding or correcting any shared fixture requirement, apply the change
  to every managed fixture in this directory in the same change, not only
  the fixture under discussion.

## Usage

1. Apply `spoke-rbac/` to both spokes: `oc apply -f clusters/dell-s4/spoke-rbac/`
2. Create the `gitops-vms` namespace and the `cloudinit-hammerdb` Secret on both
   spokes (the Secret is not stored in this public repo)
3. Apply the GitOps registration to the hub: `oc apply -f clusters/dell-s4/hub-gitops/`
4. Apply the DR resources to the hub: `oc apply -f clusters/dell-s4/hub-dr/`
   (the multi fixture: `hub-dr-multi/`, the Parasol fixture: `hub-dr-parasol/`,
   the Windows fixture: `hub-dr-win/`)
5. ArgoCD deploys the VM workload to the spoke selected by the Placement (spoke-0)
6. Run `bootstrap-hammerdb.sh` from RedHatQE/ramendr-storage-ui-tests to install
   PostgreSQL + HammerDB inside the VM
7. Windows workload: apply `hub-dr-win/` to the hub. No Secret is needed
   (the image has pre-baked Administrator credentials). Run
   `install-hammerdb-incluster.sh` with `VM_NAMESPACE=gitops-vms-win`,
   `WINDOWS_SSH_PASSWORD` and the MSSQL credentials to install SQL Server
   Express + HammerDB. The golden PVC `windows-golden-images/windows-server-2022-standard`
   must exist on the initial spoke (spoke-0).
8. Test failover via the hub Data Services DR console UI

## Prerequisites

- Steps 1-8 of the RamenDR Dell Setup completed
- OpenShift GitOps installed on the hub and both spokes
- DRPolicy `dr-policy-15m` created
- Dell CSI driver with csi-addons VolumeReplication on both spokes
- StorageClass `powerstore-sc` on both spokes (golden image source)
- StorageClass `powerstore-sc-group` and the `powerstore-vgrc-15m` and
  `powerstore-vrc-group-15m` replication classes on both spokes, with
  identical `groupreplicationid` and `replicationid` labels
