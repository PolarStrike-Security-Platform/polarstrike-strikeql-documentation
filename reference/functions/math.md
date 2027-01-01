---
description: "Round numbers and calculate with them in StrikeQL with round, floor, ceil, abs, pow, log, mod and more."
tags: [StrikeQL, Functions, Math]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Math functions

These functions take a number, or a text that is one.

| Function | What it gives | Example |
| --- | --- | --- |
| `round(value, [precision])` | The number rounded, to a whole one or to so many digits behind the point. A half goes away from zero | `round(host.cpu_percent, 1)` |
| `floor(value)`, `ceil(value)` | The whole number below, the one above | `floor(host.cpu_percent / 10)` |
| `abs(value)` | The number without its sign | `abs(change)` |
| `mod(value, divisor)` | What is left over after a division | `mod(n, 2)` |
| `floordiv(value, divisor)` | The quotient rounded down, as `//` | `floordiv(seconds, 60)` |
| `pow(base, exponent)` | The power | `pow(1024, 3)` |
| `sqrt(value)` | The square root | `sqrt(area)` |
| `exp(value)`, `ln(value)` | The power of e, and the natural logarithm | `ln(host.disk_bytes)` |
| `log(value, [base])` | The logarithm to the base 10, or to another one | `log(host.disk_bytes, 2)` |
| `pi()` | 3.14159… | `2 * pi() * r` |

Whole numbers stay exact. Where there is no result, as for `sqrt(-1)` or a division by zero, there is no value.

## Examples

{% code title="Metrics Data View | the disk of each Node, in gigabytes and percent" %}
```strikeql
event.action = "node.load" AND host.disk_total_bytes > 0
| eval used_gb = round(host.disk_bytes / pow(1024, 3), 1), used_percent = round(100 * host.disk_bytes / host.disk_total_bytes, 1)
| stats latest(used_gb) AS used_gb, latest(used_percent) AS used_percent by service.instance
```
{% endcode %}

{% code title="Metrics Data View | readings in steps of ten percent" %}
```strikeql
event.action = "node.load"
| eval step = floor(host.cpu_percent / 10) * 10
| stats count by step
```
{% endcode %}

## Next steps

* [Arithmetic](../syntax/expressions.md#arithmetic)
* [Aggregate functions](aggregate.md), for sums and averages over rows
* [Conversion functions](conversion.md)
