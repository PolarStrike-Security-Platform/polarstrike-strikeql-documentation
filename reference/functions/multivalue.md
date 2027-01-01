---
description: "Work with lists in StrikeQL with mvcount, mvindex, mvjoin, mvdedup, mvfilter, mvmap, any, all and more."
tags: [StrikeQL, Functions, Multivalue, Lists]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Multivalue functions

A field can hold a list of values. `split()`, `values()` and `list()` make lists too. A single value works like a list with one item.

| Function | What it gives | Example |
| --- | --- | --- |
| `mvcount(list)` | How many items it has. An empty list has 0 | `mvcount(user.groups)` |
| `mvindex(list, n)` | One item. The first is 0, the last is -1 | `mvindex(ports, 0)` |
| `mvjoin(list, delimiter)` | The items as one text | `mvjoin(hosts, ", ")` |
| `mvdedup(list)` | Each item once | `mvdedup(ports)` |
| `mvsort(list)` | The items in order | `mvsort(hosts)` |
| `mvappend(value, …)` | One list of all the values and lists | `mvappend(src_endpoint.ip, dst_endpoint.ip)` |
| `mvrange(start, end, [step])` | The numbers from `start` up to, but without, `end` | `mvrange(0, 24, 6)` |
| `mvzip(left, right, [delimiter])` | The items of two lists in pairs, with a comma between them or what you write | `mvzip(names, ports, ":")` |
| `mvfind(list, pattern)` | The place of the first item that fits the regular expression, counted from 0 | `mvfind(ports, /^44/)` |
| `mvfilter(condition)` | The items for which the condition is true | `mvfilter(ports < 1024)` |
| `mvmap(list, calculation)` | The result of the calculation for each item | `mvmap(ports, ports + 1)` |
| `any(list, condition)` | True when one item fits | `any(ports, ports = 443)` |
| `all(list, condition)` | True when every item fits, and for an empty list | `all(ports, ports < 1024)` |

In `mvfilter`, `mvmap`, `any` and `all`, the name of the list stands for one item after the other.

## Lists in a condition

An ordinary condition is true when one item fits: `where ports = 443`. Use `all` when every item must fit. `"admin" IN user.groups` asks the same from the other side.

## Examples

{% code title="Any Data View | try the functions" %}
```strikeql
| makeresults
| eval ports = split("443,80,3389,80", ",")
| eval number = mvcount(ports), first = mvindex(ports, 0), each_once = mvjoin(mvdedup(ports), ", "), low = mvfilter(ports < 1024), rdp = any(ports, ports = 3389)
| fields number, first, each_once, low, rdp
```
{% endcode %}

{% code title="Windows Data View | the event IDs and hosts of each provider" %}
```strikeql
metadata.log_source = "Application"
| stats values(metadata.event_code) AS event_ids, values(device.hostname) AS hosts by metadata.log_provider
| eval number = mvcount(event_ids), event_ids = mvjoin(event_ids, ", ")
| sort -number
| head 10
```
{% endcode %}

## Next steps

* [mvexpand](../commands/mvexpand.md), for one row per item
* [makemv and nomv](../commands/makemv-and-nomv.md)
* [Data types](../data-types.md#lists)
