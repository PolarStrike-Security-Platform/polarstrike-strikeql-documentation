---
description: "Add the country of an IP address with the StrikeQL iplocation command."
tags: [StrikeQL, Commands, iplocation]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# iplocation

`iplocation` adds the country of an address to each row.

## Syntax

{% code title="Syntax | the iplocation command" %}
```text
| iplocation <field> [prefix="<text>"]
```
{% endcode %}

`prefix=` stands in front of the names of the new columns. Use it when a query looks up two addresses.

## What it gives

| Column | What it holds |
| --- | --- |
| `country_iso` | The ISO code of the country |
| `country_a2` | Its code of two letters |
| `country_name` | Its name |

An address that belongs to no country, such as `10.20.30.40`, leaves the row as it is.

## Examples

{% code title="Any Data View | the countries of three addresses" %}
```strikeql
| makeresults
| eval address = split("81.2.69.142,216.160.83.56,10.20.30.40", ",")
| mvexpand address
| iplocation address
| fields address, country_a2, country_name
```
{% endcode %}

{% code title="Windows Data View | sign-ins from outside, by country" %}
```strikeql
metadata.event_code = 4624 AND src_endpoint.ip = *
| where NOT is_internal_ip(src_endpoint.ip)
| iplocation src_endpoint.ip prefix="from_"
| stats count, dc(user.name) AS users by from_country_name
| sort -count
```
{% endcode %}

## Next steps

* [lookup](lookup.md)
* [Network and hash functions](../functions/network-and-hash.md)
* [mvexpand](mvexpand.md)
