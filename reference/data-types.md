---
description: "Know the kinds of values in StrikeQL: numbers, texts, times, lengths of time, addresses, lists and missing values, and how to turn one into another."
tags: [StrikeQL, Types, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Data types

Every value has a kind, and it keeps it from the record to the result. You rarely need to think about it: a text that is as a whole a number, an address or a time is compared as one. `typeof(field)` shows the kind.

## Kinds of values

| `typeof` says | What it is | Example |
| --- | --- | --- |
| `string` | A text | `System` |
| `int` | A whole number | `7040` |
| `float` | A number with a fraction | `99.5` |
| `bool` | True or false | `true` |
| `timestamp` | A moment, exact to a billionth of a second | `2026-12-04T08:02:11.5512345Z` |
| `date` | A day | `2026-12-04` |
| `duration` | A length of time | `5m` |
| `ip`, `network`, `mac` | An address, a network, a hardware address | `10.0.0.1`, `10.0.0.0/8` |
| `uuid` | An identifier of this form | `3f2b6c1e-…` |
| `array` | A list, in order | `["admin", "user"]` |
| `object` | A value with fields of its own | `{"name": "ana"}` |
| `vector` | A list of numbers for [retrieve](commands/retrieve.md) | |
| `bytes` | Something that is no text | |
| `null` | No value | |

{% code title="Windows Data View | the kinds of three fields" %}
```strikeql
metadata.log_source = "System"
| head 1
| eval code = typeof(metadata.event_code), time = typeof(_time), level = typeof(severity_id)
| fields code, time, level
```
{% endcode %}

## Texts that are numbers

Many sources write numbers as texts. They work as numbers wherever a number is needed: in comparisons, in calculations, in `sum` and `avg`, and in the order of `sort`.

| The text | Is it a number |
| --- | --- |
| `7040`, `-5`, `99.5` | Yes |
| `0443`, `007` | No. A zero in front makes it a code |
| `1.10`, `5.50` | No. A zero at the end is written in versions |
| `1,500`, `10 MB` | No. Take the number out first, for example with [rex](commands/rex.md) |

When a comparison or a calculation had to pass over such texts, a note beside the answer says how many.

## Numbers

* Whole numbers are exact in records, in calculations and in `sum`.
* `/` gives the true quotient, `//` rounds it down.
* A calculation without a result, such as a division by zero, gives no value.

## Lists

Some fields hold several values, and `values()`, `list()` and `split()` make lists. A condition on a list is true when one item fits. `mvcount(field) = 0` finds an empty list. See [Multivalue functions](functions/multivalue.md), and [mvexpand](commands/mvexpand.md) for one row per item.

## Missing values

| Situation | What happens |
| --- | --- |
| A comparison with a missing value | It is false |
| Arithmetic and most functions | They give no value |
| `stats` with the field in brackets | `count(field)`, `sum(field)` and the others pass it over |
| `stats` with the field behind `by` | The rows without a value are a group of their own, at the end |
| `sort` | Rows without a value come last, up and down. `NULLS_FIRST` puts them first |
| To fill the gap | `fillnull`, or `coalesce(field, "none")` |

An empty text `""` is a value, and not a missing one. See [Missing values](syntax/expressions.md#missing-values) for the tests.

## Turn one kind into another

| You have | You want | Use |
| --- | --- | --- |
| A text | A number | `tonumber(field)` |
| A time or a length of time | Seconds | `tonumber(field)` |
| Any value | A text | `tostring(field)`, `printf("%.1f", field)` |
| A text or seconds | A time | `totimestamp(field)` |
| A text in another form | A time | `strptime(field, "%d.%m.%Y %H:%M")` |
| A time | A text | `strftime(_time, "%Y-%m-%d %H:%M")` |
| Several columns | One of four kinds | [convert](commands/convert.md) |

## Next steps

* [Fields](fields.md)
* [Expressions](syntax/expressions.md)
* [Conversion functions](functions/conversion.md)
