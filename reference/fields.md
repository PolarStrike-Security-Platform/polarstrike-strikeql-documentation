---
description: "Name fields in StrikeQL: paths, lists, several fields at once, the fields that every record has, and what Atlas and the Windows pack write."
tags: [StrikeQL, Fields, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Fields

A record is a set of fields with values. Most fields come from the event itself, as the pack or the source wrote them. A few stand in every record, and their names begin with `_`.

**Discover** lists the fields of the chosen Data View, and the editor suggests them while you type. To list them in a query, use [fieldnames](commands/fieldnames.md).

## Write the name of a field

| You write | It is |
| --- | --- |
| `severity_id` | A field |
| `unmapped.EventData.param1` | `param1` in `EventData` in `unmapped` |
| `collector.inputs[0].kind` | The `kind` of the first item of a list |
| `collector.inputs[*].kind` | The `kind` of every item. `collector.inputs.kind` is the same |
| `collector.inputs[0].*` | Every field of the first item |
| `"Event ID"` | A name with a space, where a command expects a name |
| `Event?ID` | The same name in the filter. `?` stands for one sign |

* Capitals do not matter: `Device.Hostname` and `device.hostname` are the same field.
* Letters of every script are allowed.
* A name with a space or a `-`, or with a digit at the beginning of one of its parts, such as `disk.2nd`, stands in quotes. See [Quoted field names](syntax/values-and-quoting.md#quoted-field-names).
* A field that a record does not have is no mistake. When no record of the chosen Indexes has it, a note beside the answer says so, with a similar name if there is one.

{% code title="Windows Data View | a name with a space" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Windows Defender/Operational"
| stats count by "unmapped.EventData.Product Name", metadata.event_code
```
{% endcode %}

## Several fields at once

A wildcard in a name stands for every field that fits. In the filter, one of them must match.

{% code title="Windows Data View | an address in any field of the source or the destination" %}
```strikeql
src_endpoint.* = 10.0.0.0/8 OR dst_endpoint.* = 10.0.0.0/8
```
{% endcode %}

{% code title="Everything Data View | records with a field whose name holds password" %}
```strikeql
*password* = *
| fieldnames *password*
```
{% endcode %}

The commands `fields`, `table`, `fillnull`, `foreach` and `fieldnames` take such names too: `fields device.*, metadata.event_code`.

## Fields that every record has

| Field | What it holds |
| --- | --- |
| `_time` | When the event happened. The time range goes by it |
| `_arrived` | When the record was stored |
| `_index` | The Index that holds the record |
| `_id` | The name of this one record. It is the same wherever you see the record |
| `_raw` | The original event, when the source keeps it |
| `_sender` | Who sent the record, by its certificate |
| `_labels` | What the sender wrote beside the record, such as `_labels.node_id` |
| `_notes` | What was unusual when the record was stored: `_notes.note` and `_notes.reason` |
| `_tenant` | The tenant that the record belongs to |
| `_key`, `_rev` | The key of the record and the number of its version, in an Index whose records can change |

`_key` can be shown with `fields` and not searched: ask for the fields that the key is made of. Every other name that begins with `_` belongs to the sender and stands in quotes: `rename "_SYSTEMD_UNIT" AS unit`, or `?SYSTEMD_UNIT = "sshd*"` in the filter.

Useful labels of records that a Node sent:

| Label | What it holds |
| --- | --- |
| `_labels.node_id` | The Node that sent it |
| `_labels.data_stream` | The kind of the records, such as `web.access` |
| `_labels.input_kind`, `_labels.source_id` | The kind of the source, and which one it is |
| `_labels.host` | The host that the records come from, when the source names it. `host` alone finds it too, where a record has no field `host` |

Behind `_labels.` a pattern goes over the names of the labels: `_labels.*_id = *`. In the filter a `?` stands for a space or another sign in the name of a label, `_labels.data?center = "berlin"`. In a command the name stands in quotes: `fields "_labels.data-center"`.

{% code title="Everything Data View | records per Index and Node" %}
```strikeql
_labels.node_id = *
| stats count, latest(_time) AS last_record by _index, _labels.node_id
| sort -count
```
{% endcode %}

## Columns that commands make

| Column | Made by |
| --- | --- |
| `count`, `percent` | `top`, `rare` |
| `_time`, `duration`, `eventcount` | `transaction` |
| `_time`, `duration`, `stages` | `sequence` |
| `_time` | `timechart`, as the beginning of each span |
| `field`, `count`, `nothing`, `kinds` | `fieldnames` |
| `country_iso`, `country_a2`, `country_name` | `iplocation` |
| `score`, `vector_score`, `vector_rank`, `keyword_rank` | `retrieve` |

A column that you name yourself does not begin with `_`, except `_time` and `_raw`.

## Fields of the Windows pack

The Windows pack writes the attributes of OCSF, which read the same for every technology. What OCSF has no attribute for stands below `unmapped`, as the event wrote it.

| Group | Fields |
| --- | --- |
| The event | `metadata.log_source` (the Windows log), `metadata.event_code` (the event ID), `metadata.log_provider` (who wrote it), `metadata.original_event_uid` (the record number), `severity_id`, `severity` |
| What it means | `class_name`, `activity_name`, `status`, `message` |
| Its own values | `unmapped.EventData.*`, such as `unmapped.EventData.param2` and `unmapped.EventData.url`, and `unmapped.UserData.*` |
| Host and accounts | `device.hostname`, `actor.user.name`, `actor.user.uid`, `user.name`, `user.domain`, `src_endpoint.ip` |
| Programs, services and scripts | `process.file.path`, `process.cmd_line`, `actor.process.file.path`, `win_service.name`, `win_service.service_start_type`, `script.script_content` |
| The original | `raw_data`, the event as Windows wrote it, when the source keeps it |

## Fields of the platform

The Data Views **Platform Logs**, **Metrics** and **Audit** hold what the platform writes about itself. Every record has `event.code`, `event.action`, `event.kind`, `service.name`, `severity` and `message`. Security Platform Essentials adds the meaning of each code and what to do. See [Records of the platform](/docs/platform/reference/platform-records.md).

| Records | Index | Useful fields |
| --- | --- | --- |
| `event.action = "node.load"`, `"indexer.load"` or `"control_plane.load"`, every minute | `metrics` | `service.instance`, `host.cpu_percent`, `host.memory_percent`, `host.disk_bytes`, `host.disk_total_bytes`. For an Indexer also `storage.used_percent`, `storage.left_bytes` |
| `event.action = "node.state"`, `"indexer.state"` or `"control_plane.state"`, on a change and every hour | `metrics` | Names, versions, settings and limits, such as `collector.inputs[*].kind` |
| `event.kind = "log"` | `internal` | `event.outcome`, `event_meaning`, `event_what_to_do` |
| `event.kind = "audit"` | `audit` | `event.outcome`, `actor.name`, `target.id` |

{% code title="Metrics Data View | records per kind" %}
```strikeql
*
| stats count by event.action
| sort -count
```
{% endcode %}

## Other names for a field

A pack or an administrator can give a field more names. `user` can then stand for `actor.user.name` or `user.name`, whichever a record has. The query is written with the one name, and finds them all.

## Hidden fields

Your role can hide fields from you. For your searches a hidden field does not exist: no word, name or pattern finds it, and it is in no result.

## Next steps

* [Values and quoting](syntax/values-and-quoting.md)
* [Data types](data-types.md)
* [fieldnames](commands/fieldnames.md)
* [Time ranges](syntax/time-ranges.md)
