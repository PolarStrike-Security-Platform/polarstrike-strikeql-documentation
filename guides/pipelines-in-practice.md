---
description: "Count, rank, compute, chart and enrich records with StrikeQL pipelines in Discover, and put lookups where their columns exist."
tags: [StrikeQL, Pipelines, Lookups, Discover]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Build tables and charts with pipelines

A pipeline is a filter followed by commands, each after a `|`. Each command takes the rows of the stage before it and passes its own rows on. This page builds the tables and charts that the Windows pack dashboards use, in **Discover** with the **Windows** Data View.

| You want to | Read |
| --- | --- |
| Count records per group | [Count and group with stats](#count-and-group-with-stats) |
| Draw counts over time | [Chart over time](#chart-over-time) |
| Add names and meanings from a lookup table | [Enrich rows with lookups](#enrich-rows-with-lookups) |
| See the most common values as a chart | [Rank values with top and rare](#rank-values-with-top-and-rare) |
| Compute new columns, thresholds and outliers | [Compute columns and filter on them](#compute-columns-and-filter-on-them) |

## Count and group with stats

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-stats-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-stats.webp" alt="A stats pipeline in Discover with the Statistics view, the line that says how many rows the pipeline returned, and a table with one row for each kind of error report"></picture><figcaption><p>stats turns records into one row per group.</p></figcaption></figure>

{% code title="Windows Data View | the most frequent Windows error reports" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Windows Error Reporting" AND metadata.event_code = "1001"
| stats count AS reports, latest(@timestamp) AS last_seen by unmapped.EventData.EventName
| sort -reports
| head 10
```
{% endcode %}

1. **Statistics** shows the result as a table, with one column for each group field and each result.
2. **N output rows** says how many rows the pipeline returned. **Complete input coverage** says that every data shard answered.
3. Each row is one group: here one kind of report, with its count and the time of the latest one.

Name each result with `AS`. Without it, the column is named after the function, such as `count` or `latest(@timestamp)`. `stats` keeps only its results and its `by` fields: every other field is gone after it. See [stats](../reference/commands/stats.md) and [Aggregate functions](../reference/functions/aggregate.md).

### Shape the table

| Command | Use it to | Example |
| --- | --- | --- |
| `table`, `fields` | Keep the named columns, in order. `fields - a, b` removes columns. | `table @timestamp, device.hostname, metadata.event_code` |
| `rename` | Give a column a readable name | `rename unmapped.EventData.EventName AS report` |
| `sort` | Order rows. `-` sorts from highest to lowest. | `sort -reports` |
| `head`, `tail` | Keep the first or last N rows | `head 10` |
| `dedup` | Keep the first row for each value | `dedup win_service.name` |
| `fillnull` | Replace missing values | `fillnull value=0 reports` |

## Chart over time

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-timechart-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-timechart.webp" alt="A timechart pipeline in Discover drawn as a line chart with one series for each Windows log that received error events"></picture><figcaption><p>timechart counts per time bucket, with one series for each value of its by field.</p></figcaption></figure>

{% code title="Windows Data View | error events per hour, by Windows log" %}
```strikeql
severity_id IN (4, 5)
| timechart span=1h count by metadata.log_source
```
{% endcode %}

1. **Visualization** draws the result. A result with a `_time` column and number columns is drawn as lines.
2. Each series is one value of the `by` field, here one Windows log.
3. **Statistics** shows the same numbers as a table, with a `_time` column for the start of each hour.

The **Application errors over time** panel of the **Windows | Applications** dashboard uses the same shape, with `metadata.log_source = "Application"` in the filter and `by metadata.log_provider`. `timechart` counts by `@timestamp`, the time field of Atlas Indexes. It takes one `by` field. To count by time and two fields, bucket the time with `bin` and group with `stats`:

{% code title="Windows Data View | errors per hour, by log and provider" %}
```strikeql
metadata.log_source IN ("System", "Application") AND severity_id IN (4, 5)
| bin @timestamp span=1h AS hour
| stats count AS errors by hour, metadata.log_source, metadata.log_provider
```
{% endcode %}

A `by` field with hundreds of values gives hundreds of series. Use `timechart` for a few series, and `stats ... by` for many groups. See [timechart](../reference/commands/timechart.md).

## Enrich rows with lookups

The Windows pack gives each event its meaning when the event arrives: the OCSF class, the activity and the outcome are fields of the record, such as `class_name`, `activity_name` and `status`. They need no lookup, and filters, pipelines and the builder all see them.

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-lookup-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-lookup.webp" alt="A pipeline result in Discover where an activity_name column, written by the Windows pack when each event arrived, says what each System event did"></picture><figcaption><p>The Windows pack names what each event did when the event arrives.</p></figcaption></figure>

{% code title="Windows Data View | System events with what they did" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager"
| stats count AS events by metadata.event_code, activity_name
| sort -events
```
{% endcode %}

1. **metadata.event_code** is the event ID Windows wrote.
2. **activity_name** is what the event did, such as `Create` for a service installed (7045) and `Reconfigure` for a start type changed (7040).

A lookup table adds columns to rows whose field value matches the table's key column. Lookup tables hold what you decide, not what an event means. The Windows pack installs these tables:

| Table | Key | Columns it adds |
| --- | --- | --- |
| `windows_laps_password_properties` | `property_key` | `laps_password_attribute` |
| `windows_security_ingest_rule_exceptions` | `tuning_key` | `excluded` |

### Automatic lookup columns

An automatic lookup runs before the first command of every pipeline. Atlas runs two, from **Assets and Identities**: `src_endpoint.ip` adds `asset_host`, `asset_owner`, `asset_criticality` and `asset_environment`, and `actor.user.name` adds `identity_email`, `identity_department`, `identity_privileged` and `identity_criticality`. Their columns exist from the first `|` on, but not in the filter, and not in the **Documents** tab of a search without a pipeline. Filter on them in a stage:

{% code title="Windows Data View | failed logons from your own assets" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4625"
| where isnotnull(asset_host)
| stats count AS failures by asset_host, asset_owner
| sort -failures
```
{% endcode %}

`asset_host:*` before the first `|` matches nothing, because the lookup has not run yet.

### Add a lookup yourself

`lookup <table> <field>` matches the field against the table's key column. `OUTPUT` picks the columns to add, and `AS` renames them. The Detection Rules of the Windows pack use it to leave out what an operator excepted:

{% code title="Windows Data View | failed logons by source, without the sources excepted from the password spray rule" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code IN ("4625", "4771") AND _exists_:src_endpoint.ip
| stats dc(user.name) AS accounts, count AS failures by src_endpoint.ip
| eval tuning_key = strcat("win-password-spray:", src_endpoint.ip)
| eval excluded = "false"
| lookup windows_security_ingest_rule_exceptions tuning_key
| where isnull(excluded) OR lower(excluded) != "true"
| sort -accounts
```
{% endcode %}

1. **tuning_key** is built the way the rule **Password spray from one source** builds it.
2. A row whose key the table lists takes the table's `excluded`, and `where` drops it when it is `true`. The table is empty until an operator adds an exception to the rule, so every source stays.

A column that a lookup adds does not exist in the stages before the lookup. Put `where excluded ...` after the `lookup` stage, never before it. See [lookup](../reference/commands/lookup.md).

## Rank values with top and rare

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-top-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-top.webp" alt="A top pipeline in Discover drawn as a bar chart of the Windows components that write the most System events"></picture><figcaption><p>A ranking is drawn as bars, one for each value.</p></figcaption></figure>

{% code title="Windows Data View | the Windows components that write the most System events" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-*"
| top 8 metadata.log_provider
```
{% endcode %}

1. **Visualization** picks the chart from the shape of the result. `top` returns one text column and two number columns, `count` and `percent`, so the result is drawn as bars.
2. Each bar is one value, with its count and its share of the matching records.

`rare 8 metadata.log_provider` returns the least frequent values in the same shape, a quick way to find unusual sources.

| Result shape | Chart |
| --- | --- |
| A `_time` column and at least one number column | Lines |
| One row with one number and no text column | One large number |
| One text column and one number column, 12 rows or fewer | Donut |
| One text column and number columns otherwise | Bars |
| Any other shape | The table only |

## Compute columns and filter on them

`eval` adds a column to each row. `where` keeps the rows for which an expression is true. A `where` after `stats` works as a threshold.

{% code title="Windows Data View | applications that crashed three times or more" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Application Error" AND metadata.event_code = "1000"
| stats count AS crashes, values(unmapped.EventData.ModuleName) AS modules by unmapped.EventData.AppName
| where crashes >= 3
| sort -crashes
```
{% endcode %}

{% hint style="info" %}
After the first `|`, text comparisons are exact and case-sensitive, unlike `=` in the filter. Use `lower(field) = "value"` to ignore case, `like(field, "svc-%")` for SQL wildcards and `match(field, "^svc[-_]")` for a regular expression. A quoted `*` is not a wildcard in `where`.
{% endhint %}

`eventstats` adds group results to every row without collapsing them. This compares each hour with all hours:

{% code title="Windows Data View | hours with far more Application events than usual" %}
```strikeql
metadata.log_source = "Application"
| bin @timestamp span=1h AS hour
| stats count AS events by hour
| eventstats avg(events) AS mean, stdev(events) AS spread
| where events > mean + 2 * spread
| sort -events
```
{% endcode %}

Each remaining row is an hour with more than two standard deviations above the mean. See [eventstats](../reference/commands/eventstats.md) and [Expressions](../reference/syntax/expressions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The pipeline returned no output rows** | A stage, often `where`, removed every row | Remove stages from the end until rows come back |
| A column is empty after `stats` | `stats` keeps only its results and its `by` fields | Add the field to `by`, or aggregate it with `values()` or `latest()` |
| A lookup column is empty in `where` | The `where` runs before the lookup stage | Move the `lookup` stage before the `where` |
| **The final table reached the 1,000-row interactive limit.** | **Discover** returns at most 1,000 pipeline rows | Aggregate, or end with `sort` and `head` |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Write queries for dashboards and reports](dashboards-and-reports.md)
* [Commands](../reference/commands/README.md)
* [Keep queries fast](performance.md)
