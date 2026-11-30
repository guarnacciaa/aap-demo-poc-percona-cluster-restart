# Testing log

Tracks testing progress for this demo. Update after each session. For procedural verification steps, see [verification.md](verification.md).

**Status values:** `Not tested` · `Pass` · `Partial` · `Fail` · `Blocked`

## Status summary

### Entry playbooks

| Component | Status | Last tested | Notes |
|---|---|---|---|
| CasC apply (`aap_config.yml`) | Not tested | — | Now merges `*_infra.yml` when `demo_manage_infrastructure=true` |
| CasC cleanup (`aap_cleanup.yml`) | Not tested | — | Includes lab setup/teardown object names |
| Smoke test (`verify.yml`) | Not tested | — | Mode-aware asserts added |

### Roles

| Component | Status | Last tested | Notes |
|---|---|---|---|
| `percona_master_restart` | Not tested | — | |
| `percona_replica_restart` | Not tested | — | |
| `percona_host_prep` | Not tested | — | Lab setup |
| `percona_pxc_install` | Not tested | — | Lab setup |
| `percona_pxc_cluster` | Not tested | — | Lab setup (bootstrap plays also inline in 03) |
| `percona_garbd` | Not tested | — | Lab setup |
| `percona_server_replica` | Not tested | — | Lab setup |
| `percona_login_path` | Not tested | — | Lab setup |

### Inventories

| Component | Status | Last tested | Notes |
|---|---|---|---|
| `percona_hosts` → CasC hosts/groups + generated `inventory.yml` | Not tested | — | Topology via `percona_edt_quorum_topology` (`garbd`: 2 EDT + garbd; `third_master`: 3 EDT); source of truth is `demo_variables.yml` |

### Job templates

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Percona INT Replica Restart | Not tested | — | Split from former combined Replica Restart; `target_vertical=int` |
| Percona EXT Replica Restart | Not tested | — | Split from former combined Replica Restart; `target_vertical=ext` |
| Percona Master Rolling Restart | Not tested | — | Now last in WF (after INT and EXT) |
| Preflight - * | Not tested | — | |
| Setup - * / Teardown - * | Not tested | — | Lab/dev only |

### Workflows

| Component | Status | Last tested | Notes |
|---|---|---|---|
| WF - Percona Cluster Maintenance | Not tested | — | Order: approval → INT → EXT → EDT |
| WF - Preflight Checks | Not tested | — | |
| WF - Lab Environment Setup | Not tested | — | Lab/dev only |
| WF - Lab Environment Teardown | Not tested | — | Lab/dev only |

## Open issues

- Lab scaffolding implemented per official Percona 8.0 docs; end-to-end
  runs against real RHEL hosts are still pending.
- Dual EDT quorum topology (`garbd` vs `third_master`) is implemented but
  not yet validated end-to-end on either path.
- Restart mechanism remains a full OS reboot (post-patching drill).
- Maintenance order is now INT → EXT → EDT (replicas before Galera
  source). Re-apply CasC after pull so AAP picks up the new templates and
  workflow edges.
