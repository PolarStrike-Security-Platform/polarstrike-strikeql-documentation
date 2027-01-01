---
description: "Turn rows into columns with the StrikeQL transpose command."
tags: [StrikeQL, Commands, transpose]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# transpose

`transpose` turns a table: the first rows become columns, and each column becomes a row. It makes a wide result with few rows easy to read.

## Syntax

{% code title="Syntax | the transpose command" %}
```text
| transpose [<n>]
```
{% endcode %}

`<n>` is how many rows are turned, 5 if you write none.

## What it gives

The column `column` with the names of the columns from before, and then `row 1`, `row 2` and so on with their values.

## Examples

{% code title="Windows Data View | one row, from top to bottom" %}
```strikeql
metadata.log_source = "System"
| stats count AS events, dc(metadata.event_code) AS event_ids, dc(metadata.log_provider) AS providers, dc(device.hostname) AS hosts
| transpose
```
{% endcode %}

{% code title="Windows Data View | the three busiest logs side by side" %}
```strikeql
*
| stats count AS events, dc(metadata.event_code) AS event_ids, dc(metadata.log_provider) AS providers by metadata.log_source
| sort -events
| transpose 3
```
{% endcode %}

## Next steps

* [untable and xyseries](untable-and-xyseries.md)
* [chart](chart.md)
