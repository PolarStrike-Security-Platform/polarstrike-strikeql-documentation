---
description: "Replace whole values of a column with the StrikeQL replace command."
tags: [StrikeQL, Commands, replace]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# replace

`replace` puts another value in place of one value of a column. To change a part of a text, use the function [replace](../functions/string.md) in `eval`.

## Syntax

{% code title="Syntax | the replace command" %}
```text
| replace <old> WITH <new> IN <field>
```
{% endcode %}

* Both values stand in quotes when they are texts.
* The old value is compared as `=` does: as a whole, without regard to capitals, and with `*` and `?` as wildcards.
* The new value is taken as it is written.

## Examples

{% code title="Windows Data View | the names of Windows for the levels" %}
```strikeql
metadata.log_source = "Application"
| replace "High" WITH "Error" IN severity
| replace "Medium" WITH "Warning" IN severity
| replace "Informational" WITH "Information" IN severity
| stats count by severity
```
{% endcode %}

{% code title="Windows Data View | one name for both logs of PowerShell" %}
```strikeql
metadata.log_source IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational")
| replace "*PowerShell*" WITH "PowerShell" IN metadata.log_source
| stats count by metadata.log_source
```
{% endcode %}

## Next steps

* [eval](eval.md)
* [String functions](../functions/string.md)
* [fillnull](fillnull.md)
