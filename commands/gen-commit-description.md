# Commit Description Generator

Generate a git commit message for a single commit: the staged changes, or a commit the user names.

## Instructions

1. Identify the change in scope: the staged changes (`git diff --cached`), or the commit the user names (`git show <commit>`). If nothing is staged and no commit is named, use the uncommitted changes (`git diff HEAD`).
2. Read the diff and any relevant source files to understand what changed and why.
3. Generate the commit message in the format below.
4. Present the message as plain text the user can copy-paste into `git commit`.

## Output Format

```
<Jira prefix> - <short summary, under 80 chars>

<Bulleted list of changes. Each bullet should say what changed and why in one sentence. Reference files or functions where it helps clarity.>

Testing:
<How the changes were tested or how a reviewer can verify them. Include commands, endpoints, or scenarios as appropriate. Keep it to 2-5 bullets.>

Closes <Jira prefix>
```

## Rules

- The first line is the subject, with no "Title:" label. Take the Jira prefix from the branch name or from the user.
- The change bullets follow the title directly, with no heading; it is implied they are the changes.
- Label the testing section with a plain "Testing:" line, not a markdown heading. There is no notes section.
- End with a "Closes" line for the ticket (e.g. `Closes PROJ-998`).
- If the repository uses a ticket tracker and you cannot find the ticket, ask the user for it. Never write a placeholder prefix and never leave the prefix out. Only in a repository that has no tracker at all, the subject is the summary alone and there is no "Closes" line.
- One commit covers one ticket. If the change spans several tickets, say so and suggest splitting it.
- Each change bullet should be a complete thought, not a file-level diff summary. "Add logrotate config for syslog on storage nodes to prevent disk fill" is good. "Modified Dockerfile" is not.
- The Testing section should reflect what was actually done or what can realistically be done. Do not invent test steps for things that can only be validated on hardware unless you know the hardware test was performed.
- Do not use em dashes, en dashes, smart quotes, or typographic ellipsis.
- Minimize formatting. Do not use backticks anywhere in the title or description: commit messages are read as plain text (git log, email, terminals), where backticks are just noise. Write paths, commands, and code references bare. Avoid bold, italic, and markdown headings.
- Do not insert line breaks in the middle of sentences. Let each sentence flow naturally.
- Do not pad with filler. If a section has one bullet, that is fine.
- Keep it proportional to the change. Do not inflate a one-liner into a wall of text.

## Example

```
PROJ-997 - Configure syslog rotation on storage nodes

- Add a logrotate config for /var/log/syslog on storage nodes (size-based, 200M, 5 rotations, compressed) to prevent unbounded growth.
- Move the etcdctl wrapper script from the base image to the storage node layer and remove ENV lines that the image conversion step drops.

Testing:
- Logrotate config verified by inspecting the built storage node image.

Closes PROJ-997
```

$ARGUMENTS
