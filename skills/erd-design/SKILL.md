---
name: erd-design
description: Use when asked to write, restructure, or review a design document (an engineering requirements document, ERD) for a feature, with SHALL requirements, decisions linked both ways, a Work section of stories, and a companion findings file, or when an existing design doc mixes requirements, design choices and test results without structure.
---

# ERD-style design document

## Overview

A design document in this form states what must be true (requirements) and what was chosen to make it true (decisions), linked in both directions, followed by the stories that deliver the decisions. Dated observations live in a companion findings file so the design cites evidence without carrying it.

The test that separates the two: a requirement still reads true if every mechanism in the design were swapped for another. "The management node shall not run data-path workloads" is a requirement. "Taint the node `NoSchedule`" is a decision that meets it. If a candidate requirement names a product, protocol, flag, file, number chosen by the team, or project phase, it is a decision.

## The document set

Two date-prefixed files in the repo's spec directory (`docs/superpowers/specs/`, or other repo-specific directory), committed:

| File | Holds | Changes when |
|---|---|---|
| `YYYY-MM-DD-<feature>-design.md` | Background, problem statement, requirements, decisions, architecture, work | a requirement, decision or story changes, or a story gets its ticket key |
| `YYYY-MM-DD-<feature>-findings.md` | Dated entries: measurements, test results, incidents, each naming the decision or story it bears on | a system teaches something |

A `YYYY-MM-DD-<feature>-analysis.md` is added only when the reasoning behind a decision is too long to sit inside it: option comparisons, source-level analysis. Keep the feature name on every filename; bare `design.md` files collide in editors that resolve by basename.

## The design document, in order

1. `# Engineering Requirements Document: <feature>`
2. `## Background`. What exists today and why it is shaped that way, for a reader who knows the product but not this corner of it: the mechanism the feature touches, what it was built for, and the assumptions it carries. Two or three paragraphs, each about one thing, in the order they were built. Name the tickets or commits that introduced them. No judgement yet; that is the problem statement's job.
3. `## Problem Statement`. What is wrong today and for whom, in a paragraph that leans on the background rather than repeating it. Then one paragraph saying this is the ERD, what R and D mean, that the stories are in the Work section, and where the findings file is.
4. `## Requirements`. A table `| ID | Requirement | Met by |`, then one `### R<n>` section per row.
   - Each requirement is one SHALL sentence, checkable on its own, free of mechanism.
   - Each `### R<n>` section is the sentence in bold, at most two sentences of why, and the same "Met by" links. Nothing else. The reasoning belongs to the decisions.
   - State accepted losses as requirements ("loss of X on replacement is accepted") so they are a contract.
   - Aim for under ten.
5. `## Decisions`. A table `| ID | Decision | Satisfies |`, then one `### D<n>` section per row. Its first line is the decision sentence in bold followed by "Satisfies [R..]", exactly as each `### R<n>` opens with its requirement in bold, so a reader landing on the anchor sees what the ID means. Then the reasoning, the alternatives rejected and why, and the constraints it creates. This is where the document's prose lives.
6. `## Architecture`. What runs where, flows, failure behavior, what the design trades away.
7. `## Work`. The stories that deliver the decisions; see below.
8. `## Related documents`. The findings file, the analysis file if any, prior specs and the tickets, one line each.

Headings are bare IDs (`### R3`, `### D7`) and links are `[D7](#d7)`, so anchors resolve in GitLab, GitHub, and Obsidian alike. Every requirement links to at least one decision and every decision to at least one requirement. Check it:

```bash
python3 - "$f" <<'PY'
import re,sys
s=open(sys.argv[1]).read()
heads={h.lower() for h in re.findall(r'^### ([RD]\d+)$',s,re.M)}
links=set(re.findall(r'\]\(#([rd]\d+)\)',s))
print("missing anchors:",sorted(links-heads),"unlinked:",sorted(heads-links))
PY
```

## The Work section

`## Work` is the bridge from decisions to tickets. A decision is not ticket-sized and says nothing about today's code or how to prove the work done; a story does.

There is one kind of item: a story, `S<n>`, numbered within the document. Do not sort items into tracks by maturity (prototype, hardening, production) or by component. Work that must be proven before it is built is a story titled `Prototype: <what>`, whose "Done when" is what was learned. Two items that deliver the same thing at different strengths are one story with the stronger acceptance test. Order and timing belong to the tickets, not to the document.

