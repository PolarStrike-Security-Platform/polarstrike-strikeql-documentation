---
description: "Give columns another name with the StrikeQL rename command."
tags: [StrikeQL, Commands, rename]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# rename

`rename` gives a column another name.

## Syntax

{% code title="Syntax | the rename command" %}
```text
| rename <field> AS <name> [, <field> AS <name> ...]
```
{% endcode %}

* A name with a space stands in quotes, on both sides: `rename "Event ID" AS event_id`.
* When there is a column with the new name already, the renamed one takes its place.
* From here on only the new name works.

## Examples

{% code title="Windows Data View | titles for a report" %}
```strikeql
metadata.log_source = "System" AND metadata.event_code = 7040
| stats count AS changes by win_service.name, win_service.service_start_type
| sort -changes
| rename win_service.name AS "Service", win_service.service_start_type AS "New start type", changes AS "Changes"
```
{% endcode %}

{% code title="Windows Data View | a plain name for a field with a space, to calculate with it" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Defender/Operational"
| rename "unmapped.EventData.Product Name" AS product
| eval product = lower(product)
| stats count by product
```
{% endcode %}

Give titles with spaces in the last command. In `where` and `eval` a text in quotes is a value and no column.

## Next steps

* [fields](fields.md)
* [eval](eval.md)
* [Quoted field names](../syntax/values-and-quoting.md#quoted-field-names)
