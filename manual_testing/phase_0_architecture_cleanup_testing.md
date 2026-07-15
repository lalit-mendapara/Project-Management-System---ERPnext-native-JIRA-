# Phase 0 — Architecture Cleanup: Manual Test Cases

Phase 0 changed only `apps/sigzen_agile/sigzen_agile/hooks.py`: removed inert commented-out
scaffold code and updated `app_description`. No DocType, schema, workflow, or permission
change. These test cases confirm the app behaves identically to before the change — this is
a pure regression pass, not a new-feature test.

---

# PH0-CLEANUP-001

## Objective
App installs and loads without error after the hooks.py cleanup.

## Role
System Manager

## Preconditions
Phase 0 code deployed, `bench --site mysite.in migrate` run.

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open Desk (`/app`)

Step 3:
Navigate to Installed Applications (Settings → Installed Applications)

## Expected Result
Desk loads with no error banner. Sigzen Agile is listed as installed with description
"ERP-integrated project cost control, estimation governance, and support management on
ERPNext" (not the old "Jira feature parity" text).

## Negative Test
n/a — this is a smoke test, no negative path.

## Pass/Fail


## Notes


---

# PH0-CLEANUP-002

## Objective
Sigzen Agile workspace still renders with all existing cards/shortcuts after the cleanup.

## Role
Product Owner

## Preconditions
At least one Project exists (any prior test/demo project).

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Open the "Sigzen Agile" workspace from the left sidebar

Step 3:
Confirm all 6 Number Cards, the "Work Items by Status" chart, and the 6 shortcuts under
"Your Shortcuts" render without error

## Expected Result
Workspace looks and behaves exactly as before Phase 0 — no visual or functional change.

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH0-CLEANUP-003

## Objective
Project creation still auto-sets billable and auto-creates a Kanban board (doc_events on
Project untouched by the hooks.py cleanup).

## Role
Projects Manager

## Preconditions
None.

## Test Steps
Step 1:
Login as Projects Manager

Step 2:
Create a new Project, Project Type = "Service"

Step 3:
Save the Project, then open Kanban Board list (Desk search "Kanban Board")

## Expected Result
Project's `is_billable` checkbox is checked automatically. A Kanban Board named
"`<project name>` Board" exists, built over Work Item filtered to this project.

## Negative Test
Create a Project with Project Type = "Product" — `is_billable` should NOT auto-check.

Expected:
`is_billable` stays unchecked; no error.

## Pass/Fail


## Notes


---

# PH0-CLEANUP-004

## Objective
Timesheet hour-cap enforcement (the app's core business objective) still fires — confirms
`doc_events["Timesheet"]` wiring survived the hooks.py cleanup untouched.

## Role
Developer

## Preconditions
A Work Item exists with a Work Item Allocation row for the logged-in Developer's Employee,
`allocated_hours` set to a small number (e.g. 2).

## Test Steps
Step 1:
Login as Developer

Step 2:
Open Timesheet → New

Step 3:
Add a row against the allocated Work Item, Activity Type set, hours = allocated_hours + 1
(i.e. deliberately over the cap)

Step 4:
Save

## Expected Result
Save is blocked with an error naming the Work Item and stating the allocation would be
exceeded, with a hint to raise an Hour Request.

## Negative Test
Log hours exactly equal to the remaining allocation (not over) — should save successfully.

Expected:
Timesheet saves without error.

## Pass/Fail


## Notes


---

# PH0-CLEANUP-005

## Objective
Daily overdue-ticket notification job still registered and runs without error (scheduler_events
untouched by the cleanup).

## Role
System Manager

## Preconditions
None (job is a no-op if no SLA is configured on Issue — that is expected, not a failure).

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open the Console (bench console) or Scheduled Job Type list, find
"sigzen_agile.support.notify_overdue_tickets"

Step 3:
Trigger it manually (Scheduled Job Type → "Execute Now", or via bench console)

## Expected Result
Job runs to completion with no traceback. If Issue has no SLA configured, it exits as a
no-op — this is correct, not a bug.

## Negative Test
n/a

## Pass/Fail


## Notes
