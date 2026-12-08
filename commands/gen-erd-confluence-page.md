# ERD Confluence Page Generator

Generate a paste-ready Confluence page from an engineering requirements document (ERD). The repository copy is the source of truth; the page is a published copy for readers who do not work in the repository. Nothing is pushed: the output is a file the user pastes into Confluence.

## Instructions

1. Read the design document the user names (`<feature>-design.md`). Publish it up to and excluding the Work section; the Work section, findings and analysis files are not published.
2. Find the commit the page is generated from: `git log -1 --format=%h -- <erd path>`, and the repository name.
3. Find the epic key: look in the ERD's "Related documents" section. If it is not there, ask the user for it; if there is no epic yet, write `<EPIC-KEY>` and say so in your reply.
4. Write the page to `~/confluence/<repo>/<feature>-design.md`. Create the directory if it does not exist. Run the /copy command to copy it to the clipboard.
5. Tell the user the two manual steps: paste the file into the page body (Confluence converts markdown on paste), and, the first time only, insert the Jira Issues macro described in the last section.

## Page Layout

```
> Generated from <repo> at <commit> on <date>. Do not edit this page. Changes to requirements and decisions go through a merge request against <erd path>. When re-pasting, replace everything above "Implementation" and leave that section alone.

<The ERD body, from the title through Architecture, transformed as below.>

## Implementation

Stories for this work are tracked under <EPIC-KEY>. Insert a Jira Issues macro here with the query: parent = <EPIC-KEY> ORDER BY key
```

## Transformations

- Intra-document links become plain text: `[D7](#d7)` becomes `D7`. Those anchors belong to GitLab; pasted into Confluence they turn into dead external links.
- Links to companion files in the repository become the file's repository path in backticks. They do not exist in Confluence.
- Drop the ERD's "Related documents" section; the banner and the Implementation section replace it.
- Change nothing else. Do not reword requirements or decisions, and do not summarize.

## Rules

- ALLOWED CHARACTERS: Do not use em dashes, en dashes, smart quotes, or typographic ellipsis.
- Keep tables as markdown tables; Confluence converts them on paste.
- Do not insert line breaks in the middle of sentences or paragraphs.

$ARGUMENTS
