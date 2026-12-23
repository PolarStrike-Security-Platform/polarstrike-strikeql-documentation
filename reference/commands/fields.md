---
description: "Keep or remove columns, and set their order, with the StrikeQL fields command, also written table."
tags: [StrikeQL, Commands, fields, table]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# fields and table

`fields`, also written `table`, keeps only the columns you list, in the order you list them. With `-` first, it removes the columns you list and keeps the rest.

## Syntax

{% code title="Syntax | the fields and table commands" %}
```strikeql
| fields [+] <field> [, <field> ...]
| fields - <field> [, <field> ...]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `+` | No | Keeps the listed columns. The same as no sign. |
| `-` | No | Removes the listed columns |
| `<field>` | Yes, at least one | Columns, separated by commas or spaces. A name listed twice is refused. |

## How it works

A column you list stays in the result even when no row has it. Its cells are then empty.

## Examples

{% code title="Windows Data View | the newest update events in a short table" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-WindowsUpdateClient"
| fields @timestamp, device.hostname, metadata.event_code, unmapped.EventData.updateTitle
| sort -@timestamp
| head 20
```
{% endcode %}

{% code title="Windows Data View | drop the raw event" %}
```strikeql
metadata.log_source = "Windows PowerShell"
| table - raw_data
```
{% endcode %}

## Next steps

* [rename](rename.md)
* [sort](sort.md)
* [eval](eval.md)
