---
description: "Turn values into numbers, texts and times in StrikeQL with tonumber, tostring, printf, tobool, totimestamp and typeof."
tags: [StrikeQL, Functions, Conversion]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Conversion functions

These functions turn one kind of value into another. A text that is a number already works as one, so you need `tonumber` mainly for times and lengths of time.

| Function | What it gives | Example |
| --- | --- | --- |
| `tonumber(value)` | The number that the text holds. Of a time the seconds since 1970, of a length of time its seconds | `tonumber(now() - _time)` |
| `tostring(value, [mode])` | The value as a text. See the modes below | `tostring(bytes, "commas")` |
| `printf(format, value, …)` | A text with the values in it | `printf("%s: %.1f percent", device.hostname, share)` |
| `tobool(value)` | `true`, `yes`, `on` and 1 are true. `false`, `no`, `off` and 0 are false | `tobool(unmapped.EventData.Enabled)` |
| `totimestamp(value)`, `todatetime` | The time of a text such as `2026-12-04T08:00:00Z`, or of seconds since 1970 | `totimestamp(unmapped.EventData.NewTime)` |
| `typeof(value)` | The [kind of the value](../data-types.md#kinds-of-values) | `typeof(metadata.event_code)` |

Modes of `tostring`:

| Mode | Makes of 86461 |
| --- | --- |
| `"commas"` | `86,461` |
| `"duration"` | `1+00:01:01`, which is one day and 61 seconds |
| `"hex"` | `0x151BD` |

Parts of a `printf` format: `%s` a text, `%d` a whole number, `%f` a number with a fraction, `%.2f` with two digits behind the point, `%x` and `%X` hexadecimal, `%o` octal, `%%` the percent sign.

## Examples

{% code title="Windows Data View | one line for each log" %}
```strikeql
*
| stats count AS total, dc(metadata.event_code) AS event_ids by metadata.log_source
| sort -total
| eval line = printf("%s: %d events, %d event IDs", metadata.log_source, total, event_ids)
| fields line
```
{% endcode %}

{% code title="Metrics Data View | large numbers that are easy to read" %}
```strikeql
event.action = "node.load"
| stats latest(host.disk_bytes) AS disk_bytes by service.instance
| eval disk_bytes = tostring(disk_bytes, "commas")
```
{% endcode %}

Turn numbers into texts in the last command. Behind it, `sort` and charts need them as numbers.

## Next steps

* [Data types](../data-types.md)
* [Time functions](time.md)
* [convert](../commands/convert.md), for several columns at once
