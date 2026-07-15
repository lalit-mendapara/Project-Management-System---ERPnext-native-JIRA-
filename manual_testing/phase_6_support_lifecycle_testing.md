# Phase 6 — Support Lifecycle: Manual Test Cases

Covers the 4-way ticket classification as genuinely distinct flows: Bug, Service Request,
Change Request, Enhancement. Issue Types reseeded to
`Bug, Service Request, Change Request, Enhancement` (replacing `Query`).

**Ready to test.**

---

# PH6-SUPPORT-001

## Objective
Bug flow — Support creates ticket, Bug button spawns a Work Item, dev fix → QA → Functional
Validation → Done, Client Confirmation before Close (unchanged core flow + new linkage).

## Role
Support Team

## Preconditions
A Project exists.

## Test Steps
Step 1:
Login as Support Team

Step 2:
Create an Issue: Issue Type = Bug, Subject, Project set, Billable checked

Step 3:
Open the Issue, click "Create → Work Item" button

## Expected Result
A Work Item is created, Type = Bug, linked back to the Issue (`Issue.work_item` set),
`billable` copied from the Issue.

## Negative Test
Click "Create → Work Item" a second time on the same Issue.

Expected:
Blocked — one Work Item per ticket (existing idempotency guard, confirm it survives
Phase 6's changes).

## Pass/Fail


## Notes


---

# PH6-SUPPORT-002

## Objective
Bug fix reaching Done (via the Phase 3 extended workflow) enables Client Confirmation
before the Issue can close.

## Role
Developer/QA/Functional Consultant (to move the Work Item through states), then Support Team

## Preconditions
Bug Work Item from PH6-SUPPORT-001, allocated and ready to work.

## Test Steps
Step 1:
Move the Work Item through To Do → ... → Done (per Phase 3 workflow)

Step 2:
Login as Support Team, open the linked Issue

Step 3:
Attempt to close the Issue

## Expected Result
The moment the Work Item's status reaches Done (Functional Validation passed), every enabled
user holding the Support Team role gets an in-app bell notification: "Bug fix for ticket
{Issue} is Done (passed Functional Validation). Confirm with the client and close the
ticket." The Issue itself is NOT auto-closed or auto-resolved — Support Team still closes it
manually via the existing Issue status field, exactly as before. The notification is the
entire "Client Confirmation" mechanism; there is no new field or button on the Issue form.
Re-saving the Work Item afterward with no further status change does not re-notify.

## Negative Test
Support Team attempts to close the Issue while the linked Work Item is still "In Progress"
(not yet Done).

Expected:
No notification has fired yet (only a Done transition triggers it) — closing the Issue this
early is not blocked by this phase's logic (Issue's own status field is unrestricted), but no
prompt exists yet either, so an early close is a Support Team judgment call, not a system
guarantee. Flag this during testing if it feels like a gap worth a follow-up phase.

## Pass/Fail


## Notes


---

# PH6-SUPPORT-003

## Objective
Service Request flow — Functional Consultant handles directly, NO Work Item spawned.

## Role
Support Team, then Functional Consultant

## Preconditions
None.

## Test Steps
Step 1:
Login as Support Team, create an Issue: Issue Type = Service Request, Subject filled

Step 2:
Confirm no "Create → Work Item" button appears for this Issue Type

Step 3:
Login as Functional Consultant, resolve the request directly, set Issue status to Resolved
then Closed

## Expected Result
No Work Item is ever created for a Service Request. Ticket closes directly through
Functional Consultant action.

## Negative Test
Attempt to manually link a Work Item to a Service Request Issue via the `work_item` field.

Expected:
Blocked at the field level — `Issue.work_item` is Read Only (system-managed, set only by
`make_work_item_from_issue`/`make_work_item_from_enhancement`). No UI path sets it manually,
for any Issue Type.

## Pass/Fail


## Notes


---

# PH6-SUPPORT-004

## Objective
"Query" Issue Type no longer exists — replaced by Service Request.

## Role
Support Team

## Preconditions
None.

## Test Steps
Step 1:
Login as Support Team

Step 2:
Create New Issue, open the Issue Type dropdown

## Expected Result
Options are exactly: Bug, Service Request, Change Request, Enhancement. "Query" is not
present.

## Negative Test
Search Issue Type list directly for "Query".

