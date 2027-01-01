---
description: "Write the StrikeQL of dashboards: a filter for the builder, a whole pipeline for a StrikeQL panel, and the query that fills a control."
tags: [StrikeQL, Dashboards, Reports]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Write queries for dashboards and reports

Every panel of a dashboard runs StrikeQL. The builder takes a filter and counts for you. A StrikeQL panel takes a whole pipeline. A report runs the panels again on a schedule.

| You want to | Read |
| --- | --- |
| Count records with the builder | [Write a builder filter](#write-a-builder-filter) |
| Draw the result of a pipeline | [Write a panel pipeline](#write-a-panel-pipeline) |
| Offer values to choose from | [Write a control query](#write-a-control-query) |
| Know what the filters of a dashboard do to your query | [How dashboard filters reach each panel](#how-dashboard-filters-reach-each-panel) |

To open the editor, edit a dashboard of your own and select **Create visualization**. The dashboard of a pack cannot be changed: duplicate it first. See [Build a dashboard](/docs/atlas/analytics/build-a-dashboard.md).

## Write a builder filter

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-filter-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-filter.webp" alt="The visualization editor in Builder mode with the Windows source, a StrikeQL filter for Application errors, the Builder and StrikeQL switch, and the live preview"></picture><figcaption><p>The builder counts the records of a filter.</p></figcaption></figure>

1. **Source**: the Data View or the Indexes that the panel reads.
2. **Builder** and **StrikeQL** change between the two ways.
3. **Filter**: which records count. It has no `|`. `*` takes all of them.
4. The preview follows what you change.

{% code title="Windows Data View | the filter of the panel for crashes" %}
```strikeql
metadata.log_provider = "Application Error" AND metadata.event_code = 1000
```
{% endcode %}

What is counted and how it is grouped you choose below the filter, with **Group by** and the metrics.

## Write a panel pipeline

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-pipeline.webp" alt="The visualization editor in StrikeQL mode with a timechart pipeline in the StrikeQL pipeline editor, its Format button and the preview drawn as lines"></picture><figcaption><p>A StrikeQL panel draws the result of its pipeline.</p></figcaption></figure>

Select **StrikeQL** beside **Data**. What you built so far is there as a pipeline.

1. **StrikeQL pipeline**: the whole query.
2. **Format** puts each command on its own line.
3. The preview draws the result.

**Test pipeline** runs it over the time range of the dashboard. **Visualization** offers the charts that fit the result, and says what is missing for the others.

{% code title="Windows Data View | the panel for errors over time" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5)
| timechart span=1h count by metadata.log_provider
```
{% endcode %}

{% code title="Windows Data View | the panel for crashing applications" %}
```strikeql
metadata.log_provider = "Application Error" AND metadata.event_code = 1000
| stats count AS crashes, dc(device.hostname) AS hosts, values(unmapped.EventData.ModuleName) AS faulting_modules, latest(_time) AS last_crash by unmapped.EventData.AppName, unmapped.EventData.AppVersion
| sort -crashes
| head 25
```
{% endcode %}

What to keep in mind:

* The time range is that of the dashboard. Do not write one into the query.
* A panel shows up to 1,000 rows. End a long table with `sort` and `head`.
* A panel only reads. `collect` and `outputlookup` are refused.
* Give columns a name with `AS` that a reader understands. It stands in the chart.

## Write a control query

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-control-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-control.webp" alt="The Add control sheet with the Windows Data View, Values from a query chosen as the control type, and a StrikeQL filter in the values query editor"></picture><figcaption><p>A control can offer only the values that a query finds.</p></figcaption></figure>

While you edit the dashboard, open **Controls** and select **Add StrikeQL control**.

1. **Data view**: where the values come from.
2. **Field**: the field whose values are offered.
3. **Values from a query**: only the values in the records that the query finds.
4. **Values query (StrikeQL)**: a filter without `|`.

{% code title="Windows Data View | offer only providers that wrote errors" %}
```strikeql
metadata.log_source IN ("System", "Application") AND severity_id IN (4, 5)
```
{% endcode %}

With `metadata.log_provider` as the field, readers choose among the providers that had errors, and not among all.

## How dashboard filters reach each panel

What a reader chooses becomes a condition, and all conditions must be true:

| The reader | The condition |
| --- | --- |
| Chooses a value in a control | `field = "value"` |
| Moves a **Range slider** | `field >= low AND field <= high` |
| Types in the search bar of the dashboard | What he typed |

* A panel of the builder gets the conditions beside its own filter.
* In a StrikeQL panel they stand in front of the first `|`. So the numbers follow the filters, and your pipeline stays as it is.
* `append`, `appendcols`, `inputlookup` and `makeresults` bring rows from elsewhere, and a filter does not reach these. A panel with them is refused.

A scheduled report runs the panels of a dashboard over its own time range and sends the result as PDF or CSV. See [Generate and schedule reports](/docs/atlas/analytics/scheduled-reports.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The builder takes a filter. Switch to StrikeQL to write a pipeline.** | There is a `\|` in the filter of the builder | Take it away, or switch to **StrikeQL** |
| The editor says that filters cannot reach the pipeline | A command brings rows from elsewhere | Take it away. To add columns from a table, use `lookup` |
| No chart for this result | The table has a shape that no chart draws, such as texts only | End with a count: `stats`, `top` or `timechart` |
| A chart with very many lines | The `by` field has many values | Take the most frequent ones with `top`, or choose another field |

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Build a dashboard](/docs/atlas/analytics/build-a-dashboard.md)
* [timechart](../reference/commands/timechart.md)
* [Keep queries fast](performance.md)
