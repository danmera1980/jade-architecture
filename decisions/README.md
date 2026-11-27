# Architecture Decision Records

24 ADRs are maintained in the product repository. Each records the context, the
options considered, the decision and its consequences.

They are listed here for scope; the records themselves contain implementation
detail and remain in the private repository.

## Foundations

| # | Decision |
|---|---|
| 001 | Multi-tenancy strategy — database per tenant |
| 002 | Authentication — JWT access plus rotating refresh tokens |
| 003 | Accounting engine — double entry as the system of record |
| 004 | Document storage |
| 005 | Deployment topology |

## Domain model

| # | Decision |
|---|---|
| 006 | Brokerage versus owned inventory |
| 007 | Branches (sucursales) |
| 007 | Row-level permissions |
| 008 | Configurable workflows |
| 014 | Custom objects |

## Regulatory and multi-country

| # | Decision |
|---|---|
| 009 | SRI electronic invoicing (Ecuador) |
| 012 | Multi-country expansion across LATAM |
| 013 | SAT / CFDI (Mexico) |

## Point of sale and food service

| # | Decision |
|---|---|
| 015 | Split payment at point of sale |
| 016 | Flat BOM recipes for food and beverage |
| 017 | Production orders — ingredient consumption on sale |
| 018 | Customer credit accounts and bearer prepaid balance |
| 019 | Product costing — labour, overhead and waste |
| 021 | Thermal receipts — fixed-width text over ESC/POS |
| 022 | Dining tables |
| 023 | Standard recipes |

## Platform and delivery

| # | Decision |
|---|---|
| 010 | PWA navigate fallback |
| 011 | Chat architecture |
| 020 | Loyalty — per-purchase prize draw resolved server-side |
| 024 | White label |

---

Two records share number 007. That is a real collision in the sequence, left
as it is rather than renumbered — renumbering decision records breaks every
reference that points at them.
