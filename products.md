---
description: "See where Atlas, Forecast and Polaris use StrikeQL, which data each of them reads, and what stays the same everywhere."
tags: [StrikeQL, Technologies, Atlas, Forecast, Polaris]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# StrikeQL across technologies

A StrikeQL query means the same in every technology of the platform. What differs is where you write it, and which data it reads.

| Technology | What you do with StrikeQL | What it reads |
| --- | --- | --- |
| Atlas | Search, build dashboards, write Detection Rules, make reports | `internal`, `metrics`, `audit`, and the Indexes of your packs and of your own |
| Forecast | Search intelligence, collect it, and write Detection Rules for Atlas from indicators | Its own Indexes. The rules read those of Atlas |
| Polaris | Nothing by hand. An investigation writes its queries and shows them to you | The Indexes of Atlas |

## Atlas

| Where | What it takes | Permission |
| --- | --- | --- |
| **Discover** | A whole query | `discover:read` |
| Saved searches | A whole query, and a **Scope filter** if you want one | `logs:read`, and `logs:saved_searches:manage` to change them |
| Dashboards | A filter in the builder, a whole query in a StrikeQL panel | `dashboards:read`, and `dashboards:manage` to change them |
| Detection Rules | A whole query in the type **Query**, a filter in the others | `detection_rules:read`, and `detection_rules:manage` to change them |
| Reports | The queries of a dashboard or of saved searches | `reports:read` |
| Baselines | A filter | `baselines:read` |

Packs bring the events of many makers into the same fields when they arrive, after the Open Cybersecurity Schema Framework (OCSF). So `device.hostname` is the host and `actor.user.name` is the person, whatever wrote the event. What only one maker has stands below `unmapped`, such as `unmapped.EventData.param2`.

Packs also bring [macros](reference/syntax/macros.md) and lookup tables, which work in every query of Atlas. This is the idea of a rule from the Windows pack:

{% code title="Windows Data View | security services that were stopped or disabled" %}
```strikeql
metadata.log_provider = "Service Control Manager"
  AND win_service.name IN ("*Defender*", "*Firewall*", "Sysmon*", "Windows Event Log", "Security Center")
  AND ((metadata.event_code = 7036 AND unmapped.EventData.param2 = "stopped")
    OR (metadata.event_code = 7040 AND win_service.service_start_type = "disabled"))
```
{% endcode %}

## Forecast

* **Discover** in Forecast searches all intelligence records. See [Search intelligence](/docs/forecast/intelligence/search.md).
* **Collection sources** have a **StrikeQL query** that says what they gather.
* **Watch in SIEM** writes a query from the indicators you choose, shows it to you, and makes a Detection Rule of it in Atlas. A domain is looked for with everything below it.

See [Hunt for threat intelligence indicators in Atlas](guides/hunt-forecast-indicators.md).

## Polaris

An investigation of Polaris searches the data of Atlas. Each step keeps the query that it ran and what came back. Copy it into **Discover** to run it yourself, or to go on from there.

## One query, one technology

A query reads the Indexes of one technology. When you ask for those of two in one query, a message names them, and you ask one query for each. See [Sources](reference/syntax/sources.md#indexes-of-other-technologies).

## What stays the same

* The commands, the functions and the messages.
* Your roles. What you may not read is in no answer, also not through a search in `[ ]`.
* The [limits](reference/limits.md).

## Next steps

* [Sources](reference/syntax/sources.md)
* [Fields](reference/fields.md)
* [Discover](/docs/atlas/analytics/discover.md)
* [Create a Detection Rule](/docs/atlas/security/detection-rules.md)
