---
description: "Compare vectors row by row in StrikeQL with cosine_sim, dot_product and l2_distance."
tags: [StrikeQL, Functions, Vector]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Vector functions

A vector is a list of numbers that stands for the meaning of a text or a picture. These functions say how near two vectors are. To find the nearest records of an Index, use [retrieve](../commands/retrieve.md).

| Function | What it gives | Nearer is |
| --- | --- | --- |
| `cosine_sim(vector, query)` | The cosine of the angle between them, from -1 to 1 | Larger |
| `dot_product(vector, query)` | The dot product | Larger, for vectors of length 1 |
| `l2_distance(vector, query)` | The distance between the two points | Smaller |

Both vectors need the same number of values. Without that there is no result. You can write a vector as a text: `"[0.12, -0.45, 0.78]"`.

## Example

{% code title="Any Data View | how near are three short vectors to one" %}
```strikeql
| makeresults count=3
| streamstats count AS n
| eval embedding = case(n = 1, "[1, 0, 0]", n = 2, "[0.8, 0.6, 0]", default = "[0, 0, 1]")
| eval similarity = round(cosine_sim(embedding, "[1, 0, 0]"), 3), distance = round(l2_distance(embedding, "[1, 0, 0]"), 3)
| sort -similarity
| fields embedding, similarity, distance
```
{% endcode %}

## Next steps

* [retrieve](../commands/retrieve.md)
* [Math functions](math.md)
