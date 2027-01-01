---
description: "Define a function of your own for stats with the StrikeQL defagg command."
tags: [StrikeQL, Commands, defagg]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# defagg

`defagg` defines a function for `stats` from the functions that are there, such as a share or a spread. It holds for the query in which it stands.

## Syntax

{% code title="Syntax | the defagg command" %}
```text
| defagg <name>(<parameter> [, <parameter> ...]) = <calculation>
```
{% endcode %}

* The calculation uses functions of `stats` on the parameters: `max(v) - min(v)`, `sum(part) / sum(all)`, `p95(v) / median(v)`. Each [aggregate function](../functions/aggregate.md) works in it, and `count()` is written with its brackets.
* In the brackets of a function stands a field and no calculation. Instead of `sum(v * 2)`, compute the column with [eval](eval.md) before, or write `sum(v) * 2`.
* A field stands in a function and never beside one. In `max(v) - v` the second `v` has another value in every row, so the query is refused.
* You call it with fields: `stats spread(host.cpu_percent) AS spread`.
* It works in `stats`, `eventstats`, `streamstats`, `timechart` and `chart`, in every command behind it.
* It cannot call itself. When it has the name of a function of StrikeQL, yours is used, and a note says so.

## Examples

{% code title="Windows Data View | the share of errors in each log" %}
```strikeql
metadata.log_source IN ("System", "Application")
| eval is_error = if(severity_id = 4, 1, 0), one = 1
| defagg share(part, all) = sum(part) / sum(all)
| stats share(is_error, one) AS error_share, count AS events by metadata.log_source
| sort -error_share
```
{% endcode %}

{% code title="Metrics Data View | how far the processor load of each Node goes up and down" %}
```strikeql
event.action = "node.load"
| defagg spread(v) = max(v) - min(v)
| stats spread(host.cpu_percent) AS cpu_spread, count AS readings by service.instance
| sort -cpu_spread
```
{% endcode %}

{% code title="Metrics Data View | Nodes whose load is far above its usual value for short times" %}
```strikeql
event.action = "node.load"
| defagg tail(v) = p95(v) / median(v)
| stats tail(host.cpu_percent) AS peak_ratio, count AS readings by service.instance
| sort -peak_ratio
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [let](let.md), for a function that works on one row
* [Aggregate functions](../functions/aggregate.md)
