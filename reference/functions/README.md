---
description: "Find every StrikeQL function, its other names and the page that describes it."
tags: [StrikeQL, Functions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Functions

StrikeQL has two kinds of functions:

* **Functions for one row** calculate a value from the values of a row. They stand in `eval`, in `where` and in every other [expression](../syntax/expressions.md).
* **Aggregate functions** calculate one value from many rows. They stand in `stats`, `eventstats`, `streamstats`, `timechart` and `chart`.

The names can be written in any letters. The editor shows what a function takes as soon as you write its bracket.

## Functions for one row

| Group | Functions |
| --- | --- |
| [Conditional](conditional.md) | `if`, `case`, `coalesce`, `nullif`, `isnull` (`is_null`), `isnotnull` (`is_not_null`), `isabsent`, `isnothing`, `in`, `match`, `like` |
| [String](string.md) | `lower`, `upper`, `trim`, `ltrim`, `rtrim`, `substr`, `len`, `replace`, `split`, `strcat`, `urlencode`, `urldecode`, `base64encode`, `base64decode` |
| [Structured data](structured-data.md) | `parse_json` (`fromjson`), `to_json` (`tojson`), `isjson` (`is_json`, `json_valid`), `spath` |
| [Math](math.md) | `abs`, `ceil`, `floor`, `round`, `sqrt`, `pow`, `log`, `ln`, `exp`, `mod`, `floordiv`, `pi` |
| [Conversion](conversion.md) | `tonumber`, `tostring`, `printf`, `tobool`, `totimestamp` (`todatetime`), `typeof` |
| [Time](time.md) | `now`, `strftime`, `strptime`, `relative_time` |
| [Network and hash](network-and-hash.md) | `cidrmatch`, `is_internal_ip`, `isvalidip`, `isipv6`, `ipv4_to_int`, `mask_ip`, `sha256`, `sha1`, `sha512`, `md5`, `entropy` |
| [Multivalue](multivalue.md) | `mvcount`, `mvindex`, `mvjoin`, `mvdedup`, `mvsort`, `mvappend`, `mvrange`, `mvzip`, `mvfind`, `mvfilter`, `mvmap`, `any`, `all` |
| [Vector](vector.md) | `cosine_sim`, `dot_product`, `l2_distance` |

## Aggregate functions

| Group | Functions |
| --- | --- |
| [Aggregate](aggregate.md) | `count` (`c`), `sum`, `avg` (`mean`), `min`, `max`, `range`, `dc` (`distinct_count`), `estdc` (`estcount`, `estdistinct_count`), `median`, `perc<N>` (`p<N>`, `percentile<N>`), `estmedian`, `estperc<N>` (`estp<N>`), `stdev` (`stddev`), `stdevp` (`stddevp`), `var` (`variance`), `varp`, `first`, `last`, `earliest`, `latest`, `mode`, `values`, `list`, `rate`, `increase` |

## What holds for all of them

* A text in the brackets stands in quotes. A word without quotes is a field.
* In the tables, a value in `[ ]` can be left out. You can give it by its name: `round(share, precision = 1)`.
* Without a value to work on, a function for one row gives no value. The same holds when the value does not fit, as in `tonumber("abc")`. `if`, `case`, `coalesce`, `nullif`, `in`, `typeof`, `to_json` and the tests such as `isnull` can work with a missing value.
* Given a list, `lower`, `upper`, `trim`, `ltrim` and `rtrim` change every item.
* Aggregate functions pass over rows without a value.

## Your own functions

[let](../commands/let.md) defines a function for one row, [defagg](../commands/defagg.md) one for `stats`, and [defpipe](../commands/defpipe.md) a command.

## Next steps

* [Expressions](../syntax/expressions.md)
* [eval](../commands/eval.md)
* [stats](../commands/stats.md)