Expected:
Not found — `patches.reseed_issue_types_phase6` deleted the "Query" Issue Type record during
migration. (On this site, no live tickets held `issue_type=Query` at migration time, so there
was nothing to relabel; the patch's relabel-then-delete order handles either case safely.)

## Pass/Fail


## Notes


---

# PH6-SUPPORT-005

## Objective
Change Request flow — Functional Analysis content (description + estimates) filled by
Functional Consultant, approval stays Product-Owner-anchored, creation narrowed to
Functional Consultant/Support Team.

## Role
Support Team, then Functional Consultant, then Product Owner

## Preconditions
None.

## Test Steps
Step 1:
Login as Support Team, create an Issue: Issue Type = Change Request, Subject filled

Step 2:
Click "Create → Change Request" button, opens pre-filled Change Request form

Step 3:
Login as Functional Consultant, fill Description (Functional Analysis) and estimated hours,
Save (status = Pending)

Step 4:
Login as Product Owner, open the Pending Change Request, Approve

## Expected Result
Approval spawns a Work Item, Type = Story, `development_estimated_hours` carried from the
Change Request, linked back to the originating Issue.

## Negative Test
Login as Developer, attempt to create a Change Request directly (not via the Issue button).

Expected:
Blocked — Change Request creation is narrowed to Functional Consultant/Support Team, per
Phase 6's permission narrowing.

## Pass/Fail


## Notes


---

# PH6-SUPPORT-006

## Objective
Enhancement flow — spawns a Work Item directly, NO Change Request record, gated by an
explicit Product-Owner-only "Product Decision" authorization.

## Role
Support Team, then Product Owner

## Preconditions
None.

## Test Steps
Step 1:
Login as Support Team, create an Issue: Issue Type = Enhancement, Subject filled

Step 2:
Login as Product Owner, open the Issue, click the Enhancement action button (spawns Work
Item directly)

## Expected Result
A Work Item, Type = Story, is created directly — NO Change Request record exists for this
Issue. The Story is linked back to the Issue.

## Negative Test
Login as Support Team (not Product Owner) and attempt to trigger the Enhancement spawn
action directly (e.g. via the same button, or via API/console if accessible to this role).

Expected:
Blocked — only Product Owner (or System Manager) may authorize the spawn. This is the
"Product Decision" gate from the spec, enforced as a real permission check, not merely
implied by button visibility.

## Pass/Fail


## Notes


---

# PH6-SUPPORT-007

## Objective
Enhancement and Change Request are now genuinely distinct — confirm no cross-wiring
remains from the pre-Phase-5 merged behavior.

## Role
Support Team

## Preconditions
None.

## Test Steps
Step 1:
Login as Support Team, create an Issue: Issue Type = Enhancement

Step 2:
Open the Issue, check available action buttons

## Expected Result
Only the Enhancement (direct Work Item spawn) path is available — the old "Create → Change
Request" button no longer appears for Enhancement-type Issues (it appears only for Change
Request-type Issues now, per Phase 6's `cr_types` split).

## Negative Test
Create an Issue with Issue Type = Change Request, confirm the Enhancement spawn button does
NOT appear for it (only the Change Request button does).

Expected:
Each Issue Type shows exactly its own action button, no overlap.

## Pass/Fail


## Notes


---

# PH6-SUPPORT-008

## Objective
Support Ticket Ageing report reflects all 4 classifications correctly (no report logic
change expected, but Issue Type values changed).

## Role
Projects Manager

## Preconditions
At least one open ticket of each Issue Type (Bug, Service Request, Change Request,
Enhancement) exists.

## Test Steps
Step 1:
Login as Projects Manager

Step 2:
Open "Support Ticket Ageing" report

Step 3:
Filter/inspect rows for each Issue Type

## Expected Result
All 4 ticket types appear correctly with accurate age_days, no "Query" references remain
anywhere in the report output.

## Negative Test
n/a

## Pass/Fail


## Notes


---

# PH6-SUPPORT-009

## Objective
A Bug Work Item accepts MULTIPLE ERPNext Tasks (Phase 4's execution architecture reused
as-is for Bug, same as Story — no separate support-specific execution model was introduced).

## Role
Developer, Team Lead

## Preconditions
A Bug Work Item exists (from PH6-SUPPORT-001).

## Test Steps
Step 1:
Login as Developer, create an ERPNext Task with Reference Work Item = the Bug

Step 2:
Create a second ERPNext Task with Reference Work Item = the same Bug

Step 3:
Log Timesheet hours against both Tasks

## Expected Result
Both Tasks are accepted (no "one Task per Work Item" restriction). Timesheet hours from both
roll up into the Bug's `actual_hours`/`actual_cost`/`completion_percentage`, same aggregation
logic as Story (Phase 4/5 already covers the full rollup + allocation-cap math in detail —
this case only confirms Bug specifically, not Story, is governed identically).

## Negative Test
n/a — this case confirms parity with Story, not a new restriction.

## Pass/Fail


## Notes
