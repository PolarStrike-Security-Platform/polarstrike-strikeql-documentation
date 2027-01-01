---
description: "Read the rows of a lookup table with the StrikeQL inputlookup command."
tags: [StrikeQL, Commands, inputlookup, Lookups]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# inputlookup

`inputlookup` gives the rows of a lookup table. Use it to see what a table holds, or to begin a query with it.

## Syntax

{% code title="Syntax | the inputlookup command" %}
```text
| inputlookup <table>
```
{% endcode %}

It usually stands first, without a filter in front. Rows that were there before it are gone.

## Examples

{% code title="Any Data View | what a table of the Windows pack holds" %}
```strikeql
| inputlookup windows_laps_password_properties
```
{% endcode %}

{% code title="Any Data View | the exceptions that were added to the rules of the Windows pack" %}
```strikeql
| inputlookup windows_security_ingest_rule_exceptions
| where excluded = "true"
| fields tuning_key
```
{% endcode %}

{% hint style="info" %}
In a dashboard, `inputlookup` is refused, because the filters of the dashboard could not reach its rows. A report of a saved search refuses it too.
{% endhint %}

## Next steps

* [lookup](lookup.md)
* [outputlookup](outputlookup.md)
* [A condition with a lookup table](../syntax/operators.md#membership-from-a-lookup)
