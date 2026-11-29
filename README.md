0.64.2: vague-wording rule ignores "if needed" when it describes a backout.

STEP 0 (read-only, then STOP for my OK):
1) Find the rule that reports 'The Details field says "<phrase>" without giving a reason'.
   Report its ID, severity, which fields it reads and its phrase list.
2) Proposed exception: do not flag "if needed", "if required", "if necessary", "as needed",
   "when needed" (and the rule's similar conditional phrases) when the same sentence is about
   backing out, i.e. one of these words is within 6 words of the phrase:
   backout, back out, rollback, roll back, failback, fail back, fallback, fall back,
   switch back, switched back, revert, restore.
   Every other use stays flagged.
3) Live counts (all pages, codes and counts only): findings today; how many the exception
   removes; how many stay; score and verdict changes.
4) Write work/vague_review.md: change number, matched phrase, the sentence (max 160 chars,
   Details/Notes only, no names), removed or kept. Then stop.

STEP 1 (after my OK): build.
- Add the exception with the word list in the rule's config, not hard-coded.
- "How this was assessed": add "A conditional phrase describing a backout (e.g. 'backout if
  needed') is not flagged; a backout only happens if something goes wrong."
- Tests: "PDC3 will remain available for quick backout if needed" -> no finding;
  "If needed, traffic can be switched back to PDC3" -> no finding; "deploy the patch if
  needed" -> finding; "we will restart services as needed" -> finding.
- Docs (rules catalogue, user guide), CHANGELOG 0.64.2, pyproject 0.64.2.

Verification: ruff; crq rules validate; tests for changed modules plus test_security;
browser -k review. Report old -> new rule set ID and the live counts again.
No git, no baseline, no audit. Do not read cr_core/config.py, cr_core/history/config.py or
.env. Never delete anything under work/history/. No heredocs (not even empty ones),
python -c, python - or stdin redirects. Delete work/vague_review.md at the end.

git add -A
git status
git commit -m "0.64.2: 'if needed' describing a backout is not vague wording" -m "- The vague-wording rule no longer flags 'if needed', 'if required', 'as needed' and similar
  when the sentence is about backing out (backout, rollback, fallback, switch back, revert,
  restore); other uses are still flagged
- Word list kept in the rule config; How this was assessed explains the exception
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push