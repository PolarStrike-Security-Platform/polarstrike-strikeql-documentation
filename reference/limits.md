---
description: "Know what StrikeQL limits, what it does not, and how many rows each place of Atlas shows."
tags: [StrikeQL, Limits, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Limits

StrikeQL has no limit for the records a query reads, the rows and groups it makes, the commands in it, the values of a list, or the answer of a subsearch. What does not fit into memory goes to the disk while the query runs, so a very large query takes longer and still ends with the whole answer.

An answer is never cut off in silence. When a place shows only a part of it, it says so.

## The language

These limits protect everybody from a query that nobody can run.

| Limit | Value |
| --- | --- |
| Length of a query, with its macros put in | 1 MiB |
| Brackets inside brackets | 1,000 |
| A regular expression | 10 MB when it is made ready. Repeats inside repeats grow fast |
| Functions of `let` and `defagg` put together | 1,000,000 parts |
| A macro, or a command of your own, that calls itself | Refused |

A query with a very long list of values is easier to keep in a lookup table: `user.name IN lookup("admins")`.

## Where a query is used

| Place | What it takes | What it shows |
| --- | --- | --- |
| **Discover** | 4,096 bytes of text | Records page by page. Of a table up to 1,000 rows |
| An export | The query of the search | Every row, or as many as you choose |
| A dashboard panel | One query | Up to 1,000 rows |
| A Detection Rule | One query that only reads | One alert for each match, up to **Max alerts per run** |

Put `sort` and `head` at the end of a pipeline to decide which rows you see:

{% code title="Windows Data View | the fifty most frequent events" %}
```strikeql
*
| stats count by metadata.log_source, metadata.event_code
| sort -count
| head 50
```
{% endcode %}

See [Export search results](/docs/atlas/analytics/export-search-results.md) for a whole table, and [Create a Detection Rule](/docs/atlas/security/detection-rules.md) for the settings of a rule.

## Exact and estimated

Every result is exact, `dc`, `median` and the percentiles too. For very many different values there are functions that estimate: `estdc` is within about 1 percent, and `estperc95` is at most 1 percent away from the true value. They need much less memory. See [Aggregate functions](functions/aggregate.md).

## Next steps

* [Keep queries fast](../guides/performance.md)
* [Messages](error-codes.md)
* [Fix queries that are refused or find nothing](../guides/errors-and-limits.md)
