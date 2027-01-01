---
description: "Run your first StrikeQL queries in Atlas Discover: find records, narrow them, then count and chart them with a pipeline."
tags: [StrikeQL, Quickstart, Discover]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Quickstart

In ten minutes you search Windows events in Atlas **Discover**, narrow the search, and count and chart what you found.

## Before you begin

* You can open **Discover** and have the permission `discover:read`.
* The Windows pack sends events, so the **Windows** Data View has data.

[Before you begin](../before-you-begin.md) shows how to check both. With other data, take its Data View and its fields.

## Run a search

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-search-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-search.webp" alt="Discover with the Windows Data View, a search for System events in the search bar, the time range, Search, and the matching records under the histogram"></picture><figcaption><p>A search lists the matching records under the histogram.</p></figcaption></figure>

1. **Data view**: in Atlas, go to **Discover** and pick **Windows**.
2. **Search query**: type `metadata.log_source = "System"`.
3. **Time range**: pick **Last 7 days**. The range is set here and not in the query.
4. **Search** runs the query.
5. **Documents** lists the records, the newest first. Select one to see all its fields.

`metadata.log_source` is a field. The Windows pack writes the name of the Windows log into it. Capitals do not matter: `"system"` finds the same.

You can also type a word without a field. `printer` finds every record that has this word in any of its values.

## Narrow the search

Keep only the events of the Service Control Manager, the part of Windows that starts and stops services:

{% code title="Windows Data View | events of the Service Control Manager" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager"
```
{% endcode %}

`AND` keeps the records for which both conditions are true.

You can add a condition without typing it:

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-filter-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-filter.webp" alt="The top values of the event ID field open from the field list in Discover, for the events of the Service Control Manager, with the Filter for and Filter out buttons of one value"></picture><figcaption><p>Add a condition from the most frequent values of a field.</p></figcaption></figure>

Select a field under **Available fields**, such as `metadata.event_code`:

1. The list shows its most frequent values and the share of each.
2. **Filter for** adds the value to your query and runs it again.
3. **Filter out** adds it with `NOT`.

`7040` is the Windows event for a service whose start type changed. `win_service.name` is the name of the service, and `win_service.service_start_type` its start type now.

## Count with a pipeline

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-pipeline.webp" alt="A pipeline result in Discover with the Statistics view selected and a table of services with how often their start type changed"></picture><figcaption><p>A pipeline turns the records into a table.</p></figcaption></figure>

Add `|` and a command. In front of the first `|` stands which records you want. Each command behind it works on the rows that the one before it gives.

{% code title="Windows Data View | the services whose start type changed most often" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7040
| stats count AS changes by win_service.name
| sort -changes
| head 10
```
{% endcode %}

1. **Statistics** shows the table: one row for each service. `stats` counts, `sort -changes` puts the highest number first, and `head 10` keeps ten rows.
2. The line above the table says how many rows there are.
3. **Visualization** draws the same result as a chart.

## Chart it over time

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-timechart-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-timechart.webp" alt="A timechart result in Discover drawn as a chart, with one series for each start type that services were set to"></picture><figcaption><p>timechart counts per day, with one line for each start type.</p></figcaption></figure>

{% code title="Windows Data View | changes per day, by start type" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7040
| timechart span=1d count by win_service.service_start_type
```
{% endcode %}

1. **Visualization** draws one line for each start type, such as `auto start`, `demand start` or `disabled`.
2. **Statistics** shows the same numbers as a table. `_time` is the beginning of each day.

## Save the search

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-save-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-save.webp" alt="The Save search sheet opened from Search actions in Discover, with the query, the name and description fields and Save search"></picture><figcaption><p>Save a search to run it again later.</p></figcaption></figure>

Open **Search actions** and select **Save as new saved search**.

1. **Name**: what the search finds.
2. **Description**: notes for whoever runs it next. You can leave it empty.
3. **Save search** saves the query with its Data View.

See [Save and reuse searches](/docs/atlas/analytics/saved-searches.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Search** stays off | The query has a mistake, or is being checked | Point at the underlined part, or open the large editor to read the message. See [Read the messages](query-editor.md#read-the-messages) |
| **No events match this search** | Nothing fits in the time range | Choose a longer range, or look at the Data View |
| A table with 0 rows | A command, such as `where`, left nothing | Take commands away from the end until rows come back |

## Next steps

* [Write queries in the editor](query-editor.md)
* [Filter records with search patterns](search-patterns.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [How StrikeQL works](how-strikeql-works.md)
