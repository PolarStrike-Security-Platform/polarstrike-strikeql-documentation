---
description: "Put a value where a row has none with the StrikeQL fillnull command."
tags: [StrikeQL, Commands, fillnull]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# fillnull

`fillnull` puts a value into columns where a row has none.

## Syntax

{% code title="Syntax | the fillnull command" %}
```text
| fillnull [value=<value>] [<field> [, <field> ...]]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `value=` | 0 | The value to put in. A text stands in quotes |
| `<field>` | Every column | The columns to fill. Wildcards work: `fillnull value=0 errors_*` |

An empty text is a value and stays.

## Examples

{% code title="Windows Data View | a zero for the hours without events" %}
```strikeql
metadata.log_source IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by metadata.log_source
| fillnull value=0
```
{% endcode %}

{% code title="Windows Data View | a word for events that name no program" %}
```strikeql
metadata.log_source = "Application"
| fillnull value="(no program)" unmapped.EventData.AppName
| stats count by unmapped.EventData.AppName
| sort -count
```
{% endcode %}

For one column, `coalesce(field, "none")` in [eval](eval.md) does the same.

## Next steps

* [Missing values](../syntax/expressions.md#missing-values)
* [timechart](timechart.md)
* [eval](eval.md)
