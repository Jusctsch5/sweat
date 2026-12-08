# Weekly Status - Session Activity Report

Review Claude Code sessions for the current week (Monday through the day asked) and produce a status summary of what was accomplished.

Arguments: `$ARGUMENTS`

- If a date is given (e.g. `2026-09-19`), report the week containing that date, from its Monday through that date inclusive.
- If no date is given, report from this Monday through today.

## Instructions

1. Use the Bash tool to run the following Python script. It scans session JSONL files under `~/.claude/projects/` across all project directories:

```bash
python3 << 'PYEOF'
import json, os, glob, datetime

args = "$ARGUMENTS".split()
ref = datetime.date.fromisoformat(args[0]) if args else datetime.date.today()
monday = ref - datetime.timedelta(days=ref.weekday())

start = datetime.datetime.combine(monday, datetime.time.min).timestamp()
end = datetime.datetime.combine(ref + datetime.timedelta(days=1), datetime.time.min).timestamp()
projects_dir = os.path.expanduser("~/.claude/projects")

sessions = []
for jsonl in glob.glob(os.path.join(projects_dir, "*", "*.jsonl")):
    mtime = os.path.getmtime(jsonl)
    if mtime < start or mtime >= end:
        continue

    project_dir_name = jsonl.split("/projects/")[1].split("/")[0]
    # Convert dir name back to path: -home-me-src becomes /home/me/src
    project_path = "/" + project_dir_name.lstrip("-").replace("-", "/")

    user_messages = []
    tools_used = set()
    files_edited = set()
    first_ts = None
    last_ts = None

    with open(jsonl) as f:
        for line in f:
            try:
                obj = json.loads(line)
            except Exception:
                continue

            ts = obj.get("timestamp")
            if ts:
                if not isinstance(ts, str):
                    ts = datetime.datetime.fromtimestamp(ts / 1000 if ts > 1e12 else ts).isoformat()[:19]
                if first_ts is None:
                    first_ts = ts
                last_ts = ts

            msg_type = obj.get("type")

            if msg_type == "user":
                content = obj.get("message", {}).get("content", "")
                if isinstance(content, str) and content.strip() and not content.startswith("<system"):
                    user_messages.append(content[:300])

            elif msg_type == "assistant":
                content = obj.get("message", {}).get("content", [])
                if isinstance(content, list):
                    for block in content:
                        if not isinstance(block, dict):
                            continue
                        if block.get("type") == "tool_use":
                            tool_name = block.get("name", "")
                            tools_used.add(tool_name)
                            inp = block.get("input", {})
                            if tool_name in ("Edit", "Write") and "file_path" in inp:
                                files_edited.add(inp["file_path"])

    if not user_messages:
        continue

    sessions.append({
        "project": project_path,
        "date": (first_ts or "")[:10] or "unknown",
        "first_ts": first_ts,
        "last_ts": last_ts,
        "mtime": datetime.datetime.fromtimestamp(mtime).isoformat()[:19],
        "user_messages": user_messages,
        "tools_used": sorted(tools_used),
        "files_edited": sorted(files_edited),
        "msg_count": len(user_messages),
    })

sessions.sort(key=lambda s: s["mtime"], reverse=True)

print(f"=== CLAUDE CODE SESSION ACTIVITY ({monday} to {ref}) ===")
print(f"Generated: {datetime.datetime.now().isoformat()[:19]}")
print(f"Sessions found: {len(sessions)}")
print()

for s in sessions:
    print(f"--- {s['project']} [{s['date']}] ---")
    print(f"  Time: {s['first_ts']} to {s['last_ts']}")
    print(f"  User messages: {s['msg_count']}")
    if s['files_edited']:
        print(f"  Files edited: {', '.join(s['files_edited'][:10])}")
    if s['tools_used']:
        print(f"  Tools used: {', '.join(s['tools_used'][:10])}")
    print("  User prompts:")
    for msg in s['user_messages'][:15]:
        clean = msg.split("<system-reminder>")[0].strip()
        if clean:
            print(f"    - {clean[:200]}")
    print()
PYEOF
```

2. After running the script, start with a short overall summary of the week across all projects, including anything still open going into next week. The summary always comes first.

3. After the summary, write a concise section per project directory. For each project:
   - Which repo was worked on, by its directory name
   - What the work was, summarized from the user's prompts rather than listed prompt by prompt
   - What was accomplished: files changed, builds run, issues resolved
   - Current status: completed, in progress, or blocked

   Group sessions in the same project into work items rather than reporting each session separately. List the items in the order they happened, but do not label them with days.

## Output Format

The report gets pasted into an email, so write plain text:

- No headers (#), no bold, italic, backticks or tables.
- Section titles are plain lines on their own, followed by a blank line.
- Each item under a section is its own line starting with "- ".
- No em dashes, en dashes, smart quotes or ellipsis characters.

Keep it scannable and focus on what was done, not on the mechanics of how Claude helped.
