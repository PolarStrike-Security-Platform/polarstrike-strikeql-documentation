---
description: "Define a function of your own for a query with the StrikeQL let command."
tags: [StrikeQL, Commands, let]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# let

`let` defines a function that works on one row, for the rest of the query. Use it when the same calculation stands in more than one place.

## Syntax

{% code title="Syntax | the let command" %}
```text
| let <name>(<parameter> [, <parameter> ...]) = <calculation>
```
{% endcode %}

* The calculation uses the parameters, written values and functions. To use a field, hand it in as a value.
* You call it with as many values as it has parameters: `level_name(severity_id)`.
* It can use other functions of your own, but not itself.
* When it has the name of a function of StrikeQL, yours is used, and a note says so.

## Examples

{% code title="Windows Data View | the names of the levels, written once" %}
```strikeql
metadata.log_source IN ("System", "Application")
| let level_name(s) = case(s = 5, "Critical", s = 4, "Error", s = 3, "Warning", default = "Information")
| eval level = level_name(severity_id)
| stats count by metadata.log_source, level
```
{% endcode %}

{% code title="Metrics Data View | a function for percent" %}
```strikeql
event.action = "node.load" AND host.disk_total_bytes > 0
| let percent(part, whole) = round(100 * part / whole, 1)
| eval disk_used = percent(host.disk_bytes, host.disk_total_bytes)
| stats latest(disk_used) AS disk_used by service.instance
```
{% endcode %}

## Next steps

* [defagg](defagg.md), for a function of `stats`
* [defpipe](defpipe.md), for a command
* [Functions](../functions/README.md)
