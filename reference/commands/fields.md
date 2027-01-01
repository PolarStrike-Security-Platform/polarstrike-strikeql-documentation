---
description: "Keep or remove columns, and put them in order, with the StrikeQL fields command."
tags: [StrikeQL, Commands, fields, table]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# fields

`fields` keeps the columns that you name, in this order. With a `-` in front it removes them and keeps the others. `table` is the same command.

## Syntax

{% code title="Syntax | the fields command" %}
```text
| fields <field> [, <field> ...]
| fields - <field> [, <field> ...]
```
{% endcode %}

* A name can hold wildcards: `fields device.*, metadata.event_code`.
* A name with a space stands in quotes: `fields "Failed sign-ins"`.
* A column that no row has is empty, and a note says so.
* In a list of objects, `fields files.name` gives the names, and `fields - files.name` removes them from every object. One item alone, such as `files[0].name`, can be kept and not removed.

Name the fields you need early in a long pipeline. Only those are read then.

## Examples

{% code title="Windows Data View | the newest updates in a short table" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Microsoft-Windows-WindowsUpdateClient"
| fields _time, device.hostname, metadata.event_code, unmapped.EventData.updateTitle
| sort -_time
| head 20
```
{% endcode %}

{% code title="Windows Data View | everything but the original event" %}
```strikeql
metadata.log_source = "Windows PowerShell"
| fields - raw_data
| head 100
```
{% endcode %}

## Next steps

* [rename](rename.md)
* [fieldnames](fieldnames.md)
* [Fields](../fields.md)