The section, in order:

1. One paragraph saying what a story is and that each is demonstrable on its own.
2. `### Decisions and the stories that deliver them`. A table `| Decision | | Delivered by |` with one row per decision: its ID, its sentence, the stories. This is the forward link from the decisions and the first thing a reader needs. Below it, name any decision with no story and any story with no decision, and say why. Do not invent a link to make the table tidy.
3. `### Stories`. One `#### S<n>. <title>` section each:

```markdown
#### S3. Node taints and role labels, applied and reconciled

Repo: $REPO. Implements: D3, D4, D5. Needs: nothing.
Jira: PROJ-1240

Where it hooks in today: what the code does now, with file and line references, and why that is insufficient.

Work: what changes, as bullets.

Done when: the acceptance test. Something a person can run and see, including one thing that must stay unchanged.
```

- A story is demonstrable on its own. If "Done when" cannot be shown on a system, it is too small or is really a decision.
- `Jira:` is written back by hand after the ticket is created; it is the only line in the document that changes without a requirement, decision or story changing.
- Story IDs are local to the document. From another document, cite them with the feature name ("voter S3").

Check the second hop the same way as the first, on the same file:

```bash
python3 - "$f" "$f" <<'PY'
import re,sys
decs=set(re.findall(r'^### (D\d+)$',open(sys.argv[1]).read(),re.M))
impl=set(re.findall(r'\bD\d+\b',' '.join(re.findall(r'Implements: ([^\n]*?)\. ',open(sys.argv[2]).read()))))
print("decisions with no story:",sorted(decs-impl),"unknown decisions cited:",sorted(impl-decs))
PY
```

Tickets and pages come from the design document and are never pushed by tooling: `gen-jira-epic` takes the document, `gen-jira-ticket` iterates its Work section, `gen-erd-confluence-page` publishes it. Each writes a file a person pastes.

## Sorting material

| The sentence is about | It goes in |
|---|---|
| an outcome that must hold whatever the design | Requirement |
| a mechanism, product, format, number, or default the team picked | Decision |
| why one option beat another | that Decision's section, or analysis if long |
| a file to edit, an acceptance test | Work, in a story |
| the order work happens in | the tickets, not the document |
| something observed on a date, on a system | findings |
| an open question, something to prove first | Work, as a story (`Prototype: ...` if it is a proof) |

When restructuring an existing doc, move text verbatim into its new home first, then fix only statements the move made false, and say which ones.

## Common mistakes

- A "Requirements" section organized by project phase or by component. Requirements are organized by outcome.
- A lab result quoted inside a requirement or decision as its justification. Put the dated result in findings; the decision states the constraint it produced and links there.
- A problem statement that explains how the current mechanism works before saying what is wrong with it. The explanation is background; move it there and keep the problem statement to the wrong and the who.
- Expanding each requirement into paragraphs. If a requirement needs a page of explanation, the explanation is a decision.
- Stories grouped as prototype, hardening, and production tracks. That records the order the team happened to work in, and it splits one deliverable across several items. One story per deliverable.
- A Work section with no decision-to-stories table. `Implements:` on each story links one way only; the reader arrives with the decision.
- Orphans: a decision nothing requires is scope creep; a requirement nothing meets is unfinished design. Both are findings about the design, so report them instead of inventing a link.

## Example

[example-erd.md](example-erd.md) is a cut-down ERD from real work: a 2-node Kubernetes cluster whose management switch joins as the third etcd member. Four requirements, five decisions, links both ways. Read it before writing one. It predates the Background section, so it opens with the problem statement; a new ERD does not. It also predates the Work section. Note what is absent from it: no phases, no dated test results, no open questions. Test results are in the findings file; open questions are prototype stories.

What to notice:

- R2 and R3 were one sentence in the first draft ("the management node shall not carry workloads"). They split because different mechanisms meet them and either could fail alone.
- D5 cites a finding without quoting it. The date, the error text, and the system it happened on are in the findings file.
- D2's "existing charts need no change" is a consequence, stated in the decision. Had it been a goal in its own right, it would be a requirement with D2 as its "Met by".
