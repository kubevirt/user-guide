# Allocating dedicated CPUs with Dynamic Resource Allocation (DRA)

**FEATURE STATE:** v1.10.0: Alpha

Use Kubernetes [Dynamic Resource Allocation (DRA)](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/) to allocate exclusive host CPUs to a VM that requests [dedicated CPU placement](dedicated_cpu_resources.md).
KubeVirt creates a `ResourceClaim` for the VirtualMachineInstance (VMI) and attaches it to the virt-launcher pod.
The CPU DRA driver pins the pod's compute container to the allocated host CPUs. The launcher then pins the guest vCPUs within that CPU set.

## Feature gate

The `CPUsWithDRA` feature gate was introduced in v1.10.0 and is disabled by default.
After completing the prerequisites below, [enable the gate on the KubeVirt CR](../cluster_admin/activating_feature_gates.md#how-to-activate-a-feature-gate).
It applies cluster-wide to newly launched VMIs that request dedicated CPUs. With the gate disabled, kubelet CPU Manager handles dedicated CPU allocation.

## Prerequisites

- **Kubernetes DRA with consumable capacity.** Enable `DRAConsumableCapacity` if it is disabled. Kubernetes v1.36 and later enable it by default.
- **Worker nodes.** Use cgroup v2 and set `cpuManagerPolicy: none` on the nodes that will run the CPU DRA driver. See the [kubelet configuration prerequisites](https://github.com/kubernetes-sigs/dra-driver-cpu/blob/main/docs/user/configuration.md#kubelet-configuration-prerequisites).
- **CPU DRA driver.** Follow the [driver installation guide](https://github.com/kubernetes-sigs/dra-driver-cpu/blob/main/docs/user/installation.md) to deploy the driver in grouped mode. The container runtime must have Node Resource Interface (NRI) and Container Device Interface (CDI) enabled. Confirm that the `dra.cpu` `DeviceClass` exists and the driver publishes CPU capacity in `ResourceSlice` objects.

    Keep `publishNodeAllocatableResourceMapping` disabled. For this Alpha workflow, the launcher pod mirrors the claimed CPU count in its CPU requests and limits. See the [driver workload requirements](https://github.com/kubernetes-sigs/dra-driver-cpu/blob/main/docs/user/workload-requirements.md).

## Creating a VM with dedicated CPUs

Save the following manifest as `vm-cpu-dra.yaml`. The `dedicatedCpuPlacement: true` setting requests an exclusive host CPU for each of the VM's two vCPUs.

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-cpu-dra
spec:
  runStrategy: Always
  template:
    spec:
      domain:
        cpu:
          sockets: 1
          cores: 2
          threads: 1
          dedicatedCpuPlacement: true
        resources:
          limits:
            memory: 256Mi
        devices:
          disks:
            - name: containerdisk
              disk:
                bus: virtio
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/cirros-container-disk-demo:latest
```

Apply the VM manifest.

```bash
kubectl apply -f vm-cpu-dra.yaml
```

## Verifying the allocation

Once the VMI and its claim exist, check them in the namespace where you created the VM.

```bash
kubectl get vmi vm-cpu-dra
kubectl get resourceclaim vm-cpu-dra-generated-kubevirt-generic-cpu -o yaml
```

Check that the VMI reaches `Running`. In the claim, check that `metadata.ownerReferences` identifies the VMI and `status.allocation.devices.results` lists the CPU DRA driver.
If the launcher pod stays `Pending` and the claim has no allocation, check the pod's scheduling events for a missing `DeviceClass` or insufficient CPU capacity in a single group.

### Verifying CPU pinning

After the VMI reaches `Running`, use the claim's `status.reservedFor` field to find the launcher pod. Run the following commands from an account with permission to exec into the pod.

```bash
namespace=$(kubectl get vmi vm-cpu-dra -o jsonpath='{.metadata.namespace}')
pod=$(kubectl get resourceclaim vm-cpu-dra-generated-kubevirt-generic-cpu \
  -o jsonpath='{.status.reservedFor[?(@.resource=="pods")].name}')

kubectl exec "$pod" -c compute -- cat /sys/fs/cgroup/cpuset.cpus.effective
kubectl exec "$pod" -c compute -- virsh \
  --connect 'qemu+unix:///session?socket=/var/run/libvirt/virtqemud-sock' \
  vcpupin "${namespace}_vm-cpu-dra" --live
```

The effective CPU set should contain two host CPU IDs for this example. In the `virsh vcpupin` output, each vCPU should be pinned to a different host CPU from that set.

## Known limitations

- [Live migration](live_migration.md) is unavailable for VMIs with DRA-allocated CPUs.
- The API rejects `spec.domain.cpu.numa.guestMappingPassthrough` for VMIs that request dedicated CPUs while `CPUsWithDRA` is enabled. See [NUMA](numa.md) for guest NUMA configuration with CPU Manager.
