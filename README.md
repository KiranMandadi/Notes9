0.67.1: CC-05 labelled as an advisory, matching how it scores.
CC-05 (restricted period) has severity: Minor in change-class.yaml, but the restricted_window
check always returns an advisory (0 points, decided in 0.60.0). Make the pack say what it does:
set CC-05 to the same advisory severity/status the other advisory rules use (e.g. CV-11), keep
locked: true, and remove the force-to-advisory special case in the check if it becomes redundant
(keep it if anything else relies on it; say which).
Results must be identical: same findings, 0 points, same messages, "Worth a look" placement.
Update the Rules page counts and their browser test if the advisory count changes, the rules
catalogue, CHANGELOG 0.67.1 and pyproject 0.67.1.
Verification: ruff; crq rules validate; tests for changed modules plus test_enterprise;
browser -k rules and -k review. Report old -> new rule set ID and confirm live CC-05 findings and
all scores are unchanged (codes and counts only). No git, no baseline, no audit. Read
.github/copilot-instructions.md first. No heredocs, python -c, python - or stdin; no sed -i on
Python files; do not read cr_core/config.py, cr_core/history/config.py or .env; never delete
anything under work/history/.


git add -A
git status
git commit -m "0.67.1: CC-05 labelled as advisory" -m "- CC-05 (restricted period) marked advisory in the rule pack, matching how it has scored
  since 0.60.0 (0 points); Rules page and catalogue show it correctly
- No change to findings or scores
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push