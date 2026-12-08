# Dev - Take One Ticket to a Merge Request

Work exactly one ticket in the current repository: read the repository's contract, find or create the ticket, implement it test-first, review it, and open the merge request. This command does not design, does not split work into tickets, and does not create epics. That is `/sweat:plan`.

Arguments: `$ARGUMENTS`

- A ticket key (e.g. `PROJ-1240`): work that ticket.
- A description of one bug or one small change: find the ticket for it, or create one, as step 2 describes.
- In a repository that has no tracker: a design document path and a story ID (e.g. `docs/specs/2026-10-07-voter-design.md S3`), or a description of the change.

If the argument string is empty, ask the user which ticket to work.

This command uses the superpowers plugin for the engineering work itself. It needs the `superpowers:test-driven-development`, `superpowers:verification-before-completion`, `superpowers:requesting-code-review` and `superpowers:writing-plans` skills. If they are not available in the session, say so and stop.

## Step 1: Read the repository contract

Nothing in this command knows how to build or test a particular repository. Those facts belong to the repository. Read its `CLAUDE.md`, then its `README.md` and CI configuration, and find each of these:

| Fact | What it is used for |
|---|---|
| Build command | Building the change before testing it |
| Unit test command | The test-first loop in step 3 |
| Integration test command, or a statement that there is none | The check before review |
| Lint command | The check before every commit |
| Target branch | Branching and the merge request |
| Ticket tracker and project key | Finding, creating and moving the ticket |
| How a merge request is opened | Step 5 |

Print the contract as you found it. If a fact is missing or two sources disagree, stop and ask the user before writing any code, and offer to add the answer to the repository's `CLAUDE.md`. Do not guess a command and do not skip a check because its command is missing.

The tracker is a fact about the repository, not a choice made per change. If the repository uses a tracker, every change in it has a ticket, and there is no way around that in this command: no placeholder key, no "untracked" exception, no skipping because the change is small. Only a repository that has no tracker at all is worked without a ticket.

## Step 2: The ticket

In a repository with a tracker, find or create the ticket before anything else:

1. If the request names a ticket key, read that ticket and use it.
2. Otherwise search the tracker's project for an open ticket that describes the same problem, using the session's tracker tools. If there is a likely match, show it and ask the user whether it is the one. Do not create a second ticket for a problem that already has one.
3. If there is no match, generate the ticket text as `/sweat:gen-jira-ticket` does. Stop and show it. Wait for the user to approve or correct the text before creating anything.
4. Create the issue with the session's tracker tools and report its key. If there is no such tool, give the user the file and wait for the key.

Then, in every repository:

5. If the ticket came from a design document, which its `Delivers:` lines or the story's `Jira:` line show, read that story and the decisions it implements. The story's "Where it hooks in today" and "Work" are the starting point for the implementation.
6. Check that this is one ticket's worth of work. If it contains a decision that someone should review before code exists, or it cannot be delivered and demonstrated as one change, stop and send the user to `/sweat:plan`. Do not split it or design it here.
7. State the acceptance check: what a person can run and see when the change works, and one thing that must stay unchanged. This is the ticket's Validation section, or the story's "Done when". If there is neither, write the check in one or two sentences and wait for the user to confirm it.

## Step 3: Implement

1. Create a branch from the target branch. Name it with the ticket key when there is one.
2. Move the ticket to its in-progress state, as described under "Ticket states" below.
3. If the change needs more than one test or touches more than one component, write the steps first with the `superpowers:writing-plans` skill, giving it the ticket text, the story if there is one, and the acceptance check as the requirements. A change smaller than that goes straight to the next step.
4. Implement with the `superpowers:test-driven-development` skill, using the unit test command from the contract. The first test fails for the reason the ticket exists.
5. Run the build, the unit tests and the lint command from the contract. If anything fails, go back to the previous step.
6. Run the acceptance check, and follow the `superpowers:verification-before-completion` skill before saying that anything passes. If the check needs a deployed system or hardware that this session cannot reach, say so plainly and leave it for the user. Do not report it as passed.
7. Commit with a message in the `/sweat:gen-commit-description` format.

If the work shows that a decision in the design document is wrong, stop and tell the user. A decision changes in the design document first, and the code follows.

## Step 4: Review

1. Run the integration test command from the contract, if there is one.
2. Review the diff against the target branch with the `superpowers:requesting-code-review` skill. Give the reviewer the ticket text as the requirements, including its `Delivers:` lines and its Validation steps, so that the review checks the change against what the ticket promised and not only for defects.
3. Fix what the review finds, and repeat step 3's checks after each fix. A finding that is declined is kept, with the reason, for the merge request description.
4. Stop. Show the user the commits, the test results as they were printed, any acceptance check that could not be run, and the review findings with what was done about each. Wait for approval before pushing anything.

## Step 5: Merge request

1. Push the branch and write the description in the `/sweat:gen-mr-description` format.
2. Open the merge request the way the contract says. If the session has no tool for that, print the description and the push result and ask the user to open it.
3. Once the merge request is open, move the ticket to its in-review state, as described under "Ticket states" below. Do not move it before the merge request exists.
4. If the ticket came from a design document, append a dated entry to its findings file for anything a test or a system showed that the design did not predict, naming the decision or story it bears on.
5. Report the merge request, the ticket with the state it is now in, and anything left undone.

## Ticket states

In a repository with a tracker, the ticket's state follows the work:

| When | The ticket moves to |
|---|---|
| Work starts (step 3) | The workflow's in-progress state |
| The merge request is open (step 5) | The workflow's in-review state |

- Workflows differ between projects, so do not assume state names. Ask the tracker which transitions are available from the ticket's current state and choose the one that means in progress or in review, whatever the project calls it.
- If the workflow has no such state, or the transition is not available from where the ticket is, leave the ticket alone and say so in the final report. Do not move it to a different state as a substitute.
- If the ticket is already in the state or past it, leave it alone. Never move a ticket backwards.
- Do not move a ticket to a done or closed state. That happens when the merge request merges, and it is not this command's to do.
- Do not change the state of an epic. An epic's state belongs to whoever planned it.
- If the session has no tracker tool, tell the user which state to move the ticket to at each of the two points.

## Rules

- One run works one ticket. If the user names several, work the first and list the rest.
- The stops are not optional: the approval of new ticket text in step 2, and the approval before the push in step 4. Do not skip one because the change looks small.
- Report results as they are. A test that was not run is "not run", with the reason.
- Do not use em dashes, en dashes, smart quotes, or typographic ellipsis in anything this command writes.
- Product-specific knowledge stays in the repository being worked on. If this command needs a fact about the repository that the contract does not give, ask for it and offer to record it there.
