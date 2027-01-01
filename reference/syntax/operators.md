---
description: "Look up every StrikeQL comparison: how to write it, what it finds, and how ranges, lists, networks, regular expressions and values from another search work."
tags: [StrikeQL, Syntax, Operators]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Operators

An operator compares a field with a value, a range, a list, a network, a pattern or what another search found. The operators work in the filter and behind a pipe, in `where`, `eval` and every other condition.

Behind a pipe a text stands in quotes, because a word without quotes is a field there. Three forms belong to the filter alone:

| In the filter | Behind a pipe |
| --- | --- |
| `severity_id = [3 TO 5]` | `severity_id IN 3 TO 5` |
| `user.name = *`, `_exists_:user.name` | `isnotnull(user.name)` |
| `user.name = svc_*` | `user.name = "svc_*"` |

## Every operator

| Operator | Example | True when |
| --- | --- | --- |
| `=`, `==` | `status = "failure"` | The whole value is the same |
| `!=` | `status != "success"` | The field has a value, and it is another one |
| `:` | `message:"denied"` | The word, or the words side by side, stand in the field |
| `<` `<=` `>` `>=` | `severity_id >= 4` | The number, time, length of time, address or text lies there in the order |
| `= [a TO b]` | `severity_id = [3 TO 5]` | The value lies between the two, both included |
| `BETWEEN a AND b` | `severity_id BETWEEN 3 AND 5` | The same |
| `IN (…)` | `metadata.event_code IN (7036, 7040)` | The value is one of these |
| `IN` a network | `src_endpoint.ip IN 10.0.0.0/8` | The address lies in the network |
| `IN` a field | `"denied" IN message` | The word stands in the field |
| `IN [ search ]` | `device.hostname IN [ … ]` | Another search found the value |
| `IN lookup("table")` | `user.name IN lookup("admins")` | The value stands in the lookup table |
| `NOT IN` | `severity_id NOT IN (1, 2)` | The opposite of each `IN` |
| `LIKE` | `process.file.path LIKE "%\\Temp\\%"` | The whole value fits. `%` is any number of signs, `_` is one |
| `CONTAINS` | `raw_data CONTAINS "token"` | The text stands anywhere in the value, also inside a word |
| `STARTSWITH`, `ENDSWITH` | `user.name STARTSWITH "svc_"` | The value begins or ends with the text |
| `=~`, `!~` | `user.name =~ /^svc_\d+$/` | The regular expression is found in the value, or is not |
| `_exists_:` | `_exists_:user.name` | The field has a value. The same as `user.name = *` |

Capitals do not matter in any of them. `CASE("Admin")` in place of a text makes them matter. `*` and `?` in a written text are wildcards, except behind `LIKE` and in regular expressions. See [Values and quoting](values-and-quoting.md).

## Lists

`IN` with brackets takes as many values as you need: numbers, texts, wildcards, networks and ranges side by side.

{% code title="Windows Data View | two events of the Service Control Manager" %}
```strikeql
metadata.log_provider = "Service Control Manager" AND metadata.event_code IN (7036, 7040)
```
{% endcode %}

{% code title="Windows Data View | addresses of two networks, and one more" %}
```strikeql
src_endpoint.ip IN (10.0.0.0/8, 192.168.0.0/16, 203.0.113.7)
```
{% endcode %}

One value alone is written with `=` and not with `IN`. A list has at least one value.

## Ranges

`[` and `]` include the value beside them, `{` and `}` leave it out. `*` leaves a side open.

| You write | It finds |
| --- | --- |
| `severity_id = [3 TO 5]` | 3, 4 and 5 |
| `severity_id = {3 TO 5]` | 4 and 5 |
| `severity_id = [4 TO *]` | 4 and more |
| `severity_id IN 3 TO 5` | 3, 4 and 5 |
| `metadata.event_code IN (1102, 7000 TO 7999)` | 1102, and everything from 7000 to 7999 |

