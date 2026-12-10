python3 - 20261209-103438-e9c3f3 <<'EOF'
import json, re, sys
from datetime import datetime
from pathlib import Path

run = Path(".vuln-remediation/runs") / sys.argv[1]
entries = []
for line in (run / "run-log.jsonl").read_text(encoding="utf-8").splitlines():
    try:
        e = json.loads(line)
    except ValueError:
        continue
    entries.append(e)
entries.sort(key=lambda e: e.get("seq", 0))

def when(e):
    return datetime.fromisoformat(str(e.get("time")).replace("Z", "+00:00"))

def label(e):
    text = re.sub(r"https?://\S+", "[url]", str(e.get("text") or ""))
    data = e.get("data") if isinstance(e.get("data"), dict) else {}
    if e.get("kind") == "evidence":
        text = str(data.get("file") or text)
    return f"{e.get('kind')}: {text}"[:90]

def mins(s):
    return f"{int(s // 60)}m{int(s % 60):02d}s"

waits = ("reply", "gate", "questions")
gaps, agent, developer = [], 0.0, 0.0
for before, after in zip(entries, entries[1:]):
    gap = (when(after) - when(before)).total_seconds()
    who = "developer" if after.get("kind") in waits else "agent/scripts"
    if who == "developer":
        developer += gap
    else:
        agent += gap
    gaps.append((gap, who, label(before), label(after)))

total = (when(entries[-1]) - when(entries[0])).total_seconds()
print(f"run {run.name}: {len(entries)} log entries over {mins(total)}")
print(f"agent and scripts: {mins(agent)}   waiting for the developer: {mins(developer)}")
reads = [e for e in entries if e.get("kind") == "read"]
sites = [e for e in entries if e.get("kind") == "site"]
print(f"pages recorded as read: {len(reads)}   site entries: {len(sites)}")

print("\nstages (time from one milestone to the next):")
marks = []
for e in entries:
    data = e.get("data") if isinstance(e.get("data"), dict) else {}
    name = None
    if e.get("kind") == "start":
        name = "start"
    elif e.get("kind") == "step":
        name = str(e.get("text"))
    elif e.get("kind") == "evidence" and data.get("file") in ("preflight.json", "tests-baseline.json", "plan-code.json", "report.json"):
        name = data.get("file") + " written"
    elif e.get("kind") == "gate" or (e.get("kind") == "reply" and data.get("gate")):
        name = "reply at " + str(data.get("gate"))
    if name:
        marks.append((when(e), name[:60]))
for (t1, n1), (t2, n2) in zip(marks, marks[1:]):
    print(f"  {mins((t2 - t1).total_seconds()):>8}  {n1}  ->  {n2}")

print("\nlongest 20 gaps between log entries:")
for gap, who, before, after in sorted(gaps, reverse=True)[:20]:
    print(f"  {mins(gap):>8}  [{who}]  after {before}  |  before {after}")
EOF