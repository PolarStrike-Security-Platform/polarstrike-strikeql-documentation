---
description: "Add columns from a lookup table to each row with the StrikeQL lookup command, and know the lookups Atlas adds on its own."
tags: [StrikeQL, Commands, lookup]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# lookup

`lookup` compares a field of each row with the key column of a lookup table, and adds the table's other columns to the rows that match. Rows without a match stay as they are. Packs bring lookup tables for what their content needs, such as the exceptions of their Detection Rules. What an event means is written when it arrives, so no table names events.

## Syntax

{% code title="Syntax | the lookup command" %}
```strikeql
| lookup <table> <match field> [OUTPUT <column> [, <column> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<table>` | Yes | The name of the lookup table. An unknown table is refused. |
| `<match field>` | Yes | The field of the row to compare with the table's key column |
| `OUTPUT <columns>` | No | The columns to add. Without `OUTPUT`, every column of the table is added. A column the table does not have is refused. |

## How it works

* The match compares the text of the value and ignores letter case.
* On a row that matches, an added column replaces a column with the same name.
* The query reads the table as it is when the query starts.

## Automatic lookups

Atlas tells every Indexer to run two lookups on every search, so that their columns are there without a `lookup` stage. They come from **Assets and Identities**:

| Columns | From the table | Matched on |
| --- | --- | --- |
| `asset_host`, `asset_owner`, `asset_criticality`, `asset_environment` | `assets` | `src_endpoint.ip` |
| `identity_email`, `identity_department`, `identity_privileged`, `identity_criticality` | `identities` | `actor.user.name` |

You can filter, group and sort on these columns in any stage after the first. A row whose value the table does not list gets no values. Packs add no automatic lookups.

## Lookup tables of the Windows pack

| Table | Key column | Other columns |
| --- | --- | --- |
| `windows_laps_password_properties` | `property_key` | `laps_password_attribute` |
| `windows_security_ingest_rule_exceptions` | `tuning_key` | `excluded`. Empty until an operator adds rule exceptions |

## Examples

{% code title="Windows Data View | failed logons by asset owner, from the automatic lookup" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = "4625"
| stats count by src_endpoint.ip, asset_owner, asset_criticality
| sort -count
```
{% endcode %}

{% code title="Windows Data View | leave out the sources an operator excepted from a rule" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code IN ("4625", "4771") AND _exists_:src_endpoint.ip
| stats count AS failures by src_endpoint.ip
| eval tuning_key = strcat("win-password-spray:", src_endpoint.ip)
| eval excluded = "false"
| lookup windows_security_ingest_rule_exceptions tuning_key
| where isnull(excluded) OR lower(excluded) != "true"
```
{% endcode %}

{% code title="Any Data View | which attribute names are LAPS password attributes" %}
```strikeql
*
| makeresults
| eval property_key = mvappend("ms-mcs-admpwd", "mslaps-password", "description")
| mvexpand property_key
| lookup windows_laps_password_properties property_key OUTPUT laps_password_attribute
| fields property_key, laps_password_attribute
```
{% endcode %}

## Next steps

* [inputlookup](inputlookup.md)
* [outputlookup](outputlookup.md)
* [Operators](../syntax/operators.md#membership-from-a-lookup)
