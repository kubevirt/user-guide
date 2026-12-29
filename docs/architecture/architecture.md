# Architecture

KubeVirt is built using a service-oriented architecture and a choreography
pattern.

## Stack

```text
      +---------------------+
      | KubeVirt            |
    ~~+---------------------+~~
      | Orchestration (K8s) |
      +---------------------+
      | Scheduling (K8s)    |
      +---------------------+
      | Container Runtime   |
    ~~+---------------------+~~
      | Operating System    |
      +---------------------+
      | Virtual (KVM)       |
    ~~+---------------------+~~
      | Physical            |
      +---------------------+
```

Users requiring virtualization services communicate with the Virtualization API
(see below), which in turn communicates with the Kubernetes cluster to schedule
the requested VirtualMachineInstances (VMIs). Scheduling, networking, and storage
are all delegated to Kubernetes, while KubeVirt provides the virtualization functionality.

## Additional Services

KubeVirt provides additional functionality to your Kubernetes cluster for virtual machine management.
Kubernetes Pods are created by submitting a Pod specification to the Kubernetes API server. This specification is then transformed into an object inside the API server. This object has a specific type, or *kind*, as it is called in the specification.

A Pod is an object of kind `Pod`. Controllers within Kubernetes know how to handle these Pod objects. When a new Pod object is observed, those controllers perform the necessary actions to bring the Pod to life and make it match the desired state.

KubeVirt uses this same mechanism. It adds three things to provide this new functionality:

1. Additional types, called [Custom Resource Definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) (CRDs), are added to the Kubernetes API.
2. Additional controllers handle cluster-wide logic associated with these new types.
3. Additional daemons handle node-specific logic associated with these new types.

Once all three components are in place, users can:

- Create objects of these new types in Kubernetes (VMIs, in our case).
- Rely on the new controllers to schedule VMIs on a host.
- Rely on a daemon, `virt-handler`, to manage each host alongside the `kubelet`, launching and configuring VMIs until they match the desired state.

One final note: both controllers and daemons run as Pods (or similar workloads) on top of the Kubernetes cluster; they are not installed alongside Kubernetes.
The new resource types are also defined through the Kubernetes API server. This allows users to interact with Kubernetes to manage VMIs.

The following diagram illustrates how the additional controllers and daemons
communicate with Kubernetes and where the additional types are stored:

![Architecture diagram](../assets/architecture.png "Architecture")

A simplified version is also available:

![Simplified architecture diagram](../assets/architecture-simple.png "Simplified architecture")

## Application Layout

- Cluster
  - KubeVirt components
    - `virt-controller`
    - `virt-handler`
    - `libvirtd`
    - …
  - KubeVirt-managed Pods
    - VMI Foo
    - VMI Bar
    - …
  - KubeVirt custom resources
    - VirtualMachine (VM) Foo
      - VirtualMachineInstance (VMI) Foo
    - VirtualMachineInstanceReplicaSet (VMIRS) Bar
      - VirtualMachineInstance (VMI) Bar

A VirtualMachineInstance (VMI) is the custom resource that represents the basic, ephemeral building block of an instance. In many cases, users do not create this object directly; instead, a higher-level resource creates it.

Higher-level resources for VMIs include:

- **VirtualMachine (VM):** A stateful VM that can be stopped and started while retaining its configuration and persistent data.
- **VirtualMachineInstanceReplicaSet (VMIRS):** Similar to a Pod ReplicaSet, a VMIRS manages a group of ephemeral VMIs with similar configurations defined in a template.

## Native Workloads

KubeVirt is deployed on top of a Kubernetes cluster. This means that you can continue to run Kubernetes-native workloads alongside the VMIs managed through KubeVirt.

Furthermore, if you can run native workloads and have KubeVirt installed, you should also be able to run VM-based workloads.

For example, application operators should not require additional permissions to use cluster features for VMs compared with using those features with a regular
Pod.

From a security perspective, installing and using KubeVirt must not grant users any permissions they do not already have for native workloads. For example, a
non-privileged application operator must never gain access to a privileged Pod through a KubeVirt feature.

## The Razor

We love virtual machines and believe they are important, so we work hard to make
them easy to use in Kubernetes. But even more than VMs, we value good design and modular, reusable components.

We frequently face a dilemma: should we solve a problem in KubeVirt in a way that is optimized specifically for VMs, or should we take a longer path and introduce the solution for Pod-based workloads as well?

To help make these decisions, we came up with the **KubeVirt Razor**:

> If something is useful for Pods, we should not implement it only for VMs.

