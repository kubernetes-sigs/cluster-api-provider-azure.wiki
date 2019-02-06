# Cluster-API Azure Roadmap

## V1Alpha1
### WIP
* HA ETCD Cluster
* HA Control Plane

## MVP
* Docs are updated and correct
* Cluster-API Cluster build creates: 
  * Vnet
  * VMs:
    * 1 Control Plane Node, co-located ETCD
    * 1 Worker Node
    * 1 SSH Bastion Node
  * API Server LoadBalancer
  * Subnets:
    * Control Plane
    * Node
  * Security Groups created and attached to appropriate Subnets:
    * Control Plane
    * Node
* Private IP addresses for all nodes
* Public IP address for API Server LoadBalancer
* Builds based off the `Master` branch will successfully stand up a cluster.

## Baseline
* Migrate code repo from Platform9 to Kubernetes-Sigs
* PROW integration
* Github integration
