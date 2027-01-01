---
description: "Add the rows of another search with the StrikeQL append command, or its columns with appendcols."
tags: [StrikeQL, Commands, append, appendcols, Subsearch]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# append and appendcols

`append` puts the rows of another search below the rows you have. `appendcols` puts its columns beside them, row by row.

## Syntax

{% code title="Syntax | the append and appendcols commands" %}
```text
| append [ <search> ]
| appendcols [ <search> ]
```
{% endcode %}

The square brackets belong to the command. Inside them stands a whole [subsearch](../syntax/pipelines.md#subsearches), with a filter and commands of its own.

## What they give

| Command | Rows | Columns |
| --- | --- | --- |
| `append` | Yours, then those of the other search | Those of both. Where a row has no such column, it has no value |
| `appendcols` | Row 1 beside row 1, row 2 beside row 2. More rows of the other search make the table longer | Yours, then those of the other search. A column that both have stays as it is in yours |

`appendcols` goes by the order of the rows only. To match rows by a value, use [join](join.md).

## Examples

{% code title="Everything Data View | records of two Indexes by kind, in one table" %}
```strikeql
from index=metrics *
| stats count AS records by event.action
| eval source = "metrics"
| append [
    from index=audit *
    | stats count AS records by event.action
    | eval source = "audit"
  ]
| sort -records
```
{% endcode %}

{% code title="Windows Data View | two totals side by side" %}
```strikeql
metadata.log_source = "System"
| stats count AS system_events
| appendcols [
    metadata.log_source = "Application"
    | stats count AS application_events
  ]
| eval system_share = round(system_events / (system_events + application_events), 3)
```
{% endcode %}

{% hint style="info" %}
In a dashboard, `append` and `appendcols` are refused, because the filters of the dashboard could not reach the rows they bring in.
{% endhint %}

## Next steps

* [join](join.md)
* [Pipelines](../syntax/pipelines.md)
* [from](from.md)
