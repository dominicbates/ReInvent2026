# Talk 1 — Building Reliable Systems

**Speaker:** Alex Example
**Track:** Reliability & Platform

## TL;DR

Reliability comes from clear ownership and simple systems, not from adding more tooling.
The speaker's team cut incident time in half by making one person accountable for each
service and deleting two layers of infrastructure.

## Key points

1. **Ownership beats process.** Every service needs a named owner who feels the pager.
2. **Prefer boring technology.** New tools add operational surface area.
3. **Measure what users feel.** Track request success and latency, not just CPU graphs.
4. **Practice failure.** Regular game days surfaced problems before customers did.

## The architecture shift

Removing a hop reduced both latency and the number of things that could break.

![Diagram of a simplified request path](images/talk-diagram.svg)

## Quotes worth keeping

> "If nobody owns it, everybody assumes somebody else is watching it."

> "Complexity is a loan you pay back every time you get paged."

## What I want to try

- Assign a clear owner to each internal service.
- Run a small game day focused on our most fragile dependency.
- Review where we can remove a layer instead of adding one.

## Related

- [Talk 2 — Data at Scale](talk2.md)
- [Historical analysis](analysis.md)
- [Back to the homepage](index.md)
