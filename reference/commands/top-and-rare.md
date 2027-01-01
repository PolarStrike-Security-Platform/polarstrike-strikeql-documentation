---
description: "Find the most and the least frequent values of a field with the StrikeQL top and rare commands."
tags: [StrikeQL, Commands, top, rare]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# top and rare

`top` gives the most frequent values of a field, and `rare` the least frequent ones, each with its count and its share.

## Syntax

{% code title="Syntax | the top and rare commands" %}
```text
| top [<n>] <field> [BY <field> [, <field> ...]]
| rare [<n>] <field> [BY <field> [, <field> ...]]
```
{% endcode %}

`<n>` is how many values you get, 10 if you write none. With `BY` you get so many for each group.

## What it gives

| Column | What it holds |
| --- | --- |
| The `BY` fields, then the field | The value |
| `count` | How many rows have it |
| `percent` | The share of all rows of the group, also of those without a value |

Values that are equally frequent stand in the order of their values.

## Examples

{% code title="Windows Data View | the ten most frequent events of the System log" %}
```strikeql
metadata.log_source = "System"
| top metadata.event_code
```
{% endcode %}

{% code title="Windows Data View | the five rarest providers on each host" %}
```strikeql
metadata.log_source = "Application"
| rare 5 metadata.log_provider by device.hostname
```
{% endcode %}

{% code title="Windows Data View | the services whose start type changes most" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7040
| top 20 win_service.name
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [sort](sort.md)
* [head and tail](head-and-tail.md)
