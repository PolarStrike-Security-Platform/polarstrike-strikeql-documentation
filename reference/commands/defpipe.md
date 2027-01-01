---
description: "Define a command of your own from other commands with the StrikeQL defpipe command."
tags: [StrikeQL, Commands, defpipe]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# defpipe

`defpipe` gives a name to one or more commands. You then use the name as a command, as often as you like in the same query.

## Syntax

{% code title="Syntax | the defpipe command, and the command it defines" %}
```text
| defpipe <name>(<parameter> [, <parameter> ...]) = [ <command> | <command> ... ]
| <name>(<value> [, <value> ...])
```
{% endcode %}

* A parameter stands for one whole value or one whole name of a field. `f.name` or a part of a text cannot be made from it.
* You give as many values as the definition has parameters. A name with a space stands in quotes.
* A command of your own can use others of your own, but not itself.

## Examples

{% code title="Windows Data View | a list of the ten most frequent values, for any field" %}
```strikeql
metadata.log_source = "System"
| defpipe top_ten(f) = [
    stats count AS events by f
    | sort -events
    | head 10
  ]
| top_ten(metadata.log_provider)
```
{% endcode %}

{% code title="Windows Data View | two reports with one definition" %}
```strikeql
metadata.log_source = "Application"
| defpipe top_three(f) = [
    top 3 f
    | rename f AS value
  ]
| top_three(metadata.log_provider)
| append [
    metadata.log_source = "Application"
    | defpipe top_three(f) = [
        top 3 f
        | rename f AS value
      ]
    | top_three(metadata.event_code)
  ]
```
{% endcode %}

To use the same commands in many queries, save them as a [macro](../syntax/macros.md) in a pack.

## Next steps

* [let](let.md)
* [Macros](../syntax/macros.md)
* [Pipelines](../syntax/pipelines.md)
