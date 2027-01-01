---
description: "Keep the rows whose field fits a regular expression with the StrikeQL regex command."
tags: [StrikeQL, Commands, regex]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# regex

`regex` keeps the rows in which a field fits a regular expression. With `!=` it keeps those in which it does not.

## Syntax

{% code title="Syntax | the regex command" %}
```text
| regex <field> = /<pattern>/
| regex <field> != /<pattern>/
```
{% endcode %}

The pattern is found anywhere in the value, and capitals do not matter. See [Regular expressions](../syntax/operators.md#regular-expressions) for what it can hold.

`where <field> =~ /<pattern>/` does the same, and can be combined with other conditions. In the filter, `<field> =~ /<pattern>/` is faster still, because fewer records are read.

## Examples

{% code title="Windows Data View | the names of programs under Program Files" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| regex unmapped.EventData.ApplicationPath = /^C:\\Program Files/
| eval program = lower(replace(unmapped.EventData.ApplicationPath, /^.*\\/, ""))
| stats count by program
```
{% endcode %}

{% code title="Windows Data View | providers outside the kernel" %}
```strikeql
metadata.log_source = "System"
| stats count by metadata.log_provider
| regex metadata.log_provider != /^Microsoft-Windows-Kernel-/
| sort -count
```
{% endcode %}

## Next steps

* [where](where.md)
* [rex](rex.md), to take a part of the text out
* [Operators](../syntax/operators.md#regular-expressions)
