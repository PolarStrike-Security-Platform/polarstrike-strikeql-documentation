---
description: "Check that you have data, a Data View and the permissions you need before you write StrikeQL."
tags: [StrikeQL, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Before you begin

You need data to search, and the right to see it. This page shows how to check both in a minute.

## What you need

| You need | Why | Read |
| --- | --- | --- |
| Access to Atlas with `discover:read` | You write most StrikeQL in **Discover** | [Discover](/docs/atlas/analytics/discover.md) |
| A connected Indexer | It keeps your data and answers your queries | [Indexers](/docs/atlas/data-management/indexers.md) |
| An Index with data | A pack makes its own: the Windows pack writes to `windows`. `internal`, `metrics` and `audit` are always there | [Indexes](/docs/atlas/data-management/indexes.md) |
| A Data View | It names the Indexes that a search reads. **Platform Logs**, **Metrics**, **Audit** and **Everything** are always there, and packs bring theirs | [Data Views](/docs/atlas/data-management/data-views.md) |

## Check your access

1. Open Atlas and go to **Discover**.
2. In **Data view**, pick one with data, such as **Windows**.
3. Type this query and select **Search**.

{% code title="Windows Data View | check that you can search" %}
```strikeql
*
| stats count by metadata.log_source
```
{% endcode %}

A table with one row for each log means that everything is in place. When you have no Windows data, pick **Everything** and run this one:

{% code title="Everything Data View | which Indexes have data" %}
```strikeql
*
| stats count AS records, latest(_time) AS newest by _index
```
{% endcode %}

When nothing is found, choose a longer time range. When a message says that you may not read, ask an administrator to add your role.

## Who can do what

| You want to | Permission |
| --- | --- |
| Search in **Discover**, export, read **Query History** | `discover:read` |
| Write with `collect` or `outputlookup` | `indexes:manage`, called **Manage Indexes** |
| Read saved searches, and change them | `logs:read`, `logs:saved_searches:manage` |
| Read dashboards, and change them | `dashboards:read`, `dashboards:manage` |
| Read Detection Rules, and change them | `detection_rules:read`, `detection_rules:manage` |

Which Indexes, records and fields you see depends on your roles too. See [Permissions](/docs/atlas/reference/permissions.md).

{% hint style="info" %}
The examples use the fields of the Windows pack, such as `metadata.event_code`, and the metrics of the platform, such as `host.cpu_percent`. With other data, take its fields: **Available fields** in **Discover** lists them.
{% endhint %}

## Next steps

* [Quickstart](guides/getting-started.md)
* [Search](reference/syntax/search.md)
* [Fields](reference/fields.md)
* [StrikeQL across technologies](products.md)
