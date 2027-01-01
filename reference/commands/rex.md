---
description: "Take values out of a text with a regular expression with the StrikeQL rex command."
tags: [StrikeQL, Commands, rex]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# rex

`rex` takes values out of a text with a regular expression. Each group with a name becomes a column.

## Syntax

{% code title="Syntax | the rex command" %}
```text
| rex field=<field> /<pattern with (?<name>...)>/
```
{% endcode %}

| Part | What it is |
| --- | --- |
| `field=` | The field with the text |
| The pattern | A [regular expression](../syntax/operators.md#regular-expressions) with at least one group `(?<name>…)`. The name becomes the column |

## What it gives

* The pattern is found anywhere in the text. The first place that fits counts.
* Capitals do not matter. `CASE(/…/)` makes them matter.
* A row whose text does not fit stays as it is.
* A text that is a number works as one in the commands behind it.

Between slashes a backslash is written once, and a slash is `\/`. In quotes every backslash is written twice.

## Examples

{% code title="Windows Data View | why requests to WMI failed" %}
```strikeql
metadata.log_source = "Microsoft-Windows-WMI-Activity/Operational" AND metadata.event_code = 5858
| rex field=raw_data /<ResultCode>(?<result_code>[^<]+)<\/ResultCode>/
| stats count AS failures by result_code
| sort -failures
```
{% endcode %}

{% code title="Windows Data View | which programs start PowerShell, and its version" %}
```strikeql
metadata.log_source = "Windows PowerShell" AND metadata.event_code = 400
| rex field=unmapped.EventData.details /HostName=(?<host_name>\S+)/
| rex field=unmapped.EventData.details /EngineVersion=(?<version>\S+)/
| stats count AS starts by host_name, version
```
{% endcode %}

{% code title="Windows Data View | the name of the program behind the last backslash" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND metadata.event_code = 2097
| rex field=unmapped.EventData.ApplicationPath /\\(?<program>[^\\]+\.exe)$/
| stats count AS rules by program
| sort -rules
```
{% endcode %}

## Next steps

* [grok](grok.md), with names for addresses and numbers
* [dissect](dissect.md), for a text whose form never changes
* [regex](regex.md), to keep the rows that fit
