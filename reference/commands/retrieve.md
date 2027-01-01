---
description: "Find the records whose vector is nearest to yours with the StrikeQL retrieve command."
tags: [StrikeQL, Commands, retrieve, Vector search]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# retrieve

`retrieve` finds the records that mean nearly the same as what you ask for. It compares a vector, a list of numbers that stands for the meaning of a text or a picture, with the one that each record holds, and gives the nearest records.

Use it when your records have such vectors, made by an embedding model before they were sent. The vector you ask with has to come from the same model.

## Syntax

{% code title="Syntax | the retrieve command" %}
```text
retrieve field=<field> vector=[<number>, <number>, ...] [k=<n>] [filter=[<filter>]] [rrf_k=<n>] [<words>]
```
{% endcode %}

It stands at the very beginning, in the place of the filter. Commands with `|` can follow.

| Part | Default | What it is |
| --- | --- | --- |
| `field=` | Needed | The field that holds the vectors |
| `vector=[ ]` | Needed | The vector you ask with. At least one of its numbers is not 0 |
| `k=` | 10 | How many records you get |
| `filter=[ ]` | Every record | Which records are compared. Write it as in front of a pipe |
| `<words>` | | Words that the records should have as well. They leave no record out. They bring those with the words further to the front |
| `rrf_k=` | 60 | How much the first places count when you give words. The smaller it is, the more they count |

Every vector is compared, so the answer is exact.

## What it gives

Whole records, the best one first, with these columns:

| Column | What it holds |
| --- | --- |
| `score` | What the records are ordered by |
| `vector_score` | How near the record is: 1 points the same way, 0 has nothing in common, -1 points the other way |
| `vector_rank` | Its place by nearness |
| `keyword_rank` | Its place by the words. Only when you give words, and empty for a record without them |

* A record without a vector in this field is not in the answer. Neither is one whose vector has another length, and a note says how many there were.
* To leave records out, write a `filter=[ ]`. Words alone only change the order.

## Examples

The vectors here are short, so that you can read them. Yours have as many numbers as your model gives.

{% code title="Any Data View | the ten nearest records" %}
```strikeql
retrieve field=embedding vector=[0.0123, -0.0456, 0.0789]
| fields score, message
```
{% endcode %}

{% code title="Any Data View | only some records, and those with certain words first" %}
```strikeql
retrieve field=embedding vector=[0.0123, -0.0456, 0.0789] k=5 filter=[lang = "en"] outage Zurich
| fields score, vector_rank, keyword_rank, message
```
{% endcode %}

{% code title="Any Data View | only what is really near" %}
```strikeql
retrieve field=embedding vector=[0.0123, -0.0456, 0.0789] k=50
| where vector_score >= 0.8
| fields vector_score, message
```
{% endcode %}

To compare vectors that you have in a table already, use the [vector functions](../functions/vector.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No record can be near to this vector | All its numbers are 0, or one is far too large | Take the vector as your model gave it |
| A note that vectors have another length | They come from another model | Ask with a vector of the model that made them |
| No records | No record in the time range has a vector in this field | Look at a record, and choose a longer range |
| A message that retrieve cannot stand here | A Detection Rule that goes on with new records, a deletion or a limit needs a filter that stays the same for each record | Write a filter |

## Next steps

* [Vector functions](../functions/vector.md)
* [Search](../syntax/search.md)
* [Sources](../syntax/sources.md)
