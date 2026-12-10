# Procedures

## Lab path (bring-your-own RHEL hosts)

Use this path when `demo_manage_infrastructure` is `true`.

1. Set `percona_edt_quorum_topology` (`garbd` or `third_master`) and fill
   matching PA hosts in `demo_variables.yml` `percona_hosts.pa`
   (RHEL 8/9, SSH + NOPASSWD sudo). See [setup.md](setup.md#lab-topology-byo-vms).
2. Apply CasC (`playbooks/aap_config.yml`) -- this also writes `inventory.yml`
   for local CLI runs.
3. Launch **WF - Lab Environment Setup** with `target_site=pa` and wait
   for every node to succeed (prep → PXC → bootstrap → garbd [no-op when
   `third_master`] → replicas → login-path).
4. Launch **WF - Preflight Checks** for `pa` and confirm every check is green.
5. Launch **WF - Percona Cluster Maintenance** for `pa`, approve the gate,
   and let INT → EXT → EDT restart in that order.
6. Run `playbooks/verify.yml -e target_site=pa` (regenerate `inventory.yml`
   first if hosts changed: `playbooks/generate_local_inventory.yml`).
7. Optional: **WF - Lab Environment Teardown** with confirmation `true` to
   uninstall lab packages and close firewall ports.

## Customer / PoC path (pre-existing Percona)

Use this path when `demo_manage_infrastructure` is `false`.

1. Fill `percona_hosts` in `demo_variables.yml` with the pre-existing
   Percona FQDNs; confirm ADM login-path works on those hosts.
2. Apply CasC (scenario + preflight templates only).
3. Launch **WF - Preflight Checks**, then **WF - Percona Cluster Maintenance**.

## Running a full maintenance cycle

1. Launch `WF - Preflight Checks` for the target architecture (`pa` or
   `pb`) and confirm every node passes. See
   [Preflight checks](#preflight-checks) below.
2. Launch `WF - Percona Cluster Maintenance` for the same architecture.
3. Approve the "Approve Percona Cluster Maintenance" workflow approval node
   when ready to proceed. Set the approval node's timeout and approver
   RBAC directly in the Controller UI -- these are not expressible via
   `infra.aap_configuration` CasC fields. Document the agreed timeout here
   once set for the target environment.
4. The workflow restarts the selected architecture in this order:
   1. every INT replica (one at a time, replication validated before the next);
   2. every EXT replica (same);
   3. every EDT Galera master (one at a time, inventory order, Primary/quorum
      validated before the next -- 2 masters with `garbd`, or 3 with
      `third_master`).
   Async replicas run before EDT so the Galera source stays writable while
   exposure verticals roll. Within EDT, one-node-at-a-time matches
   [Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html).
5. Run `ansible-playbook playbooks/verify.yml -e target_site=<pa|pb> --vault-id @prompt`
   (or the equivalent read-only check from the Controller UI) to confirm
   steady state once the workflow completes.

Equivalently, from the CLI against a local checkout:

```bash
ansible-playbook playbooks/generate_local_inventory.yml

ansible-playbook playbooks/demo/percona_replica_restart.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=int --vault-id @prompt

ansible-playbook playbooks/demo/percona_replica_restart.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt

ansible-playbook playbooks/demo/percona_master_rolling_restart.yml \
  -i inventory.yml -e target_site=pa --vault-id @prompt

ansible-playbook playbooks/verify.yml \
  -i inventory.yml -e target_site=pa --vault-id @prompt
```

## Preflight checks

Run `WF - Preflight Checks` before a maintenance cycle (and any time the
environment may have changed) to catch unreachable hosts, broken
credentials, a broken login-path, or a cluster that is already out of
quorum before a restart is ever attempted. A passing run shows every node
green with no failed assertions. Preflight stays independent from the
main demo workflow by design.

Equivalently, from the CLI:

```bash
ansible-playbook playbooks/generate_local_inventory.yml
ansible-playbook playbooks/preflight/site.yml \
  -i inventory.yml -e target_site=pa --vault-id @prompt
```

## EDT master restart -- the methodology this automation follows

This scenario simulates a restart performed after an OS patching activity,
so each node is genuinely rebooted at the OS level. This is a deliberate
choice, different from the narrower official Percona documentation on
restarting a cluster node, which only requires a service bounce
([Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html)).
Cross-checked against
[bootstrap](https://docs.percona.com/percona-xtradb-cluster/8.0/bootstrap.html)
and [cluster failover / quorum](https://docs.percona.com/percona-xtradb-cluster/8.0/failover.html):

1. Check `mysql@bootstrap.service`. If active, stop it.
2. If bootstrap was inactive, check `mysql.service`. If active, stop it.
3. Reboot the node.
4. Ensure `mysql.service` is running (never `mysql@bootstrap.service`
   again -- that unit is only for the very first node to ever start the
   cluster).
5. Verify the node has rejoined the Primary component: `wsrep_cluster_status
   == Primary`, `wsrep_ready == ON`, `wsrep_cluster_size >= 2`. Retried,
   since IST/SST resync after the reboot can take a few seconds to settle.
6. Repeat on the next EDT master (Node 2, then Node 3 when
   `percona_edt_quorum_topology` is `third_master`) only after the
   previous node passes step 5.

## INT then EXT replica restart -- the methodology this automation follows

Same reasoning as above: a full OS reboot, not only a `mysqld` service
bounce. The maintenance workflow runs this methodology first for every
INT replica, then again for every EXT replica, before any EDT master.

1. Stop `mysqld`.
2. Reboot the node.
3. Ensure `mysqld` is running.
4. Wait for `mysqladmin --login-path=... --user=<percona_login_path_user> --socket=<percona_mysql_socket> ping` to succeed.
5. Verify replication with `SHOW REPLICA STATUS\G`, confirming
   `Replica_IO_Running: Yes` and `Replica_SQL_Running: Yes`.
6. Repeat on the next replica in the same vertical only after the current
   one passes step 5.

## Re-running after a template change

Any edit to `group_vars/all/job_templates.yml`,
`job_templates_infra.yml`, `workflow_templates.yml`, or
`workflow_templates_infra.yml` only takes effect in AAP after re-running
`ansible-playbook playbooks/aap_config.yml --vault-id @prompt`.
