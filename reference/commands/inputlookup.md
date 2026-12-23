---
description: "Read the rows of a lookup table with the StrikeQL inputlookup command."
tags: [StrikeQL, Commands, inputlookup]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# inputlookup

`inputlookup` replaces the current rows with the rows of a lookup table. Use it to read or check what a lookup holds, or to start a pipeline from reference data.

## Syntax

{% code title="Syntax | the inputlookup command" %}
```strikeql
| inputlookup <table>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<table>` | Yes | One lookup table name |

## How it works

* The columns are the table's key column and its other columns, with their types.
* The rows come sorted by the key.
* `inputlookup` is a normal stage, so it comes after the first stage. Write `*` there. It drops the rows of the stages before it.

## Examples

{% code title="Any Data View | read the LAPS password attribute table" %}
```strikeql
*
| inputlookup windows_laps_password_properties
```
{% endcode %}

{% code title="Any Data View | the rule exceptions operators added to the Windows pack" %}
```strikeql
*
| inputlookup windows_security_ingest_rule_exceptions
| where lower(excluded) = "true"
| fields tuning_key
```
{% endcode %}

## Next steps

* [lookup](lookup.md)
* [outputlookup](outputlookup.md)
