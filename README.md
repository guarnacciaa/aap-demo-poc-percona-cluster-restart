![Status](https://img.shields.io/badge/Status-WIP-yellow)
![Red Hat AAP](https://img.shields.io/badge/AAP-2.6+-red)
![CasC](https://img.shields.io/badge/CasC-infra.aap__configuration-blue)
![Percona XtraDB Cluster](https://img.shields.io/badge/Percona%20XtraDB%20Cluster-8.0-blue)

# PoC: Percona Cluster Management

Proof of Concept artifact automating a controlled, quorum-aware
rolling restart of a Percona XtraDB Cluster (the primary master pair) and
its async Percona Server replicas, orchestrated end to end from Ansible
Automation Platform. Lab mode can also install and configure the cluster
on bring-your-own RHEL 8/9 hosts before you run the maintenance scenario.

> **Work in progress.** Fill `percona_hosts` and the
> [configuration checklist](docs/setup.md#configuration-checklist)
> in `demo_variables.yml` before any live run.

## How to run the demo

| Phase | What happens | Reference |
|---|---|---|
| 1. Configure | Copy `.example` files, fill in real values, apply CasC | [Quick start](#quick-start) |
| 2. Lab setup (optional) | Launch `WF - Lab Environment Setup` when `demo_manage_infrastructure=true` | [docs/setup.md](docs/setup.md) |
| 3. Validate environment | Launch `WF - Preflight Checks` | [docs/procedures.md](docs/procedures.md) |
| 4. Restart | Launch `WF - Percona Cluster Maintenance`, approve the gate | [docs/procedures.md](docs/procedures.md) |
| 5. Verify | Run `playbooks/verify.yml` | [docs/verification.md](docs/verification.md) |

```bash
# 1. Install collections
ansible-galaxy collection install -r collections/requirements.yml -p collections

# 2. Configure secrets and variables (see docs/setup.md for full detail)
cp vault.yml.example vault.yml && ansible-vault encrypt vault.yml
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml

# 3. Apply Configuration as Code
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

Then, from the Controller UI: optionally run **WF - Lab Environment Setup**,
then **WF - Preflight Checks**, then **WF - Percona Cluster Maintenance**,
selecting the target architecture (PA/PB) on each.

## Quick start

See the commands above and the full walkthrough in [docs/setup.md](docs/setup.md).

## Deployment modes

| Mode | Flag | CasC publishes | Target hosts |
|---|---|---|---|
| Lab / dev (default) | `demo_manage_infrastructure: true` | Scenario + lab setup/teardown | BYO RHEL 8/9 VMs (`percona_hosts.pa`); Ansible installs Percona. Host count depends on `percona_edt_quorum_topology` (see below) |
| Customer / PoC | `demo_manage_infrastructure: false` | Scenario + preflight only | Pre-existing Percona (`percona_hosts` FQDNs) |

**RHEL note:** PXC 8.0 supports RHEL 8 and RHEL 9 only -- not RHEL 10.

## Scenario overview

This scenario considers the Percona database tier only -- with no
application-tier coordination. The operator selects one architecture
(PA or PB); the workflow then rolling-restarts every vertical of that
site, one host at a time, in this order:

1. **INT replicas** (Percona Server async) -- stop `mysqld`, reboot,
   validate `SHOW REPLICA STATUS` before the next host.
2. **EXT replicas** (same methodology).
3. **EDT primary masters** (Galera / PXC) -- detect bootstrap vs standard
   unit, stop it, reboot, ensure `mysql.service` is running, and validate
   Primary/quorum before the next master (2 or 3 nodes depending on
   topology).

Replicas run before EDT so the Galera source stays writable while
exposure verticals roll. Within EDT, one-node-at-a-time matches
[Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html);
official PXC docs do not define INT/EXT ordering relative to the cluster.

**Restart methodology**: this artifact's scenarios simulate a restart
performed after an OS patching activity, so every node is genuinely
rebooted at the OS level, not just service-bounced. That is a deliberate
departure from the narrower service-bounce guidance in the same Percona
page linked above.

A single manual approval gate precedes the whole run. Choose how the EDT
cluster keeps an odd voting set via `percona_edt_quorum_topology` in
`demo_variables.yml` before applying CasC:

| Value | EDT voting set | Lab hosts (PA) |
|---|---|---|
| `garbd` (default) | 2 PXC masters + Galera Arbitrator | 2 EDT + 1 garbd + 2 EXT + 2 INT |
| `third_master` | 3 PXC masters (no garbd) | 3 EDT + 2 EXT + 2 INT |

See [garbd howto](https://docs.percona.com/percona-xtradb-cluster/8.0/garbd-howto.html)
and [failover / rule of 3s](https://docs.percona.com/percona-xtradb-cluster/8.0/failover.html).

**Out of scope for this artifact**: other middleware components (caches,
ESB, and similar), and any application-tier coordination.

## Architecture

```mermaid
flowchart TB
    subgraph AAP["Ansible Automation Platform"]
        Setup["WF - Lab Environment Setup"]
        WF["WF - Percona Cluster Maintenance"]
        AP["Approve Percona Cluster Maintenance"]
        JT_INT["Percona INT Replica Restart"]
        JT_EXT["Percona EXT Replica Restart"]
        JT_EDT["Percona Master Rolling Restart"]
        Setup --> WF
        WF --> AP --> JT_INT --> JT_EXT --> JT_EDT
    end

    subgraph INT_v["INT: async replicas"]
        I1["INT replica(s)"]
    end

    subgraph EXT_v["EXT: async replicas"]
        E1["EXT replica(s)"]
    end

    subgraph EDT_garbd["EDT when topology = garbd"]
        direction LR
        M1["Master 1"]
        M2["Master 2"]
        G["garbd"]
    end

    subgraph EDT_3["EDT when topology = third_master"]
        direction LR
        N1["Master 1"]
        N2["Master 2"]
        N3["Master 3"]
    end

    JT_INT -- "stop, reboot, verify replication" --> INT_v
    JT_EXT -- "stop, reboot, verify replication" --> EXT_v
    JT_EDT -- "stop, reboot, validate quorum" --> EDT_garbd
    JT_EDT -- "stop, reboot, validate quorum" --> EDT_3
    M1 -. "replicates to" .-> E1
    M2 -. "replicates to" .-> I1
    N1 -. "replicates to" .-> E1
    N2 -. "replicates to" .-> I1
```

## Repository structure

| Path | Purpose |
|---|---|
| `group_vars/all/demo_variables.yml.example` | Includes `percona_hosts` (single source of truth for FQDNs) |
| `inventory.yml` | Generated local inventory (gitignored); do not edit by hand |
| `group_vars/all/` | Configuration as Code, including `*_infra.yml` lab templates |
| `playbooks/aap_config.yml` / `aap_cleanup.yml` | Apply / remove this artifact's AAP objects |
| `playbooks/setup/` | Ordered lab install/configure playbooks (`01_` … `06_`) |
| `playbooks/teardown/` | Ordered lab uninstall playbooks |
| `playbooks/demo/` | Maintenance restart playbooks |
| `playbooks/preflight/` | Read-only environment checks |
| `roles/` | Host automation for restart and lab setup |
| `docs/` | Setup, procedures, verification, testing log |

## Prerequisites

| Collection | Tier | Why |
|---|---|---|
| `infra.aap_configuration` | Validated | Configuration as Code for AAP objects |
| `ansible.controller` | Certified | `aap_cleanup.yml` deletes and organization-deletion guard |
| `ansible.posix` | Certified | firewalld, SELinux, service primitives |

- AAP 2.6 or later.
- RHEL 8 or 9 on target hosts (not RHEL 10).

## Step-by-step deployment

See [docs/setup.md](docs/setup.md).

## Running the demo

See [docs/procedures.md](docs/procedures.md).

## Job templates and workflows

| Name | Type | Mode | Purpose |
|---|---|---|---|
| Percona INT Replica Restart | Job Template | Always | INT replica restart, one host at a time |
| Percona EXT Replica Restart | Job Template | Always | EXT replica restart, one host at a time |
| Percona Master Rolling Restart | Job Template | Always | EDT Galera master restart, one node at a time |
| Preflight - Connectivity | Job Template | Always | SSH reachability |
| Preflight - Credentials and Sudo | Job Template | Always | ADM auth + NOPASSWD sudo |
| Preflight - MySQL Login Path | Job Template | Always | `mysqladmin --login-path` |
| Preflight - Percona Cluster Quorum | Job Template | Always | EDT Primary/ready before maintenance |
| Setup - Host Prep | Job Template | Lab | OS assert, firewall, SELinux permissive |
| Setup - Install PXC | Job Template | Lab | Install PXC + shared TLS certs |
| Setup - Bootstrap Cluster | Job Template | Lab | Bootstrap/join Galera cluster |
| Setup - Install Garbd | Job Template | Lab | Galera Arbitrator (no-op when `third_master`) |
| Setup - Install Replicas | Job Template | Lab | Percona Server + async replication |
| Setup - Configure Login Path | Job Template | Lab | ADM `mysql_config_editor` login-path |
| Teardown - * | Job Template | Lab | Matching uninstall steps |
| WF - Percona Cluster Maintenance | Workflow | Always | Approval → INT → EXT → EDT |
| WF - Preflight Checks | Workflow | Always | All preflight checks in parallel |
| WF - Lab Environment Setup | Workflow | Lab | Ordered setup chain |
| WF - Lab Environment Teardown | Workflow | Lab | Ordered teardown chain |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Lab setup MySQL auth fails with password `CHANGE_ME` | Lab Percona passwords were still placeholders when `aap_config.yml` baked Setup template extra_vars | Set `vault_percona_root_password`, `vault_percona_repl_password`, and `vault_percona_login_path_password`, then re-run `aap_config.yml` before lab setup. Customer/PoC (`demo_manage_infrastructure: false`) does not need them |
| PXC packages hidden on RHEL 8 | AppStream `mysql` module still enabled | Re-run Setup - Host Prep (`dnf module disable mysql`) |
| Quorum assertion fails after master restart | `wsrep_cluster_size` dropped or status not Primary | Investigate manually; do not restart the second master -- see [crash recovery](https://docs.percona.com/percona-xtradb-cluster/8.0/crash-recovery.html) |
| Replication assertion fails | Replica lag or unhealthy source | Check the corresponding EDT master's quorum, then re-run the single failing node |
| garbd fails with SSL cipher error | Missing `socket.ssl_cipher` | Lab garbd template sets `AES128-SHA256` per official garbd docs |
| `mysqladmin` / `mysql` fails with `Can't connect to local MySQL server through socket` | The client picked up a `[client]` socket from the host `my.cnf` (or a login-path) that is not the socket `mysqld` is listening on | Set `percona_mysql_socket` (or `percona_mysql_socket_by_host` for one FQDN) to the socket that exists on the host, re-run `aap_config.yml`, then re-run the job. Every client call passes `--socket` so the host `my.cnf` cannot override it |
| `Access denied for user '<unix-user>'@'localhost' (using password: NO)` | The client did not apply the login-path and fell back to the SSH account. The MySQL account is `percona_login_path_user`, which is separate from `adm_username` | Set `percona_login_path_user` to the MySQL account, re-run `aap_config.yml`, then re-run the job. The password still comes from `adm_username`'s `.mylogin.cnf`. In lab, also re-run Setup - Configure Login Path so that file is rewritten for the new account |

## Reset / teardown

```bash
# Remove lab packages from hosts (lab mode)
# Launch WF - Lab Environment Teardown with confirmation true

# Remove AAP objects created by this artifact
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```

## References

- Percona XtraDB Cluster 8.0 documentation (install, configure, bootstrap,
  encrypt traffic, garbd, SELinux, failover, restarting nodes) --
  https://docs.percona.com/percona-xtradb-cluster/8.0/
- Percona Server 8.0 RPM install --
  https://docs.percona.com/percona-server/8.0/yum-repo.html
