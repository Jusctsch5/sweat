# Daily Status - One Day of Session Activity

Review Claude Code sessions for one day and produce a short status: what got done, what is in progress, what is blocked, and what comes next.

Arguments: `$ARGUMENTS`

- A date (e.g. `2026-09-19`): report that day.
- `yesterday`: report the day before today.
- Nothing: report today.

## Instructions

1. Use the Bash tool to run the following Python script. It scans session JSONL files under `~/.claude/projects/` across all project directories. A session can run for several days, so it keeps only the prompts and edits whose own timestamp falls on the day asked, in local time:

```bash
python3 << 'PYEOF'
import json, os, glob, datetime

args = "$ARGUMENTS".split()
today = datetime.date.today()
if args and args[0].lower() == "yesterday":
    day = today - datetime.timedelta(days=1)
elif args:
    day = datetime.date.fromisoformat(args[0])
else:
    day = today

day_start = datetime.datetime.combine(day, datetime.time.min).timestamp()
projects_dir = os.path.expanduser("~/.claude/projects")


def local_time(ts):
    """A JSONL timestamp (ISO string in UTC, or epoch seconds or milliseconds) as local time."""
    if isinstance(ts, str):
        try:
            parsed = datetime.datetime.fromisoformat(ts.replace("Z", "+00:00"))
        except ValueError:
            return None
        if parsed.tzinfo is None:
            parsed = parsed.replace(tzinfo=datetime.timezone.utc)
        return parsed.astimezone()
    if isinstance(ts, (int, float)):
        return datetime.datetime.fromtimestamp(ts / 1000 if ts > 1e12 else ts).astimezone()
    return None


def prompt_text(content):
    """The words the user typed, or '' for tool results and injected text."""
    if isinstance(content, list):
        content = " ".join(block.get("text", "") for block in content
                           if isinstance(block, dict) and block.get("type") == "text")
    if not isinstance(content, str):
        return ""
    text = content.split("<system-reminder>")[0].strip()
    if not text or text.startswith(("<", "This session is being continued", "[Request interrupted")):
        return ""
    return text


sessions = []
for jsonl in glob.glob(os.path.join(projects_dir, "*", "*.jsonl")):
    # Last written before the day began: it holds nothing from that day
    if os.path.getmtime(jsonl) < day_start:
        continue

    prompts, files_edited, commands = [], set(), []
    cwd = branch = first = last = None

    with open(jsonl) as f:
        for line in f:
            try:
                obj = json.loads(line)
            except Exception:
                continue
            when = local_time(obj.get("timestamp"))
            if when is None or when.date() != day:
                continue
            if obj.get("isSidechain") or obj.get("isMeta"):
                continue

            cwd = obj.get("cwd") or cwd
            branch = obj.get("gitBranch") or branch
            first = first or when
            last = when

            message = obj.get("message") or {}
            if obj.get("type") == "user":
                text = prompt_text(message.get("content", ""))
                if text:
                    prompts.append((when, text))
            elif obj.get("type") == "assistant":
                content = message.get("content", [])
                for block in content if isinstance(content, list) else []:
                    if not isinstance(block, dict) or block.get("type") != "tool_use":
                        continue
                    inp = block.get("input") or {}
                    if block.get("name") in ("Edit", "Write") and inp.get("file_path"):
                        files_edited.add(inp["file_path"])
                    elif block.get("name") == "Bash" and inp.get("description"):
                        commands.append(inp["description"])

    if not prompts:
        continue
    if not cwd:
        # Directory name back to a path: -home-me-src becomes /home/me/src
        name = jsonl.split("/projects/")[1].split("/")[0]
        cwd = "/" + name.lstrip("-").replace("-", "/")
    sessions.append((first, last, cwd, branch, prompts, sorted(files_edited), commands))

sessions.sort(key=lambda s: s[0])

print(f"=== CLAUDE CODE SESSION ACTIVITY ({day}, {day.strftime('%A')}) ===")
print(f"Sessions with activity: {len(sessions)}")
print()

for first, last, cwd, branch, prompts, files_edited, commands in sessions:
    print(f"--- {cwd}" + (f" (branch {branch})" if branch else "") + " ---")
    print(f"  Time: {first.strftime('%H:%M')} to {last.strftime('%H:%M')}")
    print(f"  User prompts: {len(prompts)}")
    if files_edited:
        print(f"  Files edited ({len(files_edited)}): {', '.join(files_edited[:15])}")
    if commands:
        print(f"  Commands run: {len(commands)}; the last few:")
        for description in commands[-8:]:
            print(f"    . {description[:160]}")
    print("  Prompts, in order:")
    for when, text in prompts[:40]:
        print(f"    {when.strftime('%H:%M')} {' '.join(text.split())[:300]}")
    print()
PYEOF
```

2. Work out the day's items from the prompts, in the order they happened. An item is one piece of work (a ticket, a bug, a bring-up step), not one prompt and not one session. Several sessions on the same thing are one item; one session that changed subject is several.

3. For each item decide where it stands at the end of the day. Use the last prompts on it and the last commands run, not the first ones. If the session ended on a question, an error, or work that was started but not committed, built or tested, it is not done. When the script output does not show how something ended, say so; do not guess that it finished.

4. Write the status in this order:
   - Done: what was finished, one line each. Include the ticket key or branch when the prompts name one.
   - In progress: what was started and is not finished, with what is left.
   - Blocked: what is waiting on a person, a system or a decision, and on whom or what.
   - Next: the next two or three things to do, the most pressing first, taken from what is in progress and blocked.

   Leave out a section that is empty.

## Output Format

The status gets pasted into chat or said aloud at stand-up, so write plain text and keep it short:

- No headers (#), no bold, italic, backticks or tables.
- Section titles are plain lines on their own, followed by a blank line.
- Each item is its own line starting with "- ", in one or two plain sentences.
- No em dashes, en dashes, smart quotes or ellipsis characters.
- At most about 15 lines in total. Merge small items before dropping any.

Say what was done and where it stands, not how Claude helped. Do not list prompts, sessions, file counts or times.
