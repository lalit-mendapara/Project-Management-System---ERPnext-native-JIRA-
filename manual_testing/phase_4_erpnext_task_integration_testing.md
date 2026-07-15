# Phase 4 — Developer Execution Layer: Manual Test Cases

Covers the revised architecture (locked 2026-07-15, superseding the original "1:1 Task-type
Work Item" design — see `development_plan/phase4_architecture_review_option_a_vs_b.md` and the
roadmap's Phase 4 section for the full rationale):

- Work Item Task and Sub-task types are **removed**. Only Epic, Story, Bug remain.
- ERPNext Task is the sole execution unit. Developers/Team Leads create it directly and link it
  to its governing Story or Bug via a new `reference_work_item` field — **many Tasks per
  Story/Bug**, not a 1:1 wrapper.
- Timesheets log against ERPNext Task. `Timesheet Detail.work_item` (existing field) is
  auto-derived from the Task's `reference_work_item`, not chosen by the employee.
- Story/Bug get read-only `actual_hours` / `actual_cost` / `completion_percentage` /
  `last_sync_on` fields, aggregated from every Task referencing them. `completion_percentage` is
  an **hours-weighted average** (weighted by each Task's `expected_time`), not a plain average.
- Story allocations/estimates are unchanged. The Phase 3 delivery workflow (Team Lead Review →
  QA Testing → Functional Validation → Blocked → Done) is unchanged in code and now applies to
  Story (and Bug), not to individual Tasks.
- A Task with no `reference_work_item` is a plain, ungoverned ERPNext Task — untouched by any of
  the above.
- `reference_work_item` is **server-enforced** to Story/Bug only — Epic is rejected even via
  API, not just hidden from the picker.
- The 4 pre-existing Task-type Work Items are **archived**, not left silently active: Work Item
  gains a `disabled` field, and a migration patch sets it on all of them.

**Not testable until Phase 4 is implemented.** Requires Phase 1 (roles) and Phase 3 (extended
Work Item workflow) already in place. Phase 5 (Hour Governance) depends on this phase.

---

# PH4-EXEC-001

## Objective
Developer creates an ERPNext Task referencing a Story, and it's accepted.

## Role
Developer

## Preconditions
An Approved Story exists in a Project.

## Test Steps
Step 1:
Login as Developer

Step 2:
Create a new ERPNext Task (Desk → New Task). Set `Reference Work Item` to the Story.

Step 3:
Save.

## Expected Result
Task saves successfully. `Reference Work Item` shows the Story.

## Negative Test
Attempt to set `Reference Work Item` to an Epic via the Desk picker.

Expected:
The link-query for `Reference Work Item` only offers Story/Bug typed Work Items — an Epic
cannot be picked from the dropdown. Full server-side enforcement (bypassing the picker
entirely) is covered separately in PH4-EXEC-015.

## Pass/Fail


## Notes


---

# PH4-EXEC-002

## Objective
Team Lead creates an ERPNext Task referencing a Bug.

## Role
Team Lead

## Preconditions
A Bug-type Work Item exists (QA-created or support-spawned).

## Test Steps
Step 1:
Login as Team Lead

Step 2:
Create a new ERPNext Task, `Reference Work Item` = the Bug

Step 3:
Save

## Expected Result
Succeeds, same as PH4-EXEC-001 — confirms Bug and Story are both valid targets, symmetric
treatment.

## Negative Test
n/a — parity check with PH4-EXEC-001.

## Pass/Fail


## Notes


---

# PH4-EXEC-003

## Objective
Only Developer/Team Lead (plus System Manager) may set `Reference Work Item` on a Task —
everyone else is blocked from creating a *governed* Task.

## Role
Product Owner (or any role outside Developer/Team Lead/System Manager)

## Preconditions
An Approved Story exists.

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Create a new ERPNext Task, set `Reference Work Item` to the Story

Step 3:
Save

## Expected Result
Blocked — only Developer/Team Lead/System Manager may create a Task carrying
`Reference Work Item`.

## Negative Test
Same role (Product Owner) creates a plain ERPNext Task with `Reference Work Item` left BLANK.

Expected:
Succeeds — the restriction is scoped to governed Tasks only (§ design note in the roadmap); an
ungoverned Task follows ERPNext's own core Task permissions, unaffected by this app.

## Pass/Fail


## Notes


---

# PH4-EXEC-004

## Objective
Work Item Type picker/creation no longer offers Task or Sub-task.

## Role
Any role that previously could create a Task/Sub-task-type Work Item (Developer, Team Lead,
Scrum Master)

## Preconditions
None.

## Test Steps
Step 1:
Login as Developer

Step 2:
Attempt to create a new Work Item; check the `Type` field's available options

## Expected Result
Only Epic, Story, Bug are offered. Task and Sub-task do not appear, for any role (including
System Manager's unrestricted picker).

## Negative Test
Attempt to force-create a Work Item with `work_item_type = "Task"` via API/console
(`ignore_permissions`), bypassing the UI picker.

Expected:
Tester confirms actual behavior — if the `Work Item Type` master record for "Task" still
exists (expected, since removal is "no longer selectable," not "master deleted" — see roadmap
§3), a raw API call could still technically create one. Flag this as a gap only if it turns
out the intent was a hard server-side block; the locked design accepts this as low-risk since
it requires bypassing the UI and permissions entirely.

## Pass/Fail


## Notes


---

# PH4-EXEC-005

## Objective
Pre-existing Task-type Work Items (created before this phase) remain valid, unbroken records,
and are archived (`disabled = 1`) by the migration patch rather than left silently active.

## Role
System Manager

## Preconditions
mysite.in already has Task-type Work Items from before this phase (confirm count with the
implementer — 4 at last check, 1 with an allocation row). `bench migrate` has run.

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open one of the pre-existing Task-type Work Items

Step 3:
Check the `disabled` field, and check whether it appears in a Work Item Link-query dropdown
elsewhere (e.g. the `Parent Work Item` picker on a new Story)

## Expected Result
Opens normally, no broken Link error, `work_item_type` still shows "Task" — the Work Item Type
master record was not deleted, only removed from the creation picker. `disabled = 1` on all 4
legacy records. It does NOT appear in Link-query pickers elsewhere (Frappe's standard behavior
for a field literally named `disabled`), and shows greyed out/struck through in list views.

## Negative Test
Check that a Work Item created before this phase but NOT Task/Sub-task typed (e.g. an existing
Story) is untouched — `disabled` stays 0/unset. The patch only archives Task/Sub-task rows.

Expected:
Only the 4 Task-type rows are archived; every Epic/Story/Bug record is unaffected.

## Pass/Fail


## Notes


---

# PH4-EXEC-006

## Objective
Timesheet logged against a governed ERPNext Task auto-populates `Timesheet Detail.work_item`
from the Task's `Reference Work Item` — the employee never picks Work Item directly.

## Role
Developer

## Preconditions
An ERPNext Task exists with `Reference Work Item` set to a Story (from PH4-EXEC-001).

## Test Steps
Step 1:
Login as Developer

Step 2:
From the Task, use "Create Timesheet" (or add a Timesheet row with this Task selected)

Step 3:
Save the Timesheet without touching the Work Item column, if shown at all

## Expected Result
The Timesheet Detail row's `work_item` field is auto-set to the Task's `Reference Work Item`
Story. Billable flag and Team stamping (existing `set_billable_from_work_item`/`set_team`
logic) behave exactly as they do today, since they read `work_item` unchanged.

## Negative Test
Log a Timesheet against a Task with NO `Reference Work Item` (an ungoverned Task).

Expected:
`Timesheet Detail.work_item` stays blank. No allocation/team logic fires for that row — it's
outside Sigzen Agile governance, matching PH4-EXEC-003's negative-test Task.

## Pass/Fail


## Notes


---

# PH4-EXEC-007

## Objective
The "Log Time" button/dialog is gone from the Work Item form (its only prior consumer,
Task-type Work Items, no longer exists).

## Role
Any

## Preconditions
Open a Story or Bug-type Work Item.

## Test Steps
Step 1:
Open a Story

Step 2:
Check the form toolbar for a "Log Time" button

## Expected Result
No "Log Time" button. Time logging happens from the ERPNext Task directly (PH4-EXEC-006).

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH4-EXEC-008

## Objective
Story's `actual_hours` aggregates submitted Timesheet hours across ALL Tasks referencing it.

## Role
Developer, then Scrum Master

## Preconditions
A Story with 2+ ERPNext Tasks referencing it (`Reference Work Item` = the Story), each with
submitted Timesheet hours logged (PH4-EXEC-006).

## Test Steps
Step 1:
Login as Developer, log and submit 3h against Task A and 2h against Task B, both referencing
the same Story

Step 2:
Login as Scrum Master, open the Story, check `actual_hours`

## Expected Result
`actual_hours` = 5 (3 + 2), summed across both Tasks, not just one.

## Negative Test
Attempt to manually edit `actual_hours` directly on the Story form.

Expected:
Blocked/read-only.

## Pass/Fail


## Notes


---

# PH4-EXEC-009

## Objective
Story's `actual_cost` sums the linked Tasks' ERPNext-computed costing — no parallel costing
engine.

## Role
Scrum Master or Projects Manager

## Preconditions
Continuing PH4-EXEC-008; the logging Employee has an Activity Cost rate configured.

## Test Steps
Step 1:
Login as Projects Manager

Step 2:
Open the Story, check `actual_cost`

Step 3:
Cross-check against the sum of both Tasks' own `total_costing_amount`

## Expected Result
Story's `actual_cost` equals the sum of both Tasks' `total_costing_amount` exactly — no
divergence, no separately recalculated figure.

## Negative Test
Log time with an Employee who has NO Activity Cost rate.

Expected:
That Task's contribution to `actual_cost` is 0, consistent with existing no-rate handling
(`overrides/timesheet.py::warn_missing_costing_rate`) — not an error, not fabricated cost.

## Pass/Fail


## Notes


---

# PH4-EXEC-010

## Objective
Story's `completion_percentage` is an hours-weighted average of the linked Tasks' progress,
weighted by each Task's `expected_time` — NOT a plain average.

## Role
Developer, then Scrum Master

## Preconditions
A Story with 2 Tasks: Task A at 100% progress with `expected_time` = 8h, Task B at 50%
progress with `expected_time` = 2h.

## Test Steps
Step 1:
Set/confirm Task A (progress 100, expected_time 8) and Task B (progress 50, expected_time 2)

Step 2:
Login as Scrum Master, open the Story, check `completion_percentage`

## Expected Result
`completion_percentage` = 90 — `(100*8 + 50*2) / (8+2) = 900/10 = 90`. NOT 75 (which would be
the plain, unweighted average) — the 8h Task dominates the 2h Task's contribution.

## Negative Test 1
Attempt to manually edit `completion_percentage` directly on the Story form.

Expected:
Blocked/read-only.

## Negative Test 2
A Story whose linked Tasks ALL have `expected_time` = 0 (no estimates entered on any Task).

Expected:
`completion_percentage` falls back to a plain average across those Tasks (per the locked
fallback rule) — it must not divide by zero, error, or show blank.

## Pass/Fail


## Notes


---

# PH4-EXEC-011

## Objective
`last_sync_on` on the Story advances every time its aggregate fields recompute.

## Role
Developer, then Scrum Master

## Preconditions
A Story with at least one linked, governed Task.

## Test Steps
Step 1:
Note the current `last_sync_on` on the Story

Step 2:
Submit a new Timesheet against a Task referencing this Story

Step 3:
Re-open the Story, check `last_sync_on`

## Expected Result
`last_sync_on` has advanced to the time of the Timesheet submission.

## Negative Test
Cancel that Timesheet; confirm `last_sync_on` advances again and `actual_hours`/`actual_cost`
drop back down accordingly (same recompute pass used by `update_consumed_hours` today for
allocation rows).

## Pass/Fail


## Notes


---

# PH4-EXEC-012

## Objective
Bug gets the same aggregation as Story (symmetric design — Bug is not a lesser case).

## Role
QA, then Scrum Master

## Preconditions
A Bug-type Work Item with 2+ Tasks referencing it (e.g. "Reproduce," "Fix," "Regression Test"),
Timesheet hours logged against each.

## Test Steps
Step 1:
Log and submit time against each of the Bug's linked Tasks

Step 2:
Open the Bug, check `actual_hours`/`actual_cost`/`completion_percentage`

## Expected Result
Same aggregation behavior as PH4-EXEC-008/009/010, applied to Bug instead of Story.

## Negative Test
n/a — parity check.

## Pass/Fail


## Notes


---

# PH4-EXEC-013

## Objective
The Phase 3 delivery workflow (Team Lead Review → QA Testing → Functional Validation → Done)
now carries Story (or Bug), with real ERPNext Tasks done underneath it, and needs no code
change to do so.

## Role
Developer, Team Lead, QA, Functional Consultant, in sequence (mirrors PH3-WF-001 through
PH3-WF-006, applied to a Story instead of a Task-type Work Item)

## Preconditions
A Story with all its ERPNext Tasks completed (PH4-EXEC-008 scenario, both Tasks done).

## Test Steps
Step 1:
Move the Story through To Do → In Progress → Team Lead Review → QA Testing →
Functional Validation → Done, same roles/transitions as Phase 3's test script

## Expected Result
Identical behavior to Phase 3's Task-level tests (PH3-WF-001–006), just exercised on a Story.
Confirms `create_work_item_workflow` needed no change, and the Story's `actual_hours`/
`actual_cost`/`completion_percentage` (from the Tasks underneath it) sit alongside the
workflow status without interfering with it either direction.

## Negative Test
Same negative tests as PH3-WF-001–006 (skip-ahead blocked, wrong-role transitions blocked),
re-run against the Story.

## Pass/Fail


## Notes


---

# PH4-EXEC-014 (Negative / traceability)

## Objective
An ungoverned ERPNext Task (no `Reference Work Item`) never leaks into Sigzen Agile reports,
dashboards, or hour-cap enforcement.

## Role
Scrum Master or Projects Manager

## Preconditions
An ungoverned Task exists (PH4-EXEC-003's negative-test Task), with time logged against it if
the doctype allows it without a Work Item link.

## Test Steps
Step 1:
Run Work Item Hours and Cost / Project Profitability reports

Step 2:
Check whether the ungoverned Task's hours appear anywhere

## Expected Result
The ungoverned Task's hours do not appear in any Work-Item-scoped report or the hour cap —
`Timesheet Detail.work_item` stayed blank for that row (PH4-EXEC-006's negative test), so
nothing downstream picks it up.

## Negative Test
This case IS the negative test.

## Pass/Fail


## Notes


---

# PH4-EXEC-015 (Negative, server-side enforcement)

## Objective
`reference_work_item` pointing at an Epic is rejected server-side, not just hidden from the
Desk picker — closes the gap flagged in PH4-EXEC-001.

## Role
System Manager (uses console/API to bypass the Desk picker entirely)

## Preconditions
An Epic-type Work Item exists.

## Test Steps
Step 1:
Via `bench console` (or an API call with `ignore_permissions`), attempt to create/save an
ERPNext Task with `reference_work_item` set directly to the Epic's name — bypassing the
link-query filter entirely

## Expected Result
The save is rejected with a clear validation error (`frappe.throw`) naming the problem — the
`overrides/task.py` `validate` hook checks the referenced Work Item's `hierarchy_level` and
blocks anything that isn't Story (1) or Bug (0), regardless of entry point.

## Negative Test
Same pattern, but set `reference_work_item` to a Story or a Bug via the same console path.

Expected:
Succeeds — confirms the check is a real hierarchy-level gate, not an accidental blanket
rejection.

## Pass/Fail


## Notes
