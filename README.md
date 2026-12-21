# karpenter-provider-vsphere

Karpenter provider for VMWare Vsphere

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE)
for the full license text and [NOTICE](NOTICE) for upstream attributions.

## About
This repository is intended to run together with [cloud-provider-vsphere](https://github.com/AbsaOSS/cloud-provider-vsphere) to provide a complete Karpenter implementation for vSphere environments.

## Description
This is a Karpenter provider for VMware vSphere that enables automatic node provisioning and scaling for Kubernetes clusters running on vSphere infrastructure. It allows you to dynamically provision virtual machines as Kubernetes nodes based on workload requirements, reducing the need for manual infrastructure management and optimizing resource utilization.

Key capabilities:
- Automatic VM provisioning based on pod scheduling requirements
- Integration with vSphere resources (datastores, networks, compute pools)
- Support for multiple Kubernetes distributions (RKE2, kubeadm)
- Flexible node templating via VsphereNodeClass API
- Tag-based resource discovery and VM management
- Custom user data support (cloud-config and ignition formats)

# Required flags

| Flag             | Environment variable | Required |
|------------------|----------------------|----------|
| cluster-name     | CLUSTER_NAME         | true     |
| cluster-endpoint | CLUSTER_ENDPOINT     | true     |
| vsphere-endpoint | GOVC_URL             | true     |
| vsphere-username | GOVC_USERNAME        | true     |
| vsphere-password | GOVC_PASSWORD        | true     |
| vsphere-path     | VSPHERE_FOLDER       | true     |
| vsphere-insecure | GOVC_INSECURE        | false    |
| join-token       | JOIN_TOKEN           | true     |
| kube-distro      | KUBE_DISTRO          | true     |
| zone             | ZONE                 | true     |
| region           | REGION               | true     |
| vm-discovery     | VM_DISCOVERY         | false    |

`vm-discovery` selects how the controller recognises the virtual machines of this cluster when it
lists and garbage-collects them:
* `tags` (default) - by the `karpenter.sh/clustername` tag. Only powered-on, tagged virtual machines are seen.
* `extraconfig` - also by the ownership markers that the controller writes into the virtual machine when it clones it
  (since v3.6.0). Garbage collection then removes a virtual machine whose NodeClaim is gone even when it is powered off
  or has no tags, which is what an interrupted launch leaves behind. Virtual machines without markers are handled as with `tags`.
  If vCenter cannot read a virtual machine whose name starts with the cluster name (connection state `inaccessible`, for
  example during a datastore outage), listing fails and nothing is garbage-collected until it is readable again or removed
  from the inventory. A virtual machine in the `invalid` state is skipped.


# About supported distros
* `rke2` -  as first class citizen
* `kubeadm` - to be implemented
* `rke2airgapped` - expects rke2 artifacts to be baked-in into node image

# VsphereNodeClass API
Besides `VSPHERE_FOLDER` (vsphere folder to place virtulal machines on), all placement settings are defined in `VsphereNodeClass` resource. This is done via selectors:
* `.spec.computeSelector` - defines how to search for desired resourcePool
* `.spec.datastoreSelector` - defines how to search for desired datastore
* `.spec.networkSelector` - difines how to discover network
* `.spec.imageSelector` - VM Template to use for VM Clone

All selectors have `tag` and `name` properties, those are mutually exclusive. Karpenter will find a resource either by Tag or Name. Tags are evaluated first, if no tag is found, name will be used. If both are specified, tag will be used.

* `.spec.instanceTypes` - a list of desired instance types:
  - `os`: linux
  - `cpu`: number of CPUS
  - `memory`: amount of memory in gigabytes
  - `region`: region topology
  - `zone`: zone topology
  - `maxPods`: maxPods to pass to kubelet (not implemented)
* `.spec.diskSize` - a desired root volume size in Gigabytes

* `.spec.tags` - a list of tags to apply to Karpenter managed virtual machines
  [!NOTE]
  At least two tags must be specified explicitly:
  * `topology.kubernetes.io/zone` and `k8s-zone` to satisfy Vsphere Cloud controller manager which bootstraps Kubernetes node and removes `unitialized` Taint.


* `.spec.userdata`:
  - `type` - Either `ignition` or `cloud-config`
  - `additionalUserdata` - extra init data to be merged with distribution specific
  - `cloud-config` supports `write_files` and `runcmd` statements
  - `ignition` data must be supplied it `butane` format
