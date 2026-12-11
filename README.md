TASK: Read-only research. Build a one-year count of CES changes by parent support organization, broken down by Class and by Status. Output one Excel file. This is a standalone research script. It must NOT change any existing ChangeLens logic, rules, packs, config, baseline or history.

HARD CONSTRAINTS (any breach = stop and report):
- Do not edit, rename or delete ANY existing file. Create only:
    scripts/research/ces_org_class_status.py
    work/research/ces_org_class_status_<YYYYMMDD>.xlsx
- Never read, search or print cr_core/config.py, cr_core/history/config.py or .env.
- Do not touch work/history/ or history.db. Do not use the history DB as a data source.
- Live Remedy data only, read through the existing read-only REST client/session. No cached data, no Remedy writes, never run crq login, REMEDY_ALLOW_CREATE stays off.
- No inline Python: no heredoc, no python -c, no "python -". No sed -i. Write the script as a file and run it.
- No git commands. Do not run --update-baseline or --audit.
- In chat, report codes and counts only. Never print person names (coordinator, manager, implementer, facilitator, MD names). Org names may appear in the Excel and in chat.
- If openpyxl is not installed, stop and tell me. Do not pip install.

STEP 1: DISCOVERY (report before building)
a) Find in the existing client code (read-only) the field names on CHG:Infrastructure Change for:
   - Coordinator group: Support Company, Support Organization, Support Group Name
   - Change Manager group: Company, Support Organization, Support Group Name (the second set of fields)
   - Class (Change Timing), Status, Status Reason, Submit Date
b) Confirm where "CES" sits: is it the Support Company value, or a Support Organization value? Report which field holds CES and the exact stored value.
c) Report the distinct Class values and Status values that appear in the data (values only).
Stop after Step 1 and show me the results. Do not build the sheet yet.

STEP 2: DATA PULL (after I confirm Step 1)
- Window: rolling 365 days ending at the moment the script runs, measured on Submit Date. Record the exact start and end timestamps.
- Filter server-side: the CES company/org (per Step 1b) AND Submit Date inside the window.
- The existing paging has a 5,000 safety cap, and a year of changes may exceed it. Query month by month (12+ slices) so no single query hits the cap. If any slice reaches the cap, stop and report the slice. Never silently truncate.
- De-duplicate by Change ID across slices.
- Fetch only the fields needed. No work info, no attestation fields, no people fields.

STEP 3: GROUPING
- "Parent org" = the Support Organization of the COORDINATOR group (the level above Support Group Name), not the individual group.
- Blank org = "(No organization)". Keep it as its own row.
- Also compute the same counts using the Change Manager group's Support Organization. Put them on a separate sheet, so I can see whether the two differ.

STEP 4: EXCEL (work/research/ces_org_class_status_<YYYYMMDD>.xlsx)
Sheet "By Class": rows = parent org (sorted by total, descending); columns = each Class value found (Emergency, Expedited, Latent, Normal, No Impact, Standard, plus any others found, plus "(Blank)") then Total. Add a grand-total row. Freeze the header, bold the totals, autofit the columns.
Sheet "By Status": same layout, with columns = each Status value in Remedy lifecycle order (Draft ... Closed, Cancelled, Rejected), then Total.
Sheet "By Class (Mgr org)": same as "By Class", grouped by the Change Manager group's org.
Sheet "Method": run timestamp, window start/end, date field used, CES field and value, org field used, number of slices, records per slice, total unique changes, de-dup count, cap hits (should be 0).
Check: the grand total must be equal on By Class and By Status, and must equal the unique count on Method. If not, stop and report.

STEP 5: REPORT IN CHAT
File path, total unique changes, number of orgs, the class totals and status totals (counts only), and any check that failed. Do not paste the whole table.