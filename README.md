TASK: Make the Normal-change lead-time finding advisory (shadow). Message today: "A Normal change is planned N working days after it was submitted; at least 3 are needed." (shown as MAJOR, -20). Change nothing else.

STEP 0: DISCOVERY (report, then stop for my OK)
a) Rule ID and pack file that produce this finding.
b) Does that rule ID cover ONLY the Normal-class lead time, or also other classes/checks (e.g. Expedited, Emergency)? List every condition that rule ID can fire on.
c) How CC-05 was moved to shadow in 0.67.1 (the field changed and the label/wording handling), so we follow the same pattern.
d) Tests that assert this rule's severity or score impact.
Report codes and counts only.

STEP 1: CHANGE (after my OK)
- If the rule covers only Normal lead time: set status: shadow in its pack, exactly as CC-05. Keep the rule ID, severity field, threshold (3 working days), working-day calculation and message unchanged.
- If it also covers other classes/checks: STOP and tell me. Do not split the rule yourself.
- Score impact becomes 0; the finding shows under Advisory, not "Issues to fix", and it must not drive the headline/verdict.
- Check that the "How to fix" text and any label read correctly for an advisory (same handling as CC-05). If a wording change is needed, show me the before/after first.
- Rules page: the rule shows as advisory/shadow; the "in use" and Locked counts update correctly.

TESTS:
- Update only the tests that assert this rule's severity/score.
- Add: a Normal change with 2 working days lead time → finding present as advisory, score impact 0, verdict not lowered by it.
- Full suite passes.

DOCS: CHANGELOG entry and next patch version. Guide/Rules text if it lists this rule as Major.

RULES:
- Never read cr_core/config.py, cr_core/history/config.py or .env.
- No inline Python (heredoc / python -c / python -), no sed -i, no git, no crq login, no Remedy writes.
- Do NOT run --update-baseline (I run it). Run `python scripts/check.py --audit` and report the old and new rule set ID (the ID is expected to change).
- In chat: codes and counts only.
- Report: rule ID, files changed, tests changed/added, results, rule set IDs.