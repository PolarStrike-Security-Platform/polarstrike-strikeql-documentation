---
description: "Learn what StrikeQL is, where you write it, and where to start reading."
tags: [StrikeQL, Overview]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# StrikeQL

StrikeQL is the query language of PolarStrike. With it you search everything that your platform keeps: logs, metrics, alerts and audit records. You write which records you want, and then, behind a `|`, what becomes of them: count them, compare them, chart them, or add what you know.

{% code title="Windows Data View | how busy each event is, and on how many hosts" %}
```strikeql
metadata.log_source = "System"
| stats count AS events, dc(device.hostname) AS hosts by metadata.event_code
| sort -events
| head 10
```
{% endcode %}

The first line finds the records of the System log. The others count them for each event ID, put the largest number first and keep ten rows.

You write StrikeQL in Atlas **Discover**, in dashboards, in Detection Rules and in saved searches. It is the same language everywhere. What you learn for a search is right for a rule.

## Where to start

| You want to | Read |
| --- | --- |
| Check that you can search | [Before you begin](before-you-begin.md) |
| Run your first queries | [Quickstart](guides/getting-started.md) |
| Use the editor | [Write queries in the editor](guides/query-editor.md) |
| Find records | [Filter records with search patterns](guides/search-patterns.md) |
| Count, group and chart | [Build tables and charts with pipelines](guides/pipelines-in-practice.md) |
| Hunt, or write a Detection Rule | [Write Detection Rule and hunting queries](guides/detections-and-hunting.md) |
| Build dashboards and reports | [Write queries for dashboards and reports](guides/dashboards-and-reports.md) |
| Make a slow query fast | [Keep queries fast](guides/performance.md) |
| Mend a query that is refused or finds nothing | [Fix queries that are refused or find nothing](guides/errors-and-limits.md) |
| Look up a command or a function | [StrikeQL reference](reference/README.md) |

## Four things to know

* **Capitals do not matter** when you search. `"system"` finds `System`.
* **Words need no field.** `printer` finds the word in any value.
* **`*` and `?` are wildcards,** in quotes too.
* **Behind a `|`, texts stand in quotes.** A word without quotes is a column there.

## Next steps

* [Before you begin](before-you-begin.md)
* [Quickstart](guides/getting-started.md)
* [How StrikeQL works](guides/how-strikeql-works.md)
