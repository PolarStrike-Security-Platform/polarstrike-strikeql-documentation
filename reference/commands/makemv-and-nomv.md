---
description: "Make a list from a text with the StrikeQL makemv command, or a text from a list with nomv."
tags: [StrikeQL, Commands, makemv, nomv, Lists]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# makemv and nomv

`makemv` cuts a text into a list. `nomv` joins a list into one text.

## Syntax

{% code title="Syntax | the makemv and nomv commands" %}
```text
| makemv [delim="<text>"] <field>
| nomv <field>
```
{% endcode %}

`delim=` is what stands between the items, by default a space. Both change the field itself. `nomv` puts a space between the items.

## Examples

{% code title="Windows Data View | the local ports of firewall rules, one row for each port" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND unmapped.EventData.LocalPorts = *
| makemv delim="," unmapped.EventData.LocalPorts
| mvexpand unmapped.EventData.LocalPorts
| stats count by unmapped.EventData.LocalPorts
| sort -count
```
{% endcode %}

{% code title="Windows Data View | the hosts of each provider as one text" %}
```strikeql
metadata.log_source = "Application"
| stats values(device.hostname) AS hosts by metadata.log_provider
| nomv hosts
```
{% endcode %}

In `eval`, `split(text, ",")` and `mvjoin(list, ", ")` do the same with any text between the items.

## Next steps

* [mvexpand](mvexpand.md)
* [Multivalue functions](../functions/multivalue.md)
