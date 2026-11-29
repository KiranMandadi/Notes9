0.65.0 amendment: CC-14 runs only from Scheduled For Approval onward.
The Organizational CAB Review work item is added by the workflow when a change is
submitted, so at Planning In Progress (and earlier draft statuses) it can't exist yet.
1) CC-14 and the At a glance "Org CAB" row apply only when Remedy status is Scheduled For
   Approval or later (Scheduled, Implementation In Progress, ...). Keep the statuses in the
   org_cab_review config. Before that: no finding and no row.
2) Read-only first: report how many Risk Level 4/5 changes in Planning In Progress have the
   work item (expected 0) and how many in Scheduled For Approval or later don't (codes and
   counts only). If any Planning change has it, tell me before changing anything.
3) Tests: Planning In Progress + Risk Level 4 + no work item -> no finding, no row;
   Scheduled For Approval + no work item -> finding.
Report live CC-14 counts before -> after (all pages incl. Planning). Same rules; no git, no
baseline, no audit.

git add -A
git status
git commit -m "0.65.0: Organizational CAB sign-off check for Risk Level 4 and 5" -m "- New advisory rule CC-14: Risk Level 4/5 changes from Scheduled For Approval onward need
  an Organizational CAB Review Work Detail with CAB Approval Date and CAB Facilitator
  filled; a missing item, missing values or an unreadable date are listed
- Not checked before submission (the workflow adds the work item when submitted)
- Facilitator only checked for presence, never shown or stored by the rule
- At a glance shows 'Org CAB: Signed off · <date>' or 'Not recorded'
- Advisory only; no score or verdict change; levels and statuses kept in config
- Rule set 0137c770 -> <new> (change-class 4.1.0); baseline, docs, CHANGELOG and tests updated"
git push