TASK: Read-only research. Make one Excel file with two sheets. Do not change any existing file or logic.

SOURCE: profiles/enterprise/config/support_groups.yaml (read-only). Each key under "organizations" (e.g. "CES - Core Brokerage Services Engineering") is a parent org. The list under it is its support groups.

DATA: Live Remedy (existing read-only client), not the history DB. Changes whose Coordinator Support Group is in that file, with Submit Date in the last 365 days from today. Map each change to its parent org through the group.

OUTPUT: work/research/ces_changes_by_org_<YYYYMMDD>.xlsx
- Sheet "By Class": one row per parent org; one column per Class (Emergency, Expedited, Latent, Normal, No Impact, Standard); Total column; grand-total row.
- Sheet "By Status": same layout, with one column per Status.

RULES:
- New script only: scripts/research/ces_changes_by_org.py. No edits to existing files.
- Do not read cr_core/config.py, cr_core/history/config.py or .env.
- No inline Python (heredoc / python -c), no sed -i, no git, no crq login, no Remedy writes.
- Use the existing paging; if any query hits the 5,000 cap, split by month and report it.
- In chat: file path and totals only.