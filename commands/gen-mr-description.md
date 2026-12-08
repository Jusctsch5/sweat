# MR Description Generator

Generate a GitLab merge request description for the changes on the current branch.

## Instructions

1. Identify the target branch. Default to `develop` unless the user specifies otherwise.
2. Run `git log --oneline <target>..HEAD` to get the commits in scope.
3. If the user specifies a subset of commits (e.g. "tip of 3"), scope to those.
4. Read the diffs (`git diff <base>..HEAD`) and any relevant source files to understand what changed and why.
5. Generate the MR description in the format below.
6. Present the description as plain text the user can copy-paste into GitLab.

## Output Format

```
Summary:

<A short summary of the changes, under 600 chars, if longer, break it into multiple paragraphs.>

Changes:

<Full first line of the commit message>
<Bulleted list of changes, grouped logically. Each bullet should say what changed and why in one sentence. Reference files or functions where it helps clarity. If multiple Jira tickets are covered, group bullets under the ticket ID.>

Testing:

Integration:

<Integration test suites run and their results, then any testing on a deployed system: what was deployed (cluster, tag), what was exercised (commands, endpoints, payloads), and what was observed.>

Unit:

<Each unit test file added or changed, what behavior it covers, and the result (pass counts). Note any case that was shown to fail without the fix.>

Code review:

<Discover How the change was reviewed (e.g. superpowers:requesting-code-review against the branch diff), gathering what was found, its severity, and what was done about it (fixed, with how; or not fixed, with why)>

<Then bullet list them in Fixed and Deferred/Declined sections organized by severity.>

Fixed:

<Bulleted list of findings that were fixed, with how.>

Deferred/Declined:

<Bulleted list of findings that were deferred or declined, with why.>

<List any deferred tickets that were not covered by the changes, with why.>
```

## Rules

- The first line is the title, with no "Title:" label. Derive it from the commit messages. Start it with exactly one ticket prefix, the MR's main ticket, then " - " (e.g. `PROJ-998 - ...`). Never list several prefixes in the title.
- Other tickets go in the change groups and the summary.
- If the repository uses a ticket tracker and you cannot find the ticket, ask the user for it. Never write a placeholder prefix and never leave the prefix out. Only in a repository that has no tracker at all, the title is the summary alone and the group headings carry no ticket.
- The change bullets follow the title directly, with no heading; it is implied they are the changes.
- Label the testing section with a plain "Testing:" line, not a markdown heading, with plain "Integration:" and "Unit:" sub-labels, in that order. Omit a sub-label only if that kind of testing was not done, and say so in the other. There is no notes section.
- Put a blank line after every label line (Summary:, Changes:, Testing:, Integration:, Unit:, Code review:, Fixed:, Deferred/Declined:) and between sections. GitLab renders the description as markdown and joins consecutive non-list lines into one paragraph, so "Testing:" followed directly by "Integration:" shows as "Testing: Integration:". A line followed directly by "- " bullets is fine; a commit-title group heading may sit directly above its bullets.
- Do not add a "Closes" line; ticket linking belongs in the commit messages.
- Include a "Code review:" section with the results of a code review run on the branch. If no review has been run in this session, run superpowers:requesting-code-review first. List every finding with its disposition; do not drop findings that were declined. If the review found nothing, say so in one line.
- Testing is where the MR carries detail: name the test files, the scenarios, the endpoints or commands used, and the observed results. Reviewers rely on it to judge coverage.
- For multi-commit MRs, use the full first line of each commit message as the group heading (e.g. `PROJ-998: Make Flask thread a daemon to prevent stranded leaf nodes`) so a reviewer can understand each change at a glance without reading the bullets.
- Each change bullet should be a complete thought, not a file-level diff summary. "Add logrotate config for syslog on storage nodes to prevent disk fill" is good. "Modified Dockerfile" is not.
- The Testing section should reflect what was actually done or what can realistically be done. Do not invent test steps for things that can only be validated on hardware unless you know the hardware test was performed.
- Do not use em dashes, en dashes, smart quotes, or typographic ellipsis.
- Minimize formatting. Do not use backticks anywhere in the title or description: MR descriptions are read primarily as plain text (commit messages, email, terminals), where backticks are just noise. Write paths, commands, and code references bare. Avoid bold, italic, and markdown headings.
- Do not insert line breaks in the middle of sentences. Let each sentence flow naturally.
- Do not pad with filler. If a section has one bullet, that is fine.
- If the branch has a single commit, keep it proportionally short. Do not inflate a one-liner into a wall of text.

## Example

```
PROJ-998 - Node agent fixes and storage node syslog rotation

PROJ-998: Make Flask thread a daemon to prevent stranded nodes
- Make the Flask web server thread in foo.py (a daemon thread) so the process exits cleanly when the main thread ends, preventing stranded nodes.
- Add an AST-based regression test that verifies the Flask thread is always created with daemon=True.

PROJ-997: Configure syslog rotate on storage nodes
- Add a logrotate config for /var/log/syslog on storage nodes (size-based, 200M, 5 rotations, compressed) to prevent unbounded growth.
- Move the etcdctl wrapper script from the base image to the storage node layer and remove ENV lines that the image conversion step drops.

PROJ-1001: Apply NTP server changes dynamically on leaf nodes
- Extract leaf_ntp_endpoints() in the config service to deduplicate NTP peer selection and fix a latent IndexError on small clusters.
- Add handle_config_updates() loop in agent.py that polls the config service for NTP config changes and applies them to the local ntpd via atomic config rewrite.
- Add leaf node initialization documentation with failure mode coverage.

Testing:

Integration:

- The lint job passes on all changed files.
- Logrotate config verified by inspecting the built storage node image.
- Deployed to a 5 node cluster, changed NTP servers in the config service, and confirmed leaf nodes rewrote ntp.conf and resynced within 60 seconds.

Unit:

- agent/tests/test_flask_daemon_thread.py: AST check that the Flask thread is created with daemon=True. Passes; fails against the previous non-daemon thread.
- Config service tests for leaf_ntp_endpoints(): peer selection on 1, 2 and 5 leaf clusters, including the 1-leaf case that previously raised IndexError. All pass.
```

$ARGUMENTS
