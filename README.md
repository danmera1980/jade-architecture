# Jade — Architecture Notes

Design documentation for **[Jade](https://tujade.com)**, a multi-tenant ERP SaaS
for small and mid-size companies in Ecuador and LATAM.

Sole architect and developer. This repository contains **architecture
documentation only** — no source code. Jade is a commercial product.

---

## What it is

A modular monolith running multiple isolated tenants on a single small VPS,
with **double-entry accounting as the system of record**. Commercial operations
— sales, purchases, commissions, point of sale — do not own their own truth.
They post to the ledger through a dedicated integration layer.

| | |
|---|---|
| **Backend** | NestJS · TypeScript · Prisma · PostgreSQL 16 |
| **Frontend** | React · TypeScript · Vite · Tailwind · TanStack Query |
| **Isolation** | Database-per-tenant + central platform database |
| **Auth** | JWT access + rotating refresh tokens · Argon2id |
| **Delivery** | Docker Compose · Nginx · Cloudflare |
| **Scale** | ~140k lines of TypeScript · 141 data models · 50+ backend modules |
| **Host** | A single 4 vCPU / 4 GB VPS |

---

## The four decisions worth reading

Most ERP write-ups list features. These are the four places where the design
had to choose something and give something up.

### 1. [Tenant isolation](docs/multi-tenancy.md)
Database-per-tenant instead of a shared table with a discriminator column.
Why that trade was taken, what it costs, and the resolution chain that makes
`tenant_id` **unforgeable** — a request never trusts it from the body or the
query string.

### 2. [Accounting as the system of record](docs/accounting-integration.md)
Why no commercial module is allowed to write a journal table, and what that
constraint buys when a sale, a commission and a purchase all have to agree.

### 3. [Tax authority behind a port](docs/sri-adapter.md)
Ecuador's electronic invoicing rules change on the tax authority's schedule,
not the product's. How that volatility is isolated so it cannot reach the
business modules.

### 4. [Designing for 4 GB](docs/resource-budget.md)
An explicit per-process memory budget, decided before deployment rather than
discovered under load. The deliberate choice to defer Redis, object storage and
background workers — and why they are extension points, not missing pieces.

---

## Decision records

24 architecture decision records are maintained in the product repository.
The [index](decisions/README.md) lists what was decided and when.

---

## Honest scope

This documentation describes design decisions and their trade-offs. It does not
claim commercial traction, user numbers, or revenue. The system runs in
production; the engineering is what is on display here.

Where a design has a known gap, it is written down as a gap. Notably, automated
tenant-to-tenant isolation testing is still pending a second provisioned tenant
— see the end of [multi-tenancy.md](docs/multi-tenancy.md).
