0.66.0: "Impact During Backout: No impact" is a valid answer.

1) Retire Q-VAGUE-04 ("No impact" during backout comes with a reason) with status: retired
   (id reserved, history still shows its title). Remove code, config keys and texts used only by
   it; list any helper kept because another rule uses it. Bump the core pack version.
2) Q-VAGUE-01 must not flag the same thing: a "no impact" (or similar) answer on an
   "Impact During Backout:" line in the Backout plan is never a vague claim. Other "no impact"
   claims (Summary, Notes, elsewhere in the Backout plan, Deployment strategy) are unchanged.
3) Tests: "Impact During Backout : No impact" -> no finding from any rule; "No impact" in the
   Notes without a reason -> Q-VAGUE-01 as today; Q-VAGUE-04 never fires.
4) Docs (rules catalogue, user guide), CHANGELOG 0.66.0, pyproject 0.66.0.

Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID and live counts (all pages, codes and counts
only): Q-VAGUE-04 and Q-VAGUE-01 before -> after, score and verdict changes (scores can only go
up). No git, no baseline, no audit. Usual rules: no heredocs, python -c, python - or stdin; do
not read the config files or .env; never delete anything under work/history/.

git add -A
git status
git commit -m "0.66.0: 'Impact During Backout: No impact' is a valid answer" -m "- Q-VAGUE-04 retired: a backout plan answering 'No impact' is no longer flagged
- Q-VAGUE-01 ignores the 'Impact During Backout:' line, so the same answer isn't flagged twice
- Other 'no impact' claims still need a reason
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push