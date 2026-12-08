# SWEAT: SWE-AI-Toolkit

Skills, commands, and MCP servers for software engineering work, packaged as a Claude Code plugin. Nothing here is specific to one product or repository.

## Contents

| Path | Invoke as | What it is for |
|---|---|---|
| `skills/erd-design/` | `sweat:erd-design` | Writing or restructuring an ERD-style design document: background, SHALL requirements, decisions linked both ways, a Work section of stories, with findings (and analysis when needed) as companion files |
| `commands/plan.md` | `/sweat:plan` | Plan a piece of work: explore the request, write the ERD, and create the epic (if wanted) and one ticket per story. Writes no code |
| `commands/dev.md` | `/sweat:dev` | Take one ticket to a merge request: find or create the ticket, implement test-first, review, open the merge request, and move the ticket's state as the work moves |
| `commands/gen-jira-epic.md` | `/sweat:gen-jira-epic` | Jira epic text from an ERD: problem statement, the SHALL sentences as what done means, milestones |
| `commands/gen-jira-ticket.md` | `/sweat:gen-jira-ticket` | Jira ticket text with Recreation and Validation steps; given a design document, one ticket per story in its Work section |
| `commands/gen-erd-confluence-page.md` | `/sweat:gen-erd-confluence-page` | Paste-ready Confluence page generated from an ERD, with a slot for the epic's live story list |
| `commands/gen-mr-description.md` | `/sweat:gen-mr-description` | GitLab merge request description for the current branch |
| `commands/doc.md` | `/sweat:doc` | Markdown documentation that reads cleanly rendered and raw |
| `commands/daily-status.md` | `/sweat:daily-status` | Short status for one day from Claude Code session activity: done, in progress, blocked, next. Takes a date or `yesterday` |
| `commands/weekly-status.md` | `/sweat:weekly-status` | Status report of Claude Code session activity for the current week, Monday through the day asked |
| `commands/sprint-status.md` | `/sweat:sprint-status` | Sprint retrospective written to a file, from session activity over a date range |
| `commands/todo-add.md` | `/sweat:todo-add` | Add an entry to the user-level TODO list in `~/.claude/sweat-todos.md`, shared across all projects |
| `commands/todo-list.md` | `/sweat:todo-list` | List, filter, or remove entries in the user-level TODO list |
| `commands/todo-work.md` | `/sweat:todo-work` | Pick a TODO entry by number or text, work it, then mark it done or record progress |
| `commands/todo-done.md` | `/sweat:todo-done` | Move finished TODO entries to `~/.claude/sweat-todos-done.md`, kept for the record but not listed; `--list` shows them |

Skills are picked up automatically from their description. Commands run only when typed.

## The pipeline: plan, then dev

Two commands carry work from a request to a merge request. Both use the superpowers plugin for the generic engineering disciplines (exploring a request, implementation plans, test-first development, verification, code review), so it must be installed alongside this one. This plugin adds what superpowers does not have: the ERD with its requirement and decision links, the tracker, the repository contract, and the commit and merge request formats.

Which command a piece of work starts with does not depend on its size or on whether it is called a feature or a bug. It depends on two questions:

- Is there a decision that someone should review before code exists?
- Does it take more than one ticket to deliver?

If either answer is yes, start with `/sweat:plan`, then run `/sweat:dev` once per ticket. If both are no, it is one ticket and goes straight to `/sweat:dev`.

Neither command knows anything about a particular repository. The build, test and lint commands, the target branch, the spec directory, the ticket tracker and the way a merge request is opened are the repository's contract, read from its `CLAUDE.md`. A missing fact stops the command before it writes anything.

### `/sweat:plan <request>`

```mermaid
flowchart TD
    start["Request"] --> contract["Read the repository contract:<br/>spec directory, tracker"]
    contract --> explore["Explore the request with the user<br/>(superpowers:brainstorming)"]
    explore --> gate1{{"User approves the design"}}
    gate1 --> erd["Write the design document<br/>(erd-design)"]
    erd --> gate2{{"User reviews the document"}}
    gate2 --> epicq{"Does the user<br/>want an epic?"}
    epicq -->|"yes"| epic["Write the epic text<br/>(gen-jira-epic)"]
    epic --> gate3{{"User approves the epic text"}}
    gate3 --> mkepic["Create the epic"]
    mkepic --> tickets
    epicq -->|"no"| tickets["Write one ticket per story<br/>(gen-jira-ticket)"]
    tickets --> gate4{{"User approves the tickets"}}
    gate4 --> mktickets["Create the tickets,<br/>write the keys back to the document"]
    mktickets --> handoff["Hand off: one /sweat:dev run per ticket"]
```

### `/sweat:dev <ticket>`

```mermaid
flowchart TD
    start["Ticket key or request"] --> contract["Read the repository contract:<br/>build, test, lint, target branch,<br/>tracker, merge request tool"]
    contract --> keyq{"Does the request<br/>name a ticket key?"}
    keyq -->|"yes"| readt["Read the ticket"]
    keyq -->|"no"| search["Search the tracker for<br/>an open ticket on the same problem"]
    search --> foundq{"Match found?"}
    foundq -->|"yes, user confirms it"| readt
    foundq -->|"no"| draft["Write the ticket text<br/>(gen-jira-ticket)"]
    draft --> gate0{{"User approves the ticket text"}}
    gate0 --> create["Create the ticket"]
    create --> oneq
    readt --> oneq{"Is it one ticket's work,<br/>with no open decision?"}
    oneq -->|"no"| toplan["Stop: send the user to /sweat:plan"]
    oneq -->|"yes"| branch["Branch, and move the ticket<br/>to In Progress"]

    branch --> steps["Write the steps, if the change<br/>is more than one test<br/>(superpowers:writing-plans)"]
    steps --> impl["Implement test-first<br/>(superpowers:test-driven-development)"]
    impl --> check["Build, unit tests, lint,<br/>then the acceptance check<br/>(superpowers:verification-before-completion)"]
    check -->|"fails"| impl
    check -->|"passes"| commit["Commit<br/>(gen-commit-description)"]

    commit --> review["Integration tests, then review<br/>against the ticket<br/>(superpowers:requesting-code-review)"]
    review -->|"findings to fix"| impl
    review --> gate2{{"User approves the push"}}
    gate2 --> mr["Open the merge request<br/>(gen-mr-description)"]
    mr --> inreview["Move the ticket to In Review"]
```

