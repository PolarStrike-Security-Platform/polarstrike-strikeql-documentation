---
description: "Keep the rows that fit a condition with the StrikeQL where command."
tags: [StrikeQL, Commands, where]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# where

`where` keeps the rows for which a condition is true. It stands behind a pipe, so it can use calculated columns, functions, and the result of `stats`.

## Syntax

{% code title="Syntax | the where command" %}
```text
| where <condition>
```
{% endcode %}

The condition uses every [operator](../syntax/operators.md), `AND`, `OR`, `NOT` and [functions](../functions/README.md).

{% hint style="warning" %}
A text stands in quotes: `where status = "failure"`. Without quotes, `failure` is the name of a field.
{% endhint %}

## What it gives

* Rows whose condition is true stay. Rows whose condition is false, or has no result because a value is missing, go.
* A comparison with a written text does not look at capitals. Two fields are compared with their capitals.

Conditions that need no calculation belong into the filter, in front of the first `|`. Fewer records are read then, and the answer comes sooner.

## Examples

{% code title="Windows Data View | logs with more than a thousand events" %}
```strikeql
*
| stats count AS events, dc(metadata.event_code) AS event_ids by metadata.log_source
| where events > 1000
| sort -events
```
{% endcode %}

{% code title="Windows Data View | script blocks that call the network" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
| where script.script_content CONTAINS "Invoke-WebRequest" OR script.script_content =~ /new-object\s+net\./
| fields _time, device.hostname, script.script_content
```
{% endcode %}

{% code title="Windows Data View | sign-ins at night" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = 4624
| eval hour = tonumber(strftime(_time, "%H"))
| where hour < 6 OR hour >= 22
| stats count by user.name, device.hostname
```
{% endcode %}

## Next steps

* [Operators](../syntax/operators.md)
* [Expressions](../syntax/expressions.md)
* [eval](eval.md)
