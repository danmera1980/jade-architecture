# Tax Authority Behind a Port

## The problem

Ecuador's electronic invoicing (SRI) is mandatory. It is also **external
volatility**: XML schemas, signing requirements, endpoints and validation rules
change on the tax authority's schedule, with no regard for the product roadmap.

Three properties make it hostile to inline integration:

1. It changes without notice and without versioning guarantees.
2. It is country-specific — Mexico's SAT is a different regime entirely.
3. It is legally required, so it cannot simply be switched off when it breaks.

A regulatory integration written directly into the sales module is a permanent
hostage situation: every schema change becomes a change to sales code.

## The decision

SRI is a **closed port** with a swappable adapter.

```
      Sales module
           │
           │  invoice data — domain vocabulary only
           ▼
     SriService  ◄── the port: a stable interface
           │
   ┌───────┴───────┐
   ▼               ▼
no-op          real SRI
adapter        adapter
```

**Sales must not import SRI internals.** The dependency points one way: the
tax integration knows about invoices; invoices know nothing about XML, signing
certificates or authority endpoints.

## Why a no-op adapter

The port shipped with a no-op implementation before the real integration
existed. That is the part worth explaining, because it looks like wasted work.

It is not. It means:

- The boundary is **proven** by a working implementation, not just declared.
  An interface that has only ever had one implementation is usually the wrong
  shape, and nobody finds out until the second one arrives.
- Development and test environments run without touching a government endpoint.
- The business modules were complete and testable before the regulatory work
  started.

## Why it generalizes

The same boundary absorbed a second country. Mexico's SAT/CFDI is a separate
adapter behind the same port — a decision recorded as its own ADR, not a
retrofit.

That is the return on the abstraction. It was not built because the pattern is
fashionable; it was built because the volatility was identifiable in advance,
and it paid off exactly where predicted.

## The general principle

Isolate what changes for reasons you do not control.

A tax authority, a payment processor, a shipping carrier — these change on
someone else's schedule. Each one is worth a port. Internal domain logic, which
changes for reasons you *do* control, usually is not. Abstraction applied
everywhere is just indirection.
