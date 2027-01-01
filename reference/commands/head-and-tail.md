---
description: "Keep the first or the last rows with the StrikeQL head and tail commands."
tags: [StrikeQL, Commands, head, tail, limit]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# head and tail

`head` keeps the first rows, and `tail` keeps the last ones. `limit` is the same as `head`.

## Syntax

{% code title="Syntax | the head and tail commands" %}
```text
| head <n>
| tail <n>
```
{% endcode %}

`<n>` is how many rows stay. Both go by the order of the rows, so put a `sort` before them. Records without a `sort` come newest first.

## Examples

{% code title="Windows Data View | the ten providers with the most errors" %}
```strikeql
metadata.log_source = "Application" AND severity_id = 4
| stats count AS errors by metadata.log_provider
| sort -errors
| head 10
```
{% endcode %}

{% code title="Audit Data View | the fifty newest records" %}
```strikeql
*
| head 50
| fields _time, event.action, event.outcome, actor.name
```
{% endcode %}

{% code title="Windows Data View | the five oldest starts of PowerShell in the time range" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code = 400
| sort -_time
| tail 5
```
{% endcode %}

`head` right behind the filter is fast: the search ends as soon as it has enough records.

## Next steps

* [sort](sort.md)
* [top and rare](top-and-rare.md)
* [dedup](dedup.md)
