# Phase 3 — Development Delivery Workflow: Manual Test Cases

Covers extended Work Item Lifecycle:
`To Do → In Progress → Team Lead Review → QA Testing → Functional Validation → Done`
plus cross-cutting **Blocked** status (reachable from any of the 4 active states, returns to
exact prior state on unblock). Applies at Task/Bug/Sub-task level only.

**Not testable until Phase 3 is implemented.** Requires Phase 1 roles (Team Lead) and a live
data-migration patch for any pre-existing Work Item sitting in the old "In Review" status —
confirm with the implementer that the migration ran before testing.

---

# PH3-WF-001

## Objective
Developer moves a Task from To Do to In Progress.

## Role
Developer

## Preconditions
A Task exists in status "To Do", assigned to this Developer.

## Test Steps
Step 1:
Login as Developer

Step 2:
Open the Task

Step 3:
Transition status To Do → In Progress

## Expected Result
Transition succeeds.

## Negative Test
Developer attempts to transition directly To Do → Team Lead Review (skipping In Progress).

Expected:
Blocked — not a valid transition.

## Pass/Fail


## Notes


---

# PH3-WF-002

## Objective
Developer self-submits In Progress → Team Lead Review; cannot skip ahead to QA Testing.

## Role
Developer

## Preconditions
Task in "In Progress".

## Test Steps
Step 1:
Login as Developer

Step 2:
Open the Task

Step 3:
Transition In Progress → Team Lead Review

## Expected Result
Transition succeeds.

## Negative Test
Developer attempts In Progress → QA Testing directly on a different Task.

Expected:
Blocked — Developer cannot skip Team Lead Review.

## Pass/Fail


## Notes


---

# PH3-WF-003

## Objective
Team Lead approves (Team Lead Review → QA Testing) or requests changes (→ In Progress).

## Role
Team Lead

## Preconditions
Task in "Team Lead Review" (from PH3-WF-002).

## Test Steps
Step 1:
Login as Team Lead

Step 2:
Open the Task, review it

Step 3a (approve path):
Transition Team Lead Review → QA Testing

Step 3b (reject path, use a second Task in the same state):
Transition Team Lead Review → In Progress ("Request Changes")

## Expected Result
Both transitions succeed for Team Lead. Rejected Task returns to In Progress for the
Developer to rework.

## Negative Test
Developer (not Team Lead) attempts Team Lead Review → QA Testing.

Expected:
Blocked — only Team Lead may perform this transition.

## Pass/Fail


## Notes


---

# PH3-WF-004

## Objective
QA passes (QA Testing → Functional Validation) or fails (→ In Progress, skipping Team Lead
re-review by design).

## Role
QA

## Preconditions
Task in "QA Testing" (from PH3-WF-003 approve path).

## Test Steps
Step 1:
Login as QA

Step 2:
Open the Task

Step 3a (pass path):
Transition QA Testing → Functional Validation

Step 3b (fail path, use a second Task in QA Testing):
Transition QA Testing → In Progress

## Expected Result
Both transitions succeed for QA. A failed Task returns directly to In Progress, NOT to
Team Lead Review (QA failures are treated as dev bugs, not design/code-quality issues —
confirm this is the actual implemented behavior).

## Negative Test
Team Lead attempts QA Testing → Functional Validation on a Task still in QA Testing.

Expected:
Blocked — only QA may perform this transition.

## Pass/Fail


## Notes


---

# PH3-WF-005

## Objective
Functional Consultant or Functional Head signs off (Functional Validation → Done) or rejects
(→ In Progress). This state covers both internal functional check AND client UAT relay
(collapsed per locked roadmap decision — no separate Client UAT state).

## Role
Functional Consultant (or Functional Head)

## Preconditions
Task in "Functional Validation" (from PH3-WF-004 pass path).

## Test Steps
Step 1:
Login as Functional Consultant

Step 2:
Open the Task

Step 3:
Transition Functional Validation → Done

## Expected Result
Transition succeeds. `resolved_on` is populated on the Task.

## Negative Test
Scrum Master attempts Functional Validation → Done directly (bypassing Functional
Consultant/Head sign-off).

Expected:
Blocked — Scrum Master no longer has direct Done authority once Functional Validation
exists as a distinct gate (this replaces the old 4-state behavior where Scrum Master alone
moved In Review → Done).

## Pass/Fail


## Notes


---

# PH3-WF-006

