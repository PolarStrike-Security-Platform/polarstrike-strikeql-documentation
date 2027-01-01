---
description: "Hunt with StrikeQL in Discover, turn a search into a Detection Rule, and write thresholds, chains of events and exceptions that keep alerts useful."
tags: [StrikeQL, Detection Rules, Hunting]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Write Detection Rule and hunting queries

When you hunt, you run a query by hand and look at what it finds. A Detection Rule runs the same kind of query on a schedule and raises an alert for what it finds. Write the query in **Discover** first. When its answer is what you want to be woken for, make a rule of it.

| You want to | Read |
| --- | --- |
| Find what happens too often | [Hunt with a threshold](#hunt-with-a-threshold) |
| Find what happens for the first time, or only on one host | [Hunt for what is rare](#hunt-for-what-is-rare) |
| Find events that follow each other | [Find events in order](#find-events-in-order) |
| Make a rule of a search | [Turn a search into a rule](#turn-a-search-into-a-rule) |
| Write the query of a rule | [Write the rule query](#write-the-rule-query) |
| Keep known activity out | [Leave out known activity](#leave-out-known-activity) |

## Hunt with a threshold

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-threshold-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-threshold.webp" alt="A threshold pipeline in Discover with the Statistics view and the rows of the applications that crashed three times or more, with their faulting modules"></picture><figcaption><p>where keeps the groups over the limit.</p></figcaption></figure>

{% code title="Windows Data View | applications that crashed three times or more on one host" %}
```strikeql
metadata.log_source = "Application" AND metadata.log_provider = "Application Error" AND metadata.event_code = 1000
| stats count AS crashes, values(unmapped.EventData.ModuleName) AS modules by device.hostname, unmapped.EventData.AppName
| where crashes >= 3
| sort -crashes
```
{% endcode %}

1. **Search query**: the filter finds the crashes, `stats` counts them for each host and application, and `where` keeps what is at the limit or over it.
2. **Statistics** shows a row for each of them. In a Detection Rule, each row becomes an alert.
3. The line above the table says how many rows there are.

The rule **Service crash loop** of the Windows pack has the same shape:

{% code title="Windows Data View | services that end again and again" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code IN (7031, 7034)
| stats count AS crashes by device.hostname, win_service.name
| where crashes >= 3
```
{% endcode %}

## Hunt for what is rare

What runs on every host is mostly harmless. What runs on one is worth a look:

{% code title="Windows Data View | services that were seen on one host only" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager" AND metadata.event_code = 7045
| stats dc(device.hostname) AS hosts, values(device.hostname) AS host, earliest(_time) AS first_seen by win_service.name
| where hosts = 1
| sort -first_seen
```
{% endcode %}

To ask for what is on a list, or not on it, take the list from a table or from another search. See [Membership from a subsearch](../reference/syntax/operators.md#membership-from-a-subsearch).

## Find events in order

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-sequence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-sequence.webp" alt="A sequence pipeline in Discover with one row for each completed chain of PowerShell events, with its host, start time, duration and number of stages"></picture><figcaption><p>sequence gives one row for each chain that came to its end.</p></figcaption></figure>

{% code title="Windows Data View | PowerShell starts, loads a provider and runs a script" %}
```strikeql
metadata.log_source IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational") AND metadata.event_code IN (400, 600, 4104, 403)
| sequence BY device.hostname [metadata.event_code = 400] THEN [metadata.event_code = 600] THEN [metadata.event_code = 4104] UNTIL [metadata.event_code = 403] WITHIN 10m
```
{% endcode %}

1. **Search query**: `BY` names what the events share. Each condition in `[ ]` is a step. `UNTIL` breaks a chain, and `WITHIN` is the longest time from the first step to the last.
2. Each row is a chain: the host, `_time` when it began, its `duration` in seconds and the number of `stages`.

When the order does not matter, [transaction](../reference/commands/transaction.md) puts events that lie close together into one row:

{% code title="Windows Data View | ten or more changes to services in one burst" %}
```strikeql
metadata.log_source = "System" AND metadata.log_provider = "Service Control Manager"
| transaction BY device.hostname maxpause=1m
| where eventcount >= 10
| sort -eventcount
```
{% endcode %}

## Turn a search into a rule

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-actions.webp" alt="The Search actions menu open in Discover after a search, with Add to hunt, Save as new saved search and Create Detection Rule among its items"></picture><figcaption><p>Keep a search, or begin a rule with it.</p></figcaption></figure>

Open **Search actions** after a search:

1. **Add to hunt** adds the search, or records from it, to a hunt.
2. **Save as new saved search** keeps the query and its Data View.
3. **Create Detection Rule** opens the editor of rules with the query and its Data View.

See [Run a hunt](/docs/atlas/security/hunts.md) and [Save and reuse searches](/docs/atlas/analytics/saved-searches.md).

## Write the rule query

<figure><picture><source srcset="../.gitbook/assets/strikeql-rule-query-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-rule-query.webp" alt="The Detection logic section of the Create detection rule sheet, with the rule type, a threshold pipeline in the StrikeQL query editor, the Test query button and the Data View the rule reads"></picture><figcaption><p>The editor of rules checks the query while you type.</p></figcaption></figure>

1. **Rule type** decides what the query may be. See the table below.
2. **StrikeQL query**: write it as in **Discover**.
3. **Test query** runs it over the lookback window and says how much it finds.
4. **Scope**: the Data View or the Indexes that the rule reads.

| Rule type | The query | One alert for |
| --- | --- | --- |
| **Query** | A filter | Each record that fits |
| **Query** | A pipeline | Each row that it gives. All columns of the row stand in the alert |
| Every other type | A filter. The type counts and compares by itself, with the fields below the query | What the type says |

What to keep in mind:

* The time range is the **Lookback window** of the rule. Do not write one into the query.
* A rule only reads. `collect` and `outputlookup` are refused.
* One run raises up to **Max alerts per run** alerts, 100 if you change nothing. So let a pipeline end with groups and a threshold, and not with single records.
* A rule that counts raises no alert when records could not be read, because the number could be wrong.

See [Create a Detection Rule](/docs/atlas/security/detection-rules.md) for the schedule and the settings of alerts.

## Leave out known activity

Too many alerts teach people to look away. Write what you know into the query:

{% code title="Windows Data View | downloads from addresses outside the known update sites" %}
```strikeql
metadata.log_source = "Microsoft-Windows-Bits-Client/Operational" AND metadata.event_code = 59
  AND NOT unmapped.EventData.url IN ("*.microsoft.com*", "*.windowsupdate.com*", "*.windows.com*")
```
{% endcode %}

| To leave out | Write |
| --- | --- |
| One value | `NOT metadata.log_provider = "EventLog"` |
| Several | `NOT win_service.name IN ("Windows Update", "Print Spooler")` |
| A pattern | `NOT unmapped.EventData.url = "*.example.com*"` |
| A list that others keep | `NOT device.hostname IN lookup("test_hosts")` |

When a pipeline raises too many alerts, raise the threshold, or name one more field behind `by`.

A rule can also have exceptions that you add from its alerts, and the query stays as it is. See [Tune Detection Rules](/docs/atlas/security/detection-rule-tuning.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The editor says that a rule only reads | The query ends with `collect` or `outputlookup` | Take the command away |
| The editor asks for a filter without a pipeline | The rule type counts by itself | Take the pipeline away, or choose **Query** |
| No alert, and runs that failed | Records could not be read | Look whether the Indexers answer. See [Monitor and manage Detection Rules](/docs/atlas/security/monitor-detection-rules.md) |
| No alert, and the query finds something in **Discover** | The rule reads a shorter time than you did | Compare the **Lookback window** with your time range |

## Next steps

* [Hunt for threat intelligence indicators in Atlas](hunt-forecast-indicators.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Create a Detection Rule](/docs/atlas/security/detection-rules.md)
* [Fix queries that are refused or find nothing](errors-and-limits.md)
