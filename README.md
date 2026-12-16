Answers to "Things to decide":

1. Overlaps: NOT needed. Use only the --skip-overlaps path (no report file). Leave overlaps out of the JSON entirely.

2. Logging: keep the existing _handle log line (with client IP). No separate log branch needed.

3. Gate: for /api/v1/ only, skip the session-cookie and allowed-networks checks. KEEP the Host check and the existing per-IP rate limit (return its normal 429 response in the JSON error format). Drop my separate concurrency limit; the existing rate limit replaces it. Keep the 30s timeout. Make the smallest change in _route that does this; every other route keeps its full gate.

4. Work entries in the JSON: keep entry type, date, view access (Public/Internal) and summary. Drop notes and attachment names for ALL entries. Internal entries stay as the page handles them today.

5. People: INCLUDE approvers. For each approval give the approver names/logins as the page shows them (signed_by, asked) and the approval status. Do NOT include work-entry submitters. Attestation, MD name and facilitator values must still never appear.

All of this applies only in the JSON serializer. The Review page keeps showing exactly what it shows today.

Update the tests: the redaction test must assert that no work-entry notes, no attachment names, no submitter values, and no attestation, MD name or facilitator values appear. Add a test that approver names and approval status ARE present. Add a test for 429 from the existing rate limit.

Proceed to Step 1.