# Phase 7 — Dashboard and Reporting: Manual Test Cases

Covers role-scoped Workspaces/Number Cards/Dashboard Charts replacing the single shared
workspace. All declarative config — no new business logic, but must be verified visually
per role since automated UAT cannot check dashboard rendering.

**Not testable until Phase 7 is implemented.**

---

# PH7-DASH-001

## Objective
Product Owner sees Project Profitability + Sprint Progress on their workspace.

## Role
Product Owner

## Preconditions
At least two Sprints (one Active, one Future/Completed) each with Work Items in various
statuses.

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Open their role-scoped workspace

Step 3:
Confirm Project Profitability report link/card and "Sprint Progress" chart render with
correct data

## Expected Result
Both are visible and accurate. "Sprint Progress" is a Work Item count **grouped by Sprint**
(locked decision: not filtered to "the active sprint" — Dashboard Chart has no dynamic
session-aware filter, and "active" isn't a single global state since every Project can have
its own concurrently active sprint; grouping shows every sprint's count side by side, spot-
check each sprint's segment against the actual Work Item list filtered to that Sprint).

## Negative Test
Product Owner attempts to view another role's dashboard content not meant for them (if
accessible via direct workspace URL).

Expected:
Tester notes whether cross-role workspace access is restricted or merely not linked in
navigation — flag if fully open (workspaces are typically not permission-gated by design in
Frappe, but cost data behind them must still be role-gated at the report/field level).

## Pass/Fail


## Notes


---

# PH7-DASH-002

## Objective
Functional Head sees "Pending Functional Head Review" count matching actual Epics awaiting
their review.

## Role
Functional Head

## Preconditions
2 Epics in `approval_status = "Pending Functional Head"`, 1 Epic in a different state.

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open their workspace

Step 3:
Check "Pending Functional Head Review" Number Card value

## Expected Result
Card shows exactly 2 (matches the precondition count, excludes the Epic in a different
state).

## Negative Test
Change one Epic's `approval_status` away from "Pending Functional Head", refresh the card.

Expected:
Count decrements to 1 — card is live/accurate, not stale.

## Pass/Fail


## Notes


---

# PH7-DASH-003

## Objective
Development Head (Scrum Master role) sees Developer workload chart and Work Item Hours and
Cost report (group_by=Employee).

## Role
Scrum Master

## Preconditions
Multiple Developers with Work Item Allocation rows across several Work Items.

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open their workspace

Step 3:
Confirm the Developer-workload Dashboard Chart renders, and the Work Item Hours and Cost
report is reachable with Employee grouping

## Expected Result
Chart groups allocation by employee correctly; report shows per-employee hours/cost rows.

## Negative Test
n/a — covered functionally in Phase 5 (Hour Governance); this case is presentation-only.

## Pass/Fail


## Notes


---

# PH7-DASH-004

## Objective
Team Lead sees "Pending Team Lead Review" count matching Work Items in that exact status.

## Role
Team Lead

## Preconditions
2 Tasks in status "Team Lead Review" (per Phase 3), 1 Task in a different status.

## Test Steps
Step 1:
Login as Team Lead

Step 2:
Open their workspace

Step 3:
Check "Pending Team Lead Review" Number Card value

## Expected Result
Card shows exactly 2.

## Negative Test
Team Lead approves one of the two (moves it to QA Testing), refresh the card.

Expected:
Count decrements to 1.

## Pass/Fail


## Notes


---

# PH7-DASH-005

## Objective
Developer sees "My Open Work Items" (pre-existing) and new "My Remaining Hours" card.

## Role
Developer

## Preconditions
This Developer has 2 open Work Items assigned, and a Work Item Allocation with known
remaining_hours.

## Test Steps
Step 1:
Login as Developer

Step 2:
Open their workspace

Step 3:
Check both cards' values against known data

## Expected Result
"My Open Work Items" = 2 (matches pre-existing A21-my-card-style logic). "My Remaining
Hours" matches the sum of `remaining_hours` across this employee's allocation rows.

## Negative Test
Complete (move to Done) one of the 2 open Work Items, refresh.

Expected:
"My Open Work Items" decrements to 1.

## Pass/Fail


## Notes


---

# PH7-DASH-006

## Objective
QA sees "QA Testing Queue" count matching Work Items in that exact status.

## Role
QA

## Preconditions
3 Tasks in status "QA Testing".

## Test Steps
Step 1:
Login as QA

Step 2:
Open their workspace

Step 3:
Check "QA Testing Queue" Number Card value

## Expected Result
Card shows exactly 3.

## Negative Test
n/a — mirrors PH7-DASH-004's pattern; covered by that case's negative test structure.

## Pass/Fail


## Notes


---

# PH7-DASH-007

## Objective
Cost/profitability data does not leak to Developer/QA via any dashboard card, even
indirectly (existing COST_ROLES gating must remain authoritative).

## Role
Developer, then QA

## Preconditions
Cards/charts from Phase 7 deployed.

## Test Steps
Step 1:
Login as Developer, inspect every visible card/chart on their workspace for any cost,
billing, or `costing_amount` figure

Step 2:
Repeat as QA

## Expected Result
No cost/billing figures appear anywhere on either role's workspace — only hours/counts.

## Negative Test
Developer attempts to open the Project Profitability report directly via URL/search.

Expected:
Blocked (matches existing A19-dev-denied behavior — report-level permission, not just
dashboard card omission).

## Pass/Fail


## Notes


---

# PH7-DASH-008

## Objective
Management workspace (System Manager, Projects Manager — no new role) surfaces business
visibility purely via existing reports/charts plus one new card, per the locked decision.

## Role
Projects Manager (then System Manager)

## Preconditions
At least one Project with allocation, consumed hours, and a Blocked Work Item.

## Test Steps
Step 1:
Login as Projects Manager

Step 2:
Open the Management workspace

Step 3:
Confirm it links/embeds: Project Profitability report (profitability + cost variance), Work
Item Hours and Cost report (planned vs actual, via its existing `estimate_variance` column),
"Work Items by Status" chart (project progress), "Sprint Progress" chart (sprint health), and
the new "Blocked Work Items" Number Card

## Expected Result
All 5 are present and reachable. "Blocked Work Items" count matches the actual number of Work
Items with `status = Blocked`. No new report logic anywhere — everything traces to Phase 1-6
reports/fields.

## Negative Test
Login as a role NOT in {System Manager, Projects Manager} (e.g. Developer) and attempt to
open the Management workspace directly via URL.

Expected:
Not shown in navigation (role-restricted via Workspace `roles`); underlying report access
still blocked at the report-permission level regardless (Project Profitability already
excludes Developer).

## Pass/Fail


## Notes
