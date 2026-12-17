# 02 — Tenancy, RLS & Pool Hygiene

Implemented in `apps/kernel/src/tenancy/hygiene.ts`, `apps/kernel/src/tenancy/guard.ts`, `apps/kernel/src/schema/tenant-table.ts`, and `apps/kernel/src/plugin/session.ts` ([ADR-0002](../adr/0002-orm-data-layer.md), [ADR-0007](../adr/0007-pooled-contamination-recovery.md), [ADR-0008](../adr/0008-capability-grants-and-schema-role.md), [ADR-0010](../adr/0010-operator-tenant-no-bypassrls.md)).

```mermaid
sequenceDiagram
    participant App as Kernel Service / Broker
    participant Pool as PgBouncer (transaction mode)
    participant PG as PostgreSQL Backend
    participant Admin as Direct Admin Conn (terminate)

    App->>Pool: BEGIN
    App->>Pool: SELECT current_setting('plerni.tenant_id', true), current_user, session_user, search_path, pg_backend_pid()
    Pool->>PG: Inspect before any local override
    PG-->>App: SessionState

    alt Contaminated (leaked GUC, role mismatch, or search_path drift)
        App->>Admin: pg_terminate_backend(pid)
        Admin->>PG: Terminate backend
        App->>Pool: SELECT 1 (verify backend dead)
        Note over App: discardPoolerSessions() closes local pg.Pool sockets<br/>Retry up to MAX_RETRY (2) then fail loudly
    else Clean session
        App->>Pool: SELECT set_config('plerni.tenant_id', :tenantId, true)
        App->>Pool: Read back plerni.tenant_id == :tenantId
        App->>Pool: assertTenantContext() (application-layer guard)
        opt Plugin SQL execution (ADR-0008)
            App->>Pool: SET LOCAL ROLE plerni_plugin_{id}
            App->>Pool: SELECT set_config('search_path', 'plugin_{id}, pg_catalog', true)
        end
        App->>Pool: Tenant data queries (FORCE RLS)
        App->>Pool: COMMIT
        opt Post-commit replay probe (plugin sessions, ADR-0007/0008)
            App->>Pool: observeReplay() — discard local pooler sockets if PgBouncer replayed search_path
        end
    end
```

## Two-Layer Fail-Closed Guarantees

1. **Database layer (`inspectTenantTable`):** every tenant-domain table enforces `tenant_id NOT NULL`, `ENABLE` + `FORCE ROW LEVEL SECURITY`, exactly one canonical permissive policy, tenant-preserving composite keys, and zero `GRANT ALL` or `PUBLIC` DML.
2. **Application layer (`assertTenantContext`):** fails loudly if `plerni.tenant_id` is unset or empty, preventing silent empty-row reads on reverted pooled sessions.
3. **Operator plane (`ADR-0010`):** operator admins are sessions in the `kind = operator` tenant; no runtime role holds `BYPASSRLS`.
