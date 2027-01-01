---
description: "Find out why a StrikeQL query is refused, why it finds nothing or too much, and what to change."
tags: [StrikeQL, Messages, Troubleshooting]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Fix queries that are refused or find nothing

A query can go wrong in two ways. It is refused, and a message says why. Or it runs, and the answer is not what you expected. This page helps with both.

| You want to | Read |
| --- | --- |
| Understand a message | [Read the message](#read-the-message) |
| Mend a query that is refused | [Frequent mistakes](#frequent-mistakes) |
| Know why nothing is found | [The query finds nothing](#the-query-finds-nothing) |
| Know why too much is found | [The query finds too much](#the-query-finds-too-much) |
| Mend a query in a rule or a dashboard | [Refused in a rule or a dashboard](#refused-in-a-rule-or-a-dashboard) |

## Read the message

<figure><picture><source srcset="../.gitbook/assets/strikeql-errors-check-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-errors-check.webp" alt="The large StrikeQL editor in Discover with a Windows path written with one backslash, the message under the editor that names the mistake and where it is, and Run search turned off"></picture><figcaption><p>The message names the mistake and its place.</p></figcaption></figure>

Select **Expand StrikeQL editor** to see the message of the search bar.

1. The editor underlines the place.
2. The message names the line and the column, what is wrong, and mostly what to write in its place.
3. **Run search** stays off until the query can be read.

[Messages](../reference/error-codes.md) lists the frequent ones, each with its remedy.

## Frequent mistakes

| You wrote | What is wrong | Write |
| --- | --- | --- |
| `"C:\Windows"` | A single `\` in quotes | `"C:\\Windows"` |
| A field name with `-` or a space in it | Such a name cannot stand there without quotes | See [Quoted field names](../reference/syntax/values-and-quoting.md#quoted-field-names) |
| `where status = failure` | `failure` is a column here | `where status = "failure"` |
| `stats sum(a * 2)` | A calculation in the brackets | `eval double = a * 2`, and then `stats sum(double)` |
| `timechart count by a, b` | `timechart` takes one field | `bin _time span=1h`, and then `stats count by _time, a, b` |
| `eval x = dc(a)` | `dc` counts over many rows | `eventstats dc(a) AS x` |
| `hed 10` | There is no such command | `head 10` |
| `earliest=-4h` at the beginning | The time range is set beside the query | Choose it there, or ask for a part with `_time > -4h` |

## The query finds nothing

Go through this list from the top:

1. **The time range.** Choose a longer one. Data may come late, or not at all.
2. **The Data View.** Run `*` alone. When it finds nothing either, the data is somewhere else, or your role does not reach it.
3. **The name of the field.** Open a record and read how it is written there. A warning tells you when no record has the field.
4. **The value.** `=` compares the whole value. `metadata.log_provider = "Kernel"` does not find `Microsoft-Windows-Kernel-Power`. Write `"*Kernel*"`.
5. **The conditions.** Take them away one by one. The one that brings records back is the one that was wrong.
6. **The pipeline.** Take commands away from the end. Behind `stats` only its own columns are there.

{% code title="Windows Data View | step 2 and 3 at once: which logs are there, and which fields" %}
```strikeql
*
| stats count, dc(metadata.event_code) AS event_ids by metadata.log_source
```
{% endcode %}

[fieldnames](../reference/commands/fieldnames.md) lists the fields that records have.

## The query finds too much

| Why | What to do |
| --- | --- |
| `a = 1 OR b = 2 c = 3` is read as `a = 1`, or both others | Put brackets around what belongs together |
| `*` and `?` in quotes are wildcards | Write `\*` and `\?` for the signs |
| `NOT user.name = "ana"` also keeps records without a user | Add `user.name = *`, or write `user.name != "ana"` |
| A word is found in a field that you did not think of | Name the field |
| An event ID is used by several programs | Add `metadata.log_source` and `metadata.log_provider` |

## Refused in a rule or a dashboard

| Place | Refused | What to do |
| --- | --- | --- |
| Everything that runs by itself, and every panel, hunt, export and report | `collect` and `outputlookup` | Run them yourself in **Discover** |
| A Detection Rule that is not of the type **Query** | A pipeline | Take it away, or choose **Query** |
| The builder of a dashboard, and every filter | A pipeline, and a time range | Switch to **StrikeQL**, and use the time range of the dashboard |
| A StrikeQL panel | `append`, `appendcols`, `inputlookup`, `makeresults` | Use `lookup` to add columns |
| Everywhere | Indexes of two technologies in one query | Ask one query for each. See [Sources](../reference/syntax/sources.md) |

`collect` and `outputlookup` also need the permission **Manage Indexes**.

## An answer that is not whole

**Something is missing** above an answer means that some records could not be read. The sentence beside it says which. What you see is right, and numbers can be too low. When an Indexer does not answer, see [Indexers](/docs/atlas/data-management/indexers.md).

## Next steps

* [Messages](../reference/error-codes.md)
* [Limits](../reference/limits.md)
* [Keep queries fast](performance.md)
* [Write queries in the editor](query-editor.md)
