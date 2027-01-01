---
description: "Read values out of JSON in StrikeQL with parse_json, spath, isjson and to_json."
tags: [StrikeQL, Functions, JSON]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Structured data functions

These functions read JSON that stands as a text in a field, and write a value as JSON.

| Function | What it gives | Example |
| --- | --- | --- |
| `parse_json(value)`, `fromjson` | The value that the text holds: an object, a list, a number | `parse_json(unmapped.EventData.Json)` |
| `spath(value, path)` | One value out of a JSON text or an object | `spath(doc, "service.name")` |
| `isjson(value)`, `is_json`, `json_valid` | True when the text is JSON, and no object in it has the same name twice | `isjson(unmapped.EventData.Json)` |
| `to_json(value)`, `tojson` | The value as a JSON text | `to_json(collector.inputs)` |

Fields inside an object need no function: `doc.service.name` leads into it, also behind `parse_json`.

## Paths of spath

| Path | It reads |
| --- | --- |
| `"service.name"` | `name` in `service` |
| `"inputs[0]"` | The first item of a list |
| `"inputs[*].kind"` | The `kind` of every item, as a list |
| `"root['a name']"` | A name with a space |
| `"/inputs/0/kind"` | The same as `inputs[0].kind`, as a JSON Pointer |

## Examples

{% code title="Any Data View | read a JSON text" %}
```strikeql
| makeresults
| eval text = '{"service": {"name": "Spooler", "ports": [135, 445]}}'
| eval doc = parse_json(text)
| eval name = doc.service.name, second_port = spath(text, "service.ports[1]")
| fields name, second_port
```
{% endcode %}

{% code title="Metrics Data View | the kinds of sources of each Node, as JSON" %}
```strikeql
event.action = "node.state"
| eval kinds = to_json(spath(collector, "inputs[*].kind"))
| stats latest(kinds) AS kinds by service.instance
```
{% endcode %}

## Next steps

* [Fields](../fields.md)
* [Multivalue functions](multivalue.md)
* [extract](../commands/extract.md), for pairs such as `user=ana`
