TASK: Add a read-only JSON endpoint: GET /api/v1/changes/<CRQ> returns everything the Review page shows for that change, as JSON. Purely additive. Do NOT change any existing rule, pack, scoring, config, review logic or UI behaviour.

STEP 0: DISCOVERY (report, then stop and wait for my OK)
a) How does the Console (crq ui) build the Review page for one CRQ? Name the function(s) that return the data the template renders (change fields, score, verdict, findings, CIs, tasks, approvals, calendar, etc.).
b) Does that path write anything (history DB, cache, files)? Yes/no, and where.
c) How are routes registered in the Console server?
d) The existing CRQ ID validation pattern, if any.
e) Where the existing redaction happens (attestation, MD name, facilitator, Internal Work Detail): in the data layer or in the template?
Report names and yes/no only. No code yet.

STEP 1: DESIGN (after my OK)
- New module only, e.g. cr_core/api/change_json.py, plus ONE line in the existing server to register the route. No other edits to existing files.
- The endpoint calls the SAME function the Review page uses (black box) and serializes its result. Do not re-query Remedy separately, and do not re-implement any rule or score.
- If redaction happens in the template (Step 0e), apply the same redaction in the serializer.
- Live Remedy data only, never cached.
- Read-only: GET (and OPTIONS for CORS) only. It must NOT write to the history DB or any file. If the Review path writes history, call the non-writing variant, or stop and ask me.

RESPONSE SHAPE (stable, versioned):
{
  "schema_version": "1.0",
  "tool_version": "<changelens version>",
  "rule_set_id": "<current id>",
  "generated_at": "<ISO 8601 with offset>",
  "change_id": "CRQ...",
  "change": { ...fields the Review page displays... },
  "review": { "score": n, "verdict": "Ready|Needs work|Blocked", "counts": {...}, "findings": [ {rule_id, severity, status, title, message} ] },
  "sections": { ...any other panels the page shows (CIs, tasks, approvals, calendar/freeze, etc.)... }
}
- Use field keys in snake_case. Dates in ISO 8601. Keep every finding the page shows, including advisory/shadow ones with their status.
- Content-Type: application/json; charset=utf-8.
- ?download=1 adds Content-Disposition: attachment; filename="<CRQ>.json".

ERRORS (JSON body {"error": code, "message": text}, with the same CORS headers):
- 400 invalid_id: fails the CRQ pattern (validate before any Remedy call)
- 404 not_found: CRQ doesn't exist
- 429 busy: concurrency limit reached
- 502 remedy_unavailable: Remedy error or timeout
- 500 internal_error: anything else. No stack traces or internals in the body.

ACCESS: Open, by design. No token, no allowed-caller list, no login, no origin restriction.
- CORS on all API responses: Access-Control-Allow-Origin: *, Access-Control-Allow-Methods: GET, OPTIONS, Access-Control-Allow-Headers: Content-Type. Answer an OPTIONS preflight with 204. No Allow-Credentials header.
- Apply CORS to /api/v1/ routes only. Existing Console pages stay unchanged.
- Keep redaction exactly as the Review page applies it (attestation, MD name, facilitator, Internal Work Detail never included).
- Protect Remedy: allow at most 4 concurrent API requests (extra requests get 429), and a 30-second timeout per request (502 on timeout). Make both values settings with these defaults.
- Log each call as: timestamp, CRQ, status code, duration. No client IP or user agent, and no response content.

TESTS (new test file only):
- Valid CRQ, no headers or credentials: 200, schema keys present, score and findings equal what the Review page function returns for the same change (mock Remedy).
- CORS: GET with an Origin header returns Access-Control-Allow-Origin: *. OPTIONS returns 204 with the CORS headers. Existing Console pages have no CORS headers.
- Redaction: attestation, MD name and facilitator values never appear in the JSON.
- Invalid ID: 400. Unknown CRQ: 404. Remedy failure or timeout: 502. Over the concurrency limit: 429.
- No history/file writes during a call.
- The full existing test suite still passes unchanged.

DOCS: Add a short "JSON API" section to the Guide page (URL, example response, error codes), plus a CHANGELOG entry. Bump the minor version.

RULES:
- Never read cr_core/config.py, cr_core/history/config.py or .env.
- No inline Python (heredoc / python -c / python -), no sed -i, no git, no crq login, no Remedy writes, REMEDY_ALLOW_CREATE stays off.
- Do not run --update-baseline. Run `python scripts/check.py --audit` and confirm the rule set ID is unchanged.
- In chat: codes and counts only; never paste change data or names.
- Report: files added, the one line changed, test results, rule set ID before/after.