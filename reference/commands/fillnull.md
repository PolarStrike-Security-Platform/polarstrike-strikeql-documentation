---
description: "Fill in missing and empty values with the StrikeQL fillnull command."
tags: [StrikeQL, Commands, fillnull]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# fillnull

`fillnull` replaces null and missing values. Without a list of fields, it fills every column of the result.

## Syntax

{% code title="Syntax | the fillnull command" %}
```strikeql
| fillnull [value=<value>] [<field> ...]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `value=` | No | `0` | The value to put in. A value in quotes is text. `true`, `false`, `null` and numbers without quotes keep their type. Can appear once. |
| `<field>` | No | Every column | The columns to fill. Any other `name=value` option is refused. |

## Examples

{% code title="Windows Data View | zero for hours with no events on a channel" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
| fillnull value=0
```
{% endcode %}

{% code title="Windows Data View | a label for Application events without a program name" %}
```strikeql
metadata.log_source = "Application"
| fillnull value="(no program)" unmapped.EventData.AppName
| stats count by unmapped.EventData.AppName
| sort -count
```
{% endcode %}

## Next steps

* [Data types](../data-types.md#null)
* [Conditional functions](../functions/conditional.md)
* [timechart](timechart.md)
