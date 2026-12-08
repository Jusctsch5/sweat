# Sprint Status - Sprint Activity Summary

Scan Claude Code sessions for a sprint period and write a retrospective summary file.

Arguments: `$ARGUMENTS`

- Two dates (e.g. `2026-06-01 2026-06-21`): start and end of the sprint, inclusive.
- One date: that start date through today.
- No dates: the last 3 weeks.
- An optional trailing path (e.g. `2026-06-01 2026-06-21 ~/retros`) sets the output directory. Default is `~/sprint-retros`.

## Instructions

1. Use the Bash tool to run the following Python script. It scans session JSONL files under `~/.claude/projects/` across all project directories:

```bash
python3 << 'PYEOF'
import json, os, glob, datetime
from collections import defaultdict

args = [a for a in "$ARGUMENTS".split() if not a.startswith(("~", "/", "."))]
today = datetime.date.today()

if len(args) >= 2:
    start_date = datetime.date.fromisoformat(args[0])
    end_date = datetime.date.fromisoformat(args[1])
elif len(args) == 1:
    start_date = datetime.date.fromisoformat(args[0])
    end_date = today
else:
    start_date = today - datetime.timedelta(days=21)
    end_date = today

cutoff = datetime.datetime.combine(start_date, datetime.time.min).timestamp()
end_cutoff = datetime.datetime.combine(end_date + datetime.timedelta(days=1), datetime.time.min).timestamp()
projects_dir = os.path.expanduser("~/.claude/projects")

sessions = []
for jsonl in glob.glob(os.path.join(projects_dir, "*", "*.jsonl")):
    mtime = os.path.getmtime(jsonl)
    if mtime < cutoff or mtime >= end_cutoff:
        continue

    project_dir_name = jsonl.split("/projects/")[1].split("/")[0]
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
        "user_messages": user_messages,
        "tools_used": sorted(tools_used),
        "files_edited": sorted(files_edited),
        "msg_count": len(user_messages),
    })

by_project = defaultdict(list)
for s in sessions:
    by_project[s["project"]].append(s)

for proj in by_project:
    by_project[proj].sort(key=lambda s: s["date"])

sorted_projects = sorted(by_project, key=lambda p: len(by_project[p]), reverse=True)

all_dates = [s["date"] for s in sessions if s["date"] != "unknown"]
date_range_start = min(all_dates) if all_dates else str(start_date)
date_range_end = max(all_dates) if all_dates else str(end_date)

print(f"=== SPRINT STATUS: CLAUDE CODE ACTIVITY ({date_range_start} to {date_range_end}) ===")
print(f"Generated: {datetime.datetime.now().isoformat()[:19]}")
print(f"Total sessions: {len(sessions)}")
print(f"Projects touched: {len(sorted_projects)}")
print()

for proj in sorted_projects:
    proj_sessions = by_project[proj]
    all_files = set()
    total_msgs = 0
    for s in proj_sessions:
        all_files.update(s["files_edited"])
        total_msgs += s["msg_count"]

    print("=" * 60)
    print(f"PROJECT: {proj}")
    print(f"  Sessions: {len(proj_sessions)} | Messages: {total_msgs} | Files edited: {len(all_files)}")
    print()

    by_date = defaultdict(list)
    for s in proj_sessions:
        by_date[s["date"]].append(s)

    for date in sorted(by_date):
        print(f"  [{date}]")
        for s in by_date[date]:
            print(f"    Session ({s['msg_count']} msgs, {s['first_ts']} to {s['last_ts']})")
            if s['files_edited']:
                print(f"      Files: {', '.join(s['files_edited'][:8])}")
            print("      Prompts:")
            for msg in s['user_messages'][:10]:
                clean = msg.split("<system-reminder>")[0].strip()
                if clean:
                    print(f"        - {clean[:200]}")
        print()

    if all_files:
        print("  All files edited across sprint:")
        for f in sorted(all_files):
            print(f"    - {f}")
        print()
PYEOF
```

2. After running the script, write a sprint retrospective to `<output dir>/retro-YYYY-MM-DD.md`, creating the directory if needed. `YYYY-MM-DD` is the sprint end date. The file contains:

### Header

Sprint date range from the data, total sessions, projects touched.

### Per-project section

One section per project, named by its repo directory:

- What was done: group related sessions into work items or themes, not one bullet per session. "Bug fix: crash on renamed directories" rather than "3 sessions editing rename.c".
- Key outcomes: what shipped, what merged, what is still in progress.
- Files changed: notable files only, not every edit.
- Tickets and branches: any ticket IDs or branch names that appear in the prompts.

### Sprint summary

- Major accomplishments across all projects.
- Unfinished work and carry-over items.
- Themes: debugging, new features, infrastructure, tooling.

3. Print the path of the file that was written.

## Output Format

Clean markdown, `##` header per project, bullet points throughout. Useful for a standup or sprint review: a reader should understand what was accomplished without wading through session logs.
