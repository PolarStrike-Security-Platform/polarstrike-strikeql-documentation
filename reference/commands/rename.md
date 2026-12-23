---
description: "Give columns new names with the StrikeQL rename command."
tags: [StrikeQL, Commands, rename]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# rename

`rename` moves the values of a column to a new name. The new column keeps the place of the old one.

## Syntax

{% code title="Syntax | the rename command" %}
```strikeql
| rename <source> AS <target> [, <source> AS <target> ...]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<source> AS <target>` | Yes, one or more | Pairs separated by commas. Both names are needed, and so is `AS`. |

## How it works

When `<source>` is not a column of the result, `<target>` is added as a new, empty column at the end.

## Examples

{% code title="Windows Data View | friendlier column names for a report" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = "7040"
| stats count AS changes by win_service.name, win_service.service_start_type
| rename win_service.name AS service, win_service.service_start_type AS new_start_type
```
{% endcode %}

{% code title="Metrics Data View | short names for a table panel" %}
```strikeql
event.action = "node.load"
| stats latest(host.cpu_percent) AS cpu, latest(host.memory_percent) AS memory by service.instance
| rename service.instance AS node
```
{% endcode %}

## Next steps

* [fields and table](fields.md)
* [eval](eval.md)
