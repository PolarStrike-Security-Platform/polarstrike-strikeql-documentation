---
description: "See how a query would be run, without running it, with the StrikeQL explain command."
tags: [StrikeQL, Commands, explain, Performance]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# explain

`explain` shows how a query would be run, step by step, instead of running it. Use it before a large query, to see which steps work row by row and which ones have to hold rows.

## Syntax

{% code title="Syntax | the explain command" %}
```text
<query>
| explain
```
{% endcode %}

It takes nothing and is the last command of the whole query. `explain | head 1` is refused, and so is an `explain` in `[ ]`, because the steps are always those of the whole query.

## What it gives

One row for each step:

| Column | What it holds |
| --- | --- |
| `step` | The number of the step |
| `command` | What the step does. The first one reads the records |
| `how` | How it does it: row by row, or by holding what it needs. A step that holds rows goes to the disk when its memory is used up |

The query itself is not run, so `explain` says nothing about how many records it would find.

## Example

{% code title="Windows Data View | look at a query before it runs" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN (7036, 7040)
| stats count AS changes by win_service.name
| where changes >= 10
| explain
```
{% endcode %}

## Next steps

* [Keep queries fast](../../guides/performance.md)
* [Pipelines](../syntax/pipelines.md)
* [Limits](../limits.md)
