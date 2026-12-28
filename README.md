# AI & Workflow Automation Portfolio

Practical automation workflows built for commercial operations, designed to eliminate manual reporting, reduce busywork, and surface actionable signals early. (Built with n8n tool) 

---

## Workflow 01: Automated Weekly Team Target Digest

**Type:** Rule-based Workflow Automation

**Problem:** Checking individual targets every Monday meant opening a CRM/BI dashboard and manually filtering each rep's numbers.

**Solution:** Every Monday at 8:00 AM, this workflow pulls 8 team members' target progress, calculates attainment `%` and status (`On Track`, `Watch`, `At Risk`), sorts by progress, and sends one executive-ready summary email (`73%` overall attainment / `€583,000` of `€795,000` in the mock run).

![Weekly Team Target Progression case study](Workflow%201.jpeg)

### How It Works
`Schedule Trigger` → `GetTeamTargets` (mock data) → `CalculateAttainment` (Edit Fields) → `SortByProgress` (Sort) → `BuildEmailReport` (Code) → `Send an Email` (SMTP)

### Scaling to Production
Swap `GetTeamTargets` for a **HubSpot**, **Salesforce**, or **Google Sheets** node—every calculation, sort, and reporting step stays identical. 
*(All names and figures shown are fictional mock data.)*
