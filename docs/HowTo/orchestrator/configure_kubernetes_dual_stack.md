# Configure Dual-Stack Service Kubernetes

Run the service Kubernetes cluster with both IPv4 and IPv6 on a flat admin network. IPv4 stays the default family. A flat cluster has all nodes in one admin subnet. IPv6-only clusters and IPv6 on multi-subnet Kubernetes clusters are not supported.

## Overview

With dual-stack enabled:

- Every pod receives an IPv4 address and an IPv6 address.
- A Service has the IPv4 family only, unless the Service asks for both families through its own `ipFamilyPolicy` (`PreferDualStack` or `RequireDualStack`).
- Cluster DNS is enabled over IPv4 first. It answers A records and, where the application supports IPv6, AAAA records.
- The cluster API endpoint is one field, `virtual_ip_address`. It accepts an IPv4 address, a dual-stack pair (IPv4 first), or a host name that resolves to at least an IPv4 address. An IPv6-only VIP, or a host name that resolves only to IPv6, is rejected. There is no separate IPv6 endpoint field.
- Omnia uses a host name for the API endpoint in `kubeadm` and in every join command. It registers the name in the OpenCHAMI CoreDNS service and adds it to `/etc/hosts` on every cluster node.
- The Kubernetes Node name stays the IPv4-derived name that flat clusters use today. The node IPv4 and IPv6 addresses are reported separately.
- External access to workloads uses a common host name and a MetalLB load-balancer pool that accepts IPv4 and IPv6 ranges.

IPv4-only inputs stay valid and deploy as before.

## Architecture

### Flat dual-stack cluster

All nodes share one admin subnet. kube-vip provides the API endpoint on layer 2. It runs with ARP enabled and handles IPv6 neighbor discovery (NDP) natively. MetalLB provides Service addresses on layer 2.

```mermaid
flowchart LR
    admin([Administrator / kubectl]) -->|"https://k8s-api.example.com:6443"| vip[kube-vip<br/>API endpoint VIP<br/>IPv4 + IPv6]
    vip --> cp1[Control plane 1<br/>IPv4 + IPv6]
    vip --> cp2[Control plane 2<br/>IPv4 + IPv6]
    vip --> cp3[Control plane 3<br/>IPv4 + IPv6]
    cp1 --- w1[Worker nodes<br/>IPv4 + IPv6]
    client([External client]) -->|"Service pool address<br/>IPv4 or IPv6"| mlb[MetalLB<br/>layer 2 pools]
    mlb --> w1
    w1 --> pods[Pods: IPv4 + IPv6<br/>Services: IPv4 by default]
```

### Cluster API hostname flow

Omnia publishes the cluster API host name before any node joins. It checks that the endpoint answers over TLS before the first control-plane or worker node joins.

```mermaid
flowchart TB
    cfg["virtual_ip_address<br/>and k8s_vip_hostname"] --> reg["Omnia registers the host name"]
    reg --> dns["OpenCHAMI CoreDNS<br/>A and AAAA records"]
    reg --> hosts["/etc/hosts on every cluster node<br/>written by cloud-init"]
    dns --> init["kubeadm init<br/>controlPlaneEndpoint = host name:6443"]
    hosts --> init
    init --> probe["TLS probe<br/>https://host name:6443/livez"]
    probe -->|"every declared family answers"| join["Control-plane and worker joins<br/>kubeadm join host name:6443"]
    probe -->|"a family does not answer"| stop["Joins stop<br/>the message names the family"]
```

### External communication

The Kubernetes API endpoint and the workload Service addresses are separate paths. Each path has its own owner, DNS name, certificate names, and firewall rules.

```mermaid
flowchart LR
    oim[OIM<br/>OpenCHAMI CoreDNS, repositories] -->|"resolves the cluster API host name"| nodes[Kubernetes nodes<br/>IPv4 + IPv6]
    site[Site DNS] -->|"A and AAAA records"| oim
    adm([Administrator]) -->|"TCP 6443<br/>API path"| api[kube-vip<br/>API endpoint]
    usr([Application user]) -->|"Service path<br/>IPv4 or IPv6"| pool[MetalLB pools<br/>IPv4 and IPv6]
    api --> nodes
    pool --> nodes
    nodes -->|"NFS (IPv4)"| nfs[(NFS storage)]
    nodes -->|"package and image pulls"| repo[Pulp repository on the OIM]
```

!!! note
    A MetalLB pool address is never used as the API endpoint, unless you enter it in `virtual_ip_address`.

## Prerequisites

