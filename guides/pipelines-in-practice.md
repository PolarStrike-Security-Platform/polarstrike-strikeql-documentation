---
description: "Count, rank, calculate, chart and enrich records with StrikeQL pipelines in Discover."
tags: [StrikeQL, Pipelines, Lookups, Discover]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Build tables and charts with pipelines

This page builds the tables and charts that the dashboards of the Windows pack use. Follow it in **Discover** with the **Windows** Data View.

| You want to | Read |
| --- | --- |
| Count records by group | [Count and group](#count-and-group) |
| Draw counts over time | [Chart over time](#chart-over-time) |
| Find the most and the least frequent values | [Rank values](#rank-values) |
| Calculate, and keep what is over a limit | [Calculate and compare](#calculate-and-compare) |
| Add an owner, a department or a note | [Enrich rows from a table](#enrich-rows-from-a-table) |

## Count and group

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-stats-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-stats.webp" alt="A stats pipeline in Discover with the Statistics view and a table with one row for each kind of error report"></picture><figcaption><p>stats makes one row for each group.</p></figcaption></figure>

{% code title="Windows Data View | the most frequent error reports" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Windows Error Reporting" AND metadata.event_code = 1001
| stats count AS reports, latest(_time) AS last_seen by unmapped.EventData.EventName
| sort -reports
| head 10
```
{% endcode %}

1. **Statistics** shows the table: a column for each group field, and one for each result.
2. The line above says how many rows there are.
3. Each row is a group: one kind of report, its count, and when it came last.

Give each result a name with `AS`. Behind `stats` only its results and its `by` fields are there. Everything else is gone.

### Put the table in shape

| Command | What it does | Example |
| --- | --- | --- |
| `fields` | Keeps these columns, in this order. With `-` it takes them away | `fields _time, device.hostname` |
| `rename` | Gives a column another name | `rename unmapped.EventData.EventName AS report` |
| `sort` | Puts the rows in order, with `-` the largest first | `sort -reports` |
| `head`, `tail` | Keeps the first or the last rows | `head 10` |
| `dedup` | Keeps the first row for each value | `dedup win_service.name` |
| `fillnull` | Fills empty places | `fillnull value=0 reports` |

## Chart over time

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-timechart-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-timechart.webp" alt="A timechart pipeline in Discover drawn as a line chart with one series for each Windows log that received error events"></picture><figcaption><p>timechart counts in spans of time, with one line for each value.</p></figcaption></figure>

{% code title="Windows Data View | errors per hour, by log" %}
```strikeql
severity_id IN (4, 5)
| timechart span=1h count by metadata.log_source
```
{% endcode %}

1. **Visualization** draws the table.
2. Each line is a value of the field behind `by`, here a log.
3. **Statistics** shows the numbers, one row for each hour. Hours without an error are there with 0.

`timechart` takes one field behind `by`. For two, put the time into spans with `bin` and group with `stats`:

{% code title="Windows Data View | errors per hour, by log and provider" %}
```strikeql
metadata.log_source IN ("System", "Application") AND severity_id IN (4, 5)
| bin _time span=1h
| stats count AS errors by _time, metadata.log_source, metadata.log_provider
```
{% endcode %}

A chart with hundreds of lines tells nobody anything. For a field with many values, take the ten most frequent with `top` first, or a table with `stats`.

## Rank values

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-top-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-top.webp" alt="A top pipeline in Discover drawn as a bar chart of the Windows components that write the most System events"></picture><figcaption><p>A ranking is drawn as bars, one for each value.</p></figcaption></figure>

{% code title="Windows Data View | the components that write the most events" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-*"
| top 8 metadata.log_provider
```
{% endcode %}

1. **Visualization** chooses the chart from the shape of the table.
2. Each bar is a value, with its count and its share.

`rare` in place of `top` gives the least frequent values. What is rare on one host only is often worth a look.

| The table has | The chart |
| --- | --- |
| `_time` and a column with numbers | Lines |
| One row with one number | The number, large |
| A column with texts and one with numbers, up to 12 rows | A ring |
| A column with texts and columns with numbers | Bars |
| Another shape | No chart, only the table |

## Calculate and compare

`eval` makes a column. `where` keeps the rows for which a condition is true. Behind `stats`, it is a threshold:

{% code title="Windows Data View | applications that crashed three times or more" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Application Error" AND metadata.event_code = 1000
| stats count AS crashes, values(unmapped.EventData.ModuleName) AS modules by unmapped.EventData.AppName
| where crashes >= 3
| sort -crashes
```
{% endcode %}

{% hint style="info" %}
Behind a pipe, a text stands in quotes: `where status = "failure"`. A word without quotes is a column.
{% endhint %}

`eventstats` writes the result of all rows beside each row, so you can compare a row with all others:

{% code title="Windows Data View | hours with far more events than usual" %}
```strikeql
metadata.log_source = "Application"
| bin _time span=1h
| stats count AS events by _time
| eventstats avg(events) AS average, stdev(events) AS spread
| where events > average + 2 * spread
| sort -events
```
{% endcode %}

Every row that is left is an hour that lies more than two standard deviations over the average.

## Enrich rows from a table

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-lookup-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-lookup.webp" alt="A pipeline result in Discover where an activity_name column says what each System event did"></picture><figcaption><p>activity_name says what an event did.</p></figcaption></figure>

What an event means needs no table. The Windows pack writes it into the record: `class_name`, `activity_name` and `status` are fields like all others.

{% code title="Windows Data View | events of services, and what they did" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager"
| stats count AS events by metadata.event_code, activity_name
| sort -events
```
{% endcode %}

1. `metadata.event_code` is the number that Windows wrote.
2. `activity_name` says it in words, such as `Create` for a service that was installed.

Tables hold what only you know: who owns a host, which account is an exception.

### Your assets and identities

Atlas adds these columns by itself when a command behind the pipe names one of them. They come from [Assets and Identities](/docs/atlas/response/assets-and-identities.md):

| From | Columns |
| --- | --- |
| `src_endpoint.ip` | `asset_host`, `asset_owner`, `asset_criticality`, `asset_environment` |
| `actor.user.name` | `identity_email`, `identity_department`, `identity_privileged`, `identity_criticality` |

{% code title="Windows Data View | failed sign-ins from your own assets" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = 4625
| where isnotnull(asset_host)
| stats count AS failures by asset_host, asset_owner
| sort -failures
```
{% endcode %}

They belong behind the pipe. In the filter they are not there, because the filter asks the record alone.

### A table of your own choice

`lookup` takes the name of a table and of the field by which it is searched:

{% code title="Windows Data View | sources of failed sign-ins that are no exception" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code IN (4625, 4771) AND src_endpoint.ip = *
| stats dc(user.name) AS accounts, count AS failures by src_endpoint.ip
| eval tuning_key = strcat("win-password-spray:", src_endpoint.ip)
| lookup windows_security_ingest_rule_exceptions tuning_key OUTPUT excluded
| where isnull(excluded) OR excluded != "true"
| sort -accounts
```
{% endcode %}

1. `tuning_key` is the key under which the Windows pack keeps exceptions to its rule **Password spray from one source**.
2. `lookup` adds the column `excluded`. Where the table has no row, it stays empty, and the source stays in the answer.

A column is there only behind the command that makes it. So `where excluded …` stands behind the `lookup`. See [lookup](../reference/commands/lookup.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A table with 0 rows | A command, often `where`, left nothing | Take commands away from the end until rows come back |
| A column is empty behind `stats` | The field is not in its result | Name it in `by`, or keep it with `values()` or `latest()` |
| A column of a table is empty in `where` | `where` stands in front of the `lookup` | Put it behind |
| Not all rows are on the page | **Discover** shows up to 1,000 rows of a table | Put `sort` and `head` at the end, or [export](/docs/atlas/analytics/export-search-results.md) the whole table |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Write queries for dashboards and reports](dashboards-and-reports.md)
* [Commands](../reference/commands/README.md)
* [Keep queries fast](performance.md)
