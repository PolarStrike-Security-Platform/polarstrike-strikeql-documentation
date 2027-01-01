---
description: "Look up what StrikeQL tells you about a query: mistakes that stop it, questions it asks, and notes beside the answer, each with what to do."
tags: [StrikeQL, Errors, Reference]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Messages

StrikeQL says in one sentence what it has to say, and marks the place in the query. There are three kinds:

| Kind | What it means |
| --- | --- |
| **Error** | The query cannot run. The sentence names a way out |
| **Warning** | The query runs, and something looks like a mistake. Before a rule or a panel is saved with it, you confirm it |
| **Note** | The query runs. The note tells how it was read, or what the answer leaves out |

The editor shows errors and warnings while you type, each with its line and column. Notes that need the records stand beside the answer.

Most sentences name the corrected query, so you can copy it from there. The tables below list the common ones by topic.

## Words and operators

| You wrote | You read | What to do |
| --- | --- | --- |
| `error or warning` | or is searched as a word. Did you mean OR? | Write `OR`, or leave it when you mean the word |
| `user=admin or user=root` | or stands beside a comparison, a bracket or an operator. | Write `OR`, or `"or"` for the word |
| `a = 1 && b = 2` | && is not an operator. Did you mean AND? | Write `AND` |
| `a <> 1` | <> is not an operator. Did you mean !=? | Write `!=` |
| `error OR` | OR needs something behind it. | Write the other side, or `"OR"` for the word |
| `error OR warn host=web01` | Words side by side belong together before OR. | Put brackets around what belongs together |
| `status = 200 OR 404` | 404 alone is searched in every field. | Write `status IN (200, 404)` |
| `port IN 443` | 443 is one value. | Write `port = 443` |
| `message ~ denied` | ~ is not an operator. | Write `message:denied` |
| `size > 1*` | A wildcard has no order. | Write one exact value |
| `-debug error` | A - before a word is not an operator. | Write `NOT debug error` |

## Quotes, backslashes and brackets

| You wrote | You read | What to do |
| --- | --- | --- |
| `"ana` | The text begins with " and does not end. | Add the closing quote |
| `O'Brien` | ' begins a text. To search the whole write "O'Brien". | Put the whole name in quotes |
| `"C:\Windows"` | \W means nothing inside quotes. | Write each backslash twice: `"C:\\Windows"` |
| `"C:\temp"` | \t would be a tab here. | The same: `"C:\\temp"` |
| `message:12:30:05` | A value with a : in it stands in quotes. | `message:"12:30:05"` |
| `http://example.com/a` | An address with : and // stands in quotes. | `"http://example.com/a"` |
| `(error OR warn` | This ( has no end. | Add the closing bracket |
| `error)` | This ) has no beginning. | Take it out, or add the opening bracket |
| `user =~ /abc` | The pattern begins with / and does not end. | Add the closing `/` |

## Fields

| You wrote | You read | What to do |
| --- | --- | --- |
| A name that no record has | No record has a field usr. Did you mean user? | Take the suggested name. The list of fields in **Discover** shows all names |
| `content-type = json` | A bare name has no sign -. | `content?type = json` in the filter |
| `"user name" = ana` | "user name" is a text. | `user?name = ana` in the filter |
| `` `user name` `` | ` calls a macro. | `user?name` in the filter, `"user name"` where a command takes a name |
| `_foo = 1` | _foo is not one of the fields that every record has. | `?foo = 1` for a field `_foo` of the sender |
| `_time.* = 1` | No pattern goes over _time. | Name the field without `*` and `?`. Only behind `_labels.` a pattern can stand |
| `files[0].tags[1] = a` | Before the first pipe one place such as [0] can stand in a name, and no [*] right before it. | `where files[0].tags[1] = "a"` behind a pipe |
| `sort dc(user)` | A column with brackets in its name stands in quotes. | `sort "dc(user)"`, or name the column with `AS` |
| `eval _x = 1` | Names that begin with _ are kept for the fields that every record has. | Choose a name without the `_` |

## Commands and functions

The commands stand here without the `|` in front of them.

| You wrote | You read | What to do |
| --- | --- | --- |
| `haed 5` | There is no command haed. Did you mean head? | Take the suggested name |
| `search user=ana` | There is no command search. Write where. | Names of other languages are answered with the one of StrikeQL |
| `error \|` | Behind this \| stands no command. | Write one, or take the `\|` out |
| `head` | The search ends too early. Here can stand a number. | Write how many rows |
| `stats count host` | host cannot stand here. Here can stand by, as, a comma or a pipe. | `stats count by host` |
| `where lowr(user) = "a"` | There is no function lowr. Did you mean lower? | Take the suggested name |
| `where match(user)` | match takes 2 values in the brackets. Here stands 1. | See the page of the [function](functions/README.md) |
| `where sum(a) > 1` | sum counts over many rows. It stands behind stats, not in a calculation. | `stats sum(a) AS total`, then `where total > 1` |
| `stats sum(a * 2)` | In the brackets of sum stands a field. | Calculate first: `eval x = a * 2`, then `stats sum(x)` |
| `stats lower(user)` | lower works on one row. | Calculate first with `eval` |
| `explain \| head 1` | explain shows how the whole search would run, so nothing stands behind it. | Put `explain` at the end |
| `defagg f(v) = max(v) - v` | v has another value in every row, and here stands one for many rows. | Put the field in a function: `max(v) - min(v)` |

## Conditions behind a pipe

| You wrote | You read | What to do |
| --- | --- | --- |
| `where message:denied` | Behind a pipe a text stands in quotes. | `where message:"denied"` |
| `where user = ana` | No record has a field ana. A text stands in double quotes. | `where user = "ana"` |
| `where a b` | Between a and b stands no operator. | Write `AND` or a comparison |
| `where x = null` | Nothing is equal to null. | `where isnull(x)` |
| `where 1 < a < 5` | Two comparisons are joined with AND. | `where 1 < a AND a < 5` |
| `where size > 10MB` | 10MB is no number and no length of time. | `where size > 10000000` |
| `where now() - _time > 300` | now() - _time is a length of time, and 300 has no unit. | `where now() - _time > 300s` |
| `is_internal_ip(src_ip)` in the filter | Functions stand behind a pipe. | Behind a pipe: `where is_internal_ip(src_ip)` |

## Time

| You see | What to do |
| --- | --- |
| Days and times without a zone are UTC. | Nothing, when UTC is right. Else write `_zone = "Europe/Zurich"` at the beginning |
| A message about a capital `M` | Write `m` for minutes or `mon` for months |
| latest is not after earliest at this moment, so nothing can match. | Correct the two ends of the range |
| A time range holds for the whole search. It cannot stand behind OR, NOT or in brackets. | Use a condition on `_time` in that place |
| There is no zone with this name. | Write it like `"America/New_York"` or `"+01:00"` |
| Rows have no time, and were left out. | `timechart`, `transaction` and `sequence` go by the time of the rows. Keep `_time` in the commands before them |

## Notes beside the answer

| You read | What it means |
| --- | --- |
| No record has a field usr, so its column is empty. | The rows are right, one column is empty. Correct its name |
| 1,204 values of price are texts that are no plain numbers, and were not compared. | A comparison or a sum passed over them. Take the number out first, for example with [rex](commands/rex.md) |
| 3 groups differ only in capitals, such as Admin and admin. | `by lower(user)` puts them together |
| port holds numbers. "https" is no number, so nothing can match. | The value does not fit the field |
| No message is exactly error. For the word inside write message:error. | `=` compares the whole value |
| user.* is 14 fields. | So many fields fit the name with the wildcard |
| 3 calculations divided by zero and gave nothing. | These rows have no value in the new column |
| In the table admins 2 rows stand behind another one with the same key. | The last row of the lookup table is taken |
| An Indexer did not answer. | The answer lacks the records that this Indexer holds. Look at its state under **Infrastructure**, **Indexers** |

## Reading, writing and places in Atlas

| You read | What to do |
| --- | --- |
| None of your roles may read these Indexes. | Ask an administrator to add your role in the [Indexer Policy](/docs/atlas/data-management/indexers.md) |
| One search reads the Indexes of one technology. | Write one search for each. See [Sources](syntax/sources.md#indexes-of-other-technologies) |
| The time range is set beside this search. | Take `earliest=` and `latest=` out of the main query |
| Here a search only reads. | Take `collect` or `outputlookup` out. Rules, dashboards, saved searches, hunts, exports and reports do not write |
| A filter is one condition. It has no pipe. | Take the commands out of a filter of a dashboard or a rule |
| This search has a pipe, so its answer is a table and not a list of records. | Run it as a table, or take the commands out |
| A search that writes needs the permission **Manage Indexes** | Ask for it, or take the last command out |

Messages of the Console that are not about the query, such as a service that does not answer, stand in [Error codes of Atlas](/docs/atlas/reference/error-codes.md).

## Next steps

* [Fix queries that are refused or find nothing](../guides/errors-and-limits.md)
* [Write queries in the editor](../guides/query-editor.md)
* [Limits](limits.md)
