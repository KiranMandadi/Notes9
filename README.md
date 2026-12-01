Read-only research: CI relationship types. No code, config, rule or baseline changes. No git.
Live, all pages, codes and counts only:
1) How CIs are linked: changes with a Configuration Item linked as Impacts only, Related to only,
   both, any other relationship type (list types and counts), or no CI at all.
2) CV-11 today: findings split by "no CI at all" vs "CI linked with another relationship (which)".
3) Overlap check if "Related to" CIs also counted: how many changes would get overlaps, the
   distribution of overlap counts per change (0, 1, 2-5, 6+), and the 10 CIs that cause the most
   overlaps (CI names are fine; no change numbers in chat).
4) Report where the overlap check and CV-11 read the relationship type (config key or code).
Write work/ci_rel_review.md (change number, CI name, relationship type, overlaps today vs with
Related to). I will delete it. Usual rules: no heredocs, python -c, python - or stdin; do not read
the config files or .env; never delete anything under work/history/. Stop and report.