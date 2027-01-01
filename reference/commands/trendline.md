---
description: "Smooth a line with a moving average with the StrikeQL trendline command."
tags: [StrikeQL, Commands, trendline]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# trendline

`trendline` writes the average of the last rows beside each row. It makes the direction of a restless line visible. Sort the rows first.

## Syntax

{% code title="Syntax | the trendline command" %}
```text
| trendline <kind><n>(<field>) [AS <name>]
```
{% endcode %}

`<n>` is how many rows are averaged. It stands directly behind the kind: `sma5(events)`.

| Kind | How the rows count |
| --- | --- |
| `sma` | All alike |
| `wma` | The newest one most, the oldest one least |
| `ema` | The newest one most. Older ones count less and less, and never quite nothing |

Without `AS` the column is called `sma5_events`. It is empty until there are enough rows, and where a row in between has no number.

## Examples

{% code title="Windows Data View | the events of an hour, and the average of six hours" %}
```strikeql
metadata.log_source = "System"
| timechart span=1h count AS events
| trendline sma6(events) AS trend
```
{% endcode %}

{% code title="Metrics Data View | smoothed processor load" %}
```strikeql
event.action = "node.load"
| timechart span=15m avg(host.cpu_percent) AS cpu
| trendline ema4(cpu)
```
{% endcode %}

## Next steps

* [timechart](timechart.md)
* [streamstats](streamstats.md)
* [delta and autoregress](delta-and-autoregress.md)
