# Phase 1 — Role and Permission Architecture: Manual Test Cases

Covers: creation of `Functional Head`, `Functional Consultant`, `Team Lead` roles;
Development Head documented as the existing `Scrum Master` role (no new role created);
Work Item permission split by role; team-aware Hour Request decider logic.

**Not testable until Phase 1 is implemented.** Create one user per new role before testing
(User List → New → assign Role). Reuse `manual-func-head@sigzen.local`,
`manual-func-consultant@sigzen.local`, `manual-team-lead@sigzen.local` per README convention.

---

# PH1-ROLE-001

## Objective
The 3 new roles exist and are assignable.

## Role
System Manager

## Preconditions
Phase 1 deployed, `bench --site mysite.in migrate` run.

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open Role List (`/app/role`)

Step 3:
Search for "Functional Head", "Functional Consultant", "Team Lead"

## Expected Result
All 3 roles exist, each with Desk Access enabled. No "Development Head" role exists (it is
deliberately not created — Development Head maps to the existing Scrum Master role).

## Negative Test
Search Role List for "Development Head".

Expected:
No result found.

## Pass/Fail
Pass

## Notes


---

# PH1-ROLE-002

## Objective
Functional Head has Epic/Story visibility and can edit functional estimated hours.

## Role
Functional Head

## Preconditions
An Epic and a child Story exist in some Project.

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open Work Item list, open the Story

Step 3:
Edit "Functional Estimated Hours" field and Save

## Expected Result
Functional Head can view the Epic and Story, and the edit to Functional Estimated Hours
saves successfully.

## Negative Test
Functional Head opens the Story's Allocations table (Work Item Allocation grid) and tries
to edit `allocated_hours` on an existing row.

Expected:
Field is read-only / edit is silently not saved (permlevel 2 — Functional Head has no
access to the allocation ledger, per locked decision). No allocation value changes.

Functional Head also attempts to edit "Development Estimated Hours" on the same Story and
Save.

Expected:
Edit does NOT save — Functional Head owns the functional estimate only, not the
development estimate (that stays with Scrum Master/Product Owner/System Manager).

## Pass/Fail


## Notes


---

# PH1-ROLE-003

## Objective
Functional Consultant has requirement-level write access — can edit requirement content
(description, acceptance criteria, functional notes) but is blocked from every
technical/delivery field.

## Role
Functional Consultant

## Preconditions
Same Story as PH1-ROLE-002.

## Test Steps
Step 1:
Login as Functional Consultant

Step 2:
Open the Story

Step 3:
Edit Description (requirement description / acceptance criteria / functional notes
content) and Save

## Expected Result
Functional Consultant can view the Story. The edit to Description saves successfully —
requirement-level content is this role's actual write surface, not view-only.

## Negative Test
On the same Story, Functional Consultant attempts, in turn:
- Edit "Development Estimated Hours" and Save
- Edit/assign the Developer/assignee field and Save
- Open the Work Item Allocation grid and edit `allocated_hours` or `consumed_hours`
- Assign the Work Item to a Sprint (Sprint control)

Expected:
Every one of the four is blocked or silently not saved — Functional Consultant has no
access to allocation, developer assignment, development estimates, or sprint control.
Only requirement-level fields (description/acceptance criteria/functional notes) are
writable.

## Pass/Fail


## Notes


---

# PH1-ROLE-004

## Objective
Team Lead has Developer-equivalent Work Item access (create/read/write, no delete).

## Role
Team Lead

## Preconditions
A Task exists under a Story. A separate Story exists with `approval_status = Approved`
(per Phase 2) for the create-Task positive test.

## Test Steps
Step 1:
Login as Team Lead

Step 2:
Open the Task, edit Description, Save

Step 3:
Attempt to Delete the Task (menu → Delete)

Step 4 (positive test — create):
Under the Approved Story, create a new Work Item of type Task, then a Sub-task under that
Task, Save both

## Expected Result
Edit + Save succeeds. Delete is blocked (no delete permission, same as Developer). Step 4
succeeds — Team Lead can create technical Task/Sub-task work items under an approved Story
(this is core to the role: Team Lead breaks down approved requirement work into technical
tasks for the dev team).

## Negative Test
Team Lead attempts to create a new Work Item of type Epic.

