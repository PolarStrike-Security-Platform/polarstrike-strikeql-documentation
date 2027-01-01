---
description: "Count and sum up over time, one row for each span, with the StrikeQL timechart command."
tags: [StrikeQL, Commands, timechart, Charts]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# timechart

`timechart` sums up the rows in spans of time. Each span is a row, in the order of time. With `BY`, each value of a field is a column. Charts over time are made with it.

## Syntax

{% code title="Syntax | the timechart command" %}
```text
| timechart [span=<length>] <function> [AS <name>] [, ...] [BY <field>]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `span=` | One minute | How long a span is: `30s`, `5m`, `1h`, `1d`, `1w`, `1mon`, `1q`, `1y`. It stands before the functions |
| `<function>` | | One or more [aggregate functions](../functions/aggregate.md) |
| `BY` | | One field, or a function of one |

## What it gives

| Written | Columns |
| --- | --- |
| Without `BY` | `_time`, and one column for each function |
| With `BY` and one function | `_time`, and one column for each value |
| With `BY` and several functions | `_time`, and `value:function` for each pair, such as `System:count` |

* `_time` is the beginning of the span. Spans of a day and longer begin at midnight, in the [time zone](../syntax/time-ranges.md#time-zone) of the query.
* Rows without a value for the `BY` field are counted in the column `(nothing)`.
* When `timechart` is the last command, **Discover**, dashboards and reports show every span of the time range. In a span without records, `count`, `sum` and `dc` are 0, and other functions have no value.
* With a command behind it, spans without records are missing. [fillnull](fillnull.md) fills empty columns of the spans that are there.

## Examples

{% code title="Windows Data View | events per hour and log" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
```
{% endcode %}

{% code title="Metrics Data View | average processor load per Node" %}
```strikeql
event.action = "node.load"
| timechart span=15m avg(host.cpu_percent) by service.instance
```
{% endcode %}

{% code title="Metrics Data View | two numbers per hour" %}
```strikeql
event.action = "indexer.load"
| timechart span=1h increase(ingest.records_total) AS records, max(query.longest_ms) AS slowest_query_ms
```
{% endcode %}

{% code title="Windows Data View | days as they are in Zurich" %}
```strikeql
_zone = "Europe/Zurich" metadata.log_source = "System" AND severity_id IN (4, 5)
| timechart span=1d count AS errors
```
{% endcode %}

`timechart` takes one field behind `BY`. For two, put the time into spans with [bin](bin.md) and group with `stats`:

{% code title="Windows Data View | per hour, host and level" %}
```strikeql
metadata.log_source = "System"
| bin _time span=1h
| stats count by _time, device.hostname, severity_id
```
{% endcode %}

## Next steps

* [bin](bin.md)
* [chart](chart.md)
* [trendline](trendline.md)
* [Write queries for dashboards and reports](../../guides/dashboards-and-reports.md)
