# Import API

**FEATURE STATE:**

* `import.kubevirt.io/v1alpha1` (Alpha) as of
  [virt-import `v0.1.0`](https://github.com/kubevirt/virt-import/releases/tag/v0.1.0),
  for KubeVirt v1.10

## Introduction

[virt-import](https://github.com/kubevirt/virt-import) imports
`VirtualMachines` and `VirtualMachineTemplates` from OCI artifacts stored in
container registries. Together with the [OCI format](export_api.md#oci-format)
of the Export API, it lets you export a VM on one cluster, push it to a
registry and import it on another.

An import is described by a `VirtualMachineImport`. For each import, the
controller:

1. Starts a Job that reads the artifact from the registry and validates it
2. Creates one `DataVolume` per disk, which CDI imports into a PVC
3. Creates the `VirtualMachine` or `VirtualMachineTemplate`, with its volumes
   pointing at the imported PVCs

The target kind is detected from the artifact. Everything an import creates
lands in the namespace of the `VirtualMachineImport`. Imports are
all-or-nothing: if any step fails, no target is created. The `DataVolumes` and
PVCs created up to then are kept until the `VirtualMachineImport` is deleted.

## Requirements

- KubeVirt v1.10 or later. Artifacts exported by earlier KubeVirt versions
  cannot be imported.
- CDI v1.67.0 or later
- [virt-template](../user_workloads/vm_templates.md), only to import
  `VirtualMachineTemplate` artifacts
- cert-manager, for the standalone install

## Installation

virt-import is not deployed by `virt-operator`. Install it standalone or with
the hyperconverged-cluster-operator.

### Standalone

Install virt-import from the release manifest:

```shell
$ kubectl apply -f https://github.com/kubevirt/virt-import/releases/latest/download/install.yaml
```

To uninstall, delete all imports first, while the controller still runs to
clean them up. Otherwise, their finalizers block the deletion of the CRD:

```shell
$ kubectl delete virtualmachineimports --all --all-namespaces
$ kubectl delete -f https://github.com/kubevirt/virt-import/releases/latest/download/install.yaml
```

### With the hyperconverged-cluster-operator

The hyperconverged-cluster-operator deploys virt-import when its
`deployVirtImport` feature gate is enabled, see
[HCO cluster configuration](https://github.com/kubevirt/hyperconverged-cluster-operator/blob/main/docs/cluster-configuration.md#deployvirtimport-feature-gate).

## Importing a VirtualMachine

```yaml
apiVersion: import.kubevirt.io/v1alpha1
kind: VirtualMachineImport
metadata:
  name: my-import
  namespace: default
spec:
  source:
    registry:
      url: docker://registry.example.com/vms/fedora:v1
      secretRef: registry-credentials
      certConfigMap: registry-ca
  targetName: fedora-vm
  storageClassName: ceph-block
```

- `targetName` defaults to the name of the `VirtualMachineImport`. If the
  target already exists, the import fails; an existing object is never
  overwritten.
- `secretRef` names a Secret with the keys `accessKeyId` and `secretKey`, the
  same format as for registry `DataVolumes`. You do not need read access to
  this Secret.
- `certConfigMap` names a ConfigMap with the registry's CA certificates
  (`*.crt` or `*.pem` keys).
- Registries in CDI's list of insecure registries are accessed without TLS
  verification. The list is set in `spec.config.insecureRegistries` of the
  `CDI` CR, or with the hyperconverged-cluster-operator in
  `spec.storage.storageImport.insecureRegistries` of the `HyperConverged` CR.
- `storageClassName` applies to every imported disk.

Each disk becomes a PVC named `<targetName>-<hash>`, and `status.diskImports`
lists which PVC holds which disk.

### Multi-arch artifacts

For an artifact with variants for several architectures, select one:

```yaml
spec:
  source:
    registry:
      url: docker://registry.example.com/vms/fedora:v1
      platform:
        architecture: arm64
```

If the artifact has a single variant, it is used when `architecture` is
unset. If it has several, the import fails and asks you to pick one.

### Monitoring progress

```shell
$ kubectl get vmimport
NAME        TARGET      AGE   READY   PROGRESSING   REASON
my-import   fedora-vm   2m    True    False         ImportComplete
```

The `REASON` column shows where an import is:

| Reason | Meaning |
|---|---|
| `Waiting` | CDI is not installed yet |
| `FetchingMetadata` | the artifact is being read from the registry |
| `ImportingDisks` | CDI is importing the disks |
| `CreatingTarget` | the disks are imported, the target is being created |
| `ImportComplete` | done, `status.targetRef` points at the created object |
| `ImportFailed` | the import failed; the message says why |

Temporary errors keep the current reason and show the error in the `Ready`
condition's message while the controller retries. `status.diskImports` shows
the progress of each disk.

## Importing a VirtualMachineTemplate

A `VirtualMachineTemplate` artifact is imported the same way. The template's
PVC volumes and its `DataVolumeTemplates` that clone a PVC are pointed at the
imported PVCs.

VMs created from the template in the import's namespace work as-is.

!!! Note
    A VM created from the template in another namespace clones the imported
    PVCs across namespaces. CDI only allows this if the VM's ServiceAccount
    (`default` unless the VM sets one) can clone from the import's namespace,
    see [CDI PVC cloning](https://github.com/kubevirt/containerized-data-importer/blob/main/doc/RBAC.md#pvc-cloning).
    To allow it:

    ```shell
    $ kubectl create role clone-imported-disks -n <import namespace> \
        --verb=create --resource=datavolumes.cdi.kubevirt.io/source
    $ kubectl create rolebinding clone-imported-disks -n <import namespace> \
        --role=clone-imported-disks --serviceaccount=<VM namespace>:default
    ```

## virtimportctl

`virtimportctl` creates imports without writing YAML. There is no release
binary yet: build it from the
[virt-import repository](https://github.com/kubevirt/virt-import) with
`make build`, which puts it at `bin/virtimportctl`.

```shell
$ virtimportctl create fedora --url docker://registry.example.com/vms/fedora:v1 \
    --secret registry-credentials --cert-configmap registry-ca --arch arm64
```

`create` also takes `--target-name` and `--storage-class`. Use `kubectl` to
inspect and delete imports.

## Cleanup

Deleting a `VirtualMachineImport` before it completes removes everything it
created, including the `DataVolumes` and PVCs. Once an import completes, the
`DataVolumes` and their PVCs are owned by the created VM or template and they are
deleted with it. Deleting a completed `VirtualMachineImport` only removes the
import itself.

## Permissions

Creating a `VirtualMachineImport` requires that you could create
`DataVolumes`, `VirtualMachines` and `VirtualMachineTemplates` in its namespace
yourself.

## Known limitations

- Reading the artifact does not use CDI's import proxy (`importProxy` in the
  `CDIConfig`) yet. On clusters that need a proxy to reach the registry,
  imports fail while reading the artifact.
