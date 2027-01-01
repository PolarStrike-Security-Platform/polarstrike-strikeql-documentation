---
description: "Find threat intelligence indicators in Atlas Telemetry: let Indicator match rules look for all of them, or search for one address, domain, URL or file hash with StrikeQL."
tags: [StrikeQL, Forecast, Atlas, Hunting, Threat intelligence]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Hunt for threat intelligence indicators in Atlas

Atlas compares your Telemetry with the threat intelligence sources that you add, such as Forecast, a TAXII server or a list. **Indicator match** Detection Rules look for all live indicators. To look for one of them, search with StrikeQL.

| You want to | Read |
| --- | --- |
| Know what counts as a match | [What matches](#what-matches) |
| Begin with what was found already | [Begin with an alert](#begin-with-an-alert) |
| Look for one indicator | [Search for an indicator](#search-for-an-indicator) |
| Look at the past again | [Look at the past again](#look-at-the-past-again) |

## Before you begin

* Atlas has a threat intelligence source. See [Match logs against threat intelligence](/docs/atlas/response/threat-intelligence.md).
* You have the permission `discover:read`.
* Your Telemetry has addresses, names of domains, URLs or hashes of files, for example from Sysmon through the Windows pack, or from a firewall.

## What matches

An **Indicator match** rule compares more than the exact text:

| In the event | Matches |
| --- | --- |
| `login.evil.example` in a field with a domain | The indicators `login.evil.example` and `evil.example` |
| `https://evil.example/x?id=1` in a field with a URL | The indicator with this URL, and the domain `evil.example` when the field is compared as **Domain** too |
| `203.0.113.7` in a field with an address | The indicators `203.0.113.7` and `203.0.113.0/24` |
| A SHA-256 hash | The indicator with this hash |

Capitals do not matter, and neither does the safe way to write an address, such as `hxxp://evil[.]example`. See [Match threat intelligence indicators](/docs/atlas/security/detection-rules.md#match-threat-intelligence-indicators).

## Begin with an alert

Open an alert of an **Indicator match** rule under **Alerts**. **Threat intelligence indicator** shows the indicator and every field that held it, with the value and how many events had it. Open its events in **Discover**, and widen the search from there: other hosts, a longer time, other fields.

## Search for an indicator

{% tabs %}
{% tab title="Domain" %}

{% code title="Windows Data View | lookups of a domain and everything below it" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Sysmon/Operational" AND metadata.event_code = 22
  AND dns.question.name IN ("evil.example", "*.evil.example")
| stats count AS lookups, values(device.hostname) AS hosts by dns.question.name
| sort -lookups
```
{% endcode %}

{% endtab %}

{% tab title="Address or network" %}

{% code title="Cisco ASA firewall Data View | connections into a network" %}
```strikeql
asa.message_id IN (302013, 302015, 302020) AND dst_endpoint.ip = 203.0.113.0/24
| stats count AS connections, values(dst_endpoint.port) AS ports by src_endpoint.ip, dst_endpoint.ip
| sort -connections
```
{% endcode %}

{% endtab %}

{% tab title="URL" %}

{% code title="Any Data View | requests for one URL" %}
```strikeql
http_request.url.url_string CONTAINS "evil.example/x?id=1"
| stats count AS requests by src_endpoint.ip, http_request.url.url_string
```
{% endcode %}

{% endtab %}

{% tab title="File hash" %}

{% code title="Windows Data View | processes that were started from one file" %}
```strikeql
metadata.log_provider = "Microsoft-Windows-Sysmon" AND metadata.event_code = 1
  AND unmapped.EventData.Hashes CONTAINS "SHA256=275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f"
| stats count AS starts by device.hostname, process.file.path
```
{% endcode %}

{% endtab %}
{% endtabs %}

When you do not know the field, search for the value alone. An address is found in every field that holds it, in any way of writing it:

{% code title="Everything Data View | an address anywhere" %}
```strikeql
203.0.113.7
| stats count by _index
```
{% endcode %}

{% hint style="info" %}
A `?` in quotes stands for any one sign, so a URL with a `?` can find a little more than you want. `CONTAINS`, `STARTSWITH` and `ENDSWITH` take it as it is, and `\?` does so everywhere.
{% endhint %}

To be told of every hit from now on, do not write a list of values into a rule. Use an **Indicator match** rule: it follows your sources by itself.

Forecast writes StrikeQL for you in two places. **Watch in SIEM** makes a Detection Rule in Atlas from indicators that you choose, switched off until somebody has looked at it. A **Hunt package** brings a hypothesis and its queries, and becomes a planned hunt. See [Use Forecast intelligence in Atlas](/docs/forecast/other-products/atlas.md).

## Look at the past again

Two things look at Telemetry that is there already:

* **Past-data search.** When an indicator becomes live, the rule looks for it in the past once, as many days back as **Search past days** says.
* **Recheck.** For events that reached an Indexer late, open **Indicator searches** of the rule, select **Recheck** and choose a time range.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A subdomain is not found | `=` compares the whole value | Write `IN ("evil.example", "*.evil.example")` |
| A URL finds more than itself | `?` and `*` are wildcards in quotes | Use `CONTAINS`, or write `\?` and `\*` |
| An address of a network is not found | The query names one address | Write the network: `dst_endpoint.ip = 203.0.113.0/24` |
| An event that came late raised no alert | The rule had looked at this time already | Start a **Recheck** |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [StrikeQL across technologies](../products.md)
* [Create a Detection Rule](/docs/atlas/security/detection-rules.md)