- Each Kubernetes node has an IPv4 address and an IPv6 address on the admin network. For the OIM, see [Enable or disable dual-stack](../main/configure_environment.md#enable-or-disable-dual-stack-optional).
- All Kubernetes nodes are in one admin subnet. A flat cluster keeps layer 2 and kube-vip behavior.
- Reserve IPv4 and IPv6 ranges for pods, Services, and the load-balancer pool. They must not overlap each other, any physical network in `network_spec.yml`, or any node address.
- For a host name that you supply in `virtual_ip_address`, make sure the name resolves to at least an IPv4 address on the OIM and on every node. With cluster DNS enabled (`dns_enabled: true`), nodes resolve it through CoreDNS, which forwards to your site DNS. With cluster DNS disabled, nodes resolve it only through `/etc/hosts`. See [Configure Cluster DNS](configure_cluster_dns.md).

## Configure the inputs

Edit the deployed `service_k8s_cluster` entry (`deployment: true`) in `omnia_config.yml`:

```yaml title="File: omnia_config.yml"
service_k8s_cluster:
  - cluster_name: service_cluster
    deployment: true
    k8s_cni: "calico"
    # IPv4 range first, IPv6 range second
    k8s_service_addresses: "10.233.0.0/18,2001:db8:233::/112"
    k8s_pod_network_cidr: "10.233.64.0/18,2001:db8:233:64::/64"
    # Structured MetalLB pools. Takes precedence over pod_external_ip_range.
    pod_external_ip_ranges:
      - name: "default"
        auto_assign: true
        addresses:
          - "172.16.107.170-172.16.107.200"
          - "2001:db8:107:50::/64"
    enable_k8s_ha: true
    # IPv4 VIP, a dual-stack pair (IPv4 first), or a host name; an IPv6-only VIP is rejected
    virtual_ip_address: "172.16.107.1,2001:db8:107::1"
    k8s_vip_hostname: "k8s-api.example.com"
```

| Parameter | Dual-stack rule |
|---|---|
| `k8s_service_addresses`, `k8s_pod_network_cidr` | Accept an IPv4 range and an IPv6 range. List the IPv4 range first; IPv4 is the primary family. Prefix lengths must be valid, and the ranges must not overlap the node network. |
| `virtual_ip_address` | The cluster API endpoint. Accepts an IPv4 address, a dual-stack comma-separated pair (`<ipv4_vip>,<ipv6_vip>`, IPv4 first), or a pre-configured host name that resolves to at least an IPv4 address. An IPv6-only VIP, or a host name that resolves only to AAAA records, is rejected. Existing IPv4 values stay valid. When you supply a dual-stack pair, the IPv6 VIP must be a usable unicast address (global-unicast or ULA `fc00::/7`). Link-local (`fe80::/10`), loopback (`::1`), multicast, unspecified (`::`), and IPv4-mapped addresses are rejected. The IPv6 VIP must also sit within one of the IPv6 subnets declared for `admin_network` in `network_spec.yml`, so an admin IPv6 prefix must be configured. |
| `k8s_vip_hostname` | Optional. The cluster API host name. The default is `k8s-api.<cluster_domain>`, where the cluster domain comes from `SYSTEM_DOMAIN_NAME`. It lets you name the endpoint without pre-publishing the name on your site DNS. |
| `pod_external_ip_ranges` | Optional structured list of MetalLB pools. See [Load-balancer pools](#load-balancer-pools). |
| `pod_external_ip_range` | Legacy single string pool. Still supported. |

Validation fails before any change when a range overlaps, a prefix is invalid, or the endpoint name does not resolve. The message names the field and the check that failed. Validation also rejects:

- a VIP pair with IPv6 first, two addresses of the same family, or more than two addresses;
- a VIP address outside the admin network;
- an IPv6-only VIP, or a host name that resolves only to IPv6; and
- a `virtual_ip_address` host name together with a different `k8s_vip_hostname`. The message names the conflict.

### Cluster API endpoint

How the endpoint is built depends on `virtual_ip_address`:

| `virtual_ip_address` | What Omnia does |
|---|---|
| IPv4 address | Registers the host name in CoreDNS with an A record for the VIP. |
| Dual-stack pair | Registers both an A record and an AAAA record. kube-vip runs with ARP enabled and binds both comma-separated addresses. It handles IPv6 neighbor discovery natively. The VIP prefix lengths come from `admin_netmask_bits` and `ipv6_netmask_bits`. |
| Host name | Resolves the name through DNS to obtain the VIP addresses for kube-vip, and uses the name as the control-plane endpoint. |

In every mode, Omnia writes the host name with the VIP addresses to `/etc/hosts` on every cluster node through cloud-init. Nodes resolve the name reliably during early boot and before joining, even while CoreDNS restarts. When `dns_enabled` is `false`, Omnia skips the CoreDNS registration, and the nodes rely only on `/etc/hosts`.

Endpoint behavior:

- `kubeadm init` receives `controlPlaneEndpoint: <host name>:6443`. The `cluster-info` ConfigMap and its token signature carry the host name from the start.
- Every control-plane and worker join targets `<host name>:6443`.
- The endpoint is marked pending until kube-vip exists. It is not probed before then.
- The first control-plane node publishes the cluster root CA certificate. Before the first control-plane or worker node joins, Omnia checks each declared family with a TLS health probe, `https://<host name>:6443/livez`, that verifies the certificate against that CA. Each probe must return HTTP 200. The `/livez` endpoint allows anonymous access, so the probe needs no credentials. Omnia does not use ICMP ping. A declared family that does not answer stops the joins, and the message names the family.
- Control-plane and worker nodes join with a file-based `kubeadm join --config` that targets `<host name>:6443`.
- All cluster URLs, join commands, and kubeconfig files use the host name for every address family, so no URL contains a bracketed IPv6 literal.
- The API server certificate lists the cluster host name, the VIP addresses, the node host name, and the node IPv4 and IPv6 addresses.
- When a name has both A and AAAA records, the client's resolver policy chooses the family.

### Load-balancer pools

`pod_external_ip_ranges` defines one or more MetalLB pools. Each entry has these fields:

| Field | Type | Description |
|---|---|---|
| `name` | string | Pool name. |
| `auto_assign` | boolean | Whether MetalLB assigns addresses from the pool automatically. |
| `addresses` | list | IPv4 start-end ranges, for example `"10.50.10.10-10.50.10.50"`, and IPv6 CIDR blocks, for example `"2001:db8:50:10::/64"`. |

Precedence:

- If you define `pod_external_ip_ranges`, it configures the MetalLB pools.
- If you define only `pod_external_ip_range`, Omnia wraps it in a default auto-assigned pool.
- If you define both, `pod_external_ip_ranges` wins and a validation warning states that `pod_external_ip_range` is ignored. The two are never merged.

Each pool needs a unique `name`, and at most one pool for each IP family can have `auto_assign: true`. Omnia creates a layer 2 advertisement (`L2Advertisement`) for every pool, not only the first one. Reserve a range large enough to avoid overlap and to extend later. A pool must not overlap the node or Service ranges. A Service address from an undeclared pool is not assigned, and the event names the pool.

## Bootstrap contract

Omnia renders the Kubernetes configuration with one ordered contract:

| Item | Rule |
|---|---|
| Pod and Service ranges | IPv4 first, IPv6 second (`podSubnet`, `serviceSubnet`). |
| Primary Service family | IPv4. A Service is single-stack IPv4 unless it asks for both families. |
| Kubelet node address | The node IPv4 address and the node IPv6 address, IPv4 first, passed as the `node-ip` kubelet argument (`<node_ipv4>,<node_ipv6>`) in `nodeRegistration.kubeletExtraArgs` of the `kubeadm` configuration. Omnia does not write it to `/etc/sysconfig/kubelet`. |
| API advertise address | One address: the node IPv4 address. |
| Control-plane endpoint | The cluster API host name, set in `kubeadm-config.yaml`. kube-vip binds to the VIP addresses. |
| API server certificate names | The cluster host name, the VIP addresses, the node host name, the node IPv4 and IPv6 addresses, the standard Kubernetes service names, and the first Service address of each family. |
| CNI | Address pools for both families. IPv6 forwarding is enabled on the nodes. The IPv4 default route is unchanged. |
| Cluster DNS | The CoreDNS Service is on the IPv4 family and answers A and AAAA records. |
| First control-plane bootstrap | During `kubeadm init`, `/etc/hosts` on the first control-plane node maps the host name to its own node address, so the initialization connects locally. kube-vip uses `super-admin.conf` only during this step and then switches to `admin.conf`. After initialization, `/etc/hosts` points to the VIP. |
| Joins | The first control plane, later control planes, and workers use the same ranges and endpoint. Joining nodes run `kubeadm join --config` with a `JoinConfiguration` that targets `<host name>:6443` and sets the `node-ip` argument. Later control planes use `admin.conf`, never `super-admin.conf`. |

If the IPv6 ranges are set but the CNI has no IPv6 pool, the run fails before any application is installed and names the missing pool.

## Node identity

In a flat cluster the Kubernetes Node name stays the IPv4-derived name that nodes use today. Node IPv4 and IPv6 addresses are separate outputs: the kubelet uses both, and the API server advertises the IPv4 address. The per-node NFS directories keep their IPv4-based names and are unchanged.

## Component IPv6 support

| Component | Role | IPv6 in a flat dual-stack cluster |
|---|---|---|
| Kubernetes (`kubeadm`, kubelet, API server) | Control plane and nodes | Dual-stack pod and Service ranges. The kubelet has both node addresses. The advertise address is IPv4. |
| Calico (`k8s_cni: "calico"`) | Pod network | Address pools for both families. IPv6 forwarding is enabled on the nodes. |
| Flannel (RoCE) | Pod network | Not used. Provisioning stages and applies Calico. Setting `k8s_cni: flannel` together with dual-stack CIDRs is not bypassed. L2 validation rejects it, because Flannel does not support dual-stack in Omnia. Set `k8s_cni: calico`. |
| kube-vip | API endpoint VIP | IPv4, or an IPv4 and IPv6 pair. ARP is enabled, and IPv6 neighbor discovery is handled natively. An IPv6-only VIP is not supported. |
| MetalLB | Service addresses | IPv4 and IPv6 pools in layer 2 mode. |
| CoreDNS (cluster DNS) | Cluster DNS | Service on IPv4. Answers A and AAAA records. |
| OpenCHAMI CoreDNS | Node name resolution | Publishes A and AAAA records for the cluster API host name. |
| NFS subdirectory provisioner | Persistent storage | Storage traffic stays on IPv4. |
| PowerScale CSI (optional) | Persistent storage | Not changed by dual-stack. Storage traffic stays on IPv4. |

Applications without IPv6 support stay on IPv4.

## Verify

1. Check that the cluster API host name resolves on a control-plane node, and that the API answers over TLS:

    ```bash title="Run on: control-plane node"
    getent ahosts k8s-api.example.com
    curl --cacert /etc/kubernetes/pki/ca.crt -s -o /dev/null -w '%{http_code}\n' https://k8s-api.example.com:6443/livez
    ```

    The second command prints `200`.

2. Check each address family on the endpoint:

    ```bash title="Run on: control-plane node"
    curl -4 --cacert /etc/kubernetes/pki/ca.crt -s -o /dev/null -w '%{http_code}\n' https://k8s-api.example.com:6443/livez
    curl -6 --cacert /etc/kubernetes/pki/ca.crt -s -o /dev/null -w '%{http_code}\n' https://k8s-api.example.com:6443/livez
    ```

3. Check the node addresses:

    ```bash title="Run on: control-plane node"
    kubectl get nodes -o wide
    kubectl get node <node-name> -o jsonpath='{.status.addresses}'
    ```

    Each node lists IPv4 and IPv6 internal addresses.

4. Check the kubelet node address:

    ```bash title="Run on: Kubernetes node"
    grep node-ip /var/lib/kubelet/kubeadm-flags.env
    ```

    The value is `--node-ip=<node_ipv4>,<node_ipv6>`.

5. Check that pods have both families:

    ```bash title="Run on: control-plane node"
    kubectl get pod <pod> -o jsonpath='{.status.podIPs}'
    ```

6. Create a Service with `ipFamilyPolicy: RequireDualStack` and confirm that it has both cluster IPs. A default Service has the IPv4 family only.

7. Check the MetalLB pools, and call a `LoadBalancer` Service from outside the cluster over each family:

    ```bash title="Run on: control-plane node"
    kubectl get ipaddresspools -n metallb-system -o yaml
    ```

    ```bash title="Run on: external client"
    curl -4 http://<ipv4-pool-address>
    curl -6 "http://[<ipv6-pool-address>]"
    ```

## Upgrade and existing clusters

- IPv4-only clusters and inputs behave as before, except for these deliberate differences:
    - `virtual_ip_address` also accepts a host name and a dual-stack pair. Existing IPv4 values stay valid.
    - Omnia uses a host name for the control-plane endpoint and registers it in CoreDNS.
    - IPv6 resolution is added only when you declare dual-stack ranges.
- The Node name stays IPv4-derived in flat clusters. Existing clusters keep their node names.
- You cannot change the topology mode of a deployed cluster. The existing-cluster check rejects an unsupported change with its existing message.

## Troubleshooting

See [Kubernetes Issues](../../Troubleshooting/orchestrator/kubernetes.md).
