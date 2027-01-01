---
description: "Understand the parts of a StrikeQL query, which data it reads, and how to see that an answer is whole."
tags: [StrikeQL, Concepts]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# How StrikeQL works

A query has two parts. The **filter** says which records you want. The **pipeline** behind it says what becomes of them. This page explains both, which data a query reads, and how you know that an answer is whole.

## The filter finds, the pipeline calculates

{% code title="Windows Data View | both parts of a query" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS changes by win_service.name
| sort -changes
```
{% endcode %}

The filter stands in front of the first `|`. It is made for finding: words without quotes, wildcards, fields, ranges and networks. Only the records that fit are read further.

Behind the first `|` you have a table with rows and columns. Each command takes the table of the one before it and gives its own. Here you calculate, so a word without quotes is the name of a column, and a text stands in quotes.

| | In the filter | Behind a pipe |
| --- | --- | --- |
| `status = failure` | The value `failure` | The column `failure` |
| `status = "failure"` | The value `failure` | The value `failure` |
| `printer` | The word in any value | Not possible |

When you take a word for a value behind a pipe, the message says so. See [Syntax](../reference/syntax/README.md) for the whole rule.

## Which data a query reads

Three things decide it:

1. **The Data View or the Index that you choose.** You can narrow it in the query. See [Sources](../reference/syntax/sources.md).
2. **The time range.** It stands beside the query. Every relative time, such as `now()` or `-1h`, is counted from the one moment at which the query began.
3. **Your roles.** What you may not read is not in the answer. A field that is hidden from you behaves as if no record had it.

This holds for everybody who asks, also for the parts in `[ ]`, and in every place that runs queries.

## A field that is not there

Not every record has every field. `status != "ok"` finds only records that have a status. `NOT status = "ok"` finds the ones without a status as well. Behind a pipe a missing value stays empty: a calculation with it gives nothing, and `stats` passes over it. See [Missing values](../reference/syntax/expressions.md#missing-values).

## Is the answer whole?

An answer that lacks something says so. Without a sign, it is whole.

| You see | What it means |
| --- | --- |
| Nothing | Every record that fits was read |
| **Something is missing**, with a sentence | Some records could not be read, for example because an Indexer does not answer. Numbers can be too low |
| A note | The answer is whole, and there is something to know: values that were no number, groups that differ only in capitals, a time zone |
| **The calculated values are estimates.** | You used a function that estimates, such as `estdc`. All others are exact |

Automatic work does not guess either. A Detection Rule that counts raises no alert from a number that could be wrong.

## Records or a table

Without a pipe you get records: the newest first, page by page. Records that arrive while you read do not move your pages.

With a pipe you get a table, and no pages. **Discover** and dashboards show up to 1,000 rows of it. An [export](/docs/atlas/analytics/export-search-results.md) holds all of them.

## Next steps

* [Filter records with search patterns](search-patterns.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Fields](../reference/fields.md)
* [Keep queries fast](performance.md)
