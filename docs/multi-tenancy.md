# Tenant Isolation

## The decision

**Database-per-tenant**, plus one central platform database.

```
platform_db          tenants · hostnames · platform operators
tenant_<slug>_db     everything else, per company
```

## Options considered

| Option | Isolation | Cost | Blast radius of a bug |
|---|---|---|---|
| Shared tables + `tenant_id` column | Application-level | Lowest | **Every tenant** |
| Schema per tenant | Database-level | Medium | One tenant |
| **Database per tenant** | **Database-level** | **Highest** | **One tenant** |

The deciding question was not cost. It was: *what happens the day someone
forgets a `WHERE tenant_id = ?` clause?*

With a shared table, that single omission leaks one company's financial records
to another. With a database per tenant, the same mistake returns an empty result
set. The failure mode degrades to a bug instead of a breach.

For a system whose system of record is **accounting data**, that asymmetry
decided it.

## What it costs

Honest accounting of the trade:

- Migrations run N times, once per tenant database. Migration tooling must be
  idempotent and scripted — it cannot be manual.
- Connection pools multiply. `TenantPrismaService` keeps a lazy
  `tenantId → PrismaClient` map rather than connecting eagerly to every tenant.
- Cross-tenant analytics require deliberate aggregation. There is no
  `SELECT ... GROUP BY tenant_id` shortcut.
- Provisioning is an administrative procedure, not a self-service signup wizard.

The last point is a deliberate scope choice, not an oversight.

## Making `tenant_id` unforgeable

The property that matters: **a request never trusts a tenant identifier supplied
by the caller.** Not from the body, not from the query string, not from a header.

Resolution order:

```
1. Host header        → TenantDomain lookup in platform_db
2. JWT claim          → must carry the same tenantId
3. Mismatch           → 403, request ends
4. TenantContext      → stored in AsyncLocalStorage for the request lifetime
5. Prisma client      → selected from that context, never from input
```

Two independent facts must agree before any data is touched: where the request
arrived, and what the signed token says. A forged `tenant_id` in a payload is
not rejected by a validation rule — it is simply never read.

`AsyncLocalStorage` carries the resolved context through the async call stack,
so no service method needs a `tenantId` parameter threaded through it. Removing
that parameter removes the opportunity to pass the wrong one.

Tenant clients are created lazily and **never accept a caller-supplied
connection string**.

## Branches are not tenants

A tenant may operate several branches — different cities, same company. These
share one tenant database and are separated by row-level permissions, not by
isolation.

The distinction is deliberate: branches need **consolidated views** for
management. Tenants must never have them.

A user assigned only to one branch cannot read another branch's journals,
despite both living in the same database. Management can consolidate explicitly
with a wildcard branch header.

This is the one place where isolation is enforced in application code rather
than by the database — so it is the one place that requires tests.

## Isolation tests

End-to-end tests cover, as mandatory:

1. A forged tenant identifier is ignored, and does not cause a 500.
2. An unknown Host is rejected at login.
3. A restricted role cannot post journal entries or list platform tenants.
4. One branch's journals and listings are not visible under another branch.
5. Management can consolidate across branches explicitly.

## Known gap

Automated **tenant-to-tenant** isolation testing is not yet covered. The branch
tests exercise row-level permissions within a single tenant database; proving
cross-database isolation requires provisioning a second tenant in-app, which is
currently an administrative procedure.

This is written down rather than left implicit. The isolation is structural —
separate databases, no shared business tables — but structural isolation that
is untested is an argument, not a guarantee.
