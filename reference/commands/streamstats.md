---
description: "Number rows and keep running sums and averages with the StrikeQL streamstats command."
tags: [StrikeQL, Commands, streamstats]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# streamstats

`streamstats` goes through the rows one by one and writes beside each row the count, sum or average of the rows so far. Sort the rows first.

## Syntax

{% code title="Syntax | the streamstats command" %}
```text
| streamstats [window=<n>] [current=false] <function> [AS <name>] [, ...] [BY <field> [, <field> ...]]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `window=` | All rows so far | How many rows are looked back at |
| `current=` | `true` | With `false` the row itself does not count |
| `<function>` | | An [aggregate function](../functions/aggregate.md) |
| `BY` | | Each group counts for itself |

`window=` and `current=` stand before the functions.

## Examples

{% code title="Windows Data View | number the changes of each service" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| sort _time
| streamstats count AS change by win_service.name
| fields _time, win_service.name, win_service.service_start_type, change
```
{% endcode %}

{% code title="Metrics Data View | readings far above the average of the five before" %}
```strikeql
event.action = "node.load"
| sort _time
| streamstats window=5 current=false avg(host.cpu_percent) AS before by service.instance
| where host.cpu_percent > before * 2
| fields _time, service.instance, host.cpu_percent, before
```
{% endcode %}

## Next steps

* [eventstats](eventstats.md)
* [delta and autoregress](delta-and-autoregress.md)
* [trendline](trendline.md)
