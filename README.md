Read-only measurement: relaxing the template-wording check (CV-19) for the two Justification
questions. No code, config, rule or baseline changes. No git.

Proposed relaxed matching (only for these two questions; all other questions stay exact):
- "Justification" (first question): a heading that starts with "Justification" (case-insensitive),
  colon optional, any words after it, and is the first Justification heading in the assessment.
- "Justification on why the change cannot be deferred": a heading that starts with
  "Justification" and contains defer/deferred/deferral, OR any "Justification..." heading placed
  after the "Can this be deferred 3 to 5 days" question, OR "If No, provide justification".
Answers are still read by meaning (CV-15 unchanged).

Live, all pages (Planning In Progress, Scheduled For Approval, Scheduled), codes and counts only:
1) CV-19 today: findings, how many list each of the two Justification questions, and the 10
   most common headings written for each (heading text only, max 80 chars).
2) With the relaxed matching: how many of those headings now match; CV-19 findings that
   disappear entirely vs. list fewer questions; score and verdict changes.
3) Risk check: cases where the relaxed rule would match the wrong question (e.g. the first
   Justification heading actually mentions deferral, or two headings both start with
   "Justification" and positions are ambiguous). Count and give example headings.
4) N/A check: for "Justification on why the change cannot be deferred", how many answers are
   N/A (or NA / Not applicable) when the deferral answer is Y, and whether CV-15 flags them
   today.
Write work/cv19_justification_review.md (change number, question, heading as written, matches
today Y/N, matches relaxed Y/N, deferral answer Y/N, Q9 answer is N/A Y/N). Headings only, never
answer text, no names. I will delete it.
Usual rules: no heredocs, python -c, python - or stdin; no sed -i on Python files; do not read
cr_core/config.py, cr_core/history/config.py or .env; never delete anything under work/history/.
Stop and report.