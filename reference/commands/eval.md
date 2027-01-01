---
description: "Calculate new columns, or change those that are there, with the StrikeQL eval command."
tags: [StrikeQL, Commands, eval]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# eval

`eval` calculates one or more columns. A column that is there already gets the new value.

## Syntax

{% code title="Syntax | the eval command" %}
```text
| eval <name> = <calculation> [, <name> = <calculation> ...]
```
{% endcode %}

The calculation is an [expression](../syntax/expressions.md): numbers, texts in quotes, fields and [functions](../functions/README.md).

* The calculations run from left to right. Each one can use those before it.
* A name with a space stands in quotes: `eval "Free space" = …`. Give such a name in the last command, because a calculation cannot use it again.
* A column whose calculation has no result is empty in that row.

## Examples

{% code title="Windows Data View | a name for the level of each event" %}
```strikeql
metadata.log_source = "Application"
| eval level = case(severity_id = 4, "Error", severity_id = 3, "Warning", default = "Information")
| stats count by level, metadata.log_provider
| sort -count
```
{% endcode %}

{% code title="Windows Data View | three columns in one command" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| eval service = win_service.name, disabled = if(win_service.service_start_type = "disabled", 1, 0), other = 1 - disabled
| stats sum(disabled) AS times_disabled, sum(other) AS other_changes by service
| sort -times_disabled
```
{% endcode %}

{% code title="Metrics Data View | free disk space per Node, in gigabytes" %}
```strikeql
event.action = "node.load" AND host.disk_total_bytes > 0
| eval free_gb = round((host.disk_total_bytes - host.disk_bytes) / 1073741824, 1)
| stats latest(free_gb) AS free_gb by service.instance
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md)
* [Functions](../functions/README.md)
* [where](where.md)
