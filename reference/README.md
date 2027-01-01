---
description: "Find the StrikeQL reference pages for syntax, commands, functions, fields, types, limits and messages."
tags: [StrikeQL, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# StrikeQL reference

Look up every part of the language. To learn it, begin with the [Quickstart](../guides/getting-started.md).

| Section | What it covers |
| --- | --- |
| [Syntax](syntax/README.md) | The filter, operators, logic, quotes, time ranges, sources, pipelines, expressions, comments and macros |
| [Commands](commands/README.md) | Every command, with what it needs and what it gives |
| [Functions](functions/README.md) | Every function for `eval` and `where`, and every function for `stats`, `timechart` and `chart` |
| [Fields](fields.md) | How to name a field, the fields of every record, and the fields of Atlas and the Windows pack |
| [Data types](data-types.md) | Numbers, texts, times, lists and missing values |
| [Limits](limits.md) | What is limited and what is not |
| [Messages](error-codes.md) | What the editor and the answer tell you, and what to do |

## How to read the reference

* In a syntax block, `<name>` is something you fill in, and `[ ]` around a part means that you can leave it out. Where square brackets belong to the language, as in `join device.hostname [ … ]`, the page says so.
* Words of the language such as `BY` and `AS` are often written in capitals. Small letters do the same. Only `AND`, `OR`, `NOT`, and an `IN` without brackets behind it, need capitals.
* The title of each example names the Data View it runs on, such as **Windows**. An example for **any Data View** makes its own rows or reads a lookup table.

## Next steps

* [StrikeQL](../README.md)
* [Search](syntax/search.md)
* [Commands](commands/README.md)
* [Functions](functions/README.md)
