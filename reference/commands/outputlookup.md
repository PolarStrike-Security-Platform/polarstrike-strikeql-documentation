---
description: "Write the rows of a query into a lookup table with the StrikeQL outputlookup command."
tags: [StrikeQL, Commands, outputlookup, Lookups, Writes]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# outputlookup

`outputlookup` writes the rows of a query into a lookup table. Later queries use the table with `lookup` or with `IN lookup("…")`. So the result of a hunt becomes a list for everybody.

## Syntax

{% code title="Syntax | the outputlookup command" %}
```text
| outputlookup <table> [key=<column>]
```
{% endcode %}

| You write | What happens to the table |
| --- | --- |
| Without `key=` | Your rows take the place of the whole table |
| With `key=` | Each of your rows takes the place of the row with the same value in this column, or is added. All other rows stay |

It is the last command of a query. A table that does not exist yet is made.

## Permission

You need the permission **Manage Indexes**. Only a person who runs the query writes: the same text in a saved search, a schedule, a Detection Rule, a dashboard, a hunt, an export or a report is refused. A lookup table that a pack brought stays as the pack has it. Choose a name of your own.

{% hint style="warning" %}
Without `key=` the rows that the table held before are gone. Every later query, Detection Rule and dashboard that uses the table reads the rows you wrote.
{% endhint %}

The table is written in one step when the last row is there. A query that fails or that you stop changes nothing.

## Examples

{% code title="Windows Data View | keep the hosts with changed services" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS changes by device.hostname
| outputlookup hosts_with_service_changes key=device.hostname
```
{% endcode %}

{% code title="Windows Data View | use the list" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND device.hostname IN lookup("hosts_with_service_changes")
```
{% endcode %}

## Next steps

* [lookup](lookup.md)
* [inputlookup](inputlookup.md)
* [collect](collect.md), to keep records instead of a list
