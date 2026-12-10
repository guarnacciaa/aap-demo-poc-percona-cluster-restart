# Verification

`playbooks/verify.yml` is a strictly read-only smoke test, safe to run at
any time, including right after `aap_config.yml`, after lab setup, or after
either restart playbook. It does not change any state.

## What it checks

### Local configuration (localhost)

- Always-required variables (`adm_username`, `percona_login_path_user`, `demo_manage_infrastructure`). `percona_login_path_user` is the MySQL account, not the SSH user.
- Lab Percona vault passwords are not checked here. They are optional for CasC and used only by lab setup.

### EDT primary masters (`{{ target_site }}_edt`)

- `mysql.service` is `running` (via [[host-configuration-patterns]]-style
  `service_facts`).
- `SHOW STATUS WHERE Variable_name IN (...)` reports `wsrep_cluster_status
  == Primary` and `wsrep_ready == ON`.

### EXT/INT replicas (`{{ target_site }}_ext_replica` / `_int_replica`)

- `mysqld.service` is `running`.
- `SHOW REPLICA STATUS\G` reports `Replica_IO_Running: Yes` and
  `Replica_SQL_Running: Yes`.

## Running it

```bash
ansible-playbook playbooks/verify.yml -e target_site=pa --vault-id @prompt
```

## Restart methodology: full OS reboot (patching-restart simulation)

This artifact's scenarios simulate a restart performed after an OS
patching activity, so `roles/percona_master_restart` and
`roles/percona_replica_restart` genuinely reboot each node at the OS
level, matching the full OS reboot wording.

This is a deliberate departure from the narrower official Percona
documentation on restarting a cluster node, which only requires a
service bounce:

> To restart a cluster node, shut down MySQL and restart it. [...] When it
> rejoins, the node should synchronize using IST.
> -- [Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html)

That guidance is the right call for a routine config-change or
version-upgrade rolling restart; a full host reboot is the right call for
the post-patching restart drill this artifact automates. Provisional --
revisit if the scenario's intent changes.

## Terminology note: `SHOW SLAVE STATUS` vs `SHOW REPLICA STATUS`

MySQL 8.0.22+ introduced `SHOW REPLICA STATUS` / `Replica_IO_Running` /
`Replica_SQL_Running`, deprecating the legacy `SHOW SLAVE STATUS` /
`Slave_IO_Running` / `Slave_SQL_Running` form
([MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/show-replica-status.html)).
This artifact uses the modern, documented terminology throughout, even
though some environments still use the legacy form -- per the
preference for better-documented procedures
over their indicative, as-given commands.

## `[[ansible.mysql]]` collection note

This artifact deliberately omits `ansible.mysql` from
`collections/requirements.yml`, for the same reason documented in the
related scenario: the collection's Python modules use PyMySQL, which
cannot read the `mysql_config_editor` `.mylogin.cnf` login-path file the
target environment relies on. `ansible.builtin.command` against
`mysql`/`mysqladmin --login-path=... --user=<percona_login_path_user> --socket=...` is used instead throughout. `--user` is the MySQL account and is independent of `adm_username`. The client runs as root so it reads `/root/.mylogin.cnf`.
The socket is `percona_mysql_socket`, or the host's entry in
`percona_mysql_socket_by_host` when that map is set.
