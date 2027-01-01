---
description: "Turn a wide table into a long one with the StrikeQL untable command, and back with xyseries."
tags: [StrikeQL, Commands, untable, xyseries]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# untable and xyseries

`untable` makes one row of each place in a wide table. `xyseries` does the opposite and makes a wide table from a long one.

## Syntax

{% code title="Syntax | the untable and xyseries commands" %}
```text
| untable <row> <name> <value>
| xyseries <row> <column> <value>
```
{% endcode %}

| Command | First | Second | Third |
| --- | --- | --- | --- |
| `untable` | The column that stays | The new column for the names of the other columns | The new column for their values |
| `xyseries` | The column whose values become the rows | The column whose values become the columns | The column with the values |

* `untable` leaves out places without a value.
* `xyseries` takes one value for each place. Two rows for the same place are refused: sum them up with `stats` first.

## Examples

{% code title="Windows Data View | a chart over time as one row per hour and log" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
| untable _time log events
| where events > 0
```
{% endcode %}

{% code title="Windows Data View | hosts against logs" %}
```strikeql
*
| stats count AS events by device.hostname, metadata.log_source
| xyseries device.hostname metadata.log_source events
```
{% endcode %}

## Next steps

* [chart](chart.md), which makes the wide table in one step
* [transpose](transpose.md)
* [timechart](timechart.md)
