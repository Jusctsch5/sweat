# Jira Epic Generator

Generate the text of a Jira epic from an engineering requirements document (ERD). The epic carries the ERD's contract, not its contents: why the work exists and what finished means. Decisions and their reasoning stay in the ERD.

## Instructions

1. Read the design document the user names (`<feature>-design.md`), including its Work section.
2. Write the epic text to `~/tickets/<repo>/<feature>-epic.txt`, where `<repo>` is the name of the current repository. Create the directory if it does not exist.
3. Generate the epic in the format below. Run the /copy command to copy it to the clipboard.
4. Tell the user the one write-back this creates: once the epic exists in Jira, its key goes in the ERD's "Related documents" section.

## Output Format

```
Title: <Area>: <feature name, under 80 chars>

Description:

<The ERD's problem statement, verbatim or lightly trimmed. Stop before the paragraph that describes the document itself.>

Done means:

<The requirement sentences from the ERD's Requirements table, one per line, in order, each prefixed with its ID. The SHALL sentence only: no rationale, no "Met by".>

Demonstrated by:

<If the work file defines milestones, one line per milestone: what state the system is in and what is shown. Otherwise omit this section.>

Design: <path of the ERD in the repository, and the Confluence page URL if the user gives one>
```

## Rules

- Do not copy decisions into the epic. A decision changes by merge request; a copy in Jira drifts.
- Do not invent requirements, milestones, or links that are not in the documents.
- ALLOWED CHARACTERS: Do not use em dashes, en dashes, double dashes, smart quotes, or typographic ellipsis.
- Do not add severity, priority, story points, or other Jira metadata.
- FORMATTING: Minimize formatting. Use backticks only for paths, commands, and log snippets. Avoid bold, italic, and unnecessary headings.
- Do not insert line breaks in the middle of sentences or paragraphs.

$ARGUMENTS
