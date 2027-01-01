---
description: "Calculate in where and eval: numbers, texts, times and lengths of time, functions, and what happens when a value is missing."
tags: [StrikeQL, Syntax, Expressions]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Expressions

An expression calculates one value for each row. It stands behind a pipe: in `where` and `eval`, in the brackets of a function, in the conditions of `transaction` and `sequence`, and in functions of your own.

{% code title="Windows Data View | a name for each level of the Application log" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (3, 4)
| eval kind = if(severity_id = 4, "Error", "Warning"), crash = metadata.log_provider = "Application Error"
| stats count by kind, crash
```
{% endcode %}

## What can stand in it

| You write | It is |
| --- | --- |
| `"System"`, `'System'` | A text |
| `7040`, `0.5`, `1.5e3` | A number |
| `5m`, `1.5h`, `30s` | A length of time |
| `2026-12-28`, `2026-12-28T14:03:07Z` | A day or a moment, beside a time |
| `10.0.0.1`, `10.0.0.0/8` | An address or a network |
| `true`, `false`, `null` | True, false, and no value |
| `unmapped.EventData.param1` | The value of a field. Dots lead into it |
| `collector.inputs[0]`, `collector.inputs[*].kind` | The first item of a list, and the `kind` of every item |
| `lower(user.name)` | What a function gives |

{% hint style="warning" %}
A word without quotes is always a field here. `where status = failure` compares two fields. Write `where status = "failure"`.
{% endhint %}

A field whose name has a space or a `-` gets a plain name first: `| rename "Event ID" AS event_id`. See [Quoted field names](values-and-quoting.md#quoted-field-names).

## Arithmetic

| Sign | Example | Gives |
| --- | --- | --- |
| `+` `-` `*` | `bytes_in + bytes_out` | The sum, the difference, the product |
| `/` | `7 / 2` | 3.5, always the true quotient |
| `//` | `7 // 2`, `-7 // 2` | 3 and -4, rounded down |
| `-` | `-delta` | The opposite number |

* `*`, `/` and `//` come before `+` and `-`. Brackets come first.
* Whole numbers are exact, however large they are.
* A division by zero gives no value.
* A text that is a number counts as one: `metadata.event_code + 1` works.
* Put a space on both sides of a minus between two fields: `total - errors`.
* Texts are joined with `strcat(first, " ", last)`, and not with `+`.

{% code title="Windows Data View | the share of each provider, in percent" %}
```strikeql
metadata.log_source = "Application"
| stats count AS events by metadata.log_provider
| eventstats sum(events) AS total
| eval share_pct = round(100 * events / total, 1)
| sort -events
| head 10
```
{% endcode %}

## Time arithmetic

| You write | It gives |
| --- | --- |
| `_time - 1h`, `now() + 5m` | A time |
| `now() - _time` | A length of time |
| `now() - _time > 5m` | True or false |
| `(now() - _time) / 1m` | A number, here minutes |
| `tonumber(now() - _time)` | The seconds, as a number |

A length is compared with a length: `> 5m` and not `> 300`.

{% code title="Windows Data View | how long events take to arrive" %}
```strikeql
metadata.log_source = "System"
| eval delay = _arrived - _time
| stats avg(delay) AS average, max(delay) AS longest by device.hostname
```
{% endcode %}

## Conditions

Every comparison of [Operators](operators.md) works here too, with `AND`, `OR`, `NOT` and brackets. The right side can be another field.

{% code title="Windows Data View | events that took more than a minute to arrive" %}
```strikeql
metadata.log_source = "System"
| where _arrived - _time > 1m AND NOT metadata.event_code IN (6005, 6006)
| stats count by device.hostname
```
{% endcode %}

* One comparison stands at a time. Write `a < b AND b < c`, and not `a < b < c`.
* Capitals do not matter when you compare with a written text. They matter between two fields.
* A list fits when one of its items does. `all(field, condition)` asks for every item. See [Multivalue functions](../functions/multivalue.md).

## Functions

`name(value, value)` calls a [function](../functions/README.md). Optional values can be given by name: `round(share, precision = 1)`.

`count`, `sum` and the other functions that work over many rows stand in `stats` and the commands like it. In `where` and `eval` they are refused: name the result in `stats` first, then use the name.

{% code title="Windows Data View | count first, then compare" %}
```strikeql
metadata.log_source = "System" AND severity_id IN (4, 5)
| stats count AS errors by device.hostname
| where errors > 100
```
{% endcode %}

## Missing values

A row without a value for a field has nothing there.

| With a missing value | The result |
| --- | --- |
| A comparison, such as `a = 1` or `a > b` | False |
| `NOT a = 1` | True |
| Arithmetic, such as `a + 1` | Nothing |
| A function, such as `lower(a)` | Nothing |
| `NOT` in front of a function that gives nothing, such as `NOT is_internal_ip(a)` | Nothing, and `where` leaves the row out |

`where` keeps the rows whose condition is true. To ask for a missing value:

| Function | True when |
| --- | --- |
| `isnull(field)` | The field has no value |
| `isnotnull(field)` | The field has one |
| `isabsent(field)` | The record has no such field |
| `isnothing(field)` | The record has the field, and says that it holds nothing |

`field = ""` asks for an empty text, which is a value. `coalesce(a, b, "none")` gives the first value that is there.

{% code title="Windows Data View | records of the Application log that name no program" %}
```strikeql
metadata.log_source = "Application"
| where isnull(unmapped.EventData.AppName)
| stats count by metadata.log_provider
| sort -count
```
{% endcode %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| `where` keeps nothing, and a note says that no record has the field | A text stands without quotes, or a field name is misspelled | Put the text in quotes, or take the suggested name |
| A message that there is no such function | The name is misspelled | Take the suggested name, or look it up in [Functions](../functions/README.md) |
| A message that `count` counts over many rows | A function of `stats` stands in `where` or `eval` | Count in `stats` first |
| A note that values were passed over | Some records hold a text where the calculation needs a number | `typeof(field)` shows what they hold. Take the number out with [rex](../commands/rex.md) |

## Next steps

* [Functions](../functions/README.md)
* [eval](../commands/eval.md)
* [where](../commands/where.md)
* [Data types](../data-types.md)
