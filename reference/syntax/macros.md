---
description: "Reuse saved StrikeQL fragments with backtick macros, including the macros that Security Platform Essentials, Atlas Essentials and the Windows pack install."
tags: [StrikeQL, Syntax, Macros]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Macros

A macro is a named piece of StrikeQL. You write its name between single backticks, and the name is replaced with the piece before the query runs. Packs install macros for their own data, and every Indexer receives every macro, so a macro works in every Atlas query.

{% code title="Syntax | a macro, with or without arguments" %}
```strikeql
`<name>`
`<name>(<argument>, <argument>, ...)`
```
{% endcode %}

{% code title="Metrics Data View | the platform_node_load macro" %}
```strikeql
`platform_node_load`
| timechart span=15m max(host.memory_percent) by service.instance
```
{% endcode %}

`platform_node_load` stands for this filter, the record each Node writes every minute:

{% code title="All data | what platform_node_load expands to" %}
```strikeql
_index = "metrics" AND event.action = "node.load"
```
{% endcode %}

## Macros that packs install

| Pack | Macros |
| --- | --- |
| Security Platform Essentials | `platform_control_plane_load`, `platform_indexer_load`, `platform_node_load` |
| Atlas Essentials | `atlas_first_acknowledgements`, `atlas_rule_failures` |
| Windows | `windows_admin_share_access`, `windows_app_control_blocks`, `windows_auth_failures`, `windows_defender_detections`, `windows_interactive_logons`, `windows_lolbins`, `windows_privileged_group`, `windows_process_start`, `windows_rdp_sessions`, `windows_service_installs`, `windows_sysmon` |

Other packs install their own macros. A pack macro reads the Index that the pack was installed with: when you keep the default, `windows_auth_failures` starts with `_index = "windows"`.

Most macros are filters, so you can combine them with other clauses:

{% code title="Metrics Data View | a macro combined with a clause" %}
```strikeql
`platform_indexer_load` AND _exists_:storage.used_percent
| stats latest(storage.used_percent) AS used_percent, latest(storage.left_bytes) AS left_bytes by service.instance
```
{% endcode %}

## Arguments

A macro can declare arguments. Its text refers to each one as `$name$`, and you give the values in parentheses, in order. The macros that Security Platform Essentials, Atlas Essentials and the Windows pack install take no arguments. A macro of your own pack can, such as a macro `sysmon_event` with the argument `event_code` and this text:

{% code title="Windows Data View | the text of a macro with one argument" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Sysmon" AND metadata.event_code = "$event_code$"
```
{% endcode %}

{% code title="Windows Data View | the macro with an argument" %}
```strikeql
`sysmon_event(3)`
| stats count by device.hostname
```
{% endcode %}

`sysmon_event(3)` expands to `metadata.log_provider = "Microsoft-Windows-Sysmon" AND metadata.event_code = "3"`, the network connections Sysmon saw. It returns records only from hosts that send Sysmon events.

`windows_sysmon` expands to `_index = "windows" AND (metadata.log_provider = "Microsoft-Windows-Sysmon")`, every Sysmon event.

A macro is known by its name and its number of arguments, so a macro without arguments and a macro with one argument can share a name.

## How macros expand

* Comments are removed first, then macros expand. See [Comments](comments.md).
* Expansion repeats until no macro is left, up to 16 rounds, so a macro can use other macros.
* Backticks inside double-quoted values, quoted field names and regular expressions are part of the value, not a macro.
* The expanded query must fit in 65,536 bytes.
* A macro cannot add or change a `collect` or `outputlookup` stage. Write such a stage yourself.

## Limits

| Limit | Value |
| --- | --- |
| Name length | 128 bytes |
| Arguments per macro | 32 |
| Macro text | 4,096 bytes |
| Macros per Indexer | 1,024 by default, at most 4,096 |
| Size of all macros together | 512 KiB by default, at most 2 MiB |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that the macro is undefined, or has a different number of arguments | The name is misspelled, the pack is not installed, or the argument count does not match | Check the name and the arguments: `windows_sysmon` and `windows_auth_failures` take none |
| A message that a macro cannot add a write stage | The macro text contains `collect` or `outputlookup` | Write the write stage in the query itself |
| The query is refused as too long after expansion | The macros expand to more than 65,536 bytes | Use fewer or shorter macros |

## Next steps

* [Comments](comments.md)
* [defpipe](../commands/defpipe.md)
* [let](../commands/let.md)
* [Limits](../limits.md)
