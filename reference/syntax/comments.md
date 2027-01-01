---
description: "Write notes inside a StrikeQL query, between three backticks."
tags: [StrikeQL, Syntax, Comments]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Comments

A comment stands between three backticks and three backticks. It can stand between any two words of a query, and it can go over several lines. Use it to tell the next reader of a saved search or a Detection Rule why a condition is there.

{% code title="Windows Data View | a query with comments" %}
````strikeql
``` Programs that crash, one row for each ```
metadata.log_source = "Application" AND metadata.event_code = 1000
| stats count AS crashes by unmapped.EventData.AppName ``` one row per program ```
| sort -crashes
````
{% endcode %}

* A comment changes nothing in the query. It counts as a space.
* Inside quotes, three backticks are part of the text.
* A comment without an end is refused, and the message marks where it began.
* One backtick calls a [macro](macros.md).

To try a query without one of its commands, put the line into a comment:

{% code title="Windows Data View | the last command is switched off" %}
````strikeql
metadata.log_source = "System" AND severity_id IN (4, 5)
| stats count by metadata.log_provider
``` | where count > 10 ```
````
{% endcode %}

## Next steps

* [Macros](macros.md)
* [Pipelines](pipelines.md)
