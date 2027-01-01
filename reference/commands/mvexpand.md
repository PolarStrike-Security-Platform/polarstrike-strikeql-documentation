---
description: "Make one row for each item of a list with the StrikeQL mvexpand command."
tags: [StrikeQL, Commands, mvexpand, Lists]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# mvexpand

`mvexpand` makes one row for each item of a list. The other columns are the same in each of these rows.

## Syntax

{% code title="Syntax | the mvexpand command" %}
```text
| mvexpand <field>
```
{% endcode %}

* A row with a single value, or without the field, stays as it is.
* A row with an empty list is gone.

## Examples

{% code title="Metrics Data View | on how many Nodes each kind of source runs" %}
```strikeql
event.action = "node.state"
| eval kind = collector.inputs[*].kind
| mvexpand kind
| stats dc(service.instance) AS nodes by kind
| sort -nodes
```
{% endcode %}

{% code title="Any Data View | one row for each port" %}
```strikeql
| makeresults
| eval port = split("443,80,3389", ",")
| mvexpand port
| sort port
```
{% endcode %}

To count the items of a list, `stats count by field` needs no `mvexpand` when each row holds one value. `mvcount(field)` says how many items a list has.

## Next steps

* [makemv and nomv](makemv-and-nomv.md)
* [Multivalue functions](../functions/multivalue.md)
* [stats](stats.md)
