---
description: "Change the type of a value or write it as formatted text in StrikeQL with tonumber, tostring, printf, tobool, totimestamp and typeof."
tags: [StrikeQL, Functions, Conversion]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Conversion functions

Conversion functions change the type of a value, or write it as formatted text. A value that cannot be converted gives null.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `tonumber(value: any)` | number | Reads text as a number. A time or a duration becomes seconds. Text that is not a number gives null. | `tonumber(metadata.event_code)` |
| `tostring(value: any, mode?: string)` | string | The value as text. A mode formats a number: `"commas"` adds thousands separators and two decimals for fractions, `"duration"` writes seconds as `HH:MM:SS` or `D+HH:MM:SS` past a day, and `"hex"` writes `0x` and uppercase hexadecimal. An unknown mode, or a mode on a value that is not a number, gives null. | `tostring(host.disk_bytes, "commas")` |
| `printf(format: string, value: any, ...)` | string | Formats values into text: `%s` text, `%d` whole number, `%x` and `%X` hexadecimal, `%o` octal, `%f` decimal with an optional `.N` precision (6 by default, at most 1,024), and `%%` for a percent sign. A wrong format, or a missing or wrong value, gives null. | `printf("%s: %d events", metadata.log_source, total)` |
| `tobool(value: any)` | bool | `true`, `1`, `yes` and `on` are true. `false`, `0`, `no`, `off` and empty text are false. Letter case does not matter. A number other than 0 is true. Anything else gives null. | `tobool(unmapped.EventData.Enabled)` |
| `totimestamp(value: timestamp\|number\|string)` | timestamp | Turns RFC 3339 text, or seconds since 1970, into a time in UTC. Also `todatetime`. | `totimestamp(unmapped.EventData.NewTime)` |
| `typeof(value: any)` | string | The type of the value: `int`, `float`, `bool`, `string`, `object`, `multivalue` or `null`. Accepts null. | `typeof(metadata.event_code)` |

## Examples

{% code title="Windows Data View | event IDs as numbers" %}
```strikeql
metadata.log_source = "System"
| eval event_number = tonumber(metadata.event_code)
| where event_number >= 7000 AND event_number < 8000
| stats count by event_number
| sort event_number
```
{% endcode %}

{% code title="Windows Data View | a one-line summary per channel" %}
```strikeql
*
| stats count AS total, dc(metadata.event_code) AS event_ids by metadata.log_source
| eval summary = printf("%s: %d events, %d event IDs", metadata.log_source, total, event_ids)
| sort -total
| fields summary
```
{% endcode %}

{% code title="Metrics Data View | disk use with thousands separators" %}
```strikeql
event.action = "node.load"
| stats latest(host.disk_bytes) AS disk_bytes by service.instance
| eval disk_bytes_text = tostring(disk_bytes, "commas")
```
{% endcode %}

## Next steps

* [convert](../commands/convert.md)
* [Data types](../data-types.md)
* [Time functions](time.md)
