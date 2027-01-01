---
description: "Do the same calculation for many columns with the StrikeQL foreach command."
tags: [StrikeQL, Commands, foreach]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# foreach

`foreach` does one calculation for every column whose name fits. It is useful behind `timechart` and `chart`, where the names of the columns come from the data.

## Syntax

{% code title="Syntax | the foreach command" %}
```text
| foreach <field> [, <field> ...] [ eval <name> = <calculation> [, ...] ]
```
{% endcode %}

* `<field>` names the columns, also with wildcards: `avg_*`, or `*` for all.
* `<<FIELD>>` stands for the column, on both sides of the `=`. `eval kb_<<FIELD>> = <<FIELD>> / 1000` makes a column of its own for each one.
* The square brackets belong to the command, and only `eval` can stand in them.
* A column whose name begins with a digit stands in quotes: `foreach "2", "3"`.

## Examples

{% code title="Metrics Data View | every average, rounded" %}
```strikeql
event.action = "node.load"
| stats avg(host.cpu_percent) AS avg_cpu, avg(host.memory_percent) AS avg_memory by service.instance
| foreach avg_* [ eval <<FIELD>> = round(<<FIELD>>, 1) ]
```
{% endcode %}

{% code title="Windows Data View | the share of each level in its log, in percent" %}
```strikeql
metadata.log_source IN ("System", "Application")
| chart count over metadata.log_source by severity_id
| fillnull value=0
| addtotals total
| foreach "2", "3", "4" [ eval <<FIELD>> = round(100 * <<FIELD>> / total, 1) ]
```
{% endcode %}

## Next steps

* [eval](eval.md)
* [addtotals](addtotals.md)
* [chart](chart.md)
