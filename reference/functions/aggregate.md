---
description: "Count, sum up and measure many rows in StrikeQL with count, dc, sum, avg, percentiles, values, latest, rate and more."
tags: [StrikeQL, Functions, Aggregate]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Aggregate functions

These functions make one value out of many rows. They stand in `stats`, `eventstats`, `streamstats`, `timechart` and `chart`. In their brackets stands a field. To use a calculation, make a column with `eval` first.

Rows without a value for the field are passed over. Texts that are numbers count as numbers, and a note says how many others were passed over.

## Count

| Function | What it gives |
| --- | --- |
| `count`, `c` | How many rows |
| `count(field)` | In how many rows the field has a value |
| `dc(field)`, `distinct_count` | How many different values. `Admin` and `admin` are two |
| `estdc(field)`, `estcount`, `estdistinct_count` | The same, estimated, usually within 1 percent. It needs very little memory |

## Sum and average

| Function | What it gives |
| --- | --- |
| `sum(field)` | The sum |
| `avg(field)`, `mean` | The average |
| `min(field)`, `max(field)` | The smallest and the largest number or time |
| `range(field)` | The largest less the smallest |
| `median(field)` | The value in the middle |
| `perc<N>(field)`, `p<N>`, `percentile<N>` | The value below which N percent lie, such as `perc95`. N is a whole number from 0 to 100 |
| `estmedian(field)`, `estperc<N>(field)`, `estp<N>` | The same, estimated, at most 1 percent away from the true value |
| `stdev(field)`, `stddev`, `var(field)`, `variance` | The standard deviation and the variance of a sample |
| `stdevp(field)`, `stddevp`, `varp(field)` | The same for all values that there are |

## Choose a value

| Function | What it gives |
| --- | --- |
| `latest(field)`, `earliest(field)` | The value of the newest and of the oldest row that has one |
| `first(field)`, `last(field)` | The value of the first and of the last row, in the order of the rows |
| `mode(field)` | The most frequent value |
| `values(field)` | Every different value, in order, as a list |
| `list(field)` | Every value, in the order of the rows, as a list |

{% hint style="info" %}
`latest(user.name)` and `latest(src_endpoint.ip)` side by side can come from two rows, when the newest row has only one of the two. To get both from the same row, keep that row with `dedup`.
{% endhint %}

## Counters

A counter is a number that only grows, until the program that keeps it starts again.

| Function | What it gives |
| --- | --- |
| `increase(field)` | By how much it grew, over every restart |
| `rate(field)` | The same for each second |

## Examples

{% code title="Windows Data View | errors by provider" %}
```strikeql
metadata.log_source = "Application" AND severity_id = 4
| stats count AS errors, dc(device.hostname) AS hosts, latest(_time) AS last_error, values(metadata.event_code) AS event_ids by metadata.log_provider
| sort -errors
| head 10
```
{% endcode %}

{% code title="Metrics Data View | the processor load of each Node" %}
```strikeql
event.action = "node.load"
| stats avg(host.cpu_percent) AS average, median(host.cpu_percent) AS middle, perc95(host.cpu_percent) AS p95, max(host.cpu_percent) AS highest by service.instance
```
{% endcode %}

{% code title="Metrics Data View | records that each Indexer takes in" %}
```strikeql
event.action = "indexer.load"
| stats rate(ingest.records_total) AS per_second, increase(ingest.records_total) AS records by service.instance
```
{% endcode %}

## Next steps

* [stats](../commands/stats.md)
* [timechart](../commands/timechart.md)
* [defagg](../commands/defagg.md), for a function of your own
