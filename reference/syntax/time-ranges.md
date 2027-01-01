---
description: "Choose the time range of a StrikeQL query, give a subsearch a range of its own, write relative times, set a time zone, and filter on the time of a record."
tags: [StrikeQL, Syntax, Time]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Time ranges

Every query reads the records of a time range. It goes by `_time`, the time at which the event happened. A record that came without a time has the time at which it was sent.

| You want to | Use |
| --- | --- |
| Choose the time range of a search | The time range control beside the query |
| Give a search in `[ ]` another range | `earliest=` and `latest=` in its filter |
| Find records by their time | `_time = 2026-12-28`, `_time > -2h` |
| Calculate with times | `now() - _time > 5m` behind a pipe |

## Where the range is set

In **Discover** you pick the range in the time range control. A Detection Rule has its lookback window, a dashboard its own control, and a report its period. The range stands beside the query and not in its text, so a saved query can be used with any range.

{% hint style="info" %}
`earliest=` and `latest=` in the main query are refused in Atlas, because two ranges for one search would leave open which one counts. Take them out and use the time range control.
{% endhint %}

## A range for a subsearch

A search in square brackets reads the range of the main query. To compare with another time, write `earliest=` and `latest=` in its filter.

{% code title="Windows Data View | event IDs of today that did not come up in the week before" %}
```strikeql
metadata.log_source = "System" AND NOT metadata.event_code IN [
    metadata.log_source = "System" earliest=-8d latest=-1d
    | stats count by metadata.event_code
    | fields metadata.event_code
  ]
| stats count by metadata.log_provider, metadata.event_code
| sort -count
```
{% endcode %}

* `earliest=` is part of the range, `latest=` is not. So `earliest=2026-12-27 latest=2026-12-28` is exactly one day.
* When one of the two is missing, it comes from the main query.
* They stand beside the other conditions, not behind an `OR` and not inside brackets.
* A range that can never hold anything is refused, such as one that ends before it begins.

## Times in a query

| You write | It means |
| --- | --- |
| `now` | The moment at which the search started |
| `-15m`, `-7d`, `now-1h` | So long before that moment |
| `-1d@d` or `now-1d/d` | One day back, and then down to midnight |
| `@w` | The beginning of this week, which is Monday |
| `2026-12-28` | That day |
| `2026-12-28T14:03` | That minute |
| `2026-12-28T14:03:07Z`, `2026-12-28T15:03:07+01:00` | That second, with its zone |
| `"2026-12-28 14:03"` | The same as with a `T`. The space needs quotes |
| `1798466587` | Seconds since 1970 |

The units are `s`, `m` for minutes, `h`, `d`, `w`, `mon` for months, `q` for quarters and `y`. A capital `M` is refused, because it could be a minute or a month.

## Filter on the time of a record

A time that you write short is a stretch: `2026-12-28` is the whole day.

| You write | It finds |
| --- | --- |
| `_time = 2026-12-28` | Everything of that day |
| `_time >= 2026-12-28` | From the beginning of that day |
| `_time > 2026-12-28` | After the end of that day |
| `_time = [2026-12-24 TO 2026-12-26]` | Three whole days |
| `_time > -2h` | The last two hours |

{% code title="Windows Data View | System events of one day" %}
```strikeql
metadata.log_source = "System" AND _time = 2026-12-04
```
{% endcode %}

Such a condition narrows the chosen time range and never widens it.

Behind a pipe, calculate with `now()` and a length of time:

{% code title="Windows Data View | changed start types of services, older than six hours" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| where _time < now() - 6h
| fields _time, device.hostname, win_service.name, unmapped.EventData.param2, win_service.service_start_type
```
{% endcode %}

For a month, a quarter or a year write `relative_time(now(), "-1mon")`, because their length changes. See [Time functions](../functions/time.md) and [Calculate with times](expressions.md#time-arithmetic).

## Time zone

Days and times without a zone are read in UTC. To read them in another zone, write its name once, at the beginning of the query:

{% code title="Windows Data View | events per day, with the days of Zurich" %}
```strikeql
_zone = "Europe/Zurich" metadata.log_source = "System"
| timechart span=1d count
```
{% endcode %}

The zone holds for the whole query: for written days and times, for `@d`, for spans of a day and longer, and for the text that `strftime` makes. Days, weeks, months and years follow its calendar, also when the clocks change. A note beside the answer says which zone was used.

## Time spans

`timechart` and `bin` put rows into spans of time:

| Span | Cut at |
| --- | --- |
| `30s`, `5m`, `1h`, `24h` | Fixed lengths. Parts of a second are written `500ms` |
| `1d`, `1w`, `1mon`, `1q`, `1y` | Midnight of the zone, and the calendar. A week begins on Monday |
| `90` | So many seconds |

See [timechart](../commands/timechart.md) and [bin](../commands/bin.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The time range is set beside this search. Take earliest= and latest= out of its text.** | The main query holds a range | Remove both and use the time range control |
| A message about `M` | `M` could be a minute or a month | Write `m` or `mon` |
| Records are missing at the edge of a day | The day was read in UTC | Put `_zone = "Europe/Zurich"` with your own zone at the beginning |
| Nothing is found although the data is there | The time range control and a condition on `_time` have no time in common | Widen the range in the control |
| A message that a length of time is no moment | A comparison with `_time` behind a pipe needs a moment | Write `_time > now() - 2h` |

## Next steps

* [Sources](sources.md)
* [Time functions](../functions/time.md)
* [timechart](../commands/timechart.md)
* [Fields](../fields.md)
