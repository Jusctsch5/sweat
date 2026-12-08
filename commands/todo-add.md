# Todo Add - Add to the User-Level TODO List

Append an entry to the single TODO list shared across every project and session.

Arguments: `$ARGUMENTS`

The list lives in `~/.claude/sweat-todos.md`. Claude Code already uses `~/.claude/todos/` for its own task state, so do not write there. `/sweat:todo-list` lists and removes entries; `/sweat:todo-work` works one; `/sweat:todo-done` moves finished ones to the done list.

The whole argument string is the text of the new entry. If it is empty, ask the user what to add.

## File format

Each entry is a heading line, optionally followed by description lines indented two spaces. Nothing else goes in the file:

```
- 2026-10-07 [sweat] Write the todo command
- 2026-10-07 [webapp] Investigate image copy MANIFEST_UNKNOWN in the publish job
  Found in the publish job for webapp when merging to develop.
  Error: copy failed after 111ms: ...
```

- The date is today's date when the entry was added.
- The bracketed tag is the basename of the current working directory, so each entry records where it came from.
- The heading text, after the tag, is at most 150 characters. The description has no length limit.
- A description line is never blank and never starts with `- `; indent every line, including code and log output, by two spaces.
- The entry's number is its position among heading lines, starting at 1. Numbers are not stored, so they shift after a removal.

## Instructions

1. Read `~/.claude/sweat-todos.md`. If it does not exist, create it.
2. Append one entry in the format above, then print it with its new number.
   - If the text is 150 characters or less and a single line, it is the heading, with no description. Keep it as the user wrote it.
   - Otherwise, write a heading of at most 150 characters that says what needs doing, and put the user's full text in the description, unchanged apart from the indent. If the user's first line already fits and reads as a heading, use it as the heading and the rest as the description.
   - Leave out passwords, tokens, and other secrets from both.

Do not reorder, reword, or deduplicate existing entries.
