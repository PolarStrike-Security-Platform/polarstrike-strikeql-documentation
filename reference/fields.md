---
description: "Tell record fields from document fields, write field paths correctly, and know which fields Atlas and the Windows pack produce."
tags: [StrikeQL, Fields, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-18"
---

# Fields

Every field name in a query means one of two things. A **record field** is something the Indexer keeps for every record, such as its time or its Index. A **document field** is a value from the event itself, as the pack or source wrote it.

| Kind | How it is written | Where it comes from |
| --- | --- | --- |
| Record field | One name that starts with `_` or `@`: `_index`, `@timestamp` | The Indexer, for every record |
| Document field | A path such as `metadata.event_code` or `collector.inputs[0]`, or a name in single quotes such as `'event.original'` | The event, as the pack or source parsed it |

**Discover** lists the fields of the selected Data View under **Available fields**, and the editor suggests them as you type. See [Write queries in the editor](../guides/query-editor.md).

## Record fields of Atlas Indexes

Every Atlas Index (`internal`, `metrics`, `audit`, `access`, `alerts`, every pack Index such as `windows`, and the Forecast Indexes) has these record fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `@timestamp` | Time | When the event happened. The time picker, `timechart`, `earliest()` and `latest()` use it. |
| `_ingest_at` | Time | When the Indexer accepted the record |
| `_index` | Text | The Index that holds the record |
| `_message` | Text | The message of the record. Free text searches it. |
| `_severity` | Text | The severity of the record. Free text searches it. |
| `_source_type` | Text | What kind of sender wrote the record, such as `node`, `control_plane`, `indexer` or `collector` |
| `_source_id` | Text | Which sender wrote the record |
| `_node_id` | Text | The Node that sent the record, when a Node sent it |
| `_node_role` | Text | That Node's role, such as `collector` or `gateway` |
| `_realm_id` | Text | The realm that owns the record |
| `_record_id` | Text | The unique identity of the stored record |
| `_document_key`, `_document_revision`, `_document_operation_id`, `_document_created_at`, `_document_modified_at`, `_document_version_sha256` | Text, number and time | The key, revision and history of a record that is stored in versions |

An Index outside Atlas has the same record fields except `@timestamp`, and its time range uses `_ingest_at`. A record field that an Index does not have is refused.

{% code title="Everything Data View | records per Index and sender type" %}
```strikeql
*
| stats count by _index, _source_type
| sort -count
```
{% endcode %}

## Columns that commands create

Some commands create columns that are not stored in the record:

| Column | Created by |
| --- | --- |
| `_time` | `timechart` (start of each time bucket), `makeresults`, `transaction` and `sequence` (start time) |
| `count`, `percent` | `top`, `rare` |
| `duration`, `eventcount` | `transaction` |
| `duration`, `stages` | `sequence` |
| `score`, `vector_score`, `vector_rank`, `keyword_rank` | `retrieve` |
| `country_iso`, `country_a2`, `country_name` | `iplocation` |

`_time` is not a record field. Filter on `@timestamp` or `_ingest_at` instead.

## Document field paths

A document field without quotes follows these rules:

| Step | How it is written | Example |
| --- | --- | --- |
| First key | A letter or `_`, then letters, digits or `_` | `unmapped` |
| Child key | `.` and a key | `unmapped.EventData.param1` |
| List item | `[n]`, counted from 0 | `collector.inputs[0]` |
| Every list item | `[*]` or `.*` | `collector.inputs[*].kind` |
| Child key in quotes | `['key']` | `unmapped.EventData['Product Name']` |

A name that breaks these rules, such as one with `-` or a space, needs single quotes. A name in single quotes on its own is one top-level key, never a path: `'a.b'` is the key `a.b`. See [Values and quoting](syntax/values-and-quoting.md#quoted-field-names).

{% code title="Windows Data View | a key with spaces, written as a quoted child key" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Defender/Operational"
| stats count by unmapped.EventData['Product Name'], metadata.event_code
```
{% endcode %}

## Fields of the Windows pack

The Windows pack writes OCSF 1.10 attributes, which read the same across event types and technologies. What OCSF has no attribute for stays under `unmapped`, as the event wrote it:

| Group | Fields |
| --- | --- |
| Event identity | `metadata.log_source` (the Windows log), `metadata.event_code` (the event ID, as text), `metadata.log_provider` (the event provider), `metadata.original_event_uid` (the record number), `severity_id` and `severity`, `@timestamp` |
| What the event means | `class_name`, `activity_name`, `status`, `message` |
| Event data | `unmapped.EventData.*`, such as `unmapped.EventData.param2` and `unmapped.EventData.url`; `unmapped.UserData.*` |
| Host and accounts | `device.hostname`, `actor.user.name`, `actor.user.uid`, `user.name`, `user.domain`, `src_endpoint.ip` |
| Programs, services and scripts | `process.file.path`, `process.cmd_line`, `actor.process.file.path`, `win_service.name`, `win_service.service_start_type`, `script.script_content` |
| Raw event | `raw_data`, the event as Windows wrote it, when the input keeps original events |

## Fields of the PolarStrike components

The Data Views of Security Platform Essentials hold what the platform writes about itself. Every record has `event.code`, `event.action`, `event.kind` and `service.name`, and Security Platform Essentials adds the name, meaning, cause and what to do of each code when the record is read. See [Records of the platform](/docs/platform/reference/platform-records.md):

| Records | Index | Useful fields |
| --- | --- | --- |
| `event.action = "node.load"`, `"indexer.load"` or `"control_plane.load"`, every minute | `metrics` | `service.instance`, `host.cpu_percent`, `host.memory_percent`, `host.disk_bytes`, `host.disk_total_bytes`; a Node also `pipeline.telemetry_buffered`; an Indexer also `storage.free_bytes`, `storage.indexes`, `ingest.records`, `query.longest_ms`, `query.slow` |
| `event.action = "node.state"`, `"indexer.state"` or `"control_plane.state"`, on a change and every hour | `metrics` | Names, versions, settings and limits, such as `collector.inputs[*].kind` and `storage.free_limit_bytes` |
| `event.kind = "log"` | `internal` | `event.code`, `event.outcome`, `_severity`, `_message`, `event_meaning`, `event_what_to_do` |
| `event.kind = "audit"` | `audit` | `event.code`, `event.action`, `event.outcome`, `actor.name`, `target.id` |

A number that only grows is written twice in a minute record: what was added in that minute under its own name, such as `ingest.records`, and the running total with `_total` behind the name.

{% code title="Metrics Data View | records per kind" %}
```strikeql
*
| stats count by event.action
| sort -count
```
{% endcode %}

## Field aliases

An operator can give the Indexers field aliases: one name that also matches a list of other paths. When a record lacks the field, the Indexer tries the other paths in order. Aliases apply only to document fields without quotes. No aliases exist by default.

## Hidden fields

Your role can hide fields from you. A query that names a field your role cannot read is refused with a message that the field is restricted.

## Next steps

* [Values and quoting](syntax/values-and-quoting.md)
* [Data types](data-types.md)
* [Time ranges](syntax/time-ranges.md)
