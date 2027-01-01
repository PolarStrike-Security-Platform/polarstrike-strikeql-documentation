---
description: "Use saved parts of a query by their name, with and without values, and know the macros that packs bring."
tags: [StrikeQL, Syntax, Macros]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Macros

A macro is a saved part of a query. You write its name between single backticks, and the part stands there when the query runs. Packs bring macros for their own records.

{% code title="Syntax | a macro without values, and one with values" %}
```text
`<name>`
`<name>(<value>, <value>)`
```
{% endcode %}

{% code title="Metrics Data View | the macro platform_node_load" %}
```strikeql
`platform_node_load`
| timechart span=15m max(host.memory_percent) by service.instance
```
{% endcode %}

`platform_node_load` stands for the record that each Node writes every minute:

{% code title="Metrics Data View | what the macro holds" %}
```strikeql
_index = "metrics" AND event.action = "node.load"
```
{% endcode %}

## Macros that packs bring

| Pack | Macros |
| --- | --- |
| Security Platform Essentials | `platform_control_plane_load`, `platform_indexer_load`, `platform_node_load` |
| Atlas Essentials | `atlas_first_acknowledgements`, `atlas_rule_failures` |
| Windows | `windows_admin_share_access`, `windows_app_control_blocks`, `windows_auth_failures`, `windows_defender_detections`, `windows_interactive_logons`, `windows_lolbins`, `windows_privileged_group`, `windows_process_start`, `windows_rdp_sessions`, `windows_service_installs`, `windows_sysmon` |

A macro of a pack reads the Index that the pack was installed with. Most macros are filters, so you can add conditions beside them:

{% code title="Metrics Data View | a macro and one more condition" %}
```strikeql
`platform_indexer_load` AND storage.used_percent = *
| stats latest(storage.used_percent) AS used_percent, latest(storage.left_bytes) AS left_bytes by service.instance
```
{% endcode %}

## Values

A macro can take values. Its text names each one as `$name$`. A pack of your own could bring a macro `sysmon_event` with the value `event_code` and this text:

{% code title="Windows Data View | the text of a macro with one value" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Sysmon" AND metadata.event_code = "$event_code$"
```
{% endcode %}

{% code title="Windows Data View | the macro with its value" %}
```strikeql
`sysmon_event(3)`
| stats count by device.hostname
```
{% endcode %}

`sysmon_event(3)` finds event 3 of Sysmon, the network connections. A text is given in quotes: `` `name("Ana Li")` ``.

* A value fills one place as a whole. What it holds is never read as a part of the query, so a name with a quote or a `*` in it does no harm.
* Two macros can share a name when they take a different number of values.

## How a macro is put in

A macro holds one whole part: conditions, a calculation, or one or more commands. Conditions are put in with round brackets around them, so a macro with `OR` inside fits beside an `AND`:

| The macro `noise` holds | You write | It means |
| --- | --- | --- |
| `a = 1 OR b = 2` | `` NOT `noise` c = 3 `` | `NOT (a = 1 OR b = 2) c = 3` |

* A macro can use other macros, but not itself.
* A macro cannot hold `earliest=` or `latest=`.
* A mistake inside a macro is shown at its name in your query, with the place inside the macro.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that there is no macro with this name | The name is misspelled, the pack is not installed, or the number of values does not fit | Check the name and the values |
| The query finds nothing for a macro of a pack | The chosen Data View does not hold the Index of the macro | Choose the Data View of the pack |
| A field name in backticks is refused | Backticks call macros only | Write the name in quotes where a command takes a name, as in `sort "Event ID"`. See [Quoted field names](values-and-quoting.md#quoted-field-names) |

## Next steps

* [Comments](comments.md)
* [defpipe](../commands/defpipe.md) and [let](../commands/let.md), for parts that one query uses more than once
* [What a pack brings](/docs/atlas/reference/pack-content.md)
