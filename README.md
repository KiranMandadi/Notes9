python scripts/check.py --update-baseline
python scripts/check.py --audit

git status
git diff --stat

git add -A
git commit -m "0.68.2: advisory findings use Check label; CC-01 lead time advisory

- CC-01 (Normal lead time) moved to shadow (0.68.1); class suggestion unchanged
- fix_label: Check on all 17 rules that can be advisory, plus guard test
- Pack patch bumps; rule set 7273a807; scores/verdicts unchanged by labels"
git push