# Phase 8 — Final Cleanup: Manual Test Cases

Post-rollout hygiene pass after Phases 0-7 are stable. Its actual scope depends on what
Phases 0-7 produced (per roadmap, defined retroactively) — these test cases verify the
cleanup didn't remove anything still in use, and that the whole system is consistent.

**Not testable until Phases 0-7 are complete and a cleanup pass has been performed.**

---

# PH8-CLEANUP-001

## Objective
No leftover "Query" Issue Type references anywhere in the UI after Phase 6's reseed.

## Role
System Manager

## Preconditions
Phase 6 and Phase 8 both deployed.

## Test Steps
Step 1:
Login as System Manager

Step 2:
Check Issue Type list, Issue creation dropdown, and Support Ticket Ageing report filters

## Expected Result
"Query" does not appear anywhere.

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH8-CLEANUP-002

## Objective
Work Item `status` Select does not list any state removed during Phase 3 iteration (e.g. no
stray "In Review" leftover if it was ever reintroduced by mistake during cleanup).

## Role
Scrum Master

## Preconditions
Phase 3 and Phase 8 both deployed.

## Test Steps
Step 1:
Login as Scrum Master

Step 2:
Open any Task, check the status dropdown options

## Expected Result
Only the current valid states appear: To Do, In Progress, Team Lead Review, QA Testing,
Functional Validation, Done, Blocked. No "In Review".

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH8-CLEANUP-003

## Objective
Generic (pre-Phase-7) shared dashboard cards are either deprecated or clearly distinguished
from the new role-scoped ones — no confusing duplication.

## Role
Any role with dashboard access (e.g. Product Owner)

## Preconditions
Phase 7 and Phase 8 both deployed.

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Review all workspace cards visible to this role

## Expected Result
No duplicated/confusing pair of cards showing the same metric under two different names or
scopes. Tester notes what was actually kept vs removed.

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH8-CLEANUP-004

## Objective
Full system regression — every role can still log in and perform their core action after
the cleanup pass.

## Role
All roles: Product Owner, Functional Head, Functional Consultant, Scrum Master, Team Lead,
Developer, QA, Support Team

## Preconditions
Full roadmap (Phases 0-8) deployed.

## Test Steps
Step 1:
Login as each role in turn

Step 2:
Perform one core action per role (PO: approve an Epic; Functional Head: approve a
requirement stage; Functional Consultant: create an Epic; Scrum Master: approve a
Development Hour Request; Team Lead: approve Team Lead Review; Developer: log time; QA:
pass QA Testing; Support Team: create and classify a ticket)

## Expected Result
Every role completes their core action without error.

## Negative Test
For each role, attempt one action explicitly outside their authority (reuse the relevant
negative test from that role's phase-specific file) to confirm no permission regressions
were introduced by cleanup.

## Pass/Fail


## Notes


---

# PH8-CLEANUP-005

## Objective
No console/server errors appear in Frappe error log after a full walkthrough of all phase
test suites.

## Role
System Manager

## Preconditions
All manual test files (Phase 0-7) have been executed at least once.

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open Error Log list (`/app/error-log`)

Step 3:
Filter to the testing time window

## Expected Result
No unexpected tracebacks from sigzen_agile code during the testing window (expected
`ValidationError`/`PermissionError` entries from negative-test cases are normal and not a
concern — look specifically for unhandled exceptions).

## Negative Test
n/a

## Pass/Fail


## Notes
