# AI & Workflow Automation Portfolio

Practical automation workflows built for commercial operations, designed to eliminate manual reporting, reduce busywork, and surface actionable signals early. (Built with n8n tool) 

---

## Workflow 01: Automated Weekly Team Target Digest

**Type:** Rule-based Workflow Automation

**Problem:** Checking individual targets every Monday meant opening a dashboard and manually filtering each team member numbers.

**Solution:** Every Monday at 8:00 AM, this workflow pulls all team members' target progress, calculates attainment `%` and status (`On Track`, `Watch`, `At Risk`), sorts by progress, and sends one executive-ready summary email (`73%` overall attainment / `€583,000` of `€795,000` in the mock run).

![Weekly Team Target Progression case study](Workflow%201.jpeg)

### How It Works
`Schedule Trigger` → `GetTeamTargets` (mock data) → `Calculate` (Edit Fields) → `SortByProgress` (Sort) → `BuildEmailReport` (Code) → `Send an Email` 

*(All names and figures shown are fictional mock data.)*
