# Utils Issues

Use these resolutions for the current Utils environment, cluster-log
collection, OIM domain-log backup, unattended operating-system installation,
Slurm configuration management, and cleanup workflows. The Utils Ansible log is
`/var/log/omnia/utils/utils.log`.

## Environment precheck fails

???+ note "Symptom"

    `./omnia.sh --run utils --tags precheck` reports a hostname, domain,
    administrative IP, data-path, or environment-file failure.

??? note "Resolution"

    1. Confirm `/etc/omnia/omnia.env` exists and contains the intended OIM
       values.
    2. Compare `SYSTEM_HOSTNAME` with `hostname -s` and
       `SYSTEM_DOMAIN_NAME` with `hostname -d`.
    3. Confirm `SYSTEM_ADMIN_NIC_IPV4` is assigned to an OIM interface.
    4. Confirm `OMNIA_DATA_PATH` exists and is writable.
    5. Rerun `./omnia.sh --setup-venv` only after preserving intentional
       environment customizations.

## Utils input file is missing

???+ note "Symptom"

    `collect_pxe.yml`, `install_os_config.yml`, `backup_oim_logs_config.yml`,
    or the optional `slurm_config_util_config.yml` is not present in the active
    project input directory.

??? note "Resolution"

    1. From `src/main`, run `./omnia.sh -i utils`.
    2. Confirm `OMNIA_DATA_PATH` and `OMNIA_PROJECT_NAME` select the expected
       project.
    3. Edit the staged file under
       `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/`.

## Log collection is incomplete

???+ note "Symptom"

    The support archive contains warnings or an
    `SSH_COLLECTION_FAILED.txt` marker for one or more nodes.

??? note "Resolution"

    1. Verify that the node address in `collect_pxe.yml` is correct.
    2. Confirm passwordless SSH access from the OIM to the affected node.
    3. Review the warning records in `metadata.json` for unreachable nodes,
       missing sources, or collection errors.
    4. Correct the reported issue and rerun
       `./omnia.sh --run utils --tags collect`.

## A node address in collect_pxe.yml is not valid

???+ note "Symptom"

    Validation fails with `collect_pxe_config: '<value>' is not a valid node
    address`, `contains invalid node address`, or `contains reserved IP
    address`.

??? note "Resolution"

    1. Replace the reported value with a DNS hostname (RFC 1123), an IPv4
       address, or an IPv6 address.
    2. Use only global unicast (`2000::/3`) or unique-local (`fc00::/7`) IPv6
       addresses. Link-local, loopback, multicast, unspecified, IPv4-mapped,
       site-local, and IETF-reserved addresses fail validation.
    3. Do not use IPv4 loopback, `0.0.0.0`, or `255.255.255.255`.
    4. Rerun `./omnia.sh --run utils --tags collect`.

    The role-level check reports only the first invalid value. The input
    validator names every group and value that is not valid. Correct all
    reported values before you rerun.

    For the accepted forms, see
    [collect_pxe.yml](../../Reference/Configuration/collect_pxe.md#accepted-node-address-forms).

## General Utils cleanup removes stored Slurm backups

???+ note "Symptom"

    `./omnia.sh --run utils --tags cleanup` completes, but
    Slurm configuration backup run directories have been removed.

??? note "Resolution"

    This is expected in the current source. The general `cleanup` tag includes
    `cleanup_slurm_config_backups`. Restore required content from an external
    copy. In future runs, use only the scoped cleanup tag for the workflow that
    must be cleaned.

## Slurm configuration input cannot be resolved

???+ note "Symptom"

    A Slurm configuration operation reports a missing `omnia_config.yml`,
    `storage_config.yml`, or PXE mapping file, or reports an empty
    `slurm_cluster` configuration.

??? note "Resolution"

    1. Confirm `OMNIA_DATA_PATH` and `OMNIA_PROJECT_NAME` select the deployed
       Slurm project.
    2. Review path overrides in
       `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/slurm_config_util_config.yml`.
    3. When using the defaults, confirm that `omnia_config.yml`,
       `storage_config.yml`, and `nodes_slurm.yaml` were copied into
       `$OMNIA_DATA_PATH/utils/input/$OMNIA_PROJECT_NAME/`.
    4. Confirm that the selected `omnia_config.yml` contains a nonempty
       `slurm_cluster` list.
    5. Confirm that its `nfs_storage_name` matches a `mounts[].name` value in
       `storage_config.yml`.
    6. Confirm that the YAML or CSV node mapping exists at the resolved path.

## Slurm controller is not found in the mapping

???+ note "Symptom"

    The utility reports that the Slurm controller functional group is missing
    from the PXE mapping.

??? note "Resolution"

    1. For `nodes_slurm.yaml`, confirm that at least one node's `group` begins
       with `slurm_control_node_` and has an IPv4 admin address.
    2. For `pxe_mapping_file.csv`, confirm that `FUNCTIONAL_GROUP_NAME`,
       `HOSTNAME`, and `ADMIN_IPV4` (or the deprecated `ADMIN_IP`) are
       populated for a `slurm_control_node_*` row.
    3. Correct `pxe_mapping_path` when the wrong mapping was selected and rerun
       the operation.

## PXE mapping file validation fails

???+ note "Symptom"

    A Slurm configuration operation stops with a message that starts with
    `PXE mapping file <path>`, or shows a warning about the `ADMIN_IP` column.
    The message ends with `No Slurm configuration was changed.`, except for the
    controller-group message, which is shown in the previous entry.

??? note "Resolution"

    | Message | Cause | Resolution |
    |---|---|---|
    | `has both 'ADMIN_IP' and 'ADMIN_IPV4' columns. Remove 'ADMIN_IP' (deprecated) and keep 'ADMIN_IPV4'.` | The header mixes the previous and the new column names. | Delete the `ADMIN_IP` column, or use the file as the Orchestrator wrote it. |
    | `has neither an 'ADMIN_IPV4' nor an 'ADMIN_IP' column. Found columns: <list>.` | The CSV file has no admin address column. | Use the Orchestrator `pxe_mapping_file.csv`. |
    | `is missing the required column(s): <list>.` | `HOSTNAME` or `FUNCTIONAL_GROUP_NAME` is missing. | Add the column. |
    | `column '<column>' must hold an IPv4 address for every node. Invalid value(s): <node>='<value>'.` | A CSV node has an IPv6, malformed, or empty admin address. | Enter a valid IPv4 address for each node that the message lists. |
    | `node(s) <names> have no IPv4 admin address (address name 'management' or any IPv4 address). An IPv4 admin address is required.` | A YAML node has no IPv4 address. | Add an IPv4 address named `management` to each node that the message lists. |
    | `has no 'nodes' list.` | The YAML file has no `nodes` list. | Use the generated `nodes_slurm.yaml`. |
    | `node(s) at position(s) <numbers> of the 'nodes' list have no 'name' or no 'group'.` | A YAML node is incomplete. | Add `name` and `group` to the nodes at the listed positions. |
    | `DEPRECATION WARNING: the 'ADMIN_IP' column of <path> is deprecated and will be removed in a future release. Use 'ADMIN_IPV4' instead.` | The file uses the previous header. The run continues. | Rename the column to `ADMIN_IPV4`. |

    For the accepted headers and address selection, see
    [Mapping file format](../../Reference/Configuration/slurm_config_util_config.md#mapping-file-format).

## Slurm backup destination fails

???+ note "Symptom"

    `slurm_config_backup` cannot create the local destination or mount the
    configured NFS export.

??? note "Resolution"

    1. Confirm that `slurm_backup_path` is an absolute local path or uses
       `server:/export/path` NFS syntax.
    2. Confirm that the OIM can reach and mount the export and has write
       permission and sufficient capacity.
    3. Check whether a CLI `slurm_backup_path` or `OMNIA_BACKUP_PATH` is
       overriding `slurm_config_util_config.yml`.
    4. Verify that the completed run contains the controller directories,
       `slurm.conf`, `munge.key`, and checksum entries in `metadata.json`.

## No Slurm configuration backup is available

???+ note "Symptom"

    `slurm_config_rollback` reports that no backups were found or does not list
    an expected backup.

??? note "Resolution"

    1. Resolve the same `slurm_backup_path` used when the backup was created.
    2. Confirm that timestamped run directories exist immediately below the
       destination.
    3. Confirm the selected run contains
       `<controller>/etc/slurm/slurm.conf`; a backup without this file cannot
       be restored.
    4. Restore an externally retained backup to the destination when the
       backup cleanup workflow removed the original.

## Slurm rollback cannot recover a stale NFS mount

???+ note "Symptom"

    The on-disk restore completes, but `/etc/slurm`, `/etc/munge`, or
    `/etc/my.cnf.d` remains stale on the Slurm controller after the automatic
    remount attempt.

??? note "Resolution"

    1. On the Slurm controller, run the applicable command for each path
       reported as stale:

        ```bash title="Run on: Slurm controller node"
        umount -l /etc/slurm && mount /etc/slurm
        umount -l /etc/munge && mount /etc/munge
        umount -l /etc/my.cnf.d && mount /etc/my.cnf.d
        ```

    2. Confirm that the restored files can be read.
    3. Rerun rollback:

        === "Using omnia.sh (recommended)"

            ```bash
            cd <OMNIA_SOURCE_PATH>/src/main
            ./omnia.sh --run utils --tags slurm_config_rollback
            ```

        === "Using ansible-playbook"

            ```bash
            source /opt/omnia/activate-omnia.sh
            cd <OMNIA_SOURCE_PATH>/src/utils/playbooks
            export ANSIBLE_CONFIG=../ansible.cfg
            ansible-playbook utils.yml --tags slurm_config_rollback
            ```

## Slurm rollback cannot reconfigure the controller

???+ note "Symptom"

    Rollback reports that `slurmctld` is inactive, `scontrol` is unavailable,
    or `scontrol reconfigure` failed after the files were restored.

??? note "Resolution"

    1. Treat the on-disk configuration as already changed.
    2. Run `systemctl status munge slurmdbd slurmctld --no-pager` on the
       controller.
    3. Review `journalctl -u slurmctld -n 50 --no-pager` and correct the
       restored configuration.
    4. Confirm that `scontrol` is installed and in `PATH`.
    5. Start the required services and run `scontrol reconfigure` again.

## Source ISO or checksum validation fails

???+ note "Symptom"

    The installation workflow reports that `source_iso_path` does not exist or
    that `source_iso_checksum` does not match.

??? note "Resolution"

    1. Confirm the source ISO is readable from the OIM.
    2. Calculate its SHA-256 checksum and compare it with
       `source_iso_checksum`.
    3. Replace a partial or corrupted ISO before rerunning the workflow.

## Custom ISO NFS path cannot be resolved

???+ note "Symptom"

    ISO build, Kickstart generation, or deployment cannot resolve
    `custom_iso_path` to a local NFS mount.

??? note "Resolution"

    1. Use `server:/export/path/file.iso` format.
    2. Confirm the export is mountable from the OIM.
    3. Confirm the path below the mounted export matches the path in
       `custom_iso_path`.
    4. Confirm the target iDRAC can reach the same NFS server and export.

## SSH public-key validation fails

???+ note "Symptom"

    The installation validator cannot find `ssh_public_key_path`.

??? note "Resolution"

    Create the default key or configure an existing public key:

    ```bash title="Run on: OIM"
    ssh-keygen -t rsa -b 4096 -N "" -f /root/.ssh/id_rsa
    ```

    The default public-key path is `/root/.ssh/id_rsa.pub`.

## Existing node blocks reinstallation

???+ note "Symptom"

    The target administrative IP already accepts SSH and the workflow stops.

??? note "Resolution"

    Keep `force_reinstall: false` when the node must be protected. Set it to
    `true` only after confirming that the selected node and `install_disk` may
    be reimaged.

## Installation does not become reachable

???+ note "Symptom"

    iDRAC starts the installation but SSH verification times out.

??? note "Resolution"

    1. Check the iDRAC virtual console and one-time virtual-CD boot status.
    2. Verify `target_admin_ipv4`, `network_device`, netmask, gateway, and DNS.
    3. Confirm the injected root public key is correct.
    4. Increase `ssh_verify_retries` or `ssh_verify_delay` when installation
       needs more time.

## Deprecated install-OS parameter warning

???+ note "Symptom"

    Validation prints `DEPRECATION WARNING: 'target_bmc_ip' is deprecated` or
    `DEPRECATION WARNING: 'target_admin_ip' is deprecated`.

??? note "Resolution"

    In `install_os_config.yml`, rename `target_bmc_ip` to `target_bmc_ipv4` and
    `target_admin_ip` to `target_admin_ipv4`. The workflow continues to run
    while the deprecated names are present.

## Install-OS parameter names have different values

???+ note "Symptom"

    Validation fails with `install_os_config.yml has both 'target_bmc_ip' and
    'target_bmc_ipv4' with different values` or the same message for
    `target_admin_ip` and `target_admin_ipv4`.

??? note "Resolution"

    Remove the deprecated name (`target_bmc_ip` or `target_admin_ip`) and keep
    the `target_bmc_ipv4` or `target_admin_ipv4` value that is correct. Both
    parameters must hold a valid IPv4 address.

## Registry host validation fails

???+ note "Symptom"

    Validation of `oci_image_ingest_config.yml` reports one of the following
    (`<name>` is the registry name and `<host>` is the value that you set):

    - `registries[<name>]: registry_host (or registry_hostname) must not
      include a port; the port is given in registry_port`
    - `registries[<name>]: registry_host '<host>' must be given without
      brackets`
    - `registries[<name>]: registry_host '<host>' is not allowed; a global
      unicast or unique-local IPv6 address is required`
    - `registries[<name>]: registry_host '<host>' is not a valid host name or
      IP address`
    - `registries[<name>]: 'registry_hostname' and 'registry_host' are both set
      with different values. Remove 'registry_hostname' (deprecated) and keep
      'registry_host'.`
    - A warning: `registries[<name>]: 'registry_hostname' is deprecated; rename
      it to 'registry_host'. 'registry_hostname' will be removed in a future
      release.`

??? note "Resolution"

    | Message | Resolution |
    |---|---|
    | Must not include a port | Remove the port from `registry_host` and set `registry_port`. |
    | Must be given without brackets | Enter the IPv6 address without brackets, for example `fd00::200`. |
    | Is not allowed; a global unicast or unique-local IPv6 address is required | Use a global unicast (`2000::/3`) or unique-local (`fc00::/7`) IPv6 address. Link-local, loopback, multicast, and other IPv6 classes are not accepted. |
    | Is not a valid host name or IP address | Correct the value. |
    | Both names are set with different values | Remove `registry_hostname` and keep `registry_host`. |
    | Deprecation warning | Rename `registry_hostname` to `registry_host`. The warning appears only when validation passes. |

    For the accepted forms, see
    [Registry settings](../../HowTo/utils/registry_automation.md#registry-settings).

## S3 host_base validation fails

???+ note "Symptom"

    The `oci_image_ingest` precheck stops before it makes any change and
    reports one of the following (`<path>` is the path of the `.s3cfg` file and
    `<value>` is the `host_base` value):

    - `Precheck failed: <path> key 'host_base' is empty or missing.`
    - `Precheck failed: <path> key 'host_base' '<value>' is an unbracketed IPv6
      address; an IPv6 host_base must be bracketed, for example
      '[fd00::200]:9021'.`
    - `Precheck failed: <path> key 'host_base' '<value>' is malformed.`

??? note "Resolution"

    | Message | Resolution |
    |---|---|
    | `host_base` is empty or missing | Run Image Build Manager with `--tags prepare` to create the file, or set `host_base`. |
    | Unbracketed IPv6 address | Add the brackets, for example `[fd00::200]:9021`. |
    | Malformed | Correct the value. An IPv6 address must be global unicast or unique-local. |

    For the accepted forms, see
    [S3 endpoint and boot endpoint](../../HowTo/utils/registry_automation.md#s3-endpoint-and-boot-endpoint).

## Orchestrator rejects PXE boot after OCI ingest with an IPv6 S3 host

???+ note "Symptom"

    `s3_configurations.boot_endpoint_url` in `build_status.yml` is empty, and
    the run output shows a `boot_endpoint_url reason` line. The Orchestrator
    rejects PXE boot for the endpoint.

??? note "Resolution"

    Run Image Build Manager so that its `build_status.yml` carries an
    IPv4-reachable `boot_endpoint_url`, and then rerun `oci_image_ingest`. For
    details, see
    [S3 endpoint and boot endpoint](../../HowTo/utils/registry_automation.md#s3-endpoint-and-boot-endpoint).

## Related documentation

- [Utils overview](../../HowTo/utils/index.md)
- [Install an OS unattended](../../HowTo/utils/install_os_unattended.md)
- [Back up OIM logs](../../HowTo/utils/backup_oim_logs.md)
- [Slurm configuration utilities](../../HowTo/utils/backup_slurm_config.md)
- [Slurm config utility configuration](../../Reference/Configuration/slurm_config_util_config.md)
- [Clean up Utils](../../HowTo/utils/cleanup_utils.md)
- [Collect cluster logs](../../Operations/collect_cluster_logs.md)
- [Log management](../../Operations/log_management.md)
