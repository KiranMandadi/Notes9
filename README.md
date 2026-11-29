


git add -A
git status
git commit -m "0.64.2: conditional backout wording is not a vague claim" -m "- Q-VAGUE-01 no longer lists 'back out if needed', 'roll back if needed' and 'rollback if
  needed': a backout only happens if something goes wrong
- No new phrases added; 'no impact', 'no risk', 'should be fine', 'tbd' and 'to be
  confirmed' still need a reason
- Rule set <old> -> <new>; baseline, docs, CHANGELOG and tests updated"
git push