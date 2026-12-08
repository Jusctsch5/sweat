# Todo List - List or Remove User-Level TODO Entries

List, or remove entries from, the single TODO list shared across every project and session.

Arguments: `$ARGUMENTS`

The list lives in `~/.claude/sweat-todos.md`, in the format described in `/sweat:todo-add`: each entry is a `- ` heading line, optionally followed by description lines indented two spaces. An entry's number is its position among heading lines, starting at 1.

## Subcommands

| Arguments          | Action                                                        |
|--------------------|---------------------------------------------------------------|
| (none)             | Print every entry's heading, numbered                         |
| `-d` or `--desc`   | Print every entry with its description                        |
| `rm <n> [<n> ...]` | Remove the entries with those numbers                         |
| `rm <text>`        | Remove the entry that best matches the text, after confirming |
| `clear`            | Remove every entry, after confirming with the user            |

Anything else is a fuzzy filter: print only the entries that match it, numbered as in the full list. This command never adds; to add, use `/sweat:todo-add`.

## Instructions

1. Read `~/.claude/sweat-todos.md`. If it does not exist, treat the list as empty and do not create it.
2. List: print the headings as a numbered list, `<n>. <date> [<tag>] <text>`, without descriptions. With `-d` or `--desc`, print each entry's description under its heading, indented. If empty, say the list is empty.
3. `rm`: if every argument is a number, it is a removal by number. Otherwise the whole argument string is a fuzzy match.
   - By number: check every number is in range before changing anything; if any is not, report it and change nothing. Remove those entries, heading and description lines, without asking.
   - Fuzzy: match the text case-insensitively against each entry's heading, tag, and description, allowing partial words, reordered words, and small typos. Show the matching entries with their numbers and ask the user to confirm before removing anything. If one entry clearly matches best, propose that one; if several match about equally, list them and ask which to remove; if none match, say so and print the list. Never remove on a fuzzy match without confirmation.
   - After removing, print what was removed followed by the remaining list, renumbered.
4. `clear`: show the entries and ask for confirmation before emptying the file.

Do not reorder, reword, or deduplicate entries the user did not ask to change.