For example, we discussed how VMs should connect to external network resources.
The quickest approach might seem to be adding KubeVirt-specific code to attach a VM to a host bridge. However, we chose the longer path of integrating with [Multus](https://github.com/k8snetworkplumbingwg/multus-cni) and [CNI](https://github.com/containernetworking), and improving those projects.

## VirtualMachine

A `VirtualMachine` provides additional management capabilities for a VirtualMachineInstance in the cluster. These include:

- API stability.
- Controller-level start, stop, and restart capabilities.
- Offline configuration changes that are propagated when the VirtualMachineInstance is recreated.
- Ensuring that the VirtualMachineInstance is running when it is supposed to be.

It focuses on a 1:1 relationship between the controller instance and a virtual machine instance. In many ways, it is similar to a
[StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
with `spec.replicas` set to `1`.

## How to use a VirtualMachine

When a VirtualMachine is in the Running state, it ensures that a VirtualMachineInstance object with the same name is present in the cluster.
The desired state is controlled by the `spec.runStrategy` field. For more information about run strategies, see [Run Strategies](../compute/run_strategies.md).

### Starting and stopping

Virtual machines can be started and stopped imperatively or declaratively.
Setting `spec.runStrategy` to `Always` or `Halted` means that the system continuously tries to ensure that the virtual machine is running or stopped,
respectively:

```sh
# Start the virtual machine:
kubectl patch virtualmachine vm --type merge -p \
    '{"spec":{"runStrategy": "Always"}}'

# Stop the virtual machine:
kubectl patch virtualmachine vm --type merge -p \
    '{"spec":{"runStrategy": "Halted"}}'
```

With the `Manual` run strategy, the user chooses when to start or stop the VM.
The system does not perform these actions automatically:

```sh
# Start the virtual machine:
virtctl start vm

# Stop the virtual machine:
virtctl stop vm
```

For more details, see the section on a VM's [life cycle](../user_workloads/lifecycle.md).

### Controller status

Once a VirtualMachineInstance is created, its state is tracked through the VirtualMachine's `status.created` and `status.ready` fields. If a
VirtualMachineInstance exists in the cluster, `status.created` is `true`. If the VirtualMachineInstance is also ready, `status.ready` is `true`.

If a VirtualMachineInstance reaches a final state while `spec.runStrategy` is set to `Always`, the VirtualMachine controller sets `status.ready` to `false` and recreates the VirtualMachineInstance.

Additionally, the `status.printableStatus` field provides a high-level summary of the VirtualMachine's state. This information is also displayed when listing
VirtualMachines using the CLI:

```text
$ kubectl get virtualmachines
NAME     AGE   STATUS    VOLUME
vm1      4m    Running
vm2      11s   Stopped
```

The following states are currently supported and describe the VirtualMachine's status. States may be added or removed in future releases, so avoid relying on them in automated programs:

- **Stopped:** The virtual machine is stopped and is not expected to start.
- **Provisioning:** Cluster resources associated with the virtual machine (for example, DataVolumes) are being provisioned and prepared.
- **Starting:** The virtual machine is being prepared to run.
- **Running:** The virtual machine is running.
- **Paused:** The virtual machine is paused.
- **Migrating:** The virtual machine is being migrated to another host.
- **Stopping:** The virtual machine is in the process of stopping.
- **Terminating:** The virtual machine and its associated resources (VirtualMachineInstance, DataVolumes, and so on) are being deleted.
- **Unknown:** The virtual machine's state could not be determined, typically because of an error communicating with the host on which it is running.

### Restarting

A VirtualMachineInstance can be restarted by deleting it. This also propagates configuration changes from the VirtualMachine's template:

```sh
# Restart the virtual machine (this deletes the instance):
kubectl delete virtualmachineinstance vm
```

To restart a VirtualMachine named `vm` using `virtctl`:

```sh
virtctl restart vm
```

This performs a normal restart of the VirtualMachineInstance and reschedules it on a new `virt-launcher` Pod.

To force-restart a VirtualMachine named `vm` using `virtctl`:

```sh
virtctl restart vm --force --grace-period=0
```

This attempts a normal restart and also deletes the VirtualMachineInstance's `virt-launcher` Pod, setting `GracePeriodSeconds` to the value passed to the command.

Currently, only `grace-period=0` is supported.

!!! warning "Note"
    A force restart can cause data corruption. Use it only when necessary, such as after a kernel panic or when a VirtualMachine is unresponsive to normal
    restarts.

### Fencing considerations

A VirtualMachine will not restart or recreate a VirtualMachineInstance until the current VirtualMachineInstance has been deleted from the cluster.

### Exposing as a Service

A VirtualMachine can be exposed as a Service. The Service becomes available once the VirtualMachineInstance starts, without requiring additional interaction.

For example, you can expose the SSH port (22) as a `ClusterIP` Service using `virtctl` after creating the VirtualMachine but before starting it:

```sh
virtctl expose virtualmachine vmi-ephemeral \
    --name vmiservice --port 27017 --target-port 22
```

All Service exposure options that apply to a VirtualMachineInstance also apply to a VirtualMachine.

See [Service Objects](../network/service_objects.md) for more details.

## When to use a VirtualMachine

### When API stability is required between restarts

A `VirtualMachine` ensures that the VirtualMachineInstance's API configuration remains consistent between restarts. A typical example is a license bound to the firmware UUID of a virtual machine. The `VirtualMachine` ensures that the UUID remains the same without requiring the user to manage it manually.

One of the main benefits is that users can still make use of defaulting logic when a stable API configuration is needed.

### When configuration updates should be picked up on the next restart

Use a `VirtualMachine` when its VirtualMachineInstance configuration should be modifiable within the cluster and those changes should take effect the next time the VirtualMachineInstance restarts. This does not involve hotplugging.

### When you want the cluster to manage an individual VirtualMachineInstance

Kubernetes is a declarative system. You can specify that a
VirtualMachineInstance should be running, and the `VirtualMachine` controller will try to ensure that it stays running.

!!! info "Note"
    The current behavior assumes that if a VirtualMachineInstance is defined as
    needing to run, it should be running. This differs from many traditional
    virtualization platforms, where VMs remain stopped after being switched
    off. Restart policies may be added if needed. Please provide your use case
    if you need this functionality.

### Example

```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  labels:
    kubevirt.io/vm: vm-cirros
  name: vm-cirros
spec:
  runStrategy: Halted
  template:
    metadata:
      labels:
        kubevirt.io/vm: vm-cirros
    spec:
      domain:
        devices:
          disks:
          - disk:
              bus: virtio
            name: containerdisk
          - disk:
              bus: virtio
            name: cloudinitdisk
        machine:
          type: ""
        resources:
          requests:
            memory: 64M
      terminationGracePeriodSeconds: 0
      volumes:
      - name: containerdisk
        containerDisk:
          image: kubevirt/cirros-container-disk-demo:latest
      - cloudInitNoCloud:
          userDataBase64: IyEvYmluL3NoCgplY2hvICdwcmludGVkIGZyb20gY2xvdWQtaW5pdCB1c2VyZGF0YScK
        name: cloudinitdisk
```

Save this manifest as `vm.yaml` and submit it to Kubernetes to create the controller instance:

```sh
kubectl create -f vm.yaml
```

```text
virtualmachine "vm-cirros" created
```

Because `spec.runStrategy` is set to `Halted`, no VMI will be created:

```sh
kubectl get vmis
```

```text
No resources found.
```

Now start the VirtualMachine:

```sh
virtctl start vm-cirros
```

A VirtualMachineInstance named `vm-cirros` should now be created:

```sh
kubectl describe vm vm-cirros
```

```text
Name:         vm-cirros
Namespace:    default
Labels:       kubevirt.io/vm=vm-cirros
Annotations:  <none>
API Version:  kubevirt.io/v1
Kind:         VirtualMachine
Metadata:
  Cluster Name:
  Creation Timestamp:  2018-04-30T09:25:08Z
  Generation:          0
  Resource Version:   6418
  Self Link:           /apis/kubevirt.io/v1/namespaces/default/virtualmachines/vm-cirros
  UID:                 60043358-4c58-11e8-8653-525500d15501
Spec:
  Run Strategy:  Always
  Template:
    Metadata:
      Creation Timestamp:  <nil>
      Labels:
        Kubevirt . Io / Ovmi:  vm-cirros
    Spec:
      Domain:
        Devices:
          Disks:
            Disk:
              Bus:        virtio
            Name:         containerdisk
            Volume Name:  containerdisk
            Disk:
              Bus:        virtio
            Name:         cloudinitdisk
            Volume Name:  cloudinitdisk
        Machine:
          Type:
        Resources:
          Requests:
            Memory:                      64M
      Termination Grace Period Seconds:  0
      Volumes:
        Name:  containerdisk
        Registry Disk:
          Image:  kubevirt/cirros-registry-disk-demo:latest
        Cloud Init No Cloud:
          User Data Base 64:  IyEvYmluL3NoCgplY2hvICdwcmludGVkIGZyb20gY2xvdWQtaW5pdCB1c2VyZGF0YScK
        Name:                 cloudinitdisk
Status:
  Created:  true
  Ready:    true
Events:
  Type    Reason            Age   From                              Message
  ----    ------            ----  ----                              -------
  Normal  SuccessfulCreate  15s   virtualmachine-controller  Created virtual machine: vm-cirros
```

### Kubectl command-line interactions

You can use `kubectl` to manage a VirtualMachine from the command line. The following examples demonstrate common operations:

```sh
# Define a virtual machine:
kubectl create -f vm.yaml

# Start the virtual machine:
kubectl patch virtualmachine vm --type merge -p \
    '{"spec":{"runStrategy":"Always"}}'

# View the virtual machine's status and associated events:
kubectl describe virtualmachine vm

# View the status and associated events of the created instance:
kubectl describe virtualmachineinstance vm

# Stop the virtual machine:
kubectl patch virtualmachine vm --type merge -p \
    '{"spec":{"runStrategy":"Halted"}}'

# Restart the virtual machine (this deletes the instance):
kubectl delete virtualmachineinstance vm

# Implicit cascading deletion (deletes the VirtualMachine and then its VMI):
kubectl delete virtualmachine vm

# Explicit cascading deletion:
kubectl delete virtualmachine vm --cascade=true

# Orphan deletion (the running VMI is detached, not deleted).
# Recreating the VirtualMachine can lead to adoption of the VMI:
kubectl delete virtualmachine vm --cascade=false
```
