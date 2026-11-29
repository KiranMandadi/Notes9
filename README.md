0.65.0 STEP 1: build the Organizational CAB sign-off rule. Risk Level 4 and 5 only.

Decisions on your three points: read "11/19/26" as a date and "11/192" as unreadable; a
label with nothing after it takes the next non-blank line as its value, unless that line
is the other label; the Risk Level 4 change reports the date missing.

1) New rule (next free CC id in the change-class pack), advisory (0 points), applies only
   when Risk Level is 4 or 5. Keep the levels in config. Bump the change-class pack version.
2) Read the latest non-Internal Work Detail of type "Organizational CAB Review". In its
   Notes find "CAB Approval Date:" and "CAB Facilitator:" (case-insensitive, colon optional,
   value on the same line or the next non-blank line as above).
   - Filled: any non-blank value that isn't a placeholder (blank, TBD, TBA, "-", [todo],
     N/A). The date must be readable as a date (mm/dd/yyyy or mm/dd/yy).
   - Privacy: the facilitator value is only checked for presence; never quote, store, log
     or display it. The date may be shown.
3) Messages (advisory, under "Worth a look"):
   - no work item: "Risk Level <n>: no Organizational CAB Review is recorded in Work Detail."
   - missing value(s): "Organizational CAB Review: <CAB Approval Date / CAB Facilitator /
     CAB Approval Date and CAB Facilitator> has no value." (list only the missing ones)
   - unreadable date: "Organizational CAB Review: CAB Approval Date isn't a readable date."
   Fix label "Check": "Record the CAB Approval Date and CAB Facilitator in the
   Organizational CAB Review Work Detail once the CAB has reviewed the change."
   "How this was assessed": what was checked, what was found, why advisory ("the sign-off is
   recorded after the CAB meets, so it may still be pending").
4) Scope: all classes except Standard, Latent and Emergency; advisory at every stage.
5) At a glance -> Risk: for Risk Level 4 and 5 add an "Org CAB" row: "Signed off · <date>"
   or "Not recorded" (neutral text; never the facilitator name). No row for other levels.
6) Tests (made-up fixtures): both filled -> no finding; date missing; facilitator missing;
   both missing; no work item; Risk Level 3 -> no finding and no At a glance row; value on
   the next line; "TBD" -> missing; "11/19/26" readable; "11/192" unreadable; Internal-only
   entry -> treated as no work item; facilitator name never appears in any output.
7) Docs (rules catalogue, user guide), CHANGELOG 0.65.0, pyproject 0.65.0.

Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID and live counts (all pages, codes and
counts only): findings by message type and risk level; score and verdict changes (expected
none). No git, no baseline, no audit. Do not read cr_core/config.py,
cr_core/history/config.py or .env. Never delete anything under work/history/. No heredocs
(not even empty ones), python -c, python - or stdin redirects. Delete work/cab_review.md at
the end.


git add -A
git status
git commit -m "0.65.0: Organizational CAB sign-off check for Risk Level 4 and 5" -m "- New advisory rule: Risk Level 4/5 changes need an Organizational CAB Review Work Detail
  with CAB Approval Date and CAB Facilitator filled; a missing item, missing values or an
  unreadable date are listed
- Facilitator only checked for presence, never shown or stored
- At a glance shows 'Org CAB: Signed off · <date>' or 'Not recorded' for Risk Level 4/5
- Advisory only; no score or verdict change; levels kept in config
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push