---
description: "Find events that follow each other in an order, for the same host or person, with the StrikeQL sequence command."
tags: [StrikeQL, Commands, sequence, Correlation]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# sequence

`sequence` finds events that happen one after another, in an order that you write, for the same value of a field. Use it for a chain such as "failed sign-in, then a successful one, then a new service".

## Syntax

{% code title="Syntax | the sequence command" %}
```text
| sequence BY <field> [, <field> ...]
    [<condition>] THEN [<condition>] [THEN [<condition>] ...]
    [UNTIL [<condition>]] [WITHIN <length of time>]
```
{% endcode %}

Square brackets around a condition belong to the command.

| Part | Needed | What it is |
| --- | --- | --- |
| `BY` | Yes | The fields that all events of a chain share, such as the host. A function works too: `BY lower(user.name)` |
| `[<condition>]` | Yes, two or more | The steps, in their order. Each is a [condition](../syntax/expressions.md#conditions) as in `where`, so texts stand in quotes |
| `UNTIL` | No | An event that fits here breaks the chains that are under way |
| `WITHIN` | No | The longest time from the first step to the last, such as `10m` |

## What it gives

One row for each chain that came to its end, the oldest first:

| Column | What it holds |
| --- | --- |
| The `BY` fields | Who or where |
| `_time` | When the first step happened |
| `duration` | The seconds from the first step to the last |
| `stages` | How many steps the chain has |

Other events between two steps do not matter. Capitals count in the `BY` fields: with `BY lower(user.name)` a person who writes the name in another way still belongs to the same chain.

## Examples

{% code title="Windows Data View | a service that was disabled and then stopped, within an hour" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN (7040, 7036)
| sequence BY device.hostname, win_service.name
    [metadata.event_code = 7040 AND win_service.service_start_type = "disabled"]
    THEN [metadata.event_code = 7036 AND unmapped.EventData.param2 = "stopped"]
    WITHIN 1h
```
{% endcode %}

{% code title="Windows Data View | PowerShell starts, loads a provider and runs a script, before it stops" %}
```strikeql
metadata.log_source IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational") AND metadata.event_code IN (400, 600, 4104, 403)
| sequence BY device.hostname
    [metadata.event_code = 400] THEN [metadata.event_code = 600] THEN [metadata.event_code = 4104]
    UNTIL [metadata.event_code = 403]
    WITHIN 10m
```
{% endcode %}

Put all events that a step can need into the filter. What the filter leaves out, no step can find.

## Next steps

* [transaction](transaction.md), for events that belong together without an order
* [Write Detection Rule and hunting queries](../../guides/detections-and-hunting.md)
* [where](where.md)
