Read-only research: changes that completed with complications or failed — where is the reason
recorded? No code, config, rule or baseline changes. No git.

1) Find the outcome values. Report which field(s) hold the outcome on the change (Status, Status
   Reason, Closure/Performance fields, or other) and the exact values seen, with counts, for
   changes that reached Completed or Closed in the last 90 days (same class scope as the audit;
   Emergency reported separately). Identify the values meaning "completed with complications"
   (or "Successful with issues" etc.) and "failed"/"unsuccessful"/"backed out".
2) For those changes only (all pages), check every place a reason could be written and report
   how many changes have something there:
   - Status Reason / closure fields (text present: yes/no)
   - Notes / Details field after the Executive Summary (any closure or outcome text)
   - Work Detail entries added after the scheduled start: by type (e.g. General Information,
     Closure, Backout, Customer Communication) — non-Internal only; count Internal entries
     separately but never read them
   - Tasks: implementation/backout/validation task status (Closed, Cancelled, Failed, Bypassed),
     task Status Reason, and task notes/work info with outcome text
   - Relationships: linked Incidents or Problems (by relationship type, e.g. Caused By, Related
     to), and whether they were created after the scheduled start
   - Backout: was a backout task executed or a backout mentioned
3) Coverage summary: per outcome value, how many changes have a usable reason in at least one
   place, in which place it most often appears, and how many have nothing anywhere.
4) Classify the reasons found into broad themes by keywords (e.g. backout performed, partial
   deployment, extended window/overrun, validation failed, incident raised, environment or
   access issue, vendor/third party, other). Counts only.
5) Write work/outcome_review.md: change number, class, outcome value, where a reason was found
   (columns per place: Y/N), theme, linked incident Y/N, and a reason excerpt (max 160 chars,
   non-Internal sources only, no personal names — replace any name with [name]). I will delete it.

Codes and counts only in chat; no change numbers or quotes. Do not read cr_core/config.py,
cr_core/history/config.py or .env. Never delete anything under work/history/. No heredocs (not
even empty ones), python -c, python - or stdin; no sed -i on Python files; use a script file in
work/ and delete it afterwards. Stop and report.