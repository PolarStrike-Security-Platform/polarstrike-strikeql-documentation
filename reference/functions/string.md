---
description: "Change and measure texts in StrikeQL with lower, trim, substr, len, replace, split, strcat and the URL and Base64 functions."
tags: [StrikeQL, Functions, String]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# String functions

These functions change a text or measure it. They take every value, and work on it as you see it. They count letters and signs, not bytes.

| Function | What it gives | Example |
| --- | --- | --- |
| `lower(value)` | The text in small letters. Two texts that a search takes as the same are the same behind it | `lower(user.name)` |
| `upper(value)` | The text in capitals | `upper(device.hostname)` |
| `trim(value)`, `ltrim(value)`, `rtrim(value)` | The text without white space at both ends, at the beginning, at the end | `trim(process.cmd_line)` |
| `substr(value, start, [length])` | A part of the text. The first letter is 1. Below 0, `start` counts from the end | `substr(script.script_content, 1, 80)` |
| `len(value)` | How many letters and signs it has | `len(script.script_content)` |
| `replace(value, pattern, replacement)` | The text with every place that fits the [regular expression](../syntax/operators.md#regular-expressions) replaced. `$1` is what the first group found | `replace(unmapped.EventData.ApplicationPath, /^.*\\/, "")` |
| `split(value, delimiter)` | A list: the text cut at each delimiter | `split(unmapped.EventData.LocalPorts, ",")` |
| `strcat(value, …)` | All values joined into one text. When one is missing there is no result | `strcat(device.hostname, ":", win_service.name)` |
| `urlencode(value)`, `urldecode(value)` | The text as it stands in an address, and back | `urldecode(unmapped.EventData.url)` |
| `base64encode(value)`, `base64decode(value)` | The text as Base64, and back | `base64encode("Get-Service")` |

To put a missing value into `strcat`, write `coalesce(field, "")` in its place.

## Examples

{% code title="Windows Data View | the names of programs in firewall rules" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND unmapped.EventData.ApplicationPath = *
| eval program = lower(replace(unmapped.EventData.ApplicationPath, /^.*\\/, ""))
| top 10 program
```
{% endcode %}

{% code title="Windows Data View | the longest script blocks" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
| eval length = len(script.script_content), beginning = substr(script.script_content, 1, 80)
| sort -length
| head 10
| fields _time, device.hostname, length, beginning
```
{% endcode %}

{% code title="Any Data View | encode a text and read it again" %}
```strikeql
| makeresults
| eval encoded = base64encode("Get-Service"), decoded = base64decode(encoded), address = urlencode("a b&c")
```
{% endcode %}

## Next steps

* [Multivalue functions](multivalue.md), for the list that `split` gives
* [rex](../commands/rex.md), to take a part of a text into a column
* [Conversion functions](conversion.md)
