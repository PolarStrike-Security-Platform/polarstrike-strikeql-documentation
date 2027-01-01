---
description: "Add columns from a lookup table to your rows with the StrikeQL lookup command, and use the owners and departments that Atlas adds by itself."
tags: [StrikeQL, Commands, lookup, Lookups]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# lookup

`lookup` looks a value up in a lookup table and adds the columns of the row it finds. Packs bring lookup tables for what their content needs, and [outputlookup](outputlookup.md) makes your own.

## Syntax

{% code title="Syntax | the lookup command" %}
```text
| lookup <table> <field> [OUTPUT <column> [, <column> ...]]
```
{% endcode %}

| Part | What it is |
| --- | --- |
| `<table>` | The name of the lookup table |
| `<field>` | The field of your rows whose value is looked up in the key column of the table |
| `OUTPUT` | The columns to add. Without it, every column of the table |

## What it gives

* A row without a partner stays as it is.
* A column that is there already takes the value of the table, in the rows that found a partner.
* Capitals do not matter. When the table holds both `Admin` and `admin`, the row with the same spelling is taken.
* When two rows of the table fit equally, the last one is taken, and a note says so.

## Owners and departments

Atlas adds what stands in **Assets and Identities** by itself, as soon as a command behind the pipe names one of these columns:

| Columns | Looked up by |
| --- | --- |
| `asset_host`, `asset_owner`, `asset_criticality`, `asset_environment` | `src_endpoint.ip` |
| `identity_email`, `identity_department`, `identity_privileged`, `identity_criticality` | `actor.user.name` |

Packs can add columns in the same way. Security Platform Essentials does it for the meaning of each event code of the platform.

{% code title="Windows Data View | failed sign-ins by the owner of the source" %}
```strikeql
metadata.log_source = "Security" AND metadata.event_code = 4625
| stats count by src_endpoint.ip, asset_owner, asset_criticality
| sort -count
```
{% endcode %}

{% hint style="info" %}
These columns exist behind the pipe only. In the filter, `asset_owner = "ana"` asks the record itself. Write `| where asset_owner = "ana"`.
{% endhint %}

## Lookup tables of the Windows pack

| Table | Key column | Other columns |
| --- | --- | --- |
| `windows_laps_password_properties` | `property_key` | `laps_password_attribute` |
| `windows_security_ingest_rule_exceptions` | `tuning_key` | `excluded`. Empty until somebody adds an exception to a rule |

## Examples

{% code title="Any Data View | which attributes hold a password of LAPS" %}
```strikeql
| makeresults
| eval property_key = split("ms-mcs-admpwd,mslaps-password,description", ",")
| mvexpand property_key
| lookup windows_laps_password_properties property_key OUTPUT laps_password_attribute
| fields property_key, laps_password_attribute
```
{% endcode %}

{% code title="Windows Data View | leave out the sources with an exception" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Security-Auditing" AND metadata.event_code IN (4625, 4771) AND src_endpoint.ip = *
| stats count AS failures by src_endpoint.ip
| eval tuning_key = strcat("win-password-spray:", src_endpoint.ip)
| lookup windows_security_ingest_rule_exceptions tuning_key OUTPUT excluded
| where NOT excluded = "true"
```
{% endcode %}

To keep only the rows whose value stands in a table, use [IN lookup](../syntax/operators.md#membership-from-a-lookup).

## Next steps

* [inputlookup](inputlookup.md)
* [outputlookup](outputlookup.md)
* [Assets and identities](/docs/atlas/response/assets-and-identities.md)
