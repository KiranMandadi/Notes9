TASK: Read-only research. Make one Excel file of incidents with three sheets. Do not change any existing file, logic or functionality. Report task only.

SOURCE: profiles/enterprise/config/support_groups.yaml (read-only). Each key under "organizations" (e.g. "CES - Core Brokerage Services Engineering") is a parent org. The list under it is its support groups.

DATA: Live Remedy, read-only, from the incident form HPD:Help Desk (use the existing REST client; not the history DB). Incidents whose "Assigned Group" is in that file, with Submit Date in the last 3 months (rolling 90 days from today). Map each incident to its parent org through its Assigned Group.
Before building, confirm the exact field names on HPD:Help Desk for the fields listed below (names only), then continue.

OUTPUT: work/research/ces_incidents_by_org_<YYYYMMDD>.xlsx
- Sheet "By Status": one row per parent org; one column per Status found (New, Assigned, In Progress, Pending, Resolved, Closed, Cancelled, plus any others); Total column; grand-total row.
- Sheet "By Status Reason": same layout; one column per "Status - Status Reason" pair found (e.g. "Pending - Client Hold"); blank reason shown as "Status - (No reason)"; Total column; grand-total row.
- Sheet "Raw Data": one row per incident, with columns:
    Incident ID, Parent Org (from support_groups.yaml: the organization key whose list contains the Assigned Group), Assigned Group, Status, Status Reason, Priority, Impact, Urgency, Incident Type, Service, CI, Summary, Submit Date, Last Resolved Date, Closed Date
  Sort by Submit Date (newest first). Dates in local time, as yyyy-mm-dd hh:mm. Freeze the header row and add an auto-filter.
- On all sheets: bold header and total rows, autofit column widths.
Checks: the grand totals on "By Status" and "By Status Reason", and the row count on "Raw Data", must all match. If they don't, stop and report.

RULES:
- New script only: scripts/research/ces_incidents_by_org.py. No edits to existing files.
- Do not read cr_core/config.py, cr_core/history/config.py or .env.
- No inline Python (heredoc / python -c), no sed -i, no git, no crq login, no Remedy writes.
- Fetch only the fields listed above. No work info, no Notes/Description, no names (assignee, customer, contact, submitter).
- Use the existing paging. If any query hits the 5,000 cap, split by week or month and report it.
- If openpyxl is not installed, stop and tell me. Do not pip install.
- In chat: file path and totals only. Do not print raw rows in chat.