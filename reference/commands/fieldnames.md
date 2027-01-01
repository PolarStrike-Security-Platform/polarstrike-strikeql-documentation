---
description: "List the fields that the found records have, how often, and with which kinds of values, with the StrikeQL fieldnames command."
tags: [StrikeQL, Commands, fieldnames, Fields]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# fieldnames

`fieldnames` lists the names of all fields of the rows that come to it. Use it to get to know an Index, or to find records that hold something they should not.

## Syntax

{% code title="Syntax | the fieldnames command" %}
```text
| fieldnames [<field> [, <field> ...]]
```
{% endcode %}

Without a name it lists every field. A name can hold wildcards: `fieldnames *password*, user*`.

## What it gives

One row for each field:

| Column | What it holds |
| --- | --- |
| `field` | The name |
| `count` | In how many rows it has a value |
| `nothing` | In how many rows it was sent without a value |
| `kinds` | The [kinds of values](../data-types.md) it holds, such as `string` or `int` |

## Examples

{% code title="Windows Data View | every field of the firewall log, the most frequent first" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| fieldnames
| sort -count
```
{% endcode %}

{% code title="Everything Data View | fields whose names hold password or secret" %}
```strikeql
*password* = * OR *secret* = *
| fieldnames *password*, *secret*
```
{% endcode %}

Free words look at values and never at names. So a search for `password` does not find a field of that name, and the query above does.

## Next steps

* [Fields](../fields.md)
* [fields](fields.md), to keep or remove columns
* [Search](../syntax/search.md)
