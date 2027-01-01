---
description: "Write StrikeQL that reads less and answers sooner: short time ranges, exact conditions in the filter, and named columns."
tags: [StrikeQL, Performance, Explain]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Keep queries fast

How long a query takes depends mostly on how many records it has to look at. Three habits keep that number small: a short time range, exact conditions in the filter, and only the columns you need.

| You want to | Read |
| --- | --- |
| Read fewer records | [Say it in the filter](#say-it-in-the-filter) |
| Choose conditions that are fast | [Put an exact condition first](#put-an-exact-condition-first) |
| Count over very many values | [Hold less at a time](#hold-less-at-a-time) |
| See how a query will run | [Look at the steps](#look-at-the-steps) |
| Run something long | [Let a long search run](#let-a-long-search-run) |

## Say it in the filter

What stands in front of the first `|` decides what is read. A `where` behind it comes too late: the records are read already.

{% code title="Windows Data View | slower: every event of the log is read, and then most are thrown away" %}
```strikeql
metadata.log_source = "System"
| where metadata.event_code = 7040
| stats count AS changes by win_service.name
```
{% endcode %}

{% code title="Windows Data View | faster: only the events you want are read" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS changes by win_service.name
```
{% endcode %}

Both give the same answer.

Choose the shortest time range that answers your question, and the Data View or the Index that holds the data. **Everything** reads everything.

## Put an exact condition first

| Condition | Speed |
| --- | --- |
| A whole value: `metadata.event_code = 7040`, `IN (…)` | Fast |
| A whole word: `message:timeout`, `printer` | Fast |
| A range or a network: `severity_id >= 4`, `src_endpoint.ip = 10.0.0.0/8` | Fast |
| The beginning of a value: `metadata.log_provider = "Microsoft-*"` | Fast, when it is not very short |
| A part in the middle of a field: `"*text*"`, `CONTAINS`, `ENDSWITH` | Slower, and very slow with one or two letters |
| A regular expression | Slower. Faster with a whole word in it |
| A part in the middle without a field: `*text*` | Slowest. Name the field |
| `NOT` alone | It finds nearly everything, so nearly everything is read |

Slower conditions are fine beside a fast one. Name the log and the event ID, and then look for the text:

{% code title="Windows Data View | an exact condition beside a slow one" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
  AND script.script_content CONTAINS "DownloadString"
```
{% endcode %}

You need not put them in an order yourself. The fast ones are used first, wherever they stand.

## Hold less at a time

Commands such as `where` and `eval` work row by row. `sort`, `stats`, `join` and some others have to hold rows or groups. What does not fit into memory goes to the disk, so the query still ends, and takes longer.

* End `sort` with `head` when you want the largest only.
* Group by fields with few values, not by a text that is different in every record.
* Name the columns you need before a large `sort`, `join` or `dedup`:

{% code title="Windows Data View | only three columns are held" %}
```strikeql
metadata.log_source = "System"
| fields _time, device.hostname, metadata.event_code
| sort device.hostname, _time
```
{% endcode %}

* When a number that is nearly right is enough, use a function that estimates. It needs very little memory:

| Exact | Estimated |
| --- | --- |
| `dc(field)` | `estdc(field)`, usually within 1 percent |
| `median(field)` | `estmedian(field)` |
| `perc95(field)` | `estperc95(field)`, at most 1 percent away |

Keep the exact ones in Detection Rules, where a limit decides.

## Look at the steps

Put `explain` at the end to see the steps of a query without running it. It says which of them go row by row, and which have to hold rows:

{% code title="Windows Data View | look at a query before it runs" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code IN (7036, 7040)
| stats count AS changes by win_service.name
| sort -changes
| explain
```
{% endcode %}

See [explain](../reference/commands/explain.md).

## Let a long search run

A search over months of data may take its time. Open **Search actions** and select **Run as background job**. It goes on when you leave the page, and you open the result when it is there. **Stop** ends a search that you do not need any more.

Before you start it, try the query on one hour. A mistake shows itself there just as well.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A search takes long and finds little | It has no fast condition | Name a field with its whole value |
| A search takes long and finds very much | The time range or the Data View is wider than your question | Shorten the range, or add a condition |
| A table takes long, and the same filter alone is quick | A command holds many rows | Look with `explain`, and name fewer columns before it |
| **Something is missing** above the answer | Some records could not be read | Read the sentence beside it. See [Indexers](/docs/atlas/data-management/indexers.md) |

## Next steps

* [How StrikeQL works](how-strikeql-works.md)
* [Limits](../reference/limits.md)
* [explain](../reference/commands/explain.md)
* [Fix queries that are refused or find nothing](errors-and-limits.md)
