---
description: "Write eval and where expressions: values, field references, arithmetic, comparison, function calls, types and missing values."
tags: [StrikeQL, Syntax, Expressions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Expressions

An expression computes a value for each row. You write expressions in `eval` and `where`, in `let` definitions, in the `startswith=` and `endswith=` conditions of `transaction`, in the stages of `sequence`, in `foreach` templates and as function arguments.

{% code title="Windows Data View | label Application log levels with an expression" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (3, 4)
| eval kind = if(severity_id = 4, "Error", "Warning"), crash = metadata.log_provider = "Application Error"
| stats count by kind, crash
```
{% endcode %}

## Values

| Value | Examples | Notes |
| --- | --- | --- |
| Whole number | `0`, `7040`, `-1` | Exact up to the 64-bit range. A larger number is refused. |
| Decimal number | `0.5`, `.25`, `1e3`, `2.5E-4` | Must be finite |
| Text | `"System"`, `"\d+"` | `\"` and `\\` are decoded; other backslash sequences are kept for regular expressions |
| Boolean | `true`, `false` | Letter case is ignored |
| Null | `null` | Letter case is ignored |

## Field references

A name without quotes that is not followed by `(` is a field. Names contain letters, digits, `_`, `.` and `@`, with optional path steps:

| Form | Example | Meaning |
| --- | --- | --- |
| Dotted path | `unmapped.EventData.param1` | The key `param1` inside `EventData` inside `unmapped` |
| List position | `collector.inputs[0]` | The first item of a list |
| Every list item | `collector.inputs[*].kind` | The `kind` of every item, as several values |
| Quoted key step | `unmapped.EventData['param1']` | A key written as a quoted name |
| Quoted name | `'event.original'` | A document field named exactly as written |
| Record field | `@timestamp`, `_index`, `_message` | A field that the Indexer keeps for every record |

{% hint style="info" %}
`-` means subtraction in an expression. Put a field whose name contains `-` in single quotes, otherwise `field-name` is read as `field - name`.
{% endhint %}

## Operators

| Precedence (loose to tight) | Operators | Notes |
| --- | --- | --- |
| 1 | `OR` | Three-valued logic |
| 2 | `AND` | Three-valued logic |
| 3 | `NOT` | Before its operand |
| 4 | `=`, `==`, `!=`, `<>`, `<`, `<=`, `>`, `>=` | One comparison at a time: `a < b < c` is refused |
| 5 | `+`, `-` | Numbers, and times with durations |
| 6 | `*`, `/`, `//` | `/` divides as decimals; `//` rounds the quotient down |
| 7 | `-` before a value | Negation |
| 8 | Function call, parentheses, value, field | |

The filter operators `:`, `IN`, `LIKE`, `=~`, `STARTSWITH`, `ENDSWITH`, `CONTAINS`, `BETWEEN` and `_exists_` do not exist in expressions. Use the functions `in()`, `like()`, `match()`, `cidrmatch()` and `isnotnull()` instead.

### Arithmetic

* `+`, `-`, `*` and `//` on two whole numbers give an exact whole number. A result outside the exact range is null.
* `/` always divides as decimals. Division by zero, and any other result that is not a finite number, is null.
* `//` rounds the quotient down: `-7 // 2` is `-4`.

### Comparison

* Numbers compare by value: `7040 = 7040.0` is true.
* Text compares exactly, and letter case matters. Text is never turned into a number to compare it: a field that holds the text `"7040"` is not equal to the number `7040`. Use `lower()` on both sides to ignore letter case.
* IP addresses compare as addresses.
* `<`, `<=`, `>` and `>=` order numbers, times, durations and text. Comparing two values of types that cannot be ordered together is refused when the editor knows both types.

{% hint style="warning" %}
Many fields that a pack reads from text hold text, even when they look like numbers. On the **Windows** Data View, `metadata.event_code` is text, while `severity_id` and `logon_type_id` are numbers. In expressions, compare the event ID with a quoted value, as the shipped Detection Rules do (`metadata.event_code = "7040"`), or convert it first with `tonumber()`. The filter compares number-like values by value, so `metadata.event_code = 7040` works before the first `|`.
{% endhint %}

{% code title="Windows Data View | in where, compare the event ID as text" %}
```strikeql
metadata.log_source = "System"
| where metadata.event_code = "7040"
| stats count by win_service.name
```
{% endcode %}

### Time arithmetic

| Expression | Result |
| --- | --- |
| `time + duration`, `time - duration` | A time |
| `time + number`, `time - number` | A time; the number is seconds |
| `time - time` | Seconds, as a decimal number |

Anything else, such as adding two times, is refused.

{% code title="Windows Data View | seconds between the event and its arrival at the Indexer" %}
```strikeql
metadata.log_source = "System"
| eval delay_seconds = _ingest_at - @timestamp
| stats avg(delay_seconds) AS avg_delay, max(delay_seconds) AS max_delay by device.hostname
```
{% endcode %}

## Function calls

`name(arg, ...)` calls a function or a `let` definition. Arguments can be given by position or by name (`name = value`); arguments by position come first. An unknown function is refused, with a suggestion when a function has a similar name. An aggregate such as `count()` outside `stats` and its relatives is refused. See [Functions](../functions/README.md).

{% code title="Windows Data View | an argument given by name" %}
```strikeql
metadata.log_source = "Application"
| stats count AS events by metadata.log_provider
| eventstats sum(events) AS total
| eval share_pct = round(100 * events / total, precision = 1)
| sort -events
| head 10
```
{% endcode %}

## Missing values and three-valued logic

A field that a row lacks is null. Expressions treat null as unknown:

| Expression | Result when a value is null |
| --- | --- |
| `a = b`, `a < b` and other comparisons | null |
| `a + b` and other arithmetic | null |
| `true OR null` | true |
| `false AND null` | false |
| `true AND null`, `false OR null`, `NOT null` | null |

`where` keeps a row only when its condition is true, so a row whose condition is null is dropped. Test for null on purpose with `isnull()`, `isnotnull()` or `coalesce()`.

{% code title="Windows Data View | records that are not application crashes" %}
```strikeql
metadata.log_source = "Application"
| where isnull(unmapped.EventData.AppName)
| stats count by metadata.log_provider
| sort -count
```
{% endcode %}

## Comparisons with several values

When a cell holds several values, a comparison with one value is true when any of them matches: `values = "x"` is true when one item equals `"x"`. Use `all(field, condition)` when every item must match, and `any(field, condition)` to say on purpose that one is enough. See [Multivalue functions](../functions/multivalue.md).

## Type checks

The editor checks the types of every expression before the query runs:

* A `where` condition must be true or false.
* A function argument of the wrong type is refused.
* An expression can nest up to 32 levels and hold up to 4,096 parts.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A `where` that should match returns no rows | A text field is compared with a number, such as `metadata.event_code = "7040"` | Quote the value: `metadata.event_code = "7040"`, or use `tonumber()` |
| unknown function 'lowercase' | The function name does not exist | Use the name the hint suggests, here `lower` |
| A message that an aggregate is used outside stats | `count()`, `dc()` or another aggregate stands in `eval` or `where` | Summarize in `stats` or `eventstats`, then use the result column |
| A message that the argument has the wrong type | A function received text where it needs a number, or the other way round | Convert the value with `tonumber()` or `tostring()` |

## Next steps

* [Functions](../functions/README.md)
* [eval](../commands/eval.md)
* [where](../commands/where.md)
* [Data types](../data-types.md)