Expected:
Blocked — Epic creation stays with Functional Consultant/Product Owner per the hierarchy
rules (Team Lead is a dev-side role, not requirement-side).

## Pass/Fail


## Notes


---

# PH1-ROLE-005

## Objective
Hour Request decider is team-aware — Functional Head decides Functional-team requests only.

## Role
Functional Head

## Preconditions
Two Pending Hour Requests exist on the same or different Work Items: one with Team =
Functional, one with Team = Development.

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open the Functional-team Hour Request, set Status = Approved, Save

Step 3:
Open the Development-team Hour Request, attempt Status = Approved, Save

## Expected Result
Step 2 succeeds — Functional-team request is approved, `approved_by` set to this user.
Step 3 is blocked — Functional Head cannot decide a Development-team request.

## Negative Test
Same as Step 3 above (already a negative case) — confirm the exact error names the
Scrum Master/Development Head as the correct approver for Development-team requests.

## Pass/Fail


## Notes


---

# PH1-ROLE-006

## Objective
Scrum Master (Development Head) decider is team-aware — decides Development-team requests
only, blocked from Functional-team ones.

## Role
Scrum Master

## Preconditions
Same two Pending Hour Requests as PH1-ROLE-005 (use fresh ones if already decided).

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open the Development-team Hour Request, set Status = Approved, Save

Step 3:
Open the Functional-team Hour Request, attempt Status = Approved, Save

## Expected Result
Step 2 succeeds. Step 3 is blocked — Scrum Master cannot decide a Functional-team request.

## Negative Test
Step 3 above is the negative case for this test.

## Pass/Fail


## Notes


---

# PH1-ROLE-007

## Objective
Functional Consultant is never a Hour Request decider, on either team.

## Role
Functional Consultant

## Preconditions
A Pending Hour Request exists (any team).

## Test Steps
Step 1:
Login as Functional Consultant

Step 2:
Open the Pending Hour Request

Step 3:
Attempt Status = Approved, Save

## Expected Result
Blocked — Functional Consultant has no decider authority regardless of team.

## Negative Test
Same as above (this whole case is a negative test).

## Pass/Fail


## Notes


---

# PH1-ROLE-008

## Objective
Change Request approval authority unchanged by Phase 1 — still Product Owner / Projects
Manager / System Manager only, Functional Head cannot decide.

## Role
Functional Head

## Preconditions
A Pending Change Request exists.

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open the Pending Change Request

Step 3:
Attempt Status = Approved, Save

## Expected Result
Blocked — Functional Head's involvement in Change Request is upstream (Functional
Analysis content, wired in Phase 5), not the approval decision itself.

## Negative Test
Same as above.

## Pass/Fail


## Notes


---

# PH1-PERM-001

## Objective
Row-level visibility scoping — Team Lead gets broad Work Item visibility (like Scrum
Master). Functional Consultant is NOT self-scoped like Developer/QA — it gets
project-scoped visibility into functional work items needed for requirement ownership and
validation (Epics/Stories in its projects, plus items it's directly involved in), while
still excluded from purely technical/delivery detail it has no business reason to see.

## Role
Team Lead, then Functional Consultant (two passes)

## Preconditions
Multiple Work Items exist across different employees/assignees and different Projects, not
all involving the Team Lead or Functional Consultant directly. At least one Project the
Functional Consultant is NOT associated with at all (for the cross-project negative check).

## Test Steps
Step 1:
Login as Team Lead, open Work Item list (no filters)

Step 2:
Note how many Work Items are visible

Step 3:
Repeat Steps 1-2 logged in as Functional Consultant, on a Project the Consultant is
associated with (e.g. reported an Epic on, or is otherwise tied to via requirement
ownership)

## Expected Result
Team Lead sees the broad set (same visibility tier as Scrum Master — project-wide, not
just self-involved items). Functional Consultant sees the Epics/Stories and related
functional work items within their own project(s) — visibility is project-scoped for
requirement ownership and validation purposes, NOT narrowed to only self-created/reported
items the way Developer/QA are scoped.

## Negative Test
Functional Consultant searches directly for a Work Item belonging to a Project they have no
requirement-ownership association with at all (the precondition's unrelated Project).

Expected:
Not found / permission denied — Functional Consultant's broadened visibility is still
project-scoped, not global; it does not leak into projects outside their functional
ownership.

## Pass/Fail


## Notes
