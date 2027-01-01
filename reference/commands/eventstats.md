---
description: "Write the count, sum or average of a group into each of its rows with the StrikeQL eventstats command."
tags: [StrikeQL, Commands, eventstats]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# eventstats

`eventstats` sums up groups as [stats](stats.md) does, and then writes the result into every row of the group. No row is lost. Use it to compare a row with its group.

## Syntax

{% code title="Syntax | the eventstats command" %}
```text
| eventstats <function> [AS <name>] [, <function> ...] [BY <field> [, <field> ...]]
```
{% endcode %}

The functions and the fields behind `BY` are those of `stats`. Without `BY` all rows are one group.

## Examples

{% code title="Windows Data View | the share of each log in all events" %}
```strikeql
*
| stats count AS events by metadata.log_source
| eventstats sum(events) AS all_events
| eval share_percent = round(100 * events / all_events, 1)
| sort -events
```
{% endcode %}

{% code title="Metrics Data View | readings far above the average of the Node" %}
```strikeql
event.action = "node.load"
| eventstats avg(host.cpu_percent) AS usual by service.instance
| where host.cpu_percent > usual * 2
| fields _time, service.instance, host.cpu_percent, usual
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [streamstats](streamstats.md), which counts from row to row
* [Aggregate functions](../functions/aggregate.md)