{% code title="Windows Data View | every System event ID from 7000 to 7999" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = [7000 TO 7999]
| stats count by metadata.event_code
```
{% endcode %}

The lower end stands first. A range that begins above its end is refused.

## Addresses and networks

Write an address or a network without quotes, IPv6 too. A network finds every address in it.

{% code title="Windows Data View | sign-ins from outside the company networks" %}
```strikeql
metadata.event_code = 4624 AND src_endpoint.ip = * AND NOT src_endpoint.ip IN (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, fe80::/10, ::1)
```
{% endcode %}

An address is found in every spelling: `2001:db8::1` finds `2001:0DB8:0:0::1`, also where the field holds a text. A field that holds a network finds the addresses in it: `src_endpoint.ip IN allowed_network`.

## A word or a value in a field

`IN` without brackets asks whether the left side is in the right side:

| You write | It is true when |
| --- | --- |
| `"denied" IN message` | The word `denied` stands in `message`. The same as `message:"denied"` |
| `"admin" IN user.groups` | The list `user.groups` has the item `admin` |
| `user.name IN message` | The value of `user.name` stands in `message` of the same record |
| `10.1.2.3 IN allowed_network` | The address lies in the network that the field holds |

A word without quotes is a field on both sides of this `IN`, in the filter too. `IN` is written in capitals here.

{% code title="Windows Data View | records whose message names the host" %}
```strikeql
device.hostname IN message
| stats count by device.hostname, metadata.event_code
```
{% endcode %}

## LIKE, CONTAINS, STARTSWITH and ENDSWITH

The text stands in quotes. `CONTAINS` also finds a text inside a word, where `:` finds whole words only.

{% code title="Windows Data View | firewall rules for programs under the Windows folder" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
  AND unmapped.EventData.ApplicationPath STARTSWITH "C:\\Windows\\"
```
{% endcode %}

{% code title="Windows Data View | System providers outside the Microsoft-Windows family" %}
```strikeql
metadata.log_source = "System" AND NOT metadata.log_provider STARTSWITH "Microsoft-Windows-"
| stats count by metadata.log_provider
```
{% endcode %}

A backslash in quotes is written twice. See [Values and quoting](values-and-quoting.md#windows-paths). A `*` or `?` that is meant as the sign itself is written `\*` or `\?`.

## Regular expressions

Write the pattern between slashes behind `=~` or `!~`. It is found anywhere in the value. `^` ties it to the beginning and `$` to the end.

{% code title="Windows Data View | script blocks that read processes or services" %}
```strikeql
metadata.log_source = "Microsoft-Windows-PowerShell/Operational" AND metadata.event_code = 4104
  AND script.script_content =~ /get-(process|service)/
```
{% endcode %}

{% code title="Windows Data View | System providers whose names do not begin with Microsoft-Windows-" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider !~ /^Microsoft-Windows-/
| stats count by metadata.log_provider
```
{% endcode %}

* Capitals do not matter. `CASE(/^Svc_[A-Z]+$/)` makes them matter.
* Between slashes a backslash is written once, and a slash is `\/`. In quotes every backslash is written twice: `"^svc_\\d+$"`.
* Two letters behind the last slash change how lines are read: `m` lets `^` and `$` meet every line, `s` lets `.` meet a line break.

What a pattern can hold:

| You write | It means |
| --- | --- |
| `.` | One sign, but no line break |
| `[abc]` `[a-z]` `[^a]` | One of these signs, one from a to z, one that is none of them |
| `\d` `\w` `\s` | A digit, a letter or digit or `_`, white space. `\D` `\W` `\S` are the opposite |
| `\p{L}` `\p{Lu}` `\p{N}` | A letter, a capital, a number of any script |
| `a\|b` | `a` or `b` |
| `*` `+` `?` `{2}` `{2,5}` | How often. A `?` behind it takes as little as possible |
| `^` `$` `\b` | The beginning, the end, the border of a word |
| `(…)` `(?:…)` `(?<name>…)` | A group, a group without a number, a group with a name for [rex](../commands/rex.md) |
| `(?m)` `(?s)` | The two letters from above, from here on |

A pattern cannot look ahead or behind, or back at what a group found. Such a pattern is refused before the query runs. In place of `(?!…)` add a second condition with `NOT`.

## Membership from a subsearch

`field IN [ … ]` runs the search in the brackets first, and finds the records whose value is in its answer.

{% code title="Windows Data View | System errors on hosts where an application crashed" %}
```strikeql
metadata.log_source = "System" AND severity_id IN (4, 5)
  AND device.hostname IN [
      metadata.log_source = "Application" AND metadata.event_code = 1000
      | stats count by device.hostname
    ]
```
{% endcode %}

* The answer has a column with the name of the field, or exactly one column. Anything else is refused.
* Capitals do not matter, as in every search.
* The number of values has no limit. A search that finds none makes the condition false.
* What your role may not see is hidden from the search in the brackets too.

## Membership from a lookup

`field IN lookup("table")` finds values that stand in the first column of a lookup table. `lookup("table", "column")` takes another column. Capitals do not matter.

{% code title="Windows Data View | changes to a LAPS password attribute in the directory" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = 5136 AND unmapped.EventData.AttributeLDAPDisplayName IN lookup("windows_laps_password_properties", "laps_password_attribute")
| stats count by device.hostname, unmapped.EventData.ObjectDN
```
{% endcode %}

Use the [lookup](../commands/lookup.md) command to add columns of the table to your rows.

## Two fields

Behind a pipe the right side can be a field too. Both values come from the record, so capitals matter.

{% code title="Windows Data View | accounts that changed themselves" %}
```strikeql
metadata.log_source = "Security" AND user.name = * AND actor.user.name = *
| where lower(user.name) = lower(actor.user.name)
| stats count by user.name, metadata.event_code
```
{% endcode %}

`LIKE`, `=~` and `!~` take a written pattern and no field.

## Other ways to write it

| Instead of | Write |
| --- | --- |
| `&&`, `\|\|`, `!` | `AND`, `OR`, `NOT` |
| `<>` | `!=` |
| `IN` with one value and no brackets | `field = "one value"` |
| A number behind a comparison with `OR`, such as 200 or 404 | `status_code IN (200, 404)` |
| `user.name = null` | `NOT user.name = *`, or `isnull(user.name)` behind a pipe |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| `IN` finds nothing, and a note says that no record has the field | A word without quotes beside `IN` is a field | Put the text in quotes: `"denied" IN message` |
| `>` finds too little, and a note counts values that were not compared | The field holds texts that are no plain numbers, such as `5.50` or `10 MB` | Take the number out first, for example with [rex](../commands/rex.md) |
| A regular expression is refused | It looks ahead or behind, or a bracket has no end | Read the message: it marks the place |
| The subsearch is refused because it has several columns | No column has the name of the field | Name one column at its end, with `fields device.hostname` |

## Next steps

* [Boolean logic](boolean-logic.md)
* [Values and quoting](values-and-quoting.md)
* [Expressions](expressions.md)
* [lookup](../commands/lookup.md)
