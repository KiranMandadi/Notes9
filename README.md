Neither A nor B. Instead: remove "back out if needed", "roll back if needed" and
"rollback if needed" from vague_phrases in quality_rules.yaml. A conditional backout is
never a vague claim. Do not add any generic conditional phrases and do not add the
exception. The remaining phrases (no impact, no risk, should be fine, tbd, to be confirmed)
are unchanged.
- "How this was assessed": add "Conditional backout wording ('back out if needed') is not
  flagged; a backout only happens if something goes wrong."
- Tests: "PDC3 will remain available for quick backout if needed" -> no finding;
  "roll back if needed" -> no finding; "no impact" without a reason -> finding (unchanged).
- Confirm CRQ000002498332 no longer gets Q-VAGUE-01 (expected 70 -> 90).
- Docs, CHANGELOG 0.64.2, pyproject 0.64.2.
Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID and live Q-VAGUE-01 counts before -> after
(all pages, codes and counts only), score and verdict changes. No git, no baseline, no
audit. Usual rules. Delete work/vague_review.md at the end.


git add -A
git status
git commit -m "0.64.2: conditional backout wording is not a vague claim" -m "- Q-VAGUE-01 no longer lists 'back out if needed', 'roll back if needed' and 'rollback if
  needed': a backout only happens if something goes wrong
- No new phrases added; 'no impact', 'no risk', 'should be fine', 'tbd' and 'to be
  confirmed' still need a reason
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push