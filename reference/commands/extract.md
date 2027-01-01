---
description: "Turn pairs such as user=ana into columns with the StrikeQL extract command."
tags: [StrikeQL, Commands, extract, kv]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# extract

`extract` takes pairs such as `user=ana` out of a text and makes a column of each one. `kv` is the same command.

## Syntax

{% code title="Syntax | the extract command" %}
```text
| extract field=<field> [pairdelim="<text>"] [kvdelim="<text>"]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `field=` | | The field with the text |
| `pairdelim=` | A space | What stands between two pairs |
| `kvdelim=` | `=` | What stands between the name and the value |

## What it gives

* Each name becomes a column. A column of that name that is there already gets the new value.
* Quotes around a value are taken off, and so are spaces at both ends.
* A name that comes twice has its last value.

## Examples

{% code title="Any Data View | pairs with a semicolon between them" %}
```strikeql
| makeresults
| eval text = "user=svc-backup; role=operator; site=north"
| extract field=text pairdelim=";"
| fields user, role, site
```
{% endcode %}

{% code title="Windows Data View | the details of a PowerShell start" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code = 400
| eval pairs = replace(unmapped.EventData.details, /\s+/, " ")
| extract field=pairs
| stats count AS starts by HostName, EngineVersion
```
{% endcode %}

The details stand one pair per line. `eval` puts a space in place of each line break first.

## Next steps

* [rex](rex.md)
* [dissect](dissect.md)
* [grok](grok.md)
