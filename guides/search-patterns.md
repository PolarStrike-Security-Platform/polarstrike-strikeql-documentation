---
description: "Write the filter of a StrikeQL query: words, whole values, parts of values, wildcards, regular expressions, missing fields and exclusions."
tags: [StrikeQL, Search, Filters]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Filter records with search patterns

The filter stands in front of the first `|` and says which records you want. The examples use the **Windows** Data View.

| You want to | Read |
| --- | --- |
| Look for a word when you do not know the field | [Begin with words](#begin-with-words) |
| Find a value, or one of several | [Match whole values](#match-whole-values) |
| Find a part of a value | [Match a part of a value](#match-a-part-of-a-value) |
| Find records that have a field, or have it not | [Ask whether a field is there](#ask-whether-a-field-is-there) |
| Leave out what you know | [Leave out what you do not want](#leave-out-what-you-do-not-want) |
| Choose between the operators | [Choose the operator](#choose-the-operator) |

## Begin with words

A word without a field is searched in every value of every record. Two words side by side must both be there. Quotes keep them together.

{% code title="Windows Data View | a word and a phrase" %}
```strikeql
defender "real-time protection"
```
{% endcode %}

Words are whole words: `print` does not find `printer`. Write `print*` for everything that begins so. See [Search](../reference/syntax/search.md).

Once you see in which field the value stands, name the field. The search finds less that you do not want, and it is faster.

## Match whole values

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-exact-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-exact.webp" alt="Discover with a search for one log, one provider and one event ID in the search bar, and the matching service records under the Documents tab"></picture><figcaption><p>A log, a provider and an event ID together name one kind of event.</p></figcaption></figure>

1. **Search query**: `=` compares the whole value. Capitals do not matter. `AND` asks for all conditions.
2. **Documents** lists the records.
3. Select a record to see its fields. Write their names as you see them there.

{% code title="Windows Data View | services whose start type changed" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7040
```
{% endcode %}

Numbers need no quotes, and with quotes they find the same.

### Name the source of an event ID

Different programs use the same number. Event 1000 is a crash when it comes from **Application Error**, and something else from others. Name the log and the provider with it:

{% code title="Windows Data View | crashes of applications" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Application Error" AND metadata.event_code = 1000
```
{% endcode %}

### One of several values

{% code title="Windows Data View | PowerShell that started or stopped" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code IN (400, 403)
```
{% endcode %}

A list can come from a [lookup table](../reference/syntax/operators.md#membership-from-a-lookup) or from [another search](../reference/syntax/operators.md#membership-from-a-subsearch) as well.

### Numbers, ranges and networks

{% code title="Windows Data View | errors and worse" %}
```strikeql
metadata.log_source = "System" AND severity_id >= 4
```
{% endcode %}

{% code title="Windows Data View | sign-ins from a network" %}
```strikeql
metadata.event_code = 4624 AND src_endpoint.ip = 10.0.0.0/8
```
{% endcode %}

`severity_id` is `5` for critical, `4` for an error, `3` for a warning and `1` for information.

## Match a part of a value

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-wildcard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-wildcard.webp" alt="Discover with a wildcard search for kernel providers, and the top values of the provider field that show each provider the wildcard matched"></picture><figcaption><p>A wildcard finds every provider whose name fits.</p></figcaption></figure>

1. **Search query**: `*` stands for any number of signs, `?` for one.
2. The most frequent values of `metadata.log_provider` show what was found.

{% code title="Windows Data View | events of every kernel provider" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-Kernel-*"
```
{% endcode %}

To find a real `*` or `?`, write `\*` or `\?`.

### A word, or any part

| You write | It finds |
| --- | --- |
| `field:word` | The whole word anywhere in the value |
| `field CONTAINS "text"` | The text anywhere in the value, also inside a word |
| `field STARTSWITH "text"`, `field ENDSWITH "text"` | The text at the beginning, at the end |

Behind `CONTAINS`, `STARTSWITH` and `ENDSWITH`, `*` and `?` are ordinary signs.

{% code title="Windows Data View | PowerShell that was started through powershell.exe" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code = 400
  AND unmapped.EventData.details CONTAINS "powershell.exe"
```
{% endcode %}

### Windows paths

In quotes, a backslash is written twice: `"C:\\Windows\\System32"`. See [Windows paths](../reference/syntax/values-and-quoting.md#windows-paths).

### Regular expressions

`=~` finds a pattern anywhere in the value, and `!~` what does not fit it. Capitals do not matter.

{% code title="Windows Data View | script blocks that read processes or services" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
  AND script.script_content =~ /get-(process|service)/
```
{% endcode %}

See [Regular expressions](../reference/syntax/operators.md#regular-expressions).

## Ask whether a field is there

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-exists-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-exists.webp" alt="The field list in Discover with the pointer on a field, showing the buttons that add the field as a column and filter on whether the field exists"></picture><figcaption><p>Point at a field to ask for it.</p></figcaption></figure>

Point at a field under **Available fields**:

1. **Filter where field exists** keeps the records that have it.
2. **Filter where field is missing** keeps the others.
3. **Add as column** shows it in the table of the documents and leaves the query as it is.

In the query, `field = *` asks for records with the field, and `NOT field = *` for those without it.

{% code title="Windows Data View | records with the text of a script" %}
```strikeql
script.script_content = *
```
{% endcode %}

## Leave out what you do not want

`NOT` stands in front of a condition, or of a bracket with several.

{% code title="Windows Data View | errors of applications, without crashes and error reports" %}
```strikeql
metadata.log_source = "Application" AND severity_id IN (4, 5)
  AND NOT metadata.log_provider IN ("Application Error", "Windows Error Reporting")
```
{% endcode %}

`NOT` keeps records that have no such field. `!=` does not:

| You write | Records without the field |
| --- | --- |
| `NOT user.name = "ana"` | Stay |
| `user.name != "ana"` | Go |

## Choose the operator

| You look for | Write |
| --- | --- |
| A whole value | `metadata.log_source = "System"` |
| One of several | `metadata.event_code IN (400, 403)` |
| The beginning of a value | `metadata.log_provider = "Microsoft-Windows-*"` |
| A word in a long text | `message:timeout` |
| A piece of text, also inside a word | `script.script_content CONTAINS "DownloadString"` |
| A pattern | `script.script_content =~ /get-(process\|service)/` |
| A range of numbers | `severity_id IN 3 TO 5` |
| A network | `src_endpoint.ip = 10.0.0.0/8` |
| Any value | `script.script_content = *` |
| A word in any field | `SecurityCenter` |

[Operators](../reference/syntax/operators.md) has all of them.

## Only a part of the time range

The time range stands beside the query. In the filter you can ask for a part of it with `_time`, for example to compare two parts of a day:

{% code title="Windows Data View | the last four hours of the chosen range" %}
```strikeql
_time > -4h AND metadata.log_source = "System" AND severity_id IN (4, 5)
```
{% endcode %}

See [Time ranges](../reference/syntax/time-ranges.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No events match this search** | No record fits all conditions | Take conditions away one by one, or choose a longer range |
| A word is not found, and you see it in a record | It is a part of a longer word there | Write `*word*`, or name the field and use `CONTAINS` |
| Records come that you did not ask for | `OR` and `AND` stand beside each other | Put brackets around what belongs together |
| A message about a backslash | A single `\` in quotes | Write it twice |

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Search](../reference/syntax/search.md)
* [Operators](../reference/syntax/operators.md)
