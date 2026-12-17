Decisions:

1. Pack version: PATCH bump, per the pack schema (label = wording). My "minor" was wrong.

2. Yes, include the 6 active rules with advisory_when (CC-13, CV-14, CV-15, CV-16, CV-19, INF-05). Add fix_label: Check to them too. When scored they must still show "Fix"; only their advisory display changes.

Guard test: every rule that can be advisory (status: shadow OR has advisory_when) has fix_label "Check". Add one test that a scored finding of an advisory_when rule (e.g. CC-13 before Scheduled) still shows "Fix", and the same rule at Scheduled or later shows "Check".

Leave all other wording unchanged (including "If it applies" notes). Keep the 3 existing default-"Fix" tests as they are.

Proceed to Step 1. Report: rules changed (count and IDs), packs and their old → new versions, test results, the old and new rule set IDs, and confirm that scores, verdicts and finding counts are identical before and after.