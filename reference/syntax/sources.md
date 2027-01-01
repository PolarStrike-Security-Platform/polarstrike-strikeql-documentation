---
description: "Choose which Indexes a StrikeQL query reads: the Data View beside it, from at its beginning, or a condition on _index."
tags: [StrikeQL, Syntax, Data View, Index]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Sources

A query reads records from Indexes. An **Index** is a named store for records, such as `windows` or `metrics`. A **Data View** is a saved selection of Indexes.

| What | Example | What it does |
| --- | --- | --- |
| Data View or Indexes | **Windows**, chosen in **Discover** | The Indexes that the query can read |
| `from` at the beginning | `from index=windows` | Keeps the named Indexes of them |
| `_index` in a condition | `_index = "win*"` | The same, also with wildcards, `OR` and `NOT` |

What you may read is decided by your role. An Index that your role does not include is never searched.

## Data Views that Atlas brings

| Data View | Indexes | What it holds |
| --- | --- | --- |
| **Platform Logs** | `internal` | What the parts of PolarStrike write about their work |
| **Metrics** | `metrics` | Health records of the Control Plane, the Nodes and the Indexers |
| **Audit** | `audit` | Who did what in the Consoles, and who searched which data |
| **Everything** | `*` | Every Index that you may read |

Each pack adds a Data View for its Index. The Windows pack adds **Windows** for the Index `windows`. An installation can give the Index of a pack another name, so look at the list in **Discover**.

## Name the Indexes in the query

`from` stands at the beginning of a query, and of a search in square brackets. `search` means the same.

{% code title="Syntax | from, in front of the filter" %}
```text
from index=<name>[, index=<name> ...] [view="<name>"] [<filter>]
```
{% endcode %}

{% code title="Everything Data View | two Indexes" %}
```strikeql
from index=windows, index=metrics *
| stats count by _index
```
{% endcode %}

{% code title="Everything Data View | another Index in a subsearch" %}
```strikeql
from index=windows *
| stats count AS records by _index
| append [
    from index=metrics *
    | stats count AS records by _index
  ]
```
{% endcode %}

* `index=` takes the exact name. For a pattern write `_index = "win*"` as a condition.
* `view="Windows"` stands for the Indexes of that Data View.
* Several Indexes are searched together, as one.

{% hint style="warning" %}
`index=windows` without `from` in front of it asks for a field named `index`. Write `from index=windows` or `_index = "windows"`.
{% endhint %}

## The _index field

Every record knows its Index. `_index` works in every condition and every command.

{% code title="Everything Data View | records per Index and severity" %}
```strikeql
*
| stats count by _index, severity
| sort -count
```
{% endcode %}

{% code title="Everything Data View | every Index but two" %}
```strikeql
NOT _index IN ("metrics", "audit") error
| stats count by _index
```
{% endcode %}

A query that names its Index is the fastest: the others are not opened.

## Indexes of other technologies

One search reads the Indexes of one technology. The Indexes of Atlas are searched together, and those of Forecast are searched together in Forecast. A pattern such as `*` covers the Indexes of Atlas in Atlas, and a note beside the answer names the Indexes that were left out. See [StrikeQL across technologies](../../products.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **None of your roles may read these Indexes.** | Your role does not include the Index | Ask an administrator to add your role in the [Indexer Policy](/docs/atlas/data-management/indexers.md) |
| **There is no Data View with the name …** | `view=` names a Data View that does not exist | Choose the Data View beside the query, and take `view=` out |
| **One search reads the Indexes of one technology.** | The query names Indexes of two technologies | Write one search for each |
| A message that `from` is no command | `from` stands behind a `\|` | Move it to the beginning of the query or of the subsearch |

## Next steps

* [Fields](../fields.md)
* [Time ranges](time-ranges.md)
* [from](../commands/from.md)
* [StrikeQL across technologies](../../products.md)
