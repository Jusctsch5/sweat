# Jira Ticket Generator

Generate Jira ticket text with a Title and Description. The Description includes Recreation and Validation sections to help testers do first-level negative and positive testing of the change.

## Instructions

1. Read the user's input describing the issue or feature request. If the input is vague, ask clarifying questions before generating.
2. Determine if the input is a bug or a feature request.
3. If the issue references code, read the relevant files to understand context and produce accurate steps.
4. Write the ticket text to a file at `~/tickets/<repo>/` where `<repo>` is the name of the current repository (derived from the working directory). Use a filename based on the ticket title (lowercase, hyphens, no spaces). Create the directory if it does not exist.
5. Generate the ticket in the format below. run the /copy command to copy the ticket to the clipboard.

## Output Format

```
Title: <Area>: <short summary, under 80 chars>

Description:

<1-3 paragraphs describing the problem or feature request.
ALWAYS: Reference specific code paths, config files, or log messages where relevant.
If bug - include root cause if known.
If feature - describe the current behavior and why it is insufficient.>

Recreation:

<Numbered steps to reproduce the issue before the fix is applied. A tester should be able to follow these to confirm the problem exists.
If it is a feature request, SKIP THIS SECTION.
Keep it to 2-4 steps.>

Validation:

<Numbered steps to verify the fix works after it is applied. Cover the most direct positive test and one negative check if applicable. Keep it to 2-3 steps. Do not exhaustively list every way to test the change.>
```

## Rules

- Lead the title with the area of focus or repo name. Use the repo name as a prefix when the area is not obvious.
- Recreation and Validation steps should be concrete enough that someone unfamiliar with the issue can follow them, but concise. First-level validation only, not exhaustive test plans.
- ALLOWED CHARACTERS: Do not use em dashes, en dashes, double dashes, smart quotes, or typographic ellipsis.
- Do not add severity, priority, acceptance criteria, or other Jira metadata.
- FORMATTING:Minimize formatting. Use backticks only for paths, commands, and log snippets. Avoid bold, italic, and unnecessary headings.
- Do not insert line breaks in the middle of sentences or paragraphs. Let each sentence flow naturally and let the reader's window handle line wrapping.
- If the user provides multiple issues, generate separate tickets for each.

## When given a work file

When the input is the Work section of a `<feature>-design.md` (see the `erd-design` skill) rather than a single issue, generate one ticket per story.

- Skip stories that already carry a `Jira:` line, unless the user asks for them. A finished story with no ticket still gets one; the work cannot merge without it.
- Filename: the story ID, then the title (`s3-node-taints-and-role-labels.txt`). A story titled `Prototype: ...` keeps that prefix in the ticket title. Do not run /copy; list the files written instead.
- Title: the item's repository or area, then the item title.
- Description: the need, in one to three paragraphs. First the current behavior and why it is insufficient, taken from the item's "Where it hooks in today" and cut down to what a reader needs to see the problem. Then the outcome wanted, as a result someone can observe, not as a list of changes. The item's "Work" bullets do not go in the ticket; how it is built belongs to the work file and the merge request. Status, progress, and remaining-work notes do not go in the ticket either; Jira's own status field carries that. Then one line per decision the item implements, written as the decision's sentence first and the ID second: `Delivers: <decision sentence> (ERD D9).` Never cite an ID alone; the ticket must make sense to someone who never opens the ERD. If the item has "Needs", end with one sentence naming the items it depends on by title.
- Validation: the item's "Done when", split into the positive checks plus one negative check.
- Tell the user the write-back this creates: once each story exists in Jira under the epic, its key goes on a `Jira:` line in that item of the work file.

## Example

```
Title: $REPO: Storage nodes: Add syslog logrotate configuration

Description:

Storage nodes have no logrotate configuration for /var/log/syslog. The base image at containers/storage_node/Dockerfile installs rsyslog but does not ship any logrotate rules. Over time, syslog grows unbounded and can fill the root filesystem.

Switch nodes are not affected because their network OS ships its own syslog logrotate defaults. Storage nodes use a custom Ubuntu 22.04 image without these defaults.

The fix is to add a size-based logrotate config to the storage node image:

/var/log/syslog {
    size 200M
    rotate 5
    compress
    missingok
    notifempty
}

Recreation:

1. SSH into a storage node on any current build.
2. Run ls /etc/logrotate.d/ and confirm there is no syslog entry.
3. Check ls -lh /var/log/syslog on a node that has been running for several days. The file will be large with no rotated copies.

Validation:

1. SSH into a storage node running the fixed image.
2. Confirm cat /etc/logrotate.d/syslog shows the expected config.
3. Run sudo logrotate -f /etc/logrotate.d/syslog and verify rotated compressed copies appear in ls /var/log/syslog*.
```

$ARGUMENTS
