---
description: "Combine conditions with AND, OR and NOT, group them with brackets, and choose between NOT and != for records that lack a field."
tags: [StrikeQL, Syntax, Boolean]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Boolean logic

`AND`, `OR` and `NOT` combine conditions. They are written in capitals, in the filter and behind a pipe.

| You write | It is true when |
| --- | --- |
| `a = 1 AND b = 2` | Both are true |
| `a = 1 b = 2` | Both are true. Only in the filter: behind a pipe write `AND` |
| `a = 1 OR b = 2` | One of them is true, or both |
| `NOT a = 1` | The condition is not true |

`&&`, `||` and `!` are refused, and the message names the word to write.

## What binds first

`NOT` binds most, then `AND`, then `OR`. Put brackets around what belongs together.

{% code title="Windows Data View | without brackets, OR comes last" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040 OR metadata.event_code = 4104
| stats count by metadata.log_source, metadata.event_code
```
{% endcode %}

This finds event 7040 of the System log, and event 4104 of every log. A note beside the answer says how it was read. With brackets both belong to the System log:

{% code title="Windows Data View | the alternatives in brackets" %}
```strikeql
metadata.log_source = "System" AND (metadata.event_code = 7036 OR metadata.event_code = 7040)
| stats count by metadata.event_code
```
{% endcode %}

For several values of one field, `IN` is shorter: `metadata.event_code IN (7036, 7040)`.

{% code title="Windows Data View | application errors, without crash reports" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5) AND NOT metadata.log_provider IN ("Application Error", "Windows Error Reporting")
| stats count by metadata.log_provider
```
{% endcode %}

## Missing fields

`NOT field = value` and `field != value` treat a record without the field differently. `unmapped.EventData.AppName` stands only in records about applications, so in the **Windows** Data View:

| Condition | Crash of `notepad.exe` | Crash of `msedge.exe` | A record without the field |
| --- | --- | --- | --- |
| `unmapped.EventData.AppName = "msedge.exe"` | No | Yes | No |
| `unmapped.EventData.AppName != "msedge.exe"` | Yes | No | No |
| `NOT unmapped.EventData.AppName = "msedge.exe"` | Yes | No | Yes |
| `NOT unmapped.EventData.AppName = *` | No | No | Yes |

* Use `!=` when you mean "it has another value".
* Use `NOT` when you mean "everything but these", records without the field too.

{% code title="Windows Data View | crashes of everything but the browser" %}
```strikeql
metadata.event_code = 1000 AND unmapped.EventData.AppName != "msedge.exe"
| stats count AS crashes by unmapped.EventData.AppName
| sort -crashes
```
{% endcode %}

A list works item by item. `user.groups = "admin"` is true when one item is `admin`, and `user.groups != "admin"` is true when the list has items and none is `admin`.

## Behind a pipe

`AND`, `OR` and `NOT` work the same in `where`, `eval` and every other condition. A comparison is always true or false there, also when a field is missing. What a function makes of a missing value is nothing, and `where` keeps only rows whose condition is true. See [Expressions](expressions.md#missing-values).

## Next steps

* [Operators](operators.md)
* [Expressions](expressions.md)
* [Search](search.md)
