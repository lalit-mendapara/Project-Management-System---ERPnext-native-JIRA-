# Phase 2 — Requirement Management: Manual Test Cases

Covers: Epic-scoped `approval_status` field (Draft → Pending Functional Head → Pending PO →
Approved), reusing Work Item (no new Requirement DocType).

**Implemented.** Precondition for every test case below: the Functional Consultant and
Functional Head test users must be added as **Project Users** on the test Project (Project
form → Users table) before they can create or edit any Work Item in it. This is Phase 1's
row-level visibility/write gate (`get_permission_query_conditions`/`has_permission` in
`work_item.py`) — without it, any save attempt fails with a generic PermissionError before
the approval-chain logic in `validate()` is even reached. Add both users once; reuse across
all test cases in this file.

---

# PH2-REQ-001

## Objective
Functional Consultant can create an Epic, which starts in Draft.

## Role
Functional Consultant

## Preconditions
A Project exists.

## Test Steps
Step 1:
Login as Functional Consultant

Step 2:
Open Work Item → New

Step 3:
Set Type = Epic, fill Subject/Description/Project, Save

## Expected Result
Epic saves successfully. `approval_status` field is visible (Epic-scoped) and defaults to
"Draft".

## Negative Test
Functional Consultant, on the same Epic, tries to directly set `approval_status` = Approved
on save (skipping Functional Head and PO review).

Expected:
Blocked — Consultant cannot jump straight to Approved.

## Pass/Fail


## Notes


---

# PH2-REQ-002

## Objective
Functional Consultant or Functional Head can self-submit Draft → Pending Functional Head.

## Role
Functional Consultant

## Preconditions
Epic from PH2-REQ-001 exists in Draft.

## Test Steps
Step 1:
Login as Functional Consultant

Step 2:
Open the Draft Epic

Step 3:
Set `approval_status` = "Pending Functional Head", Save

## Expected Result
Transition succeeds.

## Negative Test
Same Consultant tries to set `approval_status` directly to "Pending PO" or "Approved" from
Draft (skipping the Pending Functional Head step).

Expected:
Blocked — transitions must be sequential, no skipping.

## Pass/Fail


## Notes


---

# PH2-REQ-003

## Objective
Only Functional Head can move Pending Functional Head → Pending PO.

## Role
Functional Head

## Preconditions
Epic in "Pending Functional Head" state (from PH2-REQ-002).

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open the Epic

Step 3:
Set `approval_status` = "Pending PO", Save

## Expected Result
Transition succeeds.

## Negative Test
Login as Functional Consultant, attempt the same transition on a different Epic still in
"Pending Functional Head".

Expected:
Blocked — only Functional Head may perform this transition.

## Pass/Fail


## Notes


---

# PH2-REQ-004

## Objective
Only Product Owner can move Pending PO → Approved.

## Role
Product Owner

## Preconditions
Epic in "Pending PO" state (from PH2-REQ-003).

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Open the Epic

Step 3:
Set `approval_status` = "Approved", Save

## Expected Result
Transition succeeds. Epic is now fully approved.

## Negative Test
Login as Functional Head, attempt the same transition on a different Epic in "Pending PO".

Expected:
Blocked — only Product Owner may approve.

## Pass/Fail


## Notes


---

# PH2-REQ-005

## Objective
Approved Epic behaves exactly as today for Sprint planning at Story level — Phase 2 doesn't
affect anything below Epic.

## Role
Product Owner

## Preconditions
Approved Epic from PH2-REQ-004.

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Create a Story under the Approved Epic

Step 3:
Assign the Story to a Sprint

## Expected Result
Story creation and Sprint assignment work exactly as before Phase 2 — no new gate below
Epic level.

## Negative Test
Attempt to create a Story under an Epic still in "Draft" or "Pending Functional Head"
(not yet Approved).

Expected:
Hard blocked with a `ValidationError` naming the Epic and its current status ("Epic {0} is
not yet Approved (currently {1}). Stories cannot be created until the requirement is
approved.") — locked decision, no warning-only path. Also applies to reparenting an existing
Story onto a not-yet-Approved Epic (changing `parent_work_item`), not just creation.

## Pass/Fail


## Notes


---

# PH2-REQ-006

## Objective
Once decided, an Epic's `approval_status` step is immutable at that stage (matches the
Hour Request / Change Request "locked after decision" pattern) — cannot un-approve or skip
back a level informally.

## Role
Product Owner

## Preconditions
Epic in "Approved" state.

## Test Steps
Step 1:
Login as Product Owner

Step 2:
Open the Approved Epic

Step 3:
Attempt to change `approval_status` back to "Draft" or "Pending PO"

## Expected Result
Blocked — immutable once Approved, consistent with Hour Request/Change Request's
"locked after decision" pattern. Error: "This Epic has been approved and its approval status
can no longer be changed." No reopen/reject path exists in this phase (explicitly out of
scope — not part of the locked flow, which is linear-forward only).

## Negative Test
Any role, including Product Owner, attempts to alter `approval_status` on an Approved Epic.

Expected:
Blocked unconditionally for every role — approval_status becomes fully immutable once
Approved, with no exception.

## Pass/Fail


## Notes


---

# PH2-REQ-007

## Objective
Functional Head and Functional Consultant can save `approval_status` changes but are blocked
from changing any other base field (subject, status, sprint, assignee, priority, parent,
billable) in the same save — confirms the Phase 1 permission-model fix holds under Phase 2's
actual usage.

## Role
Functional Head (repeat with Functional Consultant)

## Preconditions
Epic in "Pending Functional Head" state, Functional Head added as a Project User.

## Test Steps
Step 1:
Login as Functional Head

Step 2:
Open the Epic

Step 3:
Change `approval_status` to "Pending PO" AND change Subject (or Sprint, or Assignee) in the
same save, then Save

## Expected Result
Blocked — error names the specific field(s) attempted ("Your role may only update the
requirement approval status here, not **subject**."). Saving `approval_status` alone (without
touching any other field) succeeds normally, per PH2-REQ-003.

## Negative Test
Same as above (this case is itself the negative-path verification for Phase 1's write-access
fix).

## Pass/Fail


## Notes


---

# PH2-REQ-008

## Objective
Backward compatibility: Epics that existed before Phase 2 was deployed are grandfathered in
as Approved, so Story creation under them isn't retroactively blocked.

## Role
System Manager

## Preconditions
At least one Epic created before this phase's migration ran (i.e. any Epic that existed on
the site prior to `bench migrate` for Phase 2).

## Test Steps
Step 1:
Login as System Manager

Step 2:
Open a pre-existing Epic (created before Phase 2)

Step 3:
Check its `approval_status` value

## Expected Result
`approval_status = "Approved"` — backfilled automatically by the
`backfill_epic_approval_status` migration patch. Creating a new Story under this Epic works
without any approval-chain friction, exactly as before Phase 2.

## Negative Test
n/a — this case verifies a one-time data migration, not a blocked action.

## Pass/Fail


## Notes
