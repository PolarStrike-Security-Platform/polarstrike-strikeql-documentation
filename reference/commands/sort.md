---
description: "Put rows in order with the StrikeQL sort command."
tags: [StrikeQL, Commands, sort]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# sort

`sort` puts the rows in order.

## Syntax

{% code title="Syntax | the sort command" %}
```text
| sort [-]<field> [ASC|DESC] [NULLS_FIRST|NULLS_LAST] [, ...]
```
{% endcode %}

| You write | It means |
| --- | --- |
| `sort user.name` | From the smallest to the largest. `ASC` says the same |
| `sort -count` | From the largest to the smallest. `count DESC` says the same |
| `sort -count, user.name` | By the first field, and where it is the same by the second |
| `sort bytes NULLS_FIRST` | Rows without a value first. Otherwise they come last, in both directions |
| `sort -"dc(user.name)"` | A column with brackets or a space in its name stands in quotes |

## What it gives

* Numbers stand by their worth, also when they are texts. Times and addresses stand in their own order, and texts by their letters without regard to capitals.
* Rows that are the same keep the order they had.

## Examples

{% code title="Windows Data View | the busiest logs first" %}
```strikeql
*
| stats count AS events by metadata.log_source
| sort -events
| head 10
```
{% endcode %}

{% code title="Windows Data View | two fields" %}
```strikeql
metadata.log_source = "Application"
| stats count AS events by device.hostname, unmapped.EventData.AppName
| sort device.hostname, -events
```
{% endcode %}

With a `head` behind it, `sort` needs little memory, however many rows there are.

## Next steps

* [head and tail](head-and-tail.md)
* [top and rare](top-and-rare.md)
* [stats](stats.md)
