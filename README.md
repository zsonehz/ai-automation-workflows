# Workflow Automation Portfolio

Practical automation workflows that I have built for commercial operations, designed to help with manual reporting, reduce work, and surface actionable signals early. (Built with n8n tool) 

---

## Workflow 01: Automated Weekly Team Target Check

**Problem:** Checking individual targets every Monday meant opening a dashboard and manually filtering each team member numbers, waiting for slow dashboard loading.

**Solution:** Every Monday at 8:00 AM, this workflow pulls all team members' target progress, calculates attainment `%` and status (`On Track`, `Watch`, `At Risk`), sorts by progress, and sends one summary email to the manager (`73%` overall attainment / `€583,000` of `€795,000` in the mock run).

![Weekly Team Target Progression case study](Workflow%201.jpeg)

### How It Works
`Schedule Trigger` → `GetTeamTargets` (mock data) → `Calculate` (Edit Fields) → `SortByProgress` (Sort) → `BuildEmailReport` (Code) → `Send an Email` 

*(All names and figures shown are fictional mock data.)*


---

## Workflow 02: Deal Exception Approval

**Problem:** When team members request non-standard pricing or discounts, managers lose time checking policy thresholds and calculating deal impact manually—slowing down deals that should clear automatically.

**Solution:** When a team member requests non-standard pricing or discounts, this workflow checks each request against commercial policy (max **10% discount** and **Net 30** terms). Standard deals auto-approve and trigger an instant confirmation email, while exceptions are scored by risk and sent to the manager in one structured email with suggested counter-offers and action buttons (`Approve`, `Send Counter`, `Decline`). In the mock run, **1 deal cleared automatically** (`€36,800` net ACV) and **2 exceptions** (`€140,000` total net ACV) were escalated for review.

![Deal Exception Approval one-pager](Workflow%202.png)


`Start` → `Deal Requests (mock data)` → `PolicyCheck, Within Policy? (If)`
* **Within policy (True):** `Write Approval Email` → `Send Approval Email`
* **Outside policy (False):** `Check Deal Risk` → `Write Manager Brief` → `Send Manager Email`

*(All names and figures shown are fictional mock data.)*
