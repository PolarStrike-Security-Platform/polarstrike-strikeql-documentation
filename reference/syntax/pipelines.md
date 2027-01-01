---
description: "Chain StrikeQL commands with the pipe, put a search inside a search, and know which commands stand first or last."
tags: [StrikeQL, Syntax, Pipeline]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Pipelines

A pipeline is a filter followed by commands, each behind a `|`. Every command gets the table that the one before it made, and gives a table to the next one.

{% code title="Syntax | a filter, then one command after another" %}
```text
<filter>
| <command> <what it needs>
| <command> <what it needs>
```
{% endcode %}

{% code title="Windows Data View | providers of the Application log with ten or more errors" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5)
| stats count AS errors, dc(metadata.event_code) AS event_ids by metadata.log_provider
| where errors >= 10
| sort -errors
| head 25
```
{% endcode %}

## Rows and columns

The rows begin as the records that the filter found, and their fields are the columns. From there commands add columns (`eval`, `rex`, `lookup`), take some away (`fields`), sum up rows (`stats`, `timechart`) or put them in order (`sort`).

* A column that a command makes hides a field of the same name from there on.
* Behind `stats` and the other commands that sum up, only their own columns are left.
* Without `sort`, records come newest first, and groups come in the order of their values.
* A row that has no value for a column has nothing there. See [Missing values](expressions.md#missing-values).

## Write a pipeline

* Put each command on its own line. **Format StrikeQL** in the editor does it for you.
* Commas stand between the columns or calculations of one command: `stats count, dc(user.name) by device.hostname`.
* Options stand before what they belong to: `timechart span=1h count`.
* The name of a column with a space stands in quotes: `stats count AS "Failed sign-ins"`.
* A misspelled command is refused with a suggestion.

## Which command stands where

| Command | Place |
| --- | --- |
| `from`, `search`, `retrieve` | At the beginning of a query or of a subsearch |
| `makeresults`, `inputlookup` | They bring rows of their own, so they usually stand first |
| `let`, `defagg`, `defpipe` | Before the command that uses what they define |
| `collect`, `outputlookup`, `explain` | At the end of the query |

There is no limit for the number of commands or for the rows between them. Large results go to the disk while the query runs.

## Subsearches

A subsearch is a whole query in square brackets, with its own filter and commands.

| Used by | Example |
| --- | --- |
| [join](../commands/join.md) | `join device.hostname [ … ]` |
| [append and appendcols](../commands/append-and-appendcols.md) | `append [ … ]` |
| `IN`, in a condition | `device.hostname IN [ … ]` |
| The filter of [retrieve](../commands/retrieve.md) | `filter=[ … ]` |

{% code title="Windows Data View | hosts with crashes, beside their System errors" %}
```strikeql
metadata.log_source = "Application" AND metadata.event_code = 1000
| stats count AS crashes by device.hostname
| join device.hostname [
    metadata.log_source = "System" AND severity_id IN (4, 5)
    | stats count AS system_errors by device.hostname
  ]
| sort -crashes
```
{% endcode %}

* It reads the same Indexes and the same time range as the main query, unless it has its own `from`, `earliest=` or `latest=`.
* Its answer is always complete. Nothing is cut off.
* A subsearch can hold another one.

`transaction` and `sequence` also use square brackets. There they hold a condition, and no search.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that there is no such command, with a suggestion | The name is misspelled | Use the suggested name |
| A message at the last `\|` | Nothing stands behind it, or two stand side by side | Take it out, or write a command |
| A note that no record has a field, behind `stats` | `stats` leaves only its own columns | Add the field to `by`, or keep it with `latest(field)` or `values(field)` |
| The table has more rows than are shown | A table in **Discover** shows a part of a long answer | Put `sort` and `head` at the end, or export it. See [Limits](../limits.md) |

## Next steps

* [Commands](../commands/README.md)
* [Expressions](expressions.md)
* [Build tables and charts with pipelines](../../guides/pipelines-in-practice.md)
