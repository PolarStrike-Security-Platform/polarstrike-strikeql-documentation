---
description: "Put events that belong together into one row, such as a session or a burst, with the StrikeQL transaction command."
tags: [StrikeQL, Commands, transaction, Correlation]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# transaction

`transaction` puts events that belong together into one row: a session from its beginning to its end, or a burst of events close to each other.

## Syntax

{% code title="Syntax | the transaction command" %}
```text
| transaction BY <field> [, <field> ...] [maxspan=<length>] [maxpause=<length>]
    [startswith=[<condition>]] [endswith=[<condition>]]
```
{% endcode %}

Square brackets around a condition belong to the command.

| Part | What it is |
| --- | --- |
| `BY` | The fields that the events of one group share |
| `maxspan=` | The longest time from the first event to the last, such as `8h` |
| `maxpause=` | The longest time between two events |
| `startswith=` | Only an event that fits this condition begins a group. Events before it are left out |
| `endswith=` | An event that fits this condition is the last one of its group |

Without `maxspan=` and `maxpause=` there is no limit in time. The conditions are written as in [where](where.md), so texts stand in quotes.

## What it gives

One row for each group, the oldest first:

| Column | What it holds |
| --- | --- |
| The `BY` fields | Who or where |
| `_time` | When the first event happened |
| `duration` | The seconds from the first event to the last |
| `eventcount` | How many events it has |

## Examples

{% code title="Windows Data View | how long PowerShell ran, per host" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code IN (400, 403)
| transaction BY device.hostname maxspan=8h startswith=[metadata.event_code = 400] endswith=[metadata.event_code = 403]
| eval length = tostring(duration, "duration")
| sort -duration
| fields _time, device.hostname, eventcount, length
```
{% endcode %}

{% code title="Windows Data View | ten or more changes to services, with less than a minute between them" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN (7036, 7040)
| transaction BY device.hostname maxpause=1m
| where eventcount >= 10
| sort -eventcount
```
{% endcode %}

## Next steps

* [sequence](sequence.md), for events in an order that you write
* [stats](stats.md), which is enough when time does not matter
* [streamstats](streamstats.md)
