---
description: "Choose between values and ask for missing ones in StrikeQL with if, case, coalesce, nullif, isnull, in, match and like."
tags: [StrikeQL, Functions, Conditional]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Conditional functions

These functions choose between values, or say whether something is true.

## Choose a value

| Function | What it gives | Example |
| --- | --- | --- |
| `if(condition, then, else)` | `then` when the condition is true, else `else` | `if(severity_id >= 4, "high", "low")` |
| `case(condition, value, …, [default = value])` | The value behind the first condition that is true. Without one, `default` | `case(severity_id = 5, "Critical", severity_id = 4, "Error", default = "Other")` |
| `coalesce(value, …)` | The first value that is there | `coalesce(user.name, actor.user.name, "nobody")` |
| `nullif(value, other)` | No value when both are the same, else the first | `nullif(unmapped.EventData.HostName, "-")` |

## Ask for a missing value

| Function | True when |
| --- | --- |
| `isnull(value)`, `is_null` | There is no value |
| `isnotnull(value)`, `is_not_null` | There is one |
| `isabsent(value)` | The record has no such field |
| `isnothing(value)` | The record has the field, and says that it holds nothing |

## Compare

These do the same as an operator. Use whichever you read more easily.

| Function | The same as |
| --- | --- |
| `in(value, candidate, …)` | The operator `IN` with a list |
| `match(value, pattern)` | The operator `=~` |
| `like(value, pattern)` | The operator `LIKE`. `%` is any number of signs, `_` is one |

None of them looks at capitals. `match(value, CASE(/…/))` does.

## Examples

{% code title="Windows Data View | a name for each level" %}
```strikeql
metadata.log_source IN ("System", "Application")
| eval level = case(severity_id = 5, "Critical", severity_id = 4, "Error", severity_id = 3, "Warning", default = "Information")
| stats count by metadata.log_source, level
```
{% endcode %}

{% code title="Windows Data View | the program, or else the provider" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5)
| eval source = coalesce(unmapped.EventData.AppName, metadata.log_provider)
| top 10 source
```
{% endcode %}

{% code title="Windows Data View | script blocks that read processes or services" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
| where match(script.script_content, /get-(process|service)/)
| fields _time, device.hostname, script.script_content
```
{% endcode %}

## Next steps

* [Operators](../syntax/operators.md)
* [Missing values](../syntax/expressions.md#missing-values)
* [where](../commands/where.md)