Reading the diagrams:

- A name in parentheses is the skill or command that does that box. A box with no name is done by the command itself.
- The hexagons are the points where a command stops for the user.
- The tracker is a fact about the repository. In a repository that uses one, every change has a ticket and neither command has an exception to that. The ticket and epic boxes are skipped only in a repository that has no tracker at all, where `/sweat:dev` takes a design document path and a story ID instead of a key.
- Epics belong to planning. `/sweat:plan` creates one only when the user wants it, and `/sweat:dev` never creates one or changes its state.
- Ticket states follow the work where the project's workflow has them: In Progress when work starts, In Review once the merge request is open. `/sweat:dev` uses whatever the project calls those states, skips a state the workflow lacks, never moves a ticket backwards, and never closes one.

### What does each box

| Box | Done by | What it does |
|---|---|---|
| Read the repository contract | `/sweat:plan` and `/sweat:dev`, step 1 | Finds the facts the command needs in the repository's own documentation, and stops if one is missing |
| Explore the request | `superpowers:brainstorming` | Clarifying questions one at a time, two or three approaches with a recommendation, and the design presented for approval |
| Write the design document | `erd-design` skill | Writes the ERD: background, SHALL requirements, decisions linked both ways, and a Work section of stories, each with a "Done when" |
| Write the epic text | `/sweat:gen-jira-epic` | Epic text from the ERD: the problem statement and the SHALL sentences as what done means |
| Write one ticket per story | `/sweat:gen-jira-ticket` | One ticket per story, quoting the decision it delivers, with the story's "Done when" as its Validation steps |
| Write the ticket text | `/sweat:gen-jira-ticket` | One ticket for a bug or a small change, with Recreation and Validation steps |
| Create the epic, create the tickets, move the ticket | The session's tracker tools, such as the Atlassian MCP server | Creates issues and picks the workflow transition that means in progress or in review. Without such a tool, the command hands the user the files and waits for the keys |
| Write the steps | `superpowers:writing-plans` | An implementation plan for one ticket, with the ticket and its acceptance check as the requirements |
| Implement test-first | `superpowers:test-driven-development` | A failing test first, then the smallest change that passes it, using the commands from the repository contract |
| Acceptance check | `superpowers:verification-before-completion` | Runs the check and reads the output before anything is reported as passing |
| Commit | `/sweat:gen-commit-description` | The commit message format: ticket prefix, change bullets, testing, and a "Closes" line |
| Review against the ticket | `superpowers:requesting-code-review` | A reviewer subagent reads the diff with the ticket text as the requirements, so it checks what the ticket promised as well as defects |
| Open the merge request | `/sweat:gen-mr-description` for the text, the repository's merge request tool to open it | The description format: summary, changes by commit, testing, and code review findings with what was done about each |

### Running the planning commands by hand

The `erd-design` skill and the three `gen-` commands can also be run one at a time, without `/sweat:plan`. Run that way, each generator writes a file that a person pastes into Jira or Confluence, and nothing is pushed.

- Issue keys are the only write-backs. The epic key goes in the ERD's "Related documents" section, once, and each story key goes on that story's `Jira:` line in the Work section. Nothing else in the ERD changes unless a requirement, decision or story does.
- The Confluence page needs one key, the epic's. The macro lists every story under the epic with live status, including stories created later, so the page never needs regenerating for ticket changes.
- A story never cites a decision by ID alone. It quotes the decision's sentence, so it stands by itself if the link rots.
- Re-pasting a regenerated page replaces everything above its Implementation section and leaves the macro alone.

## Layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace, source ./
skills/<name>/SKILL.md       one directory per skill
commands/<name>.md           one file per slash command
bin/<name>                   shell scripts for use outside Claude Code
.mcp.json                    MCP servers (none yet)
```

## Install

The repository is its own single-plugin marketplace (`.claude-plugin/marketplace.json`). From a local checkout:

```
claude plugin marketplace add /path/to/sweat
claude plugin install sweat@sweat
```

After changing files in the checkout, `claude plugin marketplace update sweat` picks them up. Remove any same-named files from `~/.claude/skills/` and `~/.claude/commands/` so the two copies do not drift.

## Shell scripts

`bin/sweat-todos` prints the `/sweat:todo-list` list, numbered the same way, and prints nothing when the list is empty. To see the list at login, add to `~/.bashrc`:

```bash
[[ $- == *i* ]] && /path/to/sweat/bin/sweat-todos
```

`sweat-todos -d` also prints each entry's description. `sweat-todos -q` prints nothing and exits 0 if there are entries, 1 if not. `SWEAT_TODOS_FILE` overrides the list's path.

## Adding to it

- A skill goes in `skills/<name>/SKILL.md` with `name` and `description` frontmatter. The description says when to use it, not what it does.
- A command goes in `commands/<name>.md`. `$ARGUMENTS` receives whatever follows the command.
- Product-specific material belongs in that product's toolkit, not here.
