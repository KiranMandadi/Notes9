([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

git add -A
git status
git commit -m "0.65.0: Organizational CAB sign-off check for Risk Level 4 and 5" -m "- New advisory rule CC-14: Risk Level 4/5 changes from Scheduled For Approval onward need
  an Organizational CAB Review Work Detail with CAB Approval Date and CAB Facilitator
  filled; a missing item, missing values or an unreadable date are listed
- Not checked before submission (the workflow adds the work item when submitted)
- Facilitator only checked for presence, never shown or stored by the rule
- At a glance shows 'Org CAB: Signed off · <date>' or 'Not recorded'
- Advisory only; no score or verdict change; levels and statuses kept in config
- Rule set 0137c770 -> <new> (change-class 4.1.0); baseline, docs, CHANGELOG and tests updated"
git push