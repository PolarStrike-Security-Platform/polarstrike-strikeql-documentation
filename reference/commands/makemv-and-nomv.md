---
description: "Split text into a list with the StrikeQL makemv command, or join a list into text with nomv."
tags: [StrikeQL, Commands, makemv, nomv, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# makemv and nomv

`makemv` splits a text field at a delimiter into a list. `nomv` does the opposite: it joins a list into one text, with a space between items.

## Syntax

{% code title="Syntax | the makemv and nomv commands" %}
```strikeql
| makemv [delim=<text>] <field>
| nomv <field>
```
{% endcode %}

## Arguments

| Command | Argument | Required | Default | What it does |
| --- | --- | --- | --- | --- |
| `makemv` | `delim=` | No | A space | The delimiter. Put it in quotes for a space or punctuation. It cannot be empty and can appear once. |
| `makemv` | `<field>` | Yes | | One text field |
| `nomv` | `<field>` | Yes | | One list field |

## How it works

* `makemv` drops empty pieces, so two delimiters in a row do not make an empty item.
* `nomv` joins the items with one space. A list stored as JSON text is joined too.

## Examples

{% code title="Windows Data View | the local ports of firewall rule changes, one row per port" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND isnotnull(unmapped.EventData.LocalPorts)
| makemv delim="," unmapped.EventData.LocalPorts
| mvexpand unmapped.EventData.LocalPorts
| stats count by unmapped.EventData.LocalPorts
| sort -count
```
{% endcode %}

{% code title="Windows Data View | the hosts of each Application provider as one text" %}
```strikeql
metadata.log_source = "Application"
| stats values(device.hostname) AS hosts by metadata.log_provider
| nomv hosts
```
{% endcode %}

## Next steps

* [mvexpand](mvexpand.md)
* [Multivalue functions](../functions/multivalue.md)
