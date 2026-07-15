# Phase 5 — Hour Governance: Manual Test Cases

Covers two things:

1. The team-split enforcement fix: the hour cap must respect Functional vs Development
   allocation **independently** on the same Work Item, not just their aggregate.
2. Task-mediated logging governance (new this phase): a restricted logger (Developer/QA)
   must log hours through a governed ERPNext Task (`reference_work_item` set to a Story or
   Bug) — never by picking a Work Item on the Timesheet row directly, and never by
   overriding the Work Item away from what the chosen Task actually references.

Both build on Phase 4 (Developer Execution Layer): `overrides/timesheet.py::before_validate`
auto-derives `Timesheet Detail.work_item` from `row.task`'s `reference_work_item` before any
of the checks below run, so every case here logs time against a **Task**, not a Work Item
directly, unless the case is specifically testing that a bare Work Item is blocked.

Team-aware Hour Request decider logic (Functional Head decides `team=Functional`, Scrum
Master decides `team=Development`, System Manager overrides either) was already correct
going into this phase (Phase 1 design) — PH5-HOUR-005 re-verifies it in this context but no
code changed for it.

**Ready to test.**

---

# PH5-HOUR-001

## Objective
An employee holding both a Functional and a Development allocation on the SAME Work Item
(Story or Bug) is capped per team independently, not by a shared aggregate.

## Role
Developer (an employee assigned both Functional and Development allocation rows)

## Preconditions
- A Story (or Bug) with two Work Item Allocation rows for the same Employee: Team=Functional,
  allocated_hours=4; Team=Development, allocated_hours=6. (`functional_estimated_hours` /
  `development_estimated_hours` on the Work Item must be at least 4 / 6 — allocation cannot
  exceed the estimate plus approved Hour Requests.)
- A governed ERPNext Task with `reference_work_item` set to that Story/Bug.

## Test Steps
Step 1:
Login as the Developer

Step 2:
Log a Timesheet: 4 hours against the governed Task, Team=Functional

Step 3:
Log a second Timesheet: 6 hours against the same Task, Team=Development

## Expected Result
Both timesheets save successfully — 4h Functional and 6h Development are independent caps,
totaling 10h on one Work Item without either being wrongly blocked. Each row's `work_item`
is auto-set to the Story/Bug from the Task.

## Negative Test
Attempt a third Timesheet: 1 more hour against the same Task, Team=Functional (would make
Functional total 5h, over its own 4h cap).

Expected:
Blocked — Functional cap of 4h is enforced independently of the Development allocation. Error
names the Functional team specifically.

## Pass/Fail


## Notes


---

# PH5-HOUR-002

## Objective
Confirm the specific bug this phase closes: an employee can NOT log hours into one team
past that team's own cap merely because the *combined* total across both teams still has
headroom. This is the precise regression the aggregate `group by parent` (no `team`) query
used to allow.

## Role
Developer (same employee/Work Item as PH5-HOUR-001)

## Preconditions
Same setup as PH5-HOUR-001 (4h Functional cap + 6h Development cap = 10h combined).

## Test Steps
Step 1:
Login as Developer

Step 2:
Log a single Timesheet: 8 hours against the governed Task, Team=Functional only (no
Development hours logged at all)

## Expected Result
**Blocked.** 8h is within the old *combined* cap of 10h, but exceeds the Functional-only cap
of 4h — the fix must reject this even though a purely-aggregate check would have allowed it.

## Negative Test
n/a — this case *is* the negative/regression check.

## Pass/Fail


## Notes


---

# PH5-HOUR-003

## Objective
Existing single-team hour cap still blocks correctly — the team-split fix must not have
broken the original single-team enforcement.

## Role
Developer

## Preconditions
A Work Item with only ONE Work Item Allocation row for this employee (Team=Development,
allocated_hours=6), and a governed Task referencing it.

## Test Steps
Step 1:
Login as Developer

Step 2:
Log 4 hours against the governed Task (Team=Development)

Step 3:
Log 3 more hours (total would be 7h, over the 6h cap)

## Expected Result
Step 2 succeeds. Step 3 is blocked — exceeds the 6h Development allocation.

## Negative Test
Same as Step 3 (this case is itself the regression check for the original single-team
behavior).

## Pass/Fail


## Notes


---

# PH5-HOUR-004

## Objective
Draft-stacking is still prevented after the team-split change — draft AND submitted
Timesheet rows from OTHER Timesheets both count toward the cap, per team.

## Role
Developer

## Preconditions
Work Item Allocation: Team=Development, allocated_hours=6, governed Task in place. One
Timesheet already exists in Draft state with 4h logged against this Task, Team=Development.

## Test Steps
Step 1:
Login as Developer

Step 2:
Create a second, separate Timesheet, log 3 more hours against the same Task, Team=Development
(would total 7h across the draft + new entry)

Step 3:
Save

