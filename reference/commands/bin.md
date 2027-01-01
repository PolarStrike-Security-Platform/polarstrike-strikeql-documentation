---
description: "Put numbers or times into spans with the StrikeQL bin command, to group by them."
tags: [StrikeQL, Commands, bin, bucket]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# bin

`bin` puts a number or a time down to the beginning of its span, so that you can group by it. `bucket` is the same command.

## Syntax

{% code title="Syntax | the bin command" %}
```text
| bin <field> span=<span> [AS <name>]
```
{% endcode %}

| Part | Needed | What it is |
| --- | --- | --- |
| `<field>` | Yes | A number or a time |
| `span=` | Yes | How wide a span is. For a number, a number such as `span=100`. For a time, `30s`, `5m`, `1h`, `1d`, `1w`, `1mon`, `1q` or `1y` |
| `AS <name>` | No | A column of its own for the result. Without it, the field itself is changed |

## What it gives

* `bin size span=100` turns 340 into 300.
* Spans of a day and longer begin at midnight, in the [time zone](../syntax/time-ranges.md#time-zone) of the query. Shorter spans are fixed lengths.
* A value that is no number and no time stays as it is.

## Examples

{% code title="Windows Data View | in how many five-minute spans the start type of a service changed" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7040
| bin _time span=5m AS slot
| stats count AS changes, dc(slot) AS spans by win_service.name
| sort -spans
| head 10
```
{% endcode %}

{% code title="Metrics Data View | how often the memory in use lies in each step of five percent" %}
```strikeql
event.action = "node.load"
| bin host.memory_percent span=5 AS memory
| stats count by memory
| sort memory
```
{% endcode %}

## Next steps

* [timechart](timechart.md), which puts rows into spans of time by itself
* [stats](stats.md)
* [Time ranges](../syntax/time-ranges.md)
