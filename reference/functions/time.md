---
description: "Write, read and move times in StrikeQL with now, strftime, strptime and relative_time."
tags: [StrikeQL, Functions, Time]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Time functions

| Function | What it gives | Example |
| --- | --- | --- |
| `now()` | The moment at which the search began. It is the same in every row | `now() - _time` |
| `strftime(time, format)` | The time as a text | `strftime(_time, "%Y-%m-%d %H:%M")` |
| `strptime(text, format)` | The time that a text holds | `strptime(unmapped.EventData.UtcTime, "%Y-%m-%d %H:%M:%S.%f")` |
| `relative_time(time, modifier)` | A time before or after another one | `relative_time(now(), "-1mon@mon")` |

They read and write in the [time zone](../syntax/time-ranges.md#time-zone) of the query, which is UTC when the query names none. In place of a time you can give seconds since 1970.

## Formats

| Part | It is | Part | It is |
| --- | --- | --- | --- |
| `%Y`, `%y` | The year, with four or two digits | `%H`, `%I`, `%p` | The hour of 24, of 12, AM or PM |
| `%m`, `%b`, `%B` | The month: 12, Dec, December | `%M`, `%S` | The minute, the second |
| `%d`, `%e`, `%j` | The day of the month, without a zero in front, the day of the year | `%f`, `%3f`, `%6f`, `%9f` | The part of a second |
| `%a`, `%A`, `%u` | The day of the week: Mon, Monday, 1 | `%z`, `%:z` | The zone: +0100, +01:00 |
| `%G`, `%V` | The year and the week of the ISO calendar | `%s` | Seconds since 1970 |
| `%F`, `%T` | The same as `%Y-%m-%d` and `%H:%M:%S` | `%%` | The percent sign |

## Modifiers of relative_time

One or more steps with `+` or `-`, and then `@` with a unit to go down to its beginning: `-7d`, `-1d@d`, `@w`, `-1mon@mon`, `+2h`. The units are `s`, `m`, `h`, `d`, `w`, `mon`, `q` and `y`. Days and longer units follow the calendar, and a week begins on Monday.

## Calculate without a function

`now() - _time` is a length of time, and `_time - 1h` a time. See [Time arithmetic](../syntax/expressions.md#time-arithmetic).

## Examples

{% code title="Windows Data View | events by day of the week and hour" %}
```strikeql
_zone = "Europe/Zurich" metadata.log_source = "System"
| eval day = strftime(_time, "%u %A"), hour = strftime(_time, "%H")
| chart count over hour by day
```
{% endcode %}

{% code title="Windows Data View | services that were changed today" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| where _time >= relative_time(now(), "@d")
| stats count AS changes, latest(_time) AS last_change by win_service.name
```
{% endcode %}

{% code title="Windows Data View | how long ago each update happened" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-WindowsUpdateClient"
| eval days_ago = round((now() - _time) / 1d, 1)
| fields _time, metadata.event_code, unmapped.EventData.updateTitle, days_ago
```
{% endcode %}

## Next steps

* [Time ranges](../syntax/time-ranges.md)
* [timechart](../commands/timechart.md)
* [bin](../commands/bin.md)
