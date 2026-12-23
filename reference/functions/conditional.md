---
description: "Choose values and test conditions in StrikeQL expressions with if, case, coalesce, nullif, isnull, isnotnull, in, match and like."
tags: [StrikeQL, Functions, Conditional]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Conditional functions

Conditional functions choose between values and test conditions. `if` and `case` work out only the branch they choose. `if`, `case`, `coalesce`, `nullif`, `isnull`, `isnotnull` and `in` accept null and work with it, instead of returning null.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `if(condition: bool, then: any, else: any)` | any | `then` when the condition is true, otherwise `else`. Null and false both choose `else`. | `if(severity_id = 4, "Error", "Other")` |
| `case(condition: bool, value: any, ..., default?: any)` | any | The value after the first true condition. Give conditions and values in pairs, and the fallback as `default = value`. With no match and no `default`, null. | `case(severity_id == 4, "Error", severity_id == 3, "Warning", default = "Other")` |
| `coalesce(value: any, ...)` | any | The first argument that is not null | `coalesce(unmapped.EventData.AppName, metadata.log_provider)` |
| `nullif(value: any, other: any)` | any | Null when the two values are equal, otherwise `value` | `nullif(unmapped.EventData.HostName, "")` |
| `isnull(value: any)` | bool | True when the value is null or the field is missing. Also `is_null`. | `isnull(unmapped.EventData.AppName)` |
| `isnotnull(value: any)` | bool | True when the value is present and not null. Also `is_not_null`. | `isnotnull(script.script_content)` |
| `in(value: any, candidate: any, ...)` | bool | True when the value equals any candidate, compared like `=` in an expression | `in(metadata.event_code, "7036", "7040")` |
| `match(value: any, pattern: string)` | bool | True when the regular expression matches anywhere in the text. Letter case matters unless the pattern starts with `(?i)`. An invalid pattern gives null. | `match(script.script_content, "(?i)get-process")` |
| `like(value: any, pattern: string)` | bool | `%` is any run of characters and `_` is one character. Covers the whole value and ignores letter case. | `like(unmapped.EventData.AppName, "ms%.exe")` |

{% hint style="info" %}
`case` takes its fallback only as `default = value`. A last value without a condition is refused, because the arguments no longer come in pairs.
{% endhint %}

{% hint style="warning" %}
Inside a function call, `name = value` gives the argument called `name` when the function has one (`default` for `case`, `precision` for `round`). Write comparisons inside a call with `==`, as in `case(severity_id == 4, "Error", default = "Other")`. Then a field that shares a name with an argument is never read as that argument.
{% endhint %}

## Examples

{% code title="Windows Data View | name the event levels with case" %}
```strikeql
metadata.log_source IN ("System", "Application")
| eval level_name = case(severity_id == 5, "Critical", severity_id == 4, "Error", severity_id == 3, "Warning", default = "Information")
| stats count by metadata.log_source, level_name
```
{% endcode %}

{% code title="Windows Data View | one name per Application record with coalesce" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5)
| eval source_name = coalesce(unmapped.EventData.AppName, metadata.log_provider)
| stats count by source_name
| sort -count
| head 10
```
{% endcode %}

{% code title="Windows Data View | script blocks that read processes, found with match" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = "4104"
| where match(script.script_content, "(?i)get-(process|service)")
| fields @timestamp, device.hostname, script.script_content
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md)
* [where](../commands/where.md)
* [Multivalue functions](multivalue.md)
