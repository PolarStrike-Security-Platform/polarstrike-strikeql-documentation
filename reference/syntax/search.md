---
description: "Write the filter of a StrikeQL query: free words, phrases, a word inside one field, whole values, and every record."
tags: [StrikeQL, Syntax, Search]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Search

A query starts with its filter: everything before the first `|`. The filter decides which records the query works on. An empty filter, or `*` alone, takes every record of the chosen Data View and time range.

| You write | It finds |
| --- | --- |
| `denied` | Records that hold the word `denied` in any value |
| `"access denied"` | The two words, side by side and in this order |
| `message:denied` | The word `denied` in the field `message` |
| `status = failure` | Records whose `status` is `failure`, as a whole |
| `user.name = "svc_*"` | Values that begin with `svc_` |
| `src_endpoint.ip = 10.0.0.0/8` | Addresses inside the network |
| `user.name = *` | Records that have a `user.name` |
| `*` | Every record |

## Free words

A word without a field is looked for in every value of the record: in all fields, in every item of a list, and in the original event where it is kept. Names of fields are not searched.

{% code title="Windows Data View | one word anywhere in the record" %}
```strikeql
SecurityCenter
```
{% endcode %}

Several words must all be in the record, in any order and in any field. Words in quotes stand side by side, in this order.

{% code title="Windows Data View | a phrase, and a word anywhere" %}
```strikeql
"Windows Error Reporting" msedge
```
{% endcode %}

### What counts as a word

A search finds whole words. A word ends at every sign that is no letter and no digit, such as a space, `.`, `-`, `_`, `/` or `\`. A capital inside a value and a change between letters and digits also begin a word, so the parts of `PowerShell` and `EventID4624` are found as well.

| You write | The value | Found |
| --- | --- | --- |
| `shell` | `PowerShell.exe` | Yes: the capital begins a word |
| `shell` | `powershell.exe` | No: `shell` stands inside a word |
| `*shell*` | `powershell.exe` | Yes: `*` looks inside words |
| `powershell.exe` | `C:\Windows\PowerShell.exe /c` | Yes |
| `cmd.exe` | `MyCmd.exe` | No |
| `4624` | `EventID4624` | Yes |
| `4624` | `14624` | No |
| `10.0.0.1` | `from 10.0.0.1:443` | Yes |
| `10.0.0.1` | `210.0.0.11` | No |
| `"access denied"` | `access was denied` | No |

Capitals never matter in what you write: `POWERSHELL.EXE` finds the same as `powershell.exe`. To look at capitals, write `CASE(Denied)`. See [Values and quoting](values-and-quoting.md#capitals).

## Field match with a colon

`field:word` is a free word that is looked for in one field. The rules are the same.

{% code title="Windows Data View | script blocks with the word invoke" %}
```strikeql
metadata.event_code = 4104 AND script.script_content:invoke
```
{% endcode %}

Brackets hold several words for one field. Inside them, words side by side must all be there, and `OR` and `NOT` work as everywhere.

| You write | It finds |
| --- | --- |
| `message:denied` | The word `denied` in `message` |
| `message:"access denied"` | The two words side by side in `message` |
| `message:(access denied)` | Both words in `message`, in any order |
| `message:(denied OR refused)` | One of the words in `message` |
| `message:(access NOT denied)` | `access` without `denied` in `message` |
| `message:access denied` | `access` in `message`, and `denied` anywhere in the record |
| `message:*` | Records that have a `message` |

For a number, a time, an address and a network, `:` and `=` are the same: `severity_id:4` finds what `severity_id = 4` finds.

A value that holds a colon stands in quotes, such as `message:"12:30:05"`. An address needs none: `src_endpoint.ip:fe80::1`.

## Whole values

`field = value` compares the whole value. Capitals do not matter. `*` stands for any number of signs and `?` for one.

{% code title="Windows Data View | one log and one event ID" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
```
{% endcode %}

`field != value` finds records that have the field with another value. Records without the field are not found by it. See [Boolean logic](boolean-logic.md#missing-fields).

[Operators](operators.md) lists every other comparison: ranges, lists, regular expressions, networks and values from another search.

## Every record

`*` takes every record. Write it in front of a command that counts or sums up:

{% code title="Everything Data View | records per Index" %}
```strikeql
*
| stats count by _index
```
{% endcode %}

`makeresults` and `inputlookup` bring rows of their own, so a query can begin with them and without a filter: `| inputlookup windows_laps_password_properties`.

## Words that have a meaning

`AND`, `OR` and `NOT` in capitals are operators. To search for such a word, put it in quotes: `"NOT" found`. Written small they are ordinary words, so `user and admin` looks for three words.

{% hint style="warning" %}
A small `and`, `or` or `not` beside a comparison is refused, because nearly always the operator was meant: write `status = failure OR status = denied`.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A word you can see in a record is not found | It stands inside a longer word, such as `shell` in `powershell` | Put a `*` on both sides: `*shell*` |
| `=` finds nothing, although the word is there | `=` compares the whole value | Use `message:denied`, or `message = "*denied*"` |
| A search finds records you did not want | The word stands in another field | Name the field: `message:denied` |
| A search for a word finds no field of that name | Free words look at values only | Write `password = *` for records with the field. [fieldnames](../commands/fieldnames.md) lists all fields of the records |

## Next steps

* [Operators](operators.md)
* [Values and quoting](values-and-quoting.md)
* [Fields](../fields.md)
* [Filter records with search patterns](../../guides/search-patterns.md)
