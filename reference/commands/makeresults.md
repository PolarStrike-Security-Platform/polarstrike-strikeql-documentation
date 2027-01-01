---
description: "Make rows to try something out with the StrikeQL makeresults command."
tags: [StrikeQL, Commands, makeresults]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# makeresults

`makeresults` makes rows out of nothing. Use it to try a function or a pattern on a value of your own before you use it on real records.

## Syntax

{% code title="Syntax | the makeresults command" %}
```text
| makeresults [count=<n>]
```
{% endcode %}

It makes one row, or `count=` rows. Each has the one column `_time`, with the moment at which the search began. It usually stands first, without a filter in front.

## Examples

{% code title="Any Data View | try a regular expression" %}
```strikeql
| makeresults
| eval line = "powershell.exe -NoProfile -EncodedCommand SQBFAFgA"
| eval encoded = match(line, /\s-enc(odedcommand)?\s/)
| fields line, encoded
```
{% endcode %}

{% code title="Any Data View | try relative times" %}
```strikeql
| makeresults
| eval today = relative_time(_time, "@d"), a_week_ago = relative_time(_time, "-7d@d")
```
{% endcode %}

{% code title="Any Data View | several rows with numbers" %}
```strikeql
| makeresults count=5
| streamstats count AS n
| eval square = n * n
```
{% endcode %}

## Next steps

* [eval](eval.md)
* [Functions](../functions/README.md)
* [inputlookup](inputlookup.md)
