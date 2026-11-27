# Designing for 4 GB

## The constraint

The whole system runs on **one VPS: 4 vCPU, 4 GB RAM, 120 GB NVMe** — serving
multiple tenants of 10 to 100 users each.

This was a design input, not a limitation discovered later.

## The budget

Decided before deployment, not after the first out-of-memory incident:

| Process | Target RSS | Configuration |
|---|---|---|
| OS + Docker | ~400–600 MB | |
| PostgreSQL | ~700 MB | `shared_buffers=256MB`, `work_mem=8MB` |
| API (Node) | ~512 MB | `--max-old-space-size=512` |
| Nginx | ~30 MB | Serves the SPA and reverse-proxies the API |
| Redis | **0** | Deferred |

The frontend compiles to static files. There is **no Node process serving the
UI in production** — Nginx serves the build directly. A server-side rendering
process would have consumed a meaningful fraction of the remaining budget to
serve an application that is behind a login anyway.

## What was deliberately left out

Redis, object storage, background workers and additional Node processes are
**out of scope** — recorded as extension points, not as missing pieces.

The distinction matters. A missing piece is an incomplete system. An extension
point is a decision with a documented trigger for revisiting it.

Each deferral was taken for a stated reason:

- **Redis** — session state lives in rotating refresh tokens; there is no cache
  tier because there is no measured cache pressure yet.
- **Object storage** — uploads go to local disk under a per-tenant directory.
  The access path is already indirected, so moving to object storage later does
  not change calling code.
- **Background workers** — nothing in the current workload needs to outlive a
  request. Adding a worker process costs memory that the budget has not got.

## Why state it explicitly

Two reasons.

**It forces the trade into the open.** "We will add Redis later if we need it"
is a plan. "Redis costs ~100 MB of a 4 GB budget and we have no measured cache
pressure" is a decision. The second one can be revisited with evidence; the
first one just drifts.

**It changes what gets built.** Knowing the API has 512 MB rules out designs
that materialize large result sets in memory. Pagination, streaming and
query-level aggregation stop being optimizations and become the default.

## The general principle

Constraints declared up front are design tools. Constraints discovered in
production are incidents.

The same system without a stated budget would have reached the same 4 GB limit —
but under load, at an unpredictable time, with the trade-offs made in a hurry.
