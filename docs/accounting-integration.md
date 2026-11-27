# Accounting as the System of Record

## The rule

**No commercial module writes to a journal table.**

```
Sales · Commissions · Purchases · Point of Sale
                 │
                 ▼
     AccountingIntegrationService
                 │
                 ▼
         AccountingService
                 │
                 ▼
   JournalEntry + JournalEntryLine
```

Sales does not import accounting internals. Accounting does not know what a sale
is. The integration layer between them is the only thing that knows both.

## Why the constraint exists

In an ERP, the same economic event is described by several modules at once. A
point-of-sale transaction is simultaneously a sale, an inventory movement, a
possible commission, and — always — a set of ledger entries that must balance.

If each module posts its own entries, each module owns a partial version of the
truth. They drift. The drift is discovered during a reconciliation, months
later, by an accountant, and by then nobody can tell which module was wrong.

Double-entry accounting already solves this: every transaction balances, or it
is not a transaction. The constraint exists so the product cannot route around
that property.

## What it buys

- **One place to audit.** Every balance traces to journal lines, and every
  journal line was written by one service.
- **New verticals cost less.** Food and beverage, retail, real estate and
  professional services post different operations — through the same layer.
- **Errors surface immediately.** An unbalanced entry fails at write time, not
  at reconciliation time.
- **The ledger stays independent.** Commercial modules can be rewritten without
  touching the system of record.

## What it costs

Adding a commercial operation means touching two places: the module, and its
mapping in the integration layer. That friction is intentional. It is the
friction that keeps a developer from solving a deadline with a direct insert.

## The architectural shape

This is a modular monolith, not microservices. Domain modules live under
separate backend directories with their own boundaries, but deploy as one
process.

The accounting rule is what makes that honest. A monolith without enforced
boundaries becomes a system where any module can reach any table. The dependency
direction here is explicit and one-way: commercial modules depend on the
integration layer, never the reverse.

Microservices were a non-goal from the start. The isolation that actually
mattered — tenant data — is handled by the database, not by process boundaries.
