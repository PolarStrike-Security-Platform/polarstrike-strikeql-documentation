---
description: "Make a table of one field against another with the StrikeQL chart command."
tags: [StrikeQL, Commands, chart]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# chart

`chart` makes a table of one field against another. Each value of the `OVER` field is a row, and each value of the `BY` field is a column.

## Syntax

{% code title="Syntax | the chart command" %}
```text
| chart <function> [AS <name>] [, <function> ...] OVER <field> [BY <field>]
```
{% endcode %}

| Part | Needed | What it is |
| --- | --- | --- |
| `<function>` | Yes | One or more [functions of stats](../functions/aggregate.md), such as `count` or `avg(size)` |
| `AS <name>` | No | The name of its column |
| `OVER <field>` | Yes | One field, for the rows |
| `BY <field>` | No | One field, for the columns |

`OVER` stands before `BY`. Both take a field or a function of one, such as `lower(user.name)`.

## What it gives

* The rows stand in the order of their values, and so do the columns.
* With several functions and a `BY`, a column is named `value:function`, such as `System:count`.
* Rows without a value for the `BY` field are counted in the column `(nothing)`.
* A place in the table that no record fits is empty. [fillnull](fillnull.md) puts a 0 there.

## Examples

{% code title="Windows Data View | levels per log" %}
```strikeql
metadata.log_source IN ("System", "Application")
| chart count over metadata.log_source by severity_id
```
{% endcode %}

{% code title="Windows Data View | firewall events per event ID and host" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| chart count AS events over metadata.event_code by device.hostname
```
{% endcode %}

## Next steps

* [timechart](timechart.md)
* [untable and xyseries](untable-and-xyseries.md)
* [stats](stats.md)
