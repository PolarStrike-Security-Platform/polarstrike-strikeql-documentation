---
description: "Keep one row, or a few, for each value with the StrikeQL dedup command."
tags: [StrikeQL, Commands, dedup]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# dedup

`dedup` keeps the first row for each value of a field and drops the rest. The rows that stay keep their order.

## Syntax

{% code title="Syntax | the dedup command" %}
```text
| dedup <field> [, <field> ...] [KEEP <n>]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `<field>` | | One or more fields. Rows with the same values in all of them belong together. A function works too: `dedup lower(user.name)` |
| `KEEP <n>` | 1 | How many rows stay for each value |

## What it gives

* Records come newest first, so `dedup` right behind the filter keeps the newest one. Put a `sort` before it for another order.
* `Admin` and `admin` are two values. `dedup lower(user.name)` takes them as one.
* Rows without a value count as one value of their own.

## Examples

{% code title="Windows Data View | the last change of each service" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| dedup win_service.name
| fields _time, device.hostname, win_service.name, unmapped.EventData.param2, win_service.service_start_type
```
{% endcode %}

{% code title="Metrics Data View | the three newest readings of each Node" %}
```strikeql
event.action = "node.load"
| dedup service.instance KEEP 3
| fields _time, service.instance, host.cpu_percent, host.memory_percent
```
{% endcode %}

## Next steps

* [sort](sort.md)
* [head and tail](head-and-tail.md)
* [stats](stats.md)
