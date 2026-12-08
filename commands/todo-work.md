# Todo Work - Work an Entry from the User-Level TODO List

Pick an entry from the single TODO list shared across every project and session, do the work it describes, and update the list when the session ends.

Arguments: `$ARGUMENTS`

The list lives in `~/.claude/sweat-todos.md`, in the format described in `/sweat:todo-add`: each entry is a `- ` heading line, optionally followed by description lines indented two spaces. An entry's number is its position among heading lines, starting at 1.

| Arguments | Entry worked                                              |
|-----------|-----------------------------------------------------------|
| (none)    | Print the numbered list and ask which entry to work       |
| `<n>`     | The entry with that number                                |
| `<text>`  | The entry that best matches the text                      |

## Instructions

1. Read `~/.claude/sweat-todos.md`. If it does not exist or is empty, say the list is empty and stop.
2. Pick the entry.
   - By number: if it is out of range, say so, print the list, and stop.
   - By text: match case-insensitively against each entry's heading, tag, and description, allowing partial words, reordered words, and small typos. If one entry clearly matches best, name it and go on. If several match about equally, list them and ask which. If none match, say so and print the list.
3. Print the chosen entry with its number and full description.
4. Check the tag against the basename of the current working directory. If they differ, the work may belong in another repository: say so and ask whether to work it here before going further.
5. Treat the heading and description as the task statement, the same as if the user had typed it. It was written earlier, possibly in a terse form: if what it asks for is unclear, ask before starting, and use the surrounding context (the tag, the date, nearby entries, the repository) to propose what it most likely means. Follow the same skills and process you would for that request typed directly.
6. When the work is finished, or the user stops it, re-read the file, since another session may have changed it, and find the entry by its heading text, not by its number.
   - Done: ask whether to mark the entry done, and on a yes move it to the done list as `/sweat:todo-done` does.
   - Partly done: offer to append what was done and what remains to the entry's description, as indented lines, so the next session can pick it up.
   - If the entry is no longer in the file, say so and change nothing.

Do not reorder, reword, or deduplicate entries the user did not ask to change.