## Expected Result
Blocked — the existing draft Timesheet's hours count toward the cap even though not yet
submitted.

## Negative Test
Cancel/delete the draft Timesheet from Step 1's precondition, then retry Step 2-3.

Expected:
Now succeeds (only 3h logged against a 6h cap, draft no longer counted).

## Pass/Fail


## Notes


---

# PH5-HOUR-005

## Objective
Hour Request team-aware decider — end-to-end from request to approval, confirming the
allocation actually updates per-team, and confirming a governed Task's rollup benefits from
the newly-approved hours.

## Role
Developer, then Functional Head

## Preconditions
Work Item with Team=Functional allocation, allocated_hours=4, fully consumed (0 remaining).

## Test Steps
Step 1:
Login as Developer, create an Hour Request: Work Item, Team=Functional,
additional_hours=2, reason filled

Step 2:
Login as Functional Head, open the Pending Hour Request, approve it

Step 3:
Login as Developer, check the Work Item's Functional allocation row

## Expected Result
Functional allocated_hours increases 4 → 6. Developer can now log up to 2 more hours on the
Functional team bucket (via a governed Task), still capped independently of Development.

## Negative Test
Repeat with Team=Development — attempt approval by Functional Head (should be blocked: only
Scrum Master or System Manager may decide a Development-team request).

Expected:
Development allocation unchanged; Functional Head's blocked attempt has zero side effects.

## Pass/Fail


## Notes


---

# PH5-HOUR-006

## Objective
Legacy Timesheet Detail rows with no `team` resolved fall back to the pre-split aggregate
cap for that row only (documented fallback, not a full-app regression).

## Role
System Manager (data setup), then Developer

## Preconditions
A Work Item with a single-team allocation only (no ambiguity), and at least one existing
Timesheet Detail row created before the team-split fix with `team` left blank.

## Test Steps
Step 1:
Login as System Manager, confirm via Report/List View that a legacy row with blank `team`
exists against this Work Item

Step 2:
Login as Developer, log new hours against the same Work Item (via a governed Task)

## Expected Result
The legacy blank-team row still counts toward the cap via the aggregate fallback (as
documented) — no error, no data loss, consistent totals.

## Negative Test
n/a — this is a compatibility check, not a blocking scenario.

## Pass/Fail


## Notes


---

# PH5-HOUR-007

## Objective
A Developer (or QA) cannot log hours by picking a Work Item on the Timesheet row directly —
Phase 4 made ERPNext Task the sole execution unit, so a bare `work_item` row would skip the
Task-driven Story/Bug rollup entirely.

## Role
Developer

## Preconditions
A governed Story or Bug (any allocation state).

## Test Steps
Step 1:
Login as Developer

Step 2:
Create a Timesheet row: set Work Item to the Story/Bug directly, leave Task blank

Step 3:
Save

## Expected Result
Blocked with "Task Required" — the row must reference a governed Task instead of the Work
Item directly.

## Negative Test
Same row, but set Task to a governed Task referencing that Story/Bug (leave Work Item blank —
it auto-derives).

Expected:
Succeeds; `work_item` on the row is auto-populated from the Task.

## Pass/Fail


## Notes


---

# PH5-HOUR-008

## Objective
A Developer cannot bypass a Task's allocation by manually typing a different Work Item into
the Timesheet row once a Task is already selected — the Task is the sole source of truth for
the link.

## Role
Developer

## Preconditions
Two Stories/Bugs, A and B, both governed by their own allocations. A governed Task
referencing Story A.

## Test Steps
Step 1:
Login as Developer

Step 2:
Create a Timesheet row: set Task to the Task referencing Story A. Manually also set Work Item
to Story B (a mismatched, unrelated Work Item)

Step 3:
Save, then reload the Timesheet and inspect the row's Work Item value

## Expected Result
The row's Work Item is forced back to Story A (the Task's actual `reference_work_item`) —
Story B is silently overwritten, never saved. Allocation and rollup calculations apply to
Story A, not B, regardless of what was typed into the Work Item cell.

## Negative Test
n/a — this case is itself the anti-bypass check.

## Pass/Fail


## Notes


---

# PH5-HOUR-009

## Objective
Privileged roles (Team Lead, System Manager) are not subject to the "Task Required" gate —
consistent with their existing broader Timesheet review/correction privileges from Phase 1.

## Role
Team Lead (or System Manager)

## Preconditions
A governed Story or Bug. Team Lead holds Timesheet create rights for the relevant employee
(review/correction scenario).

## Test Steps
Step 1:
Login as Team Lead

Step 2:
Create a Timesheet row: set Work Item to the Story/Bug directly, leave Task blank

Step 3:
Save

## Expected Result
Succeeds — the "Task Required" gate only restricts Developer/QA (unless they also hold Team
Lead or a higher privileged role), not Team Lead or System Manager.

## Negative Test
n/a — this case is itself the exemption check.

## Pass/Fail


## Notes
