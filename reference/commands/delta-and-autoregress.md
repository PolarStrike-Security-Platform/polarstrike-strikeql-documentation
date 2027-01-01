---
description: "Compare each row with an earlier one with the StrikeQL delta and autoregress commands."
tags: [StrikeQL, Commands, delta, autoregress]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# delta and autoregress

`delta` gives the difference between a number and the same field some rows before. `autoregress` puts the earlier value itself beside the row. Both go by the order of the rows, so sort them first.

## Syntax

{% code title="Syntax | the delta and autoregress commands" %}
```text
| delta <field> [AS <name>] [p=<n>]
| autoregress <field> [AS <name>] [p=<n>]
```
{% endcode %}

| Part | Default | What it is |
| --- | --- | --- |
| `<field>` | | One field |
| `AS <name>` | `delta_<field>` for `delta`, `<field>_p<n>` for `autoregress` | The new column |
| `p=` | 1 | How many rows back |

The first rows have nothing before them, so their new column is empty. Of two times, `delta` gives a length of time.

## Examples

{% code title="Windows Data View | how the number of System events changes from hour to hour" %}
```strikeql
metadata.log_source = "System"
| timechart span=1h count AS events
| delta events AS change
```
{% endcode %}

{% code title="Metrics Data View | the records of each hour, beside those of the hour before" %}
```strikeql
event.action = "indexer.load"
| timechart span=1h increase(ingest.records_total) AS records
| autoregress records
| eval growth = records - records_p1
```
{% endcode %}

To compare within groups, such as per host, use [streamstats](streamstats.md) with `by`.

## Next steps

* [streamstats](streamstats.md)
* [trendline](trendline.md)
* [timechart](timechart.md)
