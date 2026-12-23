---
description: "Combine StrikeQL clauses with AND, OR and NOT, group them with parentheses, and handle records that lack a field."
tags: [StrikeQL, Syntax, Boolean]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Boolean logic

Filter clauses combine with three boolean operators. Keywords ignore letter case, so `and` works as well as `AND`.

| Operator | Symbol form | Meaning |
| --- | --- | --- |
| `AND` | `&&` | Both sides match |
| `OR` | `\|\|` | Either side matches |
| `NOT` | `!` | The clause does not match |
| Implicit AND | Two clauses side by side | The same as `AND` |

The symbol forms work only in the filter, before the first `|`. In `eval` and `where`, write `AND`, `OR` and `NOT`. A single `&` or `|` inside a filter is refused, because a `|` outside quotes and brackets starts the next pipeline stage.

## Precedence and grouping

`NOT` binds tightest, then `AND` (including implicit AND), then `OR`. Use parentheses to group clauses the way you mean them.

{% code title="Windows Data View | without parentheses, OR applies last" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = "7040" OR metadata.event_code = "4104"
| stats count by metadata.log_source, metadata.event_code
```
{% endcode %}

This query means `(System AND 7040) OR 4104`, so it also returns event 4104 from the PowerShell channel. Group the alternatives:

{% code title="Windows Data View | grouped alternatives" %}
```strikeql
metadata.log_source = "System" AND (metadata.event_code = "7036" OR metadata.event_code = "7040")
| stats count by metadata.event_code
```
{% endcode %}

{% code title="Windows Data View | application errors, without crash reports" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5) AND NOT metadata.log_provider IN ("Application Error", "Windows Error Reporting")
| stats count by metadata.log_provider
```
{% endcode %}

## Missing fields

A positive clause needs the field to exist. A negated clause also matches records that do not have the field. `unmapped.EventData.AppName` exists only on application crash records, so on the **Windows** Data View:

| Clause | Crash of `notepad.exe` | Crash of `msedge.exe` | A record without `unmapped.EventData.AppName` |
| --- | --- | --- | --- |
| `unmapped.EventData.AppName = "msedge.exe"` | No | Yes | No |
| `unmapped.EventData.AppName != "msedge.exe"` | Yes | No | Yes |
| `NOT unmapped.EventData.AppName = "msedge.exe"` | Yes | No | Yes |
| `_exists_:unmapped.EventData.AppName AND unmapped.EventData.AppName != "msedge.exe"` | Yes | No | No |

{% hint style="warning" %}
`NOT field:value` and `field != value` return every record that lacks the field. On a Data View that mixes channels, add `_exists_:field` or a channel condition so that the negation applies only to the records you mean.
{% endhint %}

## Boolean logic in expressions

In `where` and `eval`, a comparison with a missing value is unknown, not false. `AND` and `OR` follow three-valued logic, and `where` keeps a row only when its condition is true. See [Expressions](expressions.md#missing-values-and-three-valued-logic).

## Limits

A filter can nest parentheses and `NOT` up to 64 levels deep. A deeper filter is refused.

## Next steps

* [Operators](operators.md)
* [Expressions](expressions.md)
* [Search](search.md)
