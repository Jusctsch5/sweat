# SWEAT: SWE-AI-Toolkit

Skills, commands, and MCP servers for software engineering work, packaged as a Claude Code plugin. Nothing here is specific to one product or repository.

## Contents

| Path | Invoke as | What it is for |
|---|---|---|
| `skills/erd-design/` | `sweat:erd-design` | Writing or restructuring an ERD-style design document: background, SHALL requirements, decisions linked both ways, a Work section of stories, with findings (and analysis when needed) as companion files |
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

## From requirements to tickets

The `erd-design` skill and the three `gen-` commands form one flow. The repository holds the source of truth and changes by merge request. Every generator writes a file; a person pastes it into Jira or Confluence. Nothing is pushed by tooling.

```mermaid
flowchart TD
    subgraph repo["Repository (source of truth, changes by merge request)"]
        erd["feature-design.md<br/>requirements R, decisions D,<br/>Work: stories S, each Implements D,<br/>with Done when"]
        findings["feature-findings.md<br/>dated observations"]
        findings -.->|"may change a decision"| erd
    end

    subgraph gen["Generated files (nothing is pushed)"]
        epictxt["epic text"]
        storytxt["one story text per story"]
        pagetxt["Confluence page text"]
    end

    subgraph jira["Jira"]
        epic["Epic<br/>problem statement,<br/>SHALL sentences as done"]
        stories["Stories under the epic<br/>each quotes the decision it delivers"]
        epic --- stories
    end

    subgraph conf["Confluence"]
        page["ERD page<br/>banner: generated from repo at commit"]
        macro["Jira Issues macro<br/>parent = epic key"]
        page --- macro
    end

    erd -->|"gen-jira-epic"| epictxt
    erd -->|"gen-jira-ticket"| storytxt
    erd -->|"gen-erd-confluence-page"| pagetxt

    epictxt ==>|"person creates"| epic
    storytxt ==>|"person creates"| stories
    pagetxt ==>|"person pastes"| page

    epic -.->|"epic key written back, once"| erd
    stories -.->|"story keys written back"| work
    macro -.->|"lists stories live"| stories
```

Reading it:

- Solid arrows are generators. Thick arrows are the manual publish steps. Dotted arrows are the write-backs and live links that tie the three systems together.
- Issue keys are written back into the work file, never the ERD. The ERD takes only the epic key, once, so it keeps changing only when a requirement or decision does.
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
