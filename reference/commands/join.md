---
description: "Add the columns of another search by a shared field with the StrikeQL join command."
tags: [StrikeQL, Commands, join, Subsearch]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# join

`join` runs another search and puts its columns beside your rows, wherever both have the same value in one field.

## Syntax

{% code title="Syntax | the join command" %}
```text
| join [type=inner|left] <field> [ <search> ]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `type=` | `inner` | `inner` keeps the rows that found a partner. `left` keeps all of yours. `outer` means the same as `left` |
| `<field>` | | The field that both sides have. A function works too: `join lower(user.name) [ … ]` |
| `[ <search> ]` | | A whole [subsearch](../syntax/pipelines.md#subsearches). The square brackets belong to the command |

## What it gives

* A column that both sides have takes the value of the other search.
* The other search has one row for each value. Two rows for one value are refused: sum them up with `stats` or keep one with `dedup`.
* Capitals count here, so `Admin` and `admin` do not meet. With `lower(user.name)` they do.

## Examples

{% code title="Windows Data View | hosts with changed services and with script blocks" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS service_changes by device.hostname
| join device.hostname [
    metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
    | stats count AS script_blocks by device.hostname
  ]
| sort -script_blocks
```
{% endcode %}

{% code title="Windows Data View | every host with errors, with its crashes if it had some" %}
```strikeql
metadata.log_source = "System" AND severity_id IN (4, 5)
| stats count AS errors by device.hostname
| join type=left device.hostname [
    metadata.log_source = "Application" AND metadata.event_code = 1000
    | stats count AS crashes by device.hostname
  ]
| fillnull value=0 crashes
```
{% endcode %}

To keep only the rows whose value another search found, `IN [ … ]` is shorter. Often one `stats` over both kinds of events does the same as a `join`, and faster.

## Next steps

* [append and appendcols](append-and-appendcols.md)
* [A condition with a subsearch](../syntax/operators.md#membership-from-a-subsearch)
* [lookup](lookup.md)
