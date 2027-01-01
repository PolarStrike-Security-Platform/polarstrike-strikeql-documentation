---
description: "Find every StrikeQL command, its other name and what it does, grouped by what you want to do."
tags: [StrikeQL, Commands, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Commands

A command stands behind a `|` and works on the rows that come to it. Its name comes first, then what it needs: `| stats count by device.hostname`. The editor suggests the commands while you type, and shows what each one takes. See [Write queries in the editor](../../guides/query-editor.md).

## Find records

| Command | Also written | What it does |
| --- | --- | --- |
| [from](from.md) | `search` | Names the Indexes, at the beginning of a query |
| [retrieve](retrieve.md) | | Finds the records that are nearest to a vector, at the beginning of a query |
| [fieldnames](fieldnames.md) | | Lists the fields that the records have |
| [makeresults](makeresults.md) | | Makes rows, to try something out |
| [inputlookup](inputlookup.md) | | Brings the rows of a lookup table |

## Count and sum up

| Command | Also written | What it does |
| --- | --- | --- |
| [stats](stats.md) | | Sums up the rows in groups |
| [timechart](timechart.md) | | Sums up the rows in spans of time |
| [chart](chart.md) | | Makes a table of one field against another |
| [top and rare](top-and-rare.md) | | The most and the least frequent values |
| [eventstats](eventstats.md) | | Writes the result of the group into every row |
| [streamstats](streamstats.md) | | Running counts and sums, row after row |
| [bin](bin.md) | `bucket` | Puts a number or a time into a span |

## Choose and shape rows

| Command | Also written | What it does |
| --- | --- | --- |
| [where](where.md) | | Keeps the rows that fit a condition |
| [eval](eval.md) | | Calculates columns |
| [fields](fields.md) | `table` | Keeps or removes columns |
| [rename](rename.md) | | Gives columns another name |
| [sort](sort.md) | | Puts the rows in order |
| [head and tail](head-and-tail.md) | `limit` for `head` | Keeps the first or the last rows |
| [dedup](dedup.md) | | Keeps one row for each value |
| [fillnull](fillnull.md) | | Fills in missing values |
| [convert](convert.md) | | Turns columns into another kind of value |
| [replace](replace.md) | | Replaces whole values |
| [regex](regex.md) | | Keeps the rows that fit a regular expression |

## Take values out of a text

| Command | Also written | What it does |
| --- | --- | --- |
| [rex](rex.md) | | With a regular expression |
| [grok](grok.md) | | With named patterns, such as `%{IP:source}` |
| [dissect](dissect.md) | | By the fixed text between the values |
| [extract](extract.md) | `kv` | Pairs such as `user=ana` |

## Work with lists

| Command | Also written | What it does |
| --- | --- | --- |
| [mvexpand](mvexpand.md) | | Makes one row for each item of a list |
| [makemv and nomv](makemv-and-nomv.md) | | Makes a list from a text, or a text from a list |

## Put events together

| Command | Also written | What it does |
| --- | --- | --- |
| [sequence](sequence.md) | | Finds events that follow each other in an order |
| [transaction](transaction.md) | | Puts events that belong together into one row |
| [join](join.md) | | Adds columns of another search, by a shared field |
| [append and appendcols](append-and-appendcols.md) | | Adds the rows, or the columns, of another search |

## Add knowledge and keep results

| Command | Also written | What it does |
| --- | --- | --- |
| [lookup](lookup.md) | | Adds columns from a lookup table |
| [iplocation](iplocation.md) | | Adds the country of an address |
| [outputlookup](outputlookup.md) | | Writes the rows into a lookup table |
| [collect](collect.md) | | Writes the rows into an Index |

## Calculate over rows and turn tables

| Command | Also written | What it does |
| --- | --- | --- |
| [delta and autoregress](delta-and-autoregress.md) | | The change since an earlier row, or its value |
| [trendline](trendline.md) | | Moving averages |
| [foreach](foreach.md) | | One calculation for many columns |
| [addtotals](addtotals.md) | | The sum of all numbers of a row |
| [transpose](transpose.md) | | Turns rows into columns |
| [untable and xyseries](untable-and-xyseries.md) | | Turns a wide table into a long one, and back |

## Define your own, and look inside

| Command | Also written | What it does |
| --- | --- | --- |
| [let](let.md) | | A function of your own for one row |
| [defagg](defagg.md) | | A function of your own for `stats` |
| [defpipe](defpipe.md) | | A command of your own |
| [explain](explain.md) | | Shows how the query would be run |

## Names from other languages

A command of another language is answered with the one of StrikeQL:

| You know it as | Write |
| --- | --- |
| `filter`, `search` behind a pipe, `having`, `grep` | `where` |
| `extend`, `compute` | `eval` |
| `summarize`, `aggregate`, `group by` | `stats count by field` |
| `project`, `select`, `keep` | `fields` |
| `drop`, `remove` | `fields - name` |
| `order by` | `sort` |
| `take`, `first` | `head` |
| `distinct`, `unique` | `dedup` |
| `union` | `append [ … ]` |
| `fieldsummary`, `schema` | `fieldnames` |

## Next steps

* [Pipelines](../syntax/pipelines.md)
* [Functions](../functions/README.md)
* [Build tables and charts with pipelines](../../guides/pipelines-in-practice.md)
