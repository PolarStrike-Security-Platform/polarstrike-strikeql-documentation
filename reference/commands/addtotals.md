---
description: "Add a column with the sum of all numbers of each row, with the StrikeQL addtotals command."
tags: [StrikeQL, Commands, addtotals]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# addtotals

`addtotals` adds up the numbers of each row and writes the sum into a column of its own.

## Syntax

{% code title="Syntax | the addtotals command" %}
```text
| addtotals [<name>]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `<name>` | `Total` | The name of the column. With a space it stands in quotes |

## What it gives

* Every column with a number counts, also a text that is a number. Other values are passed over.
* `_time` and the other fields that every record has do not count.

## Examples

{% code title="Windows Data View | events per hour in three logs, and their sum" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
| fillnull value=0
| addtotals all_logs
```
{% endcode %}

{% code title="Metrics Data View | waiting and lost Telemetry together, per Node" %}
```strikeql
event.action = "node.load"
| stats max(pipeline.telemetry_buffered) AS waiting, sum(pipeline.telemetry_dropped) AS lost by service.instance
| addtotals not_delivered
```
{% endcode %}

## Next steps

* [foreach](foreach.md)
* [timechart](timechart.md)
* [chart](chart.md)
