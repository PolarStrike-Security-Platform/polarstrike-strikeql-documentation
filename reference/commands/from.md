---
description: "Name the Indexes of a query at its beginning with from, also written search."
tags: [StrikeQL, Commands, from, search]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# from

`from` names the Indexes that a query reads. It stands at the beginning, in front of the filter. `search` means the same.

## Syntax

{% code title="Syntax | from, in front of the filter" %}
```text
from index=<name>[, index=<name> ...] [view="<name>"] [<filter>]
```
{% endcode %}

| Part | What it is |
| --- | --- |
| `index=` | One Index, by its exact name. It can stand several times |
| `view=` | A Data View. Its Indexes are read |
| `<filter>` | The [filter](../syntax/search.md) of the query. Without it, every record counts |

`from` keeps some of the Indexes that are chosen beside the query. It never adds one that your role may not read. See [Sources](../syntax/sources.md).

## Examples

{% code title="Everything Data View | events of services, from one Index" %}
```strikeql
from index=windows metadata.log_source = "System" AND metadata.event_code IN (7036, 7040)
| stats count by metadata.event_code
```
{% endcode %}

{% code title="Everything Data View | two Indexes together" %}
```strikeql
from index=metrics, index=audit *
| stats count by _index, event.kind
| sort -count
```
{% endcode %}

{% code title="Everything Data View | another Index for a subsearch" %}
```strikeql
from index=metrics event.action = "node.load"
| stats count AS readings
| appendcols [
    from index=audit *
    | stats count AS audit_records
  ]
```
{% endcode %}

## Next steps

* [Sources](../syntax/sources.md)
* [Search](../syntax/search.md)
* [retrieve](retrieve.md)
