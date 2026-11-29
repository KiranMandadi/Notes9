0.65.0: new advisory rule: Organizational CAB sign-off recorded (Risk Level 4 and 5).

STEP 0 (read-only, then STOP for my OK). Live, all pages, codes and counts only:
- changes at Risk Level 3, 4 and 5 (report each level separately);
- for each level: how many have an "Organizational CAB Review" Work Detail (non-Internal);
  of those, how many have both "CAB Approval Date" and "CAB Facilitator" filled, only one,
  or neither; how many have more than one such entry;
- the date formats seen in "CAB Approval Date" (e.g. 11/19/2026), counts only.
Write work/cab_review.md: change number, risk level, work item present (Y/N), date filled
(Y/N), facilitator filled (Y/N). Never the facilitator name, no names at all. Then stop.

STEP 1 (after my OK): build.
1) New rule (next free CC id in the change-class pack), advisory (0 points), applies when
   Risk Level is 4 or 5 (levels in config, so they can be changed later).
2) Read the latest non-Internal Work Detail of type "Organizational CAB Review". In its
   Notes find the labels "CAB Approval Date:" and "CAB Facilitator:" (case-insensitive,
   colon optional, value on the same line or the next line).
   - Filled: any non-blank value that isn't a placeholder (blank, TBD, TBA, "-", [todo],
     N/A). The date must be readable as a date.
   - Privacy: the facilitator value is only checked for presence; never quote, store, log
     or display it. The date may be shown.
3) Messages (advisory, under "Worth a look"):
   - no work item: "Risk Level <n>: no Organizational CAB Review is recorded in Work Detail."
   - missing value(s): "Organizational CAB Review: '<CAB Approval Date>' / '<CAB Facilitator>'
     has no value." (list only the missing ones; "CAB Approval Date isn't a readable date"
     when it's filled but not a date).
   Fix label "Check": "Record the CAB Approval Date and CAB Facilitator in the
   Organizational CAB Review Work Detail once the CAB has reviewed the change."
   "How this was assessed": what was checked, what was found, why advisory ("the sign-off
   is recorded after the CAB meets, so it may still be pending").
4) Scope: all classes except Standard, Latent and Emergency; advisory at every stage.
5) At a glance -> Risk: add "Org CAB" row for Risk Level 4/5: "Signed off · <date>" or
   "Not recorded" (neutral text, never the facilitator name).
6) Tests (made-up fixtures): both filled -> no finding; date missing; facilitator missing;
   both missing; no work item; Risk Level 3 -> no finding; value on next line; placeholder
   "TBD" -> missing; unreadable date; Internal-only entry -> treated as no work item;
   facilitator name never appears in any output.
7) Docs (rules catalogue, user guide), CHANGELOG 0.65.0, pyproject 0.65.0.
Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID and live counts (all pages, codes and
counts only): findings by message type and risk level; score/verdict changes (expected none).
No git, no baseline, no audit. Do not read cr_core/config.py, cr_core/history/config.py or
.env. Never delete anything under work/history/. No heredocs (not even empty ones),
python -c, python - or stdin redirects. Delete work/cab_review.md at the end.