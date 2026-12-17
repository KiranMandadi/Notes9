TASK: Make the action label consistent in "Worth a look": every advisory (status: shadow) rule shows "Check", not "Fix". Label only. Change nothing else.

STEP 0: DISCOVERY (report, then stop for my OK)
- List every rule with status: shadow: rule ID, pack file, current fix_label (or "default Fix" if none).
- Confirm that fix_label affects only the label shown before the how-to text (page, CLI, HTML report, JSON API), and nothing in scoring or logic.
Report IDs and labels only.

STEP 1: CHANGE (after my OK)
- For each shadow rule that isn't already "Check", add fix_label: Check in its pack (same as CC-05 and CC-01).
- Do not change any message, how_to_meet, action, severity, status, threshold or rule ID.
- Bump the minor version of each pack you touch (follow the pack schema rule), and bump the app patch version.
- Regenerate the rules catalogue if it shows labels.

TESTS:
- Add a guard test: every rule with status: shadow has fix_label "Check". This stops future advisories from drifting.
- Update any test that asserts "Fix" for these rules.
- Full suite passes.

DOCS: CHANGELOG entry ("Advisory findings now all use the Check label").

RULES:
- Never read cr_core/config.py, cr_core/history/config.py or .env.
- No inline Python (heredoc / python -c / python -), no sed -i, no git, no crq login, no Remedy writes.
- Do NOT run --update-baseline (I run it). Run the audit and report the old and new rule set IDs. Confirm that scores, verdicts and finding counts are identical before and after (label-only change).
- In chat: codes and counts only.