Decisions:

1. Class suggestion: Option A. Make the one-line change so class_from_rules uses the lead-time rule when its status is active OR shadow (never retired). The suggestion must behave exactly as today. Add a test: with CC-01 in shadow, crq draft suggest still suggests the same class for a short-lead-time change as it did before.

2. Fix label: use fix_label: Check (same as CC-05). Keep the how_to_meet and action text unchanged.

3. Measurement: OK. Save the current audit output under work/ first, make the change, then compare. Report: CC-01 finding count before/after (should be equal), and the number of changes whose score and verdict moved (counts only, e.g. Needs work → Ready: n). Don't commit or keep anything outside work/.

Also:
- Bump the change-class pack minor version (4.2.0 → 4.3.0), as the schema requires for a move to shadow, and bump the app patch version.
- Update the 6 assertions and the browser tiles test as you listed (Active 64, Advisory 11, Locked "6 of the 75 in use").
- Do not run --update-baseline. Report the old and new rule set IDs.

Proceed to Step 1.