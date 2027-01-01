---
description: "Take values out of a text by the fixed text between them, with the StrikeQL dissect command."
tags: [StrikeQL, Commands, dissect]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# dissect

`dissect` takes values out of a text by the fixed text that stands between them. It is the simplest way for a text whose form never changes.

## Syntax

{% code title="Syntax | the dissect command" %}
```text
| dissect field=<field> "<pattern>"
```
{% endcode %}

| In the pattern | It means |
| --- | --- |
| `%{name}` | The text up to the next fixed text goes into the column `name` |
| `%{}` | The same, but it is passed over |
| Everything else | Fixed text. It must stand there, in this order |

## What it gives

* The pattern begins at the beginning of the text.
* The last `%{name}` takes the rest.
* A row whose text does not fit stays as it is.

## Examples

{% code title="Any Data View | the parts of a short line" %}
```strikeql
| makeresults
| eval line = "10.1.2.3 - ana [login] ok"
| dissect field=line "%{address} - %{user} [%{action}] %{result}"
| fields address, user, action, result
```
{% endcode %}

{% code title="Windows Data View | how PowerShell changed its state" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code IN (400, 403)
| eval states = trim(replace(unmapped.EventData.details, /\s+/, " "))
| dissect field=states "NewEngineState=%{new_state} PreviousEngineState=%{previous_state} %{}"
| stats count AS changes by previous_state, new_state
```
{% endcode %}

`eval` puts one space in place of every line break and tab, so that the fixed text fits.

## Next steps

* [grok](grok.md), for parts with a known form such as an address
* [rex](rex.md), for a text whose form changes
* [extract](extract.md), for pairs such as `user=ana`
