---
description: "Find events that happen in a set order for the same key with the StrikeQL sequence command."
tags: [StrikeQL, Commands, sequence, Detection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# sequence

`sequence` finds chains of events in a set order. For each key, it looks for an event that matches stage 1, then one that matches stage 2, and so on, in time order, within an optional time limit. Each complete chain gives one row, and the key starts over.

## Syntax

{% code title="Syntax | the sequence command" %}
```strikeql
| sequence BY <field> [, <field> ...] [<stage 1 condition>] THEN [<stage 2 condition>] [THEN [...] ...] [UNTIL [<condition>]] [WITHIN <span>]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `BY <fields>` | Yes, first | The key. With several fields, the whole chain must happen on the same set of values, such as the same user on the same host. |
| `[<condition>]` stages | Yes, at least two | Conditions in square brackets, joined by `THEN`. An empty stage is refused. |
| `UNTIL [<condition>]` | No | An event that matches it cancels the chain the key has in progress. It never counts as a stage. |
| `WITHIN <span>` | No | The whole chain must finish within this time of its first stage. A chain that runs out of time starts over. No limit by default. |

## Output

One row for each complete chain:

| Column | Value |
| --- | --- |
| The `BY` fields | The key |
| `_time` | When the first stage happened, in UTC |
| `duration` | Seconds from the first stage to the last |
| `stages` | How many stages the chain has |

Each key is read once, in time order, and each stage takes the first event that matches it.

## Examples

{% code title="Windows Data View | a service set to disabled and then stopped, within an hour" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN ("7040", "7036")
| sequence BY device.hostname, win_service.name [metadata.event_code = "7040" AND win_service.service_start_type = "disabled"] THEN [metadata.event_code = "7036" AND unmapped.EventData.param2 = "stopped"] WITHIN 1h
```
{% endcode %}

{% code title="Windows Data View | a PowerShell engine start, a provider start and a script block on one host" %}
```strikeql
metadata.log_source IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational") AND metadata.event_code IN ("400", "600", "4104", "403")
| sequence BY device.hostname [metadata.event_code = "400"] THEN [metadata.event_code = "600"] THEN [metadata.event_code = "4104"] UNTIL [metadata.event_code = "403"] WITHIN 10m
```
{% endcode %}

## Next steps

* [transaction](transaction.md)
* [Write Detection Rule and hunting queries](../../guides/detections-and-hunting.md)
* [Expressions](../syntax/expressions.md)
