# Setup

## Environment requirements

- Ansible Automation Platform 2.6 or later (Platform Gateway authentication).
- **RHEL 8 or RHEL 9** on every EDT, garbd, EXT, and INT host.
  Percona XtraDB Cluster 8.0 does **not** support RHEL 10
  ([PXC 8.0.44-35 release notes](https://docs.percona.com/new/2025/12/10/percona-xtradb-cluster-8044-35-has-been-released/)).
- Network path from AAP to every managed host for SSH and MySQL
  administration (ports 3306, 4444, 4567, 4568 between PXC members).

## Deployment modes

| Mode | `demo_manage_infrastructure` | What CasC creates | Target host state |
|---|---|---|---|
| Lab / dev (default) | `true` | Scenario + lab setup/teardown job templates and workflows | Bring-your-own RHEL VMs; Ansible installs Percona |
| Customer / PoC | `false` | Scenario + preflight only | Percona already installed and configured |

## Supporting dependencies

| Dependency | Lab mode (`true`) | Customer mode (`false`) |
|---|---|---|
| Percona XtraDB Cluster (EDT) | Installed by `Setup - Install PXC` / `Bootstrap Cluster` | Pre-existing |
| Galera Arbitrator (`garbd`) | Installed by `Setup - Install Garbd` when `percona_edt_quorum_topology: garbd` (no-op for `third_master`) | Optional / pre-existing |
| Third EDT PXC master | Installed with the other EDT nodes when `percona_edt_quorum_topology: third_master` | Optional / pre-existing |
| Percona Server (EXT/INT replicas) | Installed by `Setup - Install Replicas` | Pre-existing |
| `mysql_config_editor` login-path | Created by `Setup - Configure Login Path` | Pre-existing |
| Shared TLS certs (`pxc-encrypt-cluster-traffic`) | Generated on first EDT host during setup | Pre-existing |
| RHEL base OS, SSH, sudo | Operator provides BYO VMs | Operator provides |

Official references used by the lab setup playbooks:

- [Install PXC on RHEL](https://docs.percona.com/percona-xtradb-cluster/8.0/yum.html)
- [Configure cluster on RHEL](https://docs.percona.com/percona-xtradb-cluster/8.0/configure-cluster-rhel.html)
- [Bootstrap the first node](https://docs.percona.com/percona-xtradb-cluster/8.0/bootstrap.html)
- [Galera Arbitrator](https://docs.percona.com/percona-xtradb-cluster/8.0/garbd-howto.html)
- [Encrypt PXC traffic](https://docs.percona.com/percona-xtradb-cluster/8.0/encrypt-traffic.html)
- [SELinux](https://docs.percona.com/percona-xtradb-cluster/8.0/selinux.html)

## Lab topology (BYO VMs)

Set **`percona_edt_quorum_topology`** in `demo_variables.yml`, then fill
**`percona_hosts.pa`** to match (leave PB slots as `CHANGE_ME_*` until
needed). Unused slots (third EDT when using `garbd`, or garbd when using
`third_master`) stay as `CHANGE_ME_*` and are omitted from inventory.

### Topology `garbd` (default) -- seven VMs

| Inventory group | Count | Role |
|---|---|---|
| `pa_edt` | 2 | Percona XtraDB Cluster masters (list order = restart order) |
| `pa_garbd` | 1 | Galera Arbitrator |
| `pa_ext_replica` | 2 | Percona Server async replicas (rolling: one stays up) |
| `pa_int_replica` | 2 | Percona Server async replicas (rolling: one stays up) |

### Topology `third_master` -- seven VMs

| Inventory group | Count | Role |
|---|---|---|
| `pa_edt` | 3 | Percona XtraDB Cluster masters (list order = restart order) |
| `pa_garbd` | 0 | Leave as `CHANGE_ME_*`; Setup/Teardown Garbd are no-ops |
| `pa_ext_replica` | 2 | Percona Server async replicas (rolling: one stays up) |
| `pa_int_replica` | 2 | Percona Server async replicas (rolling: one stays up) |

A leaner lab may leave the second EXT/INT slot as `CHANGE_ME_*` (CasC
omits placeholders); asserts only require at least one real replica FQDN
per vertical.

Always launch lab setup and demo workflows with `target_site=pa`.

`percona_hosts` is the single source of truth. CasC creates the Controller
inventory from it; `inventory.yml` is generated for local CLI runs (do not
edit it by hand).

## Configuration checklist

| # | Item | Where | Mode |
|---|---|---|---|
| 1 | ADM account username | `demo_variables.yml` (`adm_username`) | Always |
| 2 | AAP hostname / SCM URL | `demo_variables.yml` | Always |
| 3 | ADM password (**default**) or SSH private key | `vault.yml` (`vault_adm_password` or `vault_adm_ssh_private_key`) | Always |
| 4 | Percona root / repl / login-path passwords | `vault.yml` | Lab only |
| 5 | `demo_manage_infrastructure` | `demo_variables.yml` | Always |
| 6 | Host FQDNs (`percona_hosts`, lab needs `pa`) | `demo_variables.yml` | Always |
| 7 | EDT quorum topology (`garbd` or `third_master`) | `percona_edt_quorum_topology` | Always (lab default `garbd`) |
| 8 | systemd unit names (EDT / INT / EXT) | `percona_edt_service_name`, `percona_edt_bootstrap_service_name`, `percona_int_replica_service_name`, `percona_ext_replica_service_name` | Always (defaults match stock Percona 8.0) |
| 9 | MySQL account for `mysql` / `mysqladmin` | `percona_login_path_user` (not `adm_username`) | Always |
| 10 | Login-path name overrides (optional) | `percona_login_path_by_host` (FQDN → name; empty = hostname convention) | Always |
| 11 | MySQL client socket | `percona_mysql_socket` (environment default) and optional `percona_mysql_socket_by_host` (FQDN → path; empty = the default) | Always |

## Installing dependencies

```bash
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

## Configuring the artifact

```bash
cp ansible.cfg.example ansible.cfg
cp vault.yml.example vault.yml
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml

# Edit vault.yml (Controller + ADM password by default; optionally ADM
# SSH key instead; lab also needs Percona passwords), then encrypt it:
ansible-vault encrypt vault.yml

# Edit group_vars/all/demo_variables.yml: aap_hostname, demo_project_scm_url,
# adm_username, percona_login_path_user (MySQL account, not the SSH user),
# demo_manage_infrastructure, percona_edt_quorum_topology
# (garbd or third_master), percona_hosts (lab: fill pa to match topology),
# the per-vertical systemd unit names when they differ from stock
# Percona (percona_edt_service_name / percona_*_replica_service_name),
# percona_login_path_by_host when login-path names are non-standard,
# and percona_mysql_socket (plus percona_mysql_socket_by_host) when the
# Unix socket is not /var/lib/mysql/mysql.sock.
# inventory.yml is generated from percona_hosts by aap_config.yml (or
# playbooks/generate_local_inventory.yml) -- do not edit it by hand.

# Optional: regenerate local inventory.yml before any CLI run that needs -i
ansible-playbook playbooks/generate_local_inventory.yml
```

ADM Machine credential: set **one** of `vault_adm_password` (default) or
`vault_adm_ssh_private_key` in `vault.yml`. CasC omits the unset field so
the Controller credential receives only the chosen auth method. NOPASSWD
sudo is still expected for privilege escalation.

**Gitignore reminder:** `vault.yml` and `demo_variables.yml` never reach
AAP execution nodes. Secrets and config used by job templates must be
delivered either as AAP Credentials (ADM Machine credential above) or as
job template `extra_vars` baked at CasC-apply time (lab Percona passwords
and scenario flags in `job_templates*.yml`).

Customer/PoC credential note: when `demo_manage_infrastructure` is `false`,
you do not need the `[LAB/DEV ONLY]` Percona passwords in vault, and CasC
will not publish any setup/teardown templates capable of installing or
removing packages on target hosts. `aap_config.yml` does not fail if those
three keys are still `CHANGE_ME` or omitted. Lab setup is different: fill
them and re-run `aap_config.yml` before `WF - Lab Environment Setup`, because
that apply is what copies the passwords into the Setup job templates.

## Applying Configuration as Code

```bash
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

Safe to re-run; `infra.aap_configuration.dispatch` reconciles desired state.

## Lab environment bring-up

After CasC (with `demo_manage_infrastructure: true`):

1. Launch **WF - Lab Environment Setup** with `target_site=pa`, or run the
   numbered playbooks under `playbooks/setup/` in order from the CLI.
2. Launch **WF - Preflight Checks**.
3. Run the maintenance demo (see [procedures.md](procedures.md)).
4. When finished experimenting, launch **WF - Lab Environment Teardown**
   with confirmation set to `true`.

CLI equivalent:

```bash
ansible-playbook playbooks/setup/01_host_prep.yml -i inventory.yml -e target_site=pa --vault-id @prompt
ansible-playbook playbooks/setup/02_install_pxc.yml -i inventory.yml -e target_site=pa --vault-id @prompt
ansible-playbook playbooks/setup/03_configure_bootstrap_cluster.yml -i inventory.yml -e target_site=pa --vault-id @prompt
ansible-playbook playbooks/setup/04_install_garbd.yml -i inventory.yml -e target_site=pa --vault-id @prompt
ansible-playbook playbooks/setup/05_install_replicas.yml -i inventory.yml -e target_site=pa --vault-id @prompt
ansible-playbook playbooks/setup/06_configure_login_path.yml -i inventory.yml -e target_site=pa --vault-id @prompt
```

## Resetting / tearing down AAP objects

```bash
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```

This removes only the Organization, Credential, Inventory, Project, Labels,
Job Templates, and Workflow Templates this artifact created -- including
lab setup/teardown objects when they were created. It never removes
objects belonging to another artifact.
