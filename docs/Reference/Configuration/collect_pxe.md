# collect_pxe.yml

This Utils input selects the provisioned nodes from which the log-collection
playbook gathers data.

## Location

```text
$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/collect_pxe.yml
```

Add node addresses below the appropriate functional-group key. The current
source recognizes these groups:

- `service_kube_control_plane_rhel_10_0_x86_64`
- `service_kube_node_rhel_10_0_x86_64`
- `slurm_control_node_rhel_10_0_x86_64`
- `slurm_node_rhel_10_0_x86_64`
- `slurm_node_rhel_10_0_aarch64`
- `login_node_rhel_10_0_x86_64`
- `login_compiler_node_rhel_10_0_aarch64`

## Accepted node address forms

Each entry accepts one of the following forms:

| Form | Rule |
|---|---|
| DNS hostname | RFC 1123 hostname. A value that contains only digits and dots is not a hostname. |
| IPv4 address | Dotted-quad address with each octet from 0 through 255. Loopback (`127.0.0.0/8`), `0.0.0.0`, and `255.255.255.255` are rejected. |
| IPv6 address | Global unicast (`2000::/3`) or unique-local (`fc00::/7`) address without a zone index. |

Validation rejects every other IPv6 range, including link-local, loopback,
multicast, unspecified, IPv4-mapped, site-local, and IETF-reserved addresses.
If an entry is not valid, validation stops before collection starts and names
the invalid value and the accepted forms. For the resolution, see
[Utils Issues](../../Troubleshooting/utils/utils.md#a-node-address-in-collect_pxeyml-is-not-valid).

!!! note

    Validation accepts an IPv6 address as a node address. It does not confirm
    that log collection connects to a node by using that address.

## Usage example

```yaml title="File: $OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/collect_pxe.yml"
service_kube_control_plane_rhel_10_0_x86_64:
  - 192.168.1.10

service_kube_node_rhel_10_0_x86_64:
  - 192.168.1.20

slurm_control_node_rhel_10_0_x86_64:
  - 192.168.1.30

slurm_node_rhel_10_0_x86_64:
  - 192.168.1.40
  - compute-node-01.example.com
  - 2001:db8::40
```

Leave a functional group without entries when no nodes from that group should
be included.
