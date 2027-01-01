---
description: "Take values out of a text with named patterns such as an address or a number, with the StrikeQL grok command."
tags: [StrikeQL, Commands, grok]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# grok

`grok` takes values out of a text with patterns that have a name, such as `%{IP}` for an address. Packs use the same patterns.

## Syntax

{% code title="Syntax | the grok command" %}
```text
| grok field=<field> "<pattern>"
```
{% endcode %}

| In the pattern | It means |
| --- | --- |
| `%{IP:source}` | An address, kept in the column `source` |
| `%{INT:port:int}` | A number, kept as a number. `float` and `string` work too |
| `%{WORD}` | A word that must stand there, and is not kept |
| Everything else | A [regular expression](../syntax/operators.md#regular-expressions) |

The pattern is found anywhere in the text. At least one part needs a column. A row whose text does not fit stays as it is.

## Names of patterns

| For | Names |
| --- | --- |
| Words | `WORD`, `NOTSPACE`, `SPACE`, `DATA` (as little as possible), `GREEDYDATA` (as much as possible), `QUOTEDSTRING`, `QS`, `USERNAME`, `USER`, `UUID` |
| Numbers | `INT`, `POSINT`, `NONNEGINT`, `BASE10NUM`, `NUMBER` |
| Network | `IP`, `IPV6`, `HOSTNAME`, `IPORHOST`, `PORT`, `MAC` |
| Paths and mail | `PATH`, `URIPATH`, `URIPARAM`, `URIPATHPARAM`, `URIPROTO`, `URIHOST`, `EMAILLOCALPART`, `EMAILADDRESS` |
| Time | `YEAR`, `MONTHNUM`, `MONTHDAY`, `HOUR`, `MINUTE`, `SECOND`, `TIME` |
| Web | `HTTPVERSION`, and `COMBINEDAPACHELOG` for a whole line of a web server |

`COMBINEDAPACHELOG` makes the columns `client.ip`, `ident`, `auth`, `timestamp`, `http.method`, `url.path`, `http.version`, `http.status`, `http.bytes`, `http.referrer` and `http.user_agent` by itself.

## Examples

{% code title="Any Data View | the parts of a line of a firewall" %}
```strikeql
| makeresults
| eval line = "drop tcp 10.1.2.3:51000 -> 203.0.113.9:443"
| grok field=line "%{WORD:action} %{WORD:protocol} %{IP:source}:%{INT:source_port:int} -> %{IP:target}:%{INT:target_port:int}"
| fields action, protocol, source, source_port, target, target_port
```
{% endcode %}

{% code title="Windows Data View | the first and the last record number of each log" %}
```strikeql
metadata.log_source IN ("System", "Application")
| grok field=raw_data "<EventRecordID>%{INT:number:int}</EventRecordID>"
| stats min(number) AS first_record, max(number) AS last_record, count AS records by metadata.log_source
```
{% endcode %}

## Next steps

* [rex](rex.md)
* [dissect](dissect.md)
* [Operators](../syntax/operators.md#regular-expressions)
