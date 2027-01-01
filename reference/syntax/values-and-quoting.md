---
description: "Write values in StrikeQL: quotes, backslashes in Windows paths, wildcards, capitals, numbers and addresses, and field names with spaces."
tags: [StrikeQL, Syntax, Quoting, Wildcards]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Values and quoting

A text stands in quotes, `"like this"` or `'like this'`. Both mean the same. In the filter a single word needs no quotes. Behind a pipe a word without quotes is the name of a field.

| You write | In the filter | Behind a pipe |
| --- | --- | --- |
| `"Ana Li"`, `'Ana Li'` | A text | A text |
| `admin` | A text | The field `admin` |
| `7040`, `10.0.0.0/8`, `2026-12-28`, `5m` | A number, a network, a day, a length of time | The same |

Put a text in quotes when it holds a space or one of the signs `: ( ) [ ] , " ' = < > | & ; # $`. A forgotten quote is reported in its own line, because a text ends before the line does.

## Numbers, texts and addresses

What is stored decides how two values are compared, and not whether you wrote quotes. `metadata.event_code = 7040` and `metadata.event_code = "7040"` are the same search, on both sides of the pipe.

| You write | The record holds | Found |
| --- | --- | --- |
| `= 443` | The number 443, or the text `443` | Yes |
| `= 443` | The text `0443` | No: a code with a zero in front is no number |
| `= 1.1` | The text `1.10` | No: such texts are versions |
| `= 10.0.0.0/8` | The address `10.1.2.3`, also as text | Yes |
| `= "2001:DB8::1"` | The address `2001:db8::1` | Yes |
| `= 2026-12-28` | Every time of that day | Yes |
| `= true` | True, or the text `true` | Yes |
| `= a` | A list with the item `a` | Yes |

A number is written with digits and a point: `1500000` and not `1,500,000`. A size is a number too: write `10000000` in place of 10 MB. A length of time has a unit: `5m`, `1.5h`, `30s`.

## Backslashes

In quotes a backslash begins a sign that has another meaning:

| You write | It is |
| --- | --- |
| `\\` | A backslash |
| `\"` and `\'` | A quote |
| `\*` and `\?` | The sign itself, and no wildcard |
| `\%` and `\_` | The sign itself behind `LIKE` |
| `\n` `\r` `\t` | A line break, a return, a tab. Not behind a comparison |
| `\u0009` | The sign with this number, here a tab |

Every other backslash is refused, and the message marks its place.

### Windows paths

Write every backslash of a path twice:

{% code title="Windows Data View | programs under Program Files that a firewall rule names" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
  AND unmapped.EventData.ApplicationPath = "C:\\Program Files\\*"
```
{% endcode %}

In the filter a name without quotes keeps its backslash as it is: `user.name = CORP\ana`. A path with a drive letter holds a colon, so it stands in quotes.

Between the slashes of a regular expression a backslash of the path is written twice, and nothing more:

{% code title="Windows Data View | the same paths with a regular expression" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| where unmapped.EventData.ApplicationPath =~ /^C:\\Program Files\\/
| stats count by unmapped.EventData.ApplicationPath
```
{% endcode %}

## Wildcards

`*` is any number of signs, also none. `?` is exactly one sign, as you see it on the screen. A wildcard works in quotes and without them, and the pattern covers the whole value.

{% code title="Windows Data View | every provider whose name begins with Microsoft-Windows-Kernel" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-Kernel-*"
| stats count by metadata.log_provider
```
{% endcode %}

{% code title="Windows Data View | wildcards in a list" %}
```strikeql
metadata.event_code = 4104 AND script.script_content IN ("*Get-Process*", "*Get-Service*")
```
{% endcode %}

To search for the sign itself, put a backslash in front of it:

{% code title="Windows Data View | downloads whose address holds a question mark" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Bits-Client/Operational" AND metadata.event_code = 59
  AND unmapped.EventData.url CONTAINS "\?"
```
{% endcode %}

| Where | `*` and `?` |
| --- | --- |
| A free word, and behind `:`, `=`, `!=`, `IN`, `CONTAINS`, `STARTSWITH`, `ENDSWITH` | Wildcards. In a free word they stop at a space |
| Behind `LIKE` | Plain signs. There `%` is any number of signs and `_` is one |
| In a regular expression | They say how often. See [Operators](operators.md#regular-expressions) |
| A value that comes from a record or a lookup table | Plain signs |
| The name of a field | `user.*` are all fields below `user`. See [Fields](../fields.md#several-fields-at-once) |

## Capitals

**A search does not look at capitals.** `admin`, `Admin` and `ADMIN` find the same records, in the filter and in `where`, in lists, wildcards and regular expressions, and in values from a subsearch or a lookup table. It holds for every script: `straße` and `STRASSE` are the same.

**A result keeps them.** `stats count by user.name` gives one row for `Admin` and one for `admin`, because an odd spelling can be the trace you look for. Two fields of a record that you compare with each other are the same only with the same capitals.

| You want | Write |
| --- | --- |
| Only this spelling | `user.name = CASE("Admin")`, `CASE(Denied)`, `=~ CASE(/^Svc_/)` |
| One row for all spellings | `stats count by lower(user.name) AS person` |
| Two fields compared without capitals | `where lower(user.name) = lower(actor.user.name)` |

{% hint style="warning" %}
A count by name can be kept low by somebody who writes the name in another way each time. In a Detection Rule that counts by a name, group by `lower(user.name)`. A note beside the answer says when groups differ only in capitals.
{% endhint %}

## Quoted field names

A name of letters, digits, `_`, `@` and dots needs no quotes, when none of its parts between the dots begins with a digit. Any other name, such as one with a space or a `-`, stands in quotes wherever a command expects the name of a field:

{% code title="Windows Data View | a field whose name has a space" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Defender/Operational"
| stats count by "unmapped.EventData.Product Name", metadata.event_code
```
{% endcode %}

In the filter and in a calculation a text in quotes is always a value. Two ways lead to such a field there:

| Where | Write |
| --- | --- |
| In the filter | A `?` in place of the sign: `unmapped.EventData.Product?Name = "*Antivirus"`. For `disk.2nd` write `disk.?nd` |
| A field named `latest` or `earliest`, in the filter | `?atest` or `?arliest`, because `latest=` is the [time range](time-ranges.md) |
| In `where` and `eval` | Give it a plain name first, with [rename](../commands/rename.md) |

{% code title="Windows Data View | a plain name first, then a condition" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Defender/Operational"
| rename "unmapped.EventData.Product Name" AS product
| where product = "*Antivirus"
| stats count by product, metadata.event_code
```
{% endcode %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message about a backslash | A single backslash in quotes, as in a Windows path | Write it twice: `"C:\\Program Files"` |
| A message that a text has no end | The closing quote is missing | Add it in the same line |
| `where` finds nothing, and a note says that no record has the field | A text stands without quotes | `where status = "failure"`, and not `where status = failure` |
| A name with an apostrophe is refused, such as `O'Brien` | The `'` begins a text | Put the whole name in quotes: `"O'Brien"` |

## Next steps

* [Operators](operators.md)
* [Fields](../fields.md)
* [Data types](../data-types.md)
