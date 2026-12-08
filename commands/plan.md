# Plan - Turn a Request into a Design Document and Tickets

Plan a piece of work in the current repository: explore it with the user, write the design document, and create the tickets that `/sweat:dev` will later work one at a time. This command writes no code.

Arguments: `$ARGUMENTS`

The argument string is the request, or the path of an existing `<feature>-design.md` whose tickets have not been created yet. If it is empty, ask the user what to plan.

This command uses the superpowers plugin for exploring the request. If the `superpowers:brainstorming` skill is not available in the session, say so and stop.

## When planning is needed

Work needs this command when either of these is true:

- There is a decision that someone should be able to review before code exists.
- It takes more than one ticket to deliver.

If neither is true, the work is one ticket. Say so and send the user to `/sweat:dev`, which finds or creates that ticket itself. The size of the work and what it is called (feature, bug, enhancement) do not matter to this test.

## Step 1: Read the repository contract

Read the repository's `CLAUDE.md`, then its `README.md`, and find two facts:

| Fact | What it is used for |
|---|---|
| Spec directory | Where the design document goes |
| Ticket tracker and project key | Creating the epic and the tickets |

If a fact is missing, stop and ask the user, and offer to add the answer to the repository's `CLAUDE.md`.

The tracker is a fact about the repository. In a repository that uses one, every story gets a ticket. In a repository that has no tracker at all, steps 4 and 5 are skipped and the stories in the design document are the units of work.

## Step 2: Explore the request

Use the `superpowers:brainstorming` skill to explore the request with the user: the project context, clarifying questions one at a time, two or three approaches with a recommendation, and the design presented in sections for approval.

Follow that skill up to the point where the user has approved the design, with two changes that this command makes to it:

- The written design is an engineering requirements document in the `erd-design` form, not the skill's default spec. Step 3 writes it.
- Do not go on to `superpowers:writing-plans` when the design is approved. An implementation plan is written per ticket, by `/sweat:dev`. This command ends at tickets.

If the argument is an existing design document, skip this step.

## Step 3: Write the design document

1. Write the design document with the `erd-design` skill, in the spec directory from the contract. The approaches the user rejected in step 2 go in the decisions as rejected alternatives.
2. Run both link checks from the `erd-design` skill and fix what they report.
3. Commit the design document.
4. Stop. Show the user the requirements table, the decisions table and the story list, and ask them to review the file. Apply the changes they ask for and show the tables again. Do not create anything in the tracker until the user approves.

Every story must be workable as one ticket: demonstrable on its own, with a "Done when" a person can run. A story that still contains an open decision is not ready. Make the decision with the user, or turn the story into a `Prototype:` story whose "Done when" is what was learned.

## Step 4: The epic

An epic is the user's decision, not this command's. Ask whether the work should have one. Recommend one when there are three or more stories or the stories span more than one repository, and recommend against one otherwise.

If the user wants an epic:

1. Generate its text as `/sweat:gen-jira-epic` does and show it.
2. After the user approves the text, create the epic with the tracker tools available in the session. If there is no such tool, give the user the file and wait for the key.
3. Write the epic key in the design document's "Related documents" section.

If the user already has an epic, take its key and write it in the same place.

## Step 5: The tickets

1. Generate one ticket per story as `/sweat:gen-jira-ticket` does when given a Work section. Skip a story that already has a `Jira:` line.
2. Stop. List the ticket titles with the files written, and wait for the user to approve creating them.
3. Create each issue with the session's tracker tools, under the epic when there is one. If there is no such tool, list the files, ask the user to create the issues, and wait for the keys.
4. Write each key on its story's `Jira:` line and commit the design document.

Leave every new ticket in the state the tracker gives it. `/sweat:dev` moves a ticket when work on it starts.

## Step 6: Hand off

Report the design document's path, the epic key if there is one, and the tickets in the order they should be worked, which is the order that respects each story's "Needs" line. Tell the user that each one is worked with `/sweat:dev <ticket key>`, or in a repository with no tracker with `/sweat:dev <design document path> S<n>`.

## Rules

- This command writes no code and creates no branch other than what committing the design document needs.
- The stops are not optional: the design approval in step 2, the review of the written document in step 3, and the approval before anything is created in the tracker in steps 4 and 5.
- Do not invent requirements, decisions or stories to make the document look complete. An orphan is reported, as the `erd-design` skill says.
- Do not use em dashes, en dashes, smart quotes, or typographic ellipsis in anything this command writes.
