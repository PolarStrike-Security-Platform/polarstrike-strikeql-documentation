---
description: "Turn columns into numbers, texts, true or false, or times with the StrikeQL convert command."
tags: [StrikeQL, Commands, convert]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# convert

`convert` turns columns into another kind of value. You need it rarely, because a text that is a number already works as one. It helps to make a time from a text, and to have one kind in a whole column.

## Syntax

{% code title="Syntax | the convert command" %}
```text
| convert <kind>(<field>) [AS <name>] [, <kind>(<field>) ...]
```
{% endcode %}

| Kind | Gives |
| --- | --- |
| `number` | A number. Of a time or a length of time, its seconds |
| `string` | A text |
| `bool` | True or false |
| `timestamp` | A time, from a text such as `2026-12-04T08:00:00Z` or from seconds since 1970 |

Without `AS` the column itself is changed. A value that cannot be turned into the kind is gone afterwards.

## Examples

{% code title="Windows Data View | how far the clock of a host was moved" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = 4616
| convert timestamp(unmapped.EventData.PreviousTime) AS before, timestamp(unmapped.EventData.NewTime) AS after
| eval moved_seconds = tonumber(after - before)
| fields _time, device.hostname, before, after, moved_seconds
| head 20
```
{% endcode %}

## Next steps

* [Conversion functions](../functions/conversion.md)
* [Data types](../data-types.md)
* [eval](eval.md)
