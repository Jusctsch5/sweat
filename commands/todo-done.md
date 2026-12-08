# Todo Done - Mark User-Level TODO Entries Done

Move entries from the single TODO list shared across every project and session to the done list, where they are kept for the record but no longer listed by `/sweat:todo-list`.

Arguments: `$ARGUMENTS`

The open list lives in `~/.claude/sweat-todos.md`, in the format described in `/sweat:todo-add`: each entry is a `- ` heading line, optionally followed by description lines indented two spaces. An entry's number is its position among heading lines, starting at 1.

The done list lives in `~/.claude/sweat-todos-done.md`, in the same format. Each moved entry keeps its heading and description unchanged, followed by one more description line, `  Done: <date>`, with today's date. Entries are appended in the order they were marked done, so the oldest is first.

## Subcommands

| Arguments             | Action                                                           |
|-----------------------|------------------------------------------------------------------|
| (none)                | Print the numbered open list and ask which entries are done      |
| `<n> [<n> ...]`       | Mark the entries with those numbers done                         |
| `<text>`              | Mark the entry that best matches the text done, after confirming |
| `--list` or `-l`      | Print the done list, headings and done dates, newest first       |
| `--list <text>`       | Print only the done entries that match the text                  |

## Instructions

1. Read `~/.claude/sweat-todos.md`. If it does not exist or is empty and the command is not `--list`, say the list is empty and stop.
2. By number: check every number is in range before changing anything; if any is not, report it and change nothing. Mark those entries done without asking.
3. By text: match case-insensitively against each entry's heading, tag, and description, allowing partial words, reordered words, and small typos. If one entry clearly matches best, propose it; if several match about equally, list them and ask which; if none match, say so and print the list. Never mark an entry done on a fuzzy match without confirmation.
4. To mark an entry done, append it to `~/.claude/sweat-todos-done.md` (create the file if it does not exist) with its `Done:` line, then remove it, heading and description lines, from `~/.claude/sweat-todos.md`. Write the done file first, so an interrupted move leaves a duplicate rather than a lost entry.
5. After moving, print what was marked done followed by the remaining open list, renumbered.
6. `--list`: read `~/.claude/sweat-todos-done.md`. If it does not exist or is empty, say nothing is done yet. Otherwise print `<done date> <date> [<tag>] <text>` per entry, newest first, without numbers or descriptions. With text, filter as in step 3 and print the matching entries with their descriptions.

Never edit or remove entries in the done list; to delete an entry outright instead of keeping it, use `/sweat:todo-list rm`. Do not reorder, reword, or deduplicate entries the user did not ask to change.
