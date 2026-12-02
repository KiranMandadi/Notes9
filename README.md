Continue 0.66.0, which a previous session started but didn't finish. Check `git status` and
`git diff` first to see what's already done, then complete only what's missing:

1) Retire Q-VAGUE-04 ("No impact" during backout comes with a reason) with status: retired
   (id reserved, history still shows its title). Remove code, config keys and texts used only by
   it; bump the core pack version.
2) Q-VAGUE-01 must not flag a "no impact" answer on an "Impact During Backout:" line in the
   Backout plan. Other "no impact" claims are unchanged.
3) Tests: "Impact During Backout : No impact" -> no finding from any rule; "No impact" in Notes
   without a reason -> Q-VAGUE-01 as today; Q-VAGUE-04 never fires. Fix any test that counts
   rules or rule packs (e.g. the browser test asserting the number of rules).
4) Docs (rules catalogue, user guide), CHANGELOG 0.66.0, pyproject 0.66.0.

Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID, live Q-VAGUE-04 / Q-VAGUE-01 counts before ->
after (all pages, codes and counts only), score and verdict changes.
No git, no baseline, no audit. Read .github/copilot-instructions.md first. No heredocs,
python -c, python - or stdin; no in-place `sed -i` edits on Python files (use the editor); do not
read cr_core/config.py, cr_core/history/config.py or .env; never delete anything under
work/history/; delete temporary files in work/.

git add -A
git status
git commit -m "0.66.0: 'Impact During Backout: No impact' is a valid answer" -m "- Q-VAGUE-04 retired: a backout plan answering 'No impact' is no longer flagged
- Q-VAGUE-01 ignores the 'Impact During Backout:' line, so the same answer isn't flagged twice
- Other 'no impact' claims still need a reason
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push