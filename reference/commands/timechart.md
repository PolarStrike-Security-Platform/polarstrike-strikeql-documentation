---
description: "Sum up rows in fixed time buckets with the StrikeQL timechart command, for charts over time."
tags: [StrikeQL, Commands, timechart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# timechart

`timechart` puts rows into time buckets of a fixed size by their time, computes aggregates for each bucket, and returns one row per bucket in time order. With `BY`, each value of the split field gets its own column. Charts over time on dashboards use it.

## Syntax

{% code title="Syntax | the timechart command" %}
```strikeql
| timechart [span=<duration>] <aggregate> [AS <name>] [, ...] [BY <field>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `span=` | No | `60`, one minute | The size of each bucket: a number of seconds above 0, or a number with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Months and years are refused. |
| `<aggregate>` | Yes | | Any [aggregate function](../functions/aggregate.md) except those you define with `defagg` |
| `AS <name>` | No | The call | The name of the aggregate's column |
| `BY <field>` | No | | One field to split by. A second field is refused. |

## Output

| Case | Columns |
| --- | --- |
| No `BY` | `_time`, then one column for each aggregate |
| `BY` and one aggregate | `_time`, then one column for each split value |
| `BY` and several aggregates | `_time`, then `<value>:<aggregate name>` for each pair |

* `_time` is the start of the bucket, in UTC. Buckets line up with whole spans counted from 1 January 1970.
* Split columns are sorted by name. A null split value is named `(null)`, and empty text `(empty)`.
* When `timechart` is the last command, a search, a dashboard panel or a report shows a row for every bucket of its time range. A count, a sum or a distinct count with no rows behind it is 0, for a whole bucket and for a split value, so a chart never skips an interval. Any other aggregate, such as an average, leaves that cell empty, and a line breaks there.
* Detection rules and scheduled deliveries get only the buckets that have rows. There, a bucket with no rows for a split value has an empty cell.
* The time comes from `@timestamp` on Atlas Indexes.

## Limits

The result can have at most 256 columns. More is refused as over a limit.

## Examples

{% code title="Windows Data View | events per hour by channel" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
```
{% endcode %}

{% code title="Metrics Data View | average CPU per Node every 15 minutes" %}
```strikeql
event.action = "node.load"
| timechart span=15m avg(host.cpu_percent) by service.instance
```
{% endcode %}

{% code title="Metrics Data View | records taken in and the slowest query, per hour" %}
```strikeql
event.action = "indexer.load"
| timechart span=1h increase(ingest.records_total) AS records, max(query.longest_ms) AS slowest_query_ms
```
{% endcode %}

## Next steps

* [chart](chart.md)
* [bin](bin.md)
* [Time ranges](../syntax/time-ranges.md)
* [Write queries for dashboards and reports](../../guides/dashboards-and-reports.md)
