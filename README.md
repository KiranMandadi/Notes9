0.65.1: CV-11 message names the CI linked with another relationship. Wording only.

CV-11 logic is unchanged: it fires at every stage when no Configuration Item is linked as
Impacts. Do not count "Related to" anywhere (CV-11 and the overlap check keep reading Impacts
only).

1) Message when one or more links of request type "Configuration Item" exist but none is
   Impacts (ignore Jira issues, CRQs and every other request type):
     "<CI name> is linked as '<relationship>', not 'Impacts'."
   Up to 3 CIs, then "and N more". Fix:
     "Add it as an impacted application so it's linked as Impacts." (plural: "Add them as
     impacted applications so they're linked as Impacts.")
2) When no Configuration Item is linked at all: keep today's message and fix.
3) "How this was assessed" -> What was found: list the CI names with their relationship type
   (CIs only).
4) Tests: CI linked only as Related to -> new message naming it; two CIs; four CIs ("and 1
   more"); Jira issue linked as Related to with no CI -> today's message (Jira never named);
   CI linked as Impacts -> no finding.
5) CHANGELOG 0.65.1; pyproject 0.65.1.

Verification: ruff; tests for changed modules; browser -k review. Report whether the rule set
ID changed, and live CV-11 counts split by "CI linked with another relationship" vs "no CI at
all" (all pages incl. Planning In Progress; codes and counts only).
No git, no baseline, no audit. Delete work/ci_rel_review.md. Usual rules: no heredocs,
python -c, python - or stdin; do not read the config files or .env; never delete anything
under work/history/.


git add -A
git status
git commit -m "0.65.1: CV-11 names the CI linked with another relationship" -m "- When a Configuration Item is linked only as 'Related to' (or another type), the advisory
  names it and says to add it as an impacted application
- Jira and other non-CI links are never named; no CI at all keeps today's message
- Wording only; CV-11 still fires at every stage and counts Impacts only"
git push