---
description: "Write StrikeQL in the editor: suggestions for fields, values and commands, the arguments of functions, the messages while you type, and the large editor."
tags: [StrikeQL, Editor, Discover]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Write queries in the editor

Every place that takes StrikeQL has the same editor: **Discover**, Detection Rules, dashboards and saved searches. It suggests what fits, and it says what is wrong before you run anything.

| You want to | Read |
| --- | --- |
| Type a query with suggestions | [Use suggestions](#use-suggestions) |
| See what a function or a command takes | [See the arguments](#see-the-arguments) |
| Find and mend a mistake | [Read the messages](#read-the-messages) |
| Write a long query on several lines | [Use the large editor](#use-the-large-editor) |

## Use suggestions

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-suggestions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-suggestions.webp" alt="The Discover search bar with a partly typed field name and the StrikeQL suggestions list showing the matching field and its type"></picture><figcaption><p>The editor suggests what fits at the cursor.</p></figcaption></figure>

1. **Search query**: start typing. You see the fields of your data, then the values of the field you compare. Behind a `|` you see commands, and in a command the functions and columns that can stand there.
2. **StrikeQL suggestions** is the list. Move with the arrow keys and take one with **Enter** or **Tab**. **Ctrl+Space** opens the list, **Escape** closes it.
3. **Format StrikeQL** puts each command on its own line.
4. **Search** runs the query, as does **Enter**. **Shift+Enter** begins another line. While a search runs, the button reads **Stop**: it ends the search and keeps the records that came.

When you leave a query without running it, **Discover** keeps it. The next time it offers **Restore** and **Discard**.

The editor takes up to 4,096 bytes of text. Near the end it shows how much is used.

## See the arguments

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-signature-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-signature.webp" alt="The Discover search bar with the cursor inside a round function call, and the hint under it that shows the arguments of round and what it returns"></picture><figcaption><p>In the brackets of a function you see what it takes.</p></figcaption></figure>

1. **Search query**: type the name of a function and `(`, such as `round(`.
2. The hint shows what the function takes, where you are in it, and what it gives. For a command it shows how the command is written.

[Functions](../reference/functions/README.md) and [Commands](../reference/commands/README.md) describe every one of them.

## Read the messages

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-check-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-check.webp" alt="The Discover search bar with a misspelled command underlined in red, the Search button turned off, and the button that opens the large editor"></picture><figcaption><p>A query with a mistake cannot run.</p></figcaption></figure>

1. **Search query**: the editor underlines what is wrong.
2. **Search** stays off until the query can be read. Point at it to read why.
3. **Expand StrikeQL editor** opens the large editor with the whole message.

A message says where the mistake is, what is wrong and mostly what to write in its place:

| Kind | What it means |
| --- | --- |
| **Error** | The query cannot run |
| **Warning** | The query runs, and probably does not do what you want, such as a field that no record has |
| **Note** | Something worth knowing, such as the time zone that is used |

A query that writes, with `collect` or `outputlookup`, names the Index or the table before you run it. [Messages](../reference/error-codes.md) lists the frequent ones with the remedy.

## Use the large editor

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-expanded-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-expanded.webp" alt="The large StrikeQL editor open over Discover with a query on three lines, the message under the editor that names a mistake, Run search and the button that closes it"></picture><figcaption><p>The large editor shows a long query on its lines.</p></figcaption></figure>

Select **Expand StrikeQL editor** in the search bar.

1. The editor shows the query with line numbers and underlines the mistake, here `hed`. **Ctrl+Enter** runs the query.
2. The message stands below. Select it to go to the place. When there are several, **All messages** lists them.
3. **Run search** runs the query and closes the editor.
4. **Exit expanded query editor** closes it and keeps your text, as does **Escape**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Checking the query…** at **Search** | The query is being checked | Wait a moment |
| **Correct the query to run it.** | The query has a mistake | Mend the underlined part |
| **The query could not be checked.** | The check got no answer | Select **Retry StrikeQL validation** in the bar |
| A note that fields are missing in the suggestions | Not every Indexer answered | Select the warning sign to load them again. You can type every field yourself |

## Next steps

* [Quickstart](getting-started.md)
* [Fix queries that are refused or find nothing](errors-and-limits.md)
* [Search](../reference/syntax/search.md)
* [Commands](../reference/commands/README.md)