## Objective
Only Scrum Master can reopen Done → To Do (unchanged from the original 4-state workflow).

## Role
Scrum Master

## Preconditions
Task in "Done".

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open the Task

Step 3:
Transition Done → To Do

## Expected Result
Transition succeeds. `resolved_on` clears.

## Negative Test
Developer attempts Done → To Do.

Expected:
Blocked — only Scrum Master may reopen.

## Pass/Fail


## Notes


---

# PH3-WF-007

## Objective
Work Item can be marked Blocked from any of the 4 active states (In Progress, Team Lead
Review, QA Testing, Functional Validation), with a required reason.

## Role
Developer (repeat with Team Lead, QA, Functional Consultant for full coverage)

## Preconditions
Task in "In Progress".

## Test Steps
Step 1:
Login as Developer

Step 2:
Open the Task

Step 3:
Transition In Progress → Blocked; attempt Save without filling `blocked_reason`

Step 4:
Fill `blocked_reason` (e.g. "Waiting on client credentials"), Save

## Expected Result
Step 3 is blocked — reason is required. Step 4 succeeds — Task is now "Blocked".

## Negative Test
Developer attempts To Do → Blocked (not an active state yet — nothing to block).

Expected:
Blocked — Blocked is not reachable from To Do.

## Pass/Fail


## Notes


---

# PH3-WF-008

## Objective
Unblocking returns the Work Item to the exact state it was blocked from, not to To Do.

## Role
Same role that owns the state it will return to (e.g. QA, if blocked from QA Testing)

## Preconditions
A Task blocked from "QA Testing" (repeat PH3-WF-007 pattern starting from QA Testing
instead of In Progress).

## Test Steps
Step 1:
Login as QA (or whichever role owns QA Testing)

Step 2:
Open the Blocked Task

Step 3:
Transition Blocked → (unblock action)

## Expected Result
Task returns to "QA Testing" exactly (not reset to To Do or any other state).

## Negative Test
Repeat with a Task blocked from "Team Lead Review" — confirm it returns to "Team Lead
Review" specifically, proving the return-state is tracked per-item, not hardcoded.

Expected:
Each unblocked Task returns to its own specific prior state.

## Pass/Fail


## Notes


---

# PH3-WF-009

## Objective
Blocked is not reachable from Done (already finished — nothing to block).

## Role
Scrum Master

## Preconditions
Task in "Done".

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open the Done Task

Step 3:
Attempt transition Done → Blocked

## Expected Result
Blocked — not a valid transition.

## Negative Test
Same as above (this case is itself a negative test).

## Pass/Fail


## Notes


---

# PH3-WF-010

## Objective
Extra states do not affect existing budget/allocation/consumed-hours logic (keyed off
submitted Timesheet, independent of status).

## Role
Developer, then Scrum Master

## Preconditions
Task with an active Work Item Allocation, several hours logged via Timesheet at various
points in the extended workflow (e.g. while In Progress and while Blocked).

## Test Steps
Step 1:
Login as Developer, log hours against the Task while it is "In Progress"

Step 2:
Move the Task through Team Lead Review → QA Testing → Functional Validation → Done

Step 3:
Login as Scrum Master, open the Task's Work Item Allocation row, check `consumed_hours`

## Expected Result
`consumed_hours` reflects the sum of all submitted Timesheet hours against this Task,
regardless of which status they were logged in — status changes alone never alter
consumed/remaining hours.

## Negative Test
Attempt to log Timesheet hours against a Task currently in "Blocked" status.

Expected:
Tester confirms actual behavior (roadmap notes this is NOT specially blocked by design —
the hour cap logic only cares about logged-vs-allocated, independent of status). Flag if
the implemented behavior differs from this expectation.

## Pass/Fail


## Notes


---

# PH3-WF-011

## Objective
Epic/Story level is unaffected by the extended states — rollup continues to work exactly as
before Phase 3.

## Role
Scrum Master

## Preconditions
Epic with a Story and multiple Tasks in various new states (In Progress, Team Lead Review,
QA Testing, Done).

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open the Epic

Step 3:
View the Hours Roll-up section

## Expected Result
Roll-up aggregates consumed/estimated hours correctly across all child Tasks regardless of
their individual extended-workflow state — Epic/Story themselves still only use the
original To Do/In Progress/In Review/Done-equivalent states (per roadmap, extended states
apply at Task/Bug/Sub-task level only).

## Negative Test
n/a

## Pass/Fail


## Notes
