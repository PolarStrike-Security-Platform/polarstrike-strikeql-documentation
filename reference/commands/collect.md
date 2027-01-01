---
description: "Keep the result of a query as records of an Index with the StrikeQL collect command, for summaries that later queries read fast."
tags: [StrikeQL, Commands, collect, Writes]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# collect

`collect` writes the rows of a query into an Index, as records like any other. Use it to keep a short summary of many records, such as counts per hour, and to search that instead.

## Syntax

{% code title="Syntax | the collect command" %}
```text
| collect index=<name>
```
{% endcode %}

`index=` names an Index of Atlas that takes new records. It is the last command of a query.

## Permission

You need the permission **Manage Indexes**. Only a person who runs the query writes: the same text in a saved search, a schedule, a Detection Rule, a dashboard, a hunt, an export or a report is refused.

## What it writes

* One record for each row, with its columns as fields.
* `_time` and `_raw` go along. A row without a time gets the time of the run.
* The records are written when the last row is there. A query that fails or that you stop writes nothing.
* When the connection breaks and the Console asks again, nothing is written twice.

{% hint style="warning" %}
Running the query a second time is a run of its own and writes its rows again. Choose a time range that does not overlap with the one before.
{% endhint %}

## Examples

Choose a whole day as the time range, then keep a short table of it:

{% code title="Windows Data View | a summary of changes to services, per hour" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN (7036, 7040)
| bin _time span=1h
| stats count AS service_events by _time, device.hostname, metadata.event_code
| collect index=service_summary
```
{% endcode %}

{% code title="Everything Data View | search the summary" %}
```strikeql
from index=service_summary *
| stats sum(service_events) AS service_events by device.hostname
| sort -service_events
```
{% endcode %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that a search only reads here | The place, such as a dashboard, never writes | Run the query in **Discover** |
| A message about the permission | Your role lacks **Manage Indexes** | Ask an administrator |
| A message that `collect` stands last | A command follows it | Move it to the end |

## Next steps

* [outputlookup](outputlookup.md)
* [stats](stats.md)
* [Manage Indexes](/docs/atlas/data-management/indexes.md)
