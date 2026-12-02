# Talk 2 — Data at Scale

**Speaker:** Sam Example
**Track:** Data & AI

## TL;DR

Most data problems are actually ownership and testing problems. The speaker walked through
a pipeline that serves millions of events a day and explained how they keep it cheap and
trustworthy without a huge team.

## Key points

1. **Make data contracts explicit.** Producers and consumers agree on schemas up front.
2. **Test the pipeline, not just the code.** Assertions on fresh data caught most issues.
3. **Cost is a feature.** Every job has a budget, and expensive jobs get reviewed.
4. **Start with the question.** Build the smallest pipeline that answers a real question.

## A useful example

The attendance chart from the [historical analysis](analysis.md) is a good example of a
small dataset that still needs a contract and a freshness check.

![Bar chart used as an example dataset](images/attendance-chart.svg)

## Quotes worth keeping

> "A dashboard nobody trusts is worse than no dashboard at all."

> "If a job costs more than the decision it informs, turn it off."

## What I want to try

- Add schema contracts between our main producer and consumer.
- Put a simple cost budget on our nightly jobs.
- Write freshness assertions for the tables we rely on most.

## Related

- [Talk 1 — Building Reliable Systems](talk1.md)
- [Historical analysis](analysis.md)
- [Back to the homepage](index.md)
