---
description: "Understand the two parts of a StrikeQL query, the filter and the commands behind it, what differs between them, and how operators bind."
tags: [StrikeQL, Syntax, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Syntax

A StrikeQL query is a filter, followed by any number of commands. Each command stands behind a `|`.

* The **filter** picks the records. It holds words, and comparisons of a field with a value.
* The **commands** work on what the filter found: they count, group, calculate, sort and join. What a command calculates is an [expression](expressions.md).

{% code title="Windows Data View | a filter, then three commands" %}
```strikeql
metadata.log_source = "Application" AND metadata.event_code = 1000
| eval program = lower(unmapped.EventData.AppName)
| where program IN ("msedge.exe", "explorer.exe")
| stats count AS crashes by device.hostname, program
```
{% endcode %}

## Before the pipe and behind it

A comparison means the same in both parts. Three things are read differently:

| | In the filter | Behind a pipe |
| --- | --- | --- |
| A word without quotes | A text: `user.name = admin` | The name of a field. A text stands in quotes: `where user.name = "admin"` |
| Two conditions side by side | Both must match, as with `AND` | `AND` is written |
| `+` `-` `*` `/` | Signs inside a word: `web-01` | Arithmetic: `bytes - 1` |

Everything else is the same: the operators, capitals, wildcards, quotes, numbers, times and networks. [Operators](operators.md) names the three short forms that only the filter knows.

{% hint style="info" %}
Put texts in quotes in both parts. Then a condition can move from the filter into `where` without a change.
{% endhint %}

## How operators bind

From the loosest to the tightest. Round brackets come before all of them.

| Level | Operators |
| --- | --- |
| 1 | `OR` |
| 2 | `AND`, and in the filter two conditions side by side |
| 3 | `NOT` |
| 4 | One comparison: `=` `!=` `<` `<=` `>` `>=` `:` `=~` `!~` `IN` `LIKE` `CONTAINS` `STARTSWITH` `ENDSWITH` `BETWEEN` |
| 5 | `+` `-` (behind a pipe) |
| 6 | `*` `/` `//` (behind a pipe) |
| 7 | `-` in front of a value |

`a = 1 OR b = 2 AND NOT c = 3` is `a = 1 OR (b = 2 AND (NOT c = 3))`. Brackets cost nothing and make a query easier to read.

## Capitals

`AND`, `OR` and `NOT` are written in capitals, and so is an `IN` without brackets behind it. Everything else can be written in any letters: commands, functions, options, and the names of fields, Indexes, lookup tables and macros. A search for a value does not look at capitals either. See [Values and quoting](values-and-quoting.md#capitals).

## Pages in this section

| Page | What it covers |
| --- | --- |
| [Search](search.md) | Free words, a word inside one field, whole values, every record |
| [Operators](operators.md) | Every comparison, and what it finds |
| [Boolean logic](boolean-logic.md) | `AND`, `OR`, `NOT`, brackets, and records that lack a field |
| [Values and quoting](values-and-quoting.md) | Quotes, backslashes, wildcards, capitals, and names with spaces |
| [Time ranges](time-ranges.md) | The time range control, ranges of a subsearch, relative times, time zones |
| [Sources](sources.md) | Data Views, Indexes, `from` and `_index` |
| [Pipelines](pipelines.md) | The pipe, subsearches, and which command stands where |
| [Expressions](expressions.md) | Calculations, functions, and values that are missing |
| [Comments](comments.md) | Notes inside a query |
| [Macros](macros.md) | Saved parts of a query, called by their name |

## Next steps

* [Commands](../commands/README.md)
* [Functions](../functions/README.md)
* [Fields](../fields.md)
