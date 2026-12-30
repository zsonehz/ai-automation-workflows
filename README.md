# Workflow Automation Portfolio

Practical automation workflows built for commercial operations, designed to help with manual reporting, reduce work, and surface actionable signals early. (Built with n8n tool) 

---

## Workflow 01: Automated Weekly Team Target Digest

**Type:** Rule-based Workflow Automation

**Problem:** Checking individual targets every Monday meant opening a dashboard and manually filtering each team member numbers.

**Solution:** Every Monday at 8:00 AM, this workflow pulls all team members' target progress, calculates attainment `%` and status (`On Track`, `Watch`, `At Risk`), sorts by progress, and sends one executive-ready summary email (`73%` overall attainment / `€583,000` of `€795,000` in the mock run).

![Weekly Team Target Progression case study](Workflow%201.jpeg)

### How It Works
`Schedule Trigger` → `GetTeamTargets` (mock data) → `Calculate` (Edit Fields) → `SortByProgress` (Sort) → `BuildEmailReport` (Code) → `Send an Email` 

*(All names and figures shown are fictional mock data.)*


---

## Workflow 02: Deal Exception Approval

**Type:** Rule-based Workflow Automation

**Problem:** When team members request non-standard discounts or extended payment terms, managers lose time checking policy thresholds and before replying slowing down deals that should clear automatically.

**Solution:** Each incoming request is checked against commercial policy. Standard deals auto-approve and trigger an instant confirmation email, while exceptions are scored by risk and grouped into a structured manager email. In the mock run, 1 deal cleared automatically (€36,800 net ACV) and 2 exceptions (€140,000 net ACV) were flagged for review.

![Deal Exception Approval one-pager](Workflow%202.jpeg)

### How It Works

`Start` → `Deal Requests (mock data)` → `Within Policy? (If)`
* **Within policy (True):** `Write Approval Email` → `Send Approval Email`
* **Outside policy (False):** `Check Deal Risk` → `Write Manager Brief`

*(All names and figures shown are fictional mock data.)*
