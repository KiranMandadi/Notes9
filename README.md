TASK: Read-only. Find 1–2 live CRQs where CC-01 (Normal lead time, now advisory) fires, for testing. No code or file changes.

- Use the existing live search, the same one the Pending page / crq summary uses, against live Remedy (not history, not cache).
- Candidates: Class = Normal, open status (Draft through Scheduled For Approval / Scheduled), planned start in the future, within my configured support groups.
- Run the normal review (crq review <id> --skip-overlaps, no --html) on candidates until you have 2 where CC-01 fires. Stop after 2, or after reviewing 25 candidates, whichever comes first.
- For each match report ONLY: CRQ ID, Status, working days of lead time, score, verdict, and confirm CC-01 shows as advisory with label "Check" and 0 points.
- If none are found, report how many were checked and their lead-time range (counts only).

RULES: No Remedy writes, no crq login, no history writes, no files outside work/, no git, no inline Python. In chat: IDs, codes and counts only; no names or summaries.