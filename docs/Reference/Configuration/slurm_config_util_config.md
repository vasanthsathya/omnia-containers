# Slurm Config Utility Configuration

The optional `slurm_config_util_config.yml` file controls input-path,
Slurm-share, backup-destination, and interactive behavior overrides for the
Utils Slurm configuration workflows.

After initializing Utils, edit:

```text
$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/slurm_config_util_config.yml
```

When this file is absent, the utility derives its inputs and output locations
from the active Omnia project.

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `omnia_config_path` | Absolute path | No | `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/omnia_config.yml` | Omnia configuration containing `slurm_cluster` and its `nfs_storage_name`. |
| `storage_config_path` | Absolute path | No | `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/storage_config.yml` | Storage configuration containing the matching NFS entry in `mounts`. |
| `pxe_mapping_path` | Absolute path | No | `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/nodes_slurm.yaml` | YAML `nodes_slurm.yaml` or CSV `pxe_mapping_file.csv` used to find the first `slurm_control_node_*` controller. The format is selected from the filename extension (`.csv` selects CSV; every other extension selects YAML). For the accepted headers and address selection, see [Mapping file format](#mapping-file-format). |
| `slurm_share_dir_name` | String | No | `slurm` | Active configuration directory below the selected NFS `mount_point`. |
| `slurm_backups_dir_name` | String | No | `slurm_backups` | Reserved directory-name setting. The current workflow selects its backup root through `slurm_backup_path`; do not use this field to change the backup destination. |
| `nfs_storage_name` | String | No | First `slurm_cluster` entry's `nfs_storage_name` | Selects a specific `storage_config.yml` mount by name. |
| `slurm_backup_path` | String | No | Utils project output | Absolute local directory or raw NFS export in `server:/export/path` format. |
| `backup_base_name` | String | No | `slurm_config` | Intended prefix for timestamped backup directories. For a reliable per-run override in the current source, pass `-e backup_base_name=<name>`. |
| `slurm_cleanup_confirm_token` | String | No | `YES` | Exact token required before deleting the active Slurm configuration. |
| `rollback_backup_list_limit` | Integer | No | `20` | Maximum number of backups displayed, newest first, during rollback selection. |

## Example

```yaml title="slurm_config_util_config.yml"
omnia_config_path: ""
storage_config_path: ""
pxe_mapping_path: ""

slurm_share_dir_name: "slurm"
slurm_backups_dir_name: "slurm_backups"
nfs_storage_name: ""

slurm_backup_path: "192.0.2.20:/exports/omnia/slurm"
backup_base_name: "slurm_config"

slurm_cleanup_confirm_token: "YES"
rollback_backup_list_limit: 20
```

## Input resolution

The three Slurm configuration operations resolve `omnia_config_path`,
`storage_config_path`, and `pxe_mapping_path` in this order:

1. Command-line extra variable.
2. Value in `slurm_config_util_config.yml`.
3. Project-derived default.

## Input file sourcing

By default, place the following files in
`$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/`:

| Utils input | Source |
|---|---|
| `omnia_config.yml` | Copy from `$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/omnia_config.yml`. |
| `storage_config.yml` | Copy from `$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/storage_config.yml`. |
| `nodes_slurm.yaml` | Copy the OpenCHAMI-generated mapping from `$OMNIA_DATA_PATH/openchami/workdir/nodes/nodes_slurm.yaml`. |
| `pxe_mapping_file.csv` | As a CSV alternative, copy from `$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/pxe_mapping_file.csv`. |

Copy the files into the Utils input directory; do not create symbolic links.
Alternatively, set the three path parameters in this file or pass them as
command-line extra variables to read the source files from another location.

## Mapping file format

The utility reads one mapping file and uses it only to find the Slurm
controller: the first node of the first `slurm_control_node_*` group, with its
hostname and IPv4 address. The utility never uses an IPv6 value. For the full
header of the Orchestrator mapping file, see
[PXE mapping file](../SampleFiles/pxe_mapping_file.md).

### CSV mapping file

The utility reads the columns of `pxe_mapping_file.csv` by name, not by
position.

| Item | Rule |
|---|---|
| Admin address column | `ADMIN_IPV4`. The previous name `ADMIN_IP` is deprecated and will be removed in a future release. The utility accepts it and shows a warning. |
| Required columns | `HOSTNAME`, `FUNCTIONAL_GROUP_NAME`, and `ADMIN_IPV4` or `ADMIN_IP`. |
| Ignored columns | `ADMIN_IPV6`, `BMC_IPV4`, `BMC_IPV6`, `BMC_IP`, `IB_*`, and all other columns. |
| Both `ADMIN_IP` and `ADMIN_IPV4` | The run fails before it changes anything. |
| IPv6 columns absent | The file works. |
| Admin address value | Every node must have a valid IPv4 address in the admin address column. An IPv6, malformed, or empty value fails. |

The canonical header, as the Orchestrator writes it, is:

```text title="Canonical header"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IPV4,BMC_MAC,BMC_IPV4,IB_NIC_NAME,IB_IPV4,IB_IPV6,ADMIN_IPV6,BMC_IPV6
```

The previous header is still accepted:

```text title="Previous header"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
```

### YAML mapping file

The `nodes_slurm.yaml` file lists each node with `ip_addrs` entries that have
a `network` name. The utility selects the admin address in this order:

1. The IPv4 entry named `management`.
2. The first IPv4 address of the node, when no entry has that name.

The utility ignores the `admin_ipv6` entry. A dual-stack node looks like this.
The controller address is `192.0.2.103`, whatever the order of the two entries.

```yaml title="nodes_slurm.yaml"
nodes:
  - name: slurm-control-node1
    group: slurm_control_node_rhel_10_2_x86_64
    interfaces:
      - mac_addr: 10:70:FD:36:5F:4C
        ip_addrs:
          - network: management
            ip_addr: 192.0.2.103
          - network: admin_ipv6
            ip_addr: fd00:10:43:1::102
```

All mapping checks run before any backup, cleanup, or rollback step. A failure
leaves the Slurm configuration unchanged. For the error messages and their
fixes, see
[PXE mapping file validation fails](../../Troubleshooting/utils/utils.md#pxe-mapping-file-validation-fails).

The backup destination uses a separate order:

1. Command-line `slurm_backup_path`.
2. `slurm_backup_path` in this configuration file.
3. `OMNIA_BACKUP_PATH`.
4. `$OMNIA_DATA_PATH/utils/output/$OMNIA_PROJECT_NAME/slurm_config_util`.

For example:

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run utils --tags slurm_config_backup \
      -e slurm_backup_path="/mnt/omnia-backups/slurm" \
      -e backup_base_name="before_upgrade"
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/utils/playbooks
    export ANSIBLE_CONFIG=../ansible.cfg
    ansible-playbook utils.yml --tags slurm_config_backup \
      -e slurm_backup_path="/mnt/omnia-backups/slurm" \
      -e backup_base_name="before_upgrade"
    ```

!!! warning

    Ensure the configured active Slurm path and backup destination are
    different. `slurm_config_cleanup` deletes the complete active Slurm
    configuration path, while `cleanup_slurm_config_backups` deletes every run
    directory below the resolved backup destination.

## Related documentation

- [Slurm Configuration Utilities](../../HowTo/utils/backup_slurm_config.md)
- [Clean Up Utils](../../HowTo/utils/cleanup_utils.md)
- [Utils Contract](../domain_contracts/utils_contract.md)
