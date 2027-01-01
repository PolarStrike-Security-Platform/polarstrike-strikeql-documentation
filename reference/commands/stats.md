---
description: "Count, sum up and group rows with the StrikeQL stats command."
tags: [StrikeQL, Commands, stats, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# stats

`stats` turns many rows into few: one row for each group, with counts, sums, averages and lists. Without `BY` all rows are one group.

## Syntax

{% code title="Syntax | the stats command" %}
```text
| stats <function> [AS <name>] [, <function> [AS <name>] ...] [BY <field> [, <field> ...]]
```
{% endcode %}

| Part | What it is |
| --- | --- |
| `<function>` | `count`, `sum(field)`, `dc(field)`, `values(field)` and the other [aggregate functions](../functions/aggregate.md), or one of your own made with [defagg](defagg.md). In the brackets stands a field and no calculation |
| `AS <name>` | The name of the column. Without it, the column is named as you wrote it, such as `dc(user.name)` |
| `BY <field>` | The fields that make the groups. A function works too, and can have a name: `BY lower(user.name) AS person` |

## What it gives

* One row for each group: first the `BY` fields, then the results.
* The groups stand in the order of their values. Use [sort](sort.md) for another one.
* Rows without a value for a `BY` field are a group of their own, at the end.
* `Admin` and `admin` are two groups, and a note says when groups differ only in capitals. `BY lower(user.name)` takes them as one.
* All other columns are gone. To keep one, name it in `BY`, or keep a value with `values(field)` or `latest(field)`.

## Examples

{% code title="Windows Data View | events per log, with the number of hosts and event IDs" %}
```strikeql
*
| stats count AS events, dc(device.hostname) AS hosts, dc(metadata.event_code) AS event_ids by metadata.log_source
| sort -events
```
{% endcode %}

{% code title="Windows Data View | services with a changed start type" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS changes, values(unmapped.EventData.param2) AS before, values(win_service.service_start_type) AS after, latest(_time) AS last_change by win_service.name
| sort -changes
```
{% endcode %}

{% code title="Metrics Data View | memory in use per Node" %}
```strikeql
event.action = "node.load"
| stats avg(host.memory_percent) AS average, perc95(host.memory_percent) AS p95, max(host.memory_percent) AS highest by service.instance
| sort -p95
```
{% endcode %}

To count with a condition, calculate a column first:

{% code title="Windows Data View | errors and all events side by side" %}
```strikeql
metadata.log_source IN ("System", "Application")
| eval is_error = if(severity_id >= 4, 1, 0)
| stats sum(is_error) AS errors, count AS events by device.hostname
| eval share = round(100 * errors / events, 1)
```
{% endcode %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that a field stands in the brackets | A calculation stands in them, such as `sum(a * 2)` | Calculate with `eval` first |
| A note about values that were passed over | Some values are texts that are no numbers | Take the number out first, for example with [rex](rex.md) |
| A later command finds no value for a field | The field is not in the result of `stats` | Add it to `BY`, or keep it with `values(field)` |

## Next steps

* [Aggregate functions](../functions/aggregate.md)
* [timechart](timechart.md)
* [eventstats](eventstats.md)
* [top and rare](top-and-rare.md)
