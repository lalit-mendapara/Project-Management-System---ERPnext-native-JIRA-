# Sigzen Agile — Development Roadmap

## Context

The prior architecture audit found the existing foundation (7 DocTypes: Sprint, Work Item,
Work Item Type, Work Item Priority, Work Item Allocation, Hour Request, Change Request +
customized core Project/Timesheet/Issue) is sound and lean — no dead code, no orphaned
DocTypes, no unnecessary duplication of ERPNext functionality. The core hour-cap objective
(a developer can't log past allocated hours) already works and is tested (`enforce_allocation`
in `overrides/timesheet.py`, confirmed by UAT check A11-exceeded).

What's missing is alignment to the real 7-role org chart and the two real business cycles
(New Implementation→Delivery, Support→Solution Delivery). Today: 4 of 7 roles don't exist
(Functional Head, Functional Consultant, Development Head, Team Lead), Epics are created
directly by the Product Owner with no upstream capture chain, Work Item has only 4 generic
states (no Team Lead review, no QA-owned state, no functional validation), the hour cap
doesn't respect the Functional/Development team split, and Enhancement tickets are wrongly
merged into the Change Request flow.

This roadmap sequences the fix across 9 phases. Per the user's explicit instructions:
practical over exhaustive, reuse ERPNext/existing app patterns over new DocTypes, and no
implementation until each phase is separately approved (per the existing delivery protocol
in `apps/sigzen_agile/CLAUDE.md`: one phase per approval cycle).

**Decisions locked for this roadmap** (confirmed by user):
- **No "Development Head" role is created anywhere in this roadmap.** Development Head
  maps onto the existing "Scrum Master" role — a documented equivalence, not a new role, not
  a rename. Zero rename risk across workflows/hardcoded role-sets/66 UAT checks.
- **Client UAT collapses into Functional Validation** — one state, owned by Functional
  Consultant/Head (no Desk "Client" role exists; sign-off is always relayed). 6 states
  total in the extended Work Item lifecycle, plus a cross-cutting **Blocked** status (§Phase 3).
- **Enhancement spawns a Work Item directly**, no Change Request record — but the
  "Product Decision" step in the spec is kept as an explicit Product-Owner-only authorization
  gate on the spawn action itself (§Phase 6), not skipped.
- **Functional Consultant has no technical/allocation permissions on Work Item** — it is a
  read + requirement-capture role only. Only Functional Head gets estimate-level write; only
  Scrum Master/System Manager touch the Work Item Allocation ledger (§Phase 1).
- **Work Item's hierarchy stops at Story/Bug; ERPNext Task is the sole execution layer
  (§Phase 4, revised 2026-07-15, superseding the original 2026-07-14 "1:1 Task-type Work Item"
  design — see `development_plan/phase4_architecture_review_option_a_vs_b.md`).** Work Item
  Task and Sub-task types are removed. Developers/Team Leads create ERPNext Task directly,
  referencing the governing Story or Bug via a `reference_work_item` link (many Tasks per
  Story/Bug, not 1:1). Timesheets log against ERPNext Task; Story/Bug get read-only
  actual-hours/cost/completion-% fields aggregated from their linked Tasks. Work Item keeps
  estimates/allocations (Story/Bug level, unchanged) and the Phase 3 delivery workflow, which
  was never type-scoped and now carries Story/Bug instead of Task with no code change.
  Sequenced immediately after Phase 3 (workflow) and before Hour Governance (Phase 5), which
  depends on it, though more lightly than originally planned: Phase 4 already keeps
  `Timesheet Detail.work_item` correctly populated, so Phase 5 needs no Task-join of its own.

---

# Phase 0: Architecture Cleanup

**1. Objective**
Clear minor hygiene debt before building on top of the codebase — confirm there's nothing
to remove first, per the "don't over-engineer" instruction.

**2. Current Problem**
Audit found the app is already lean — no duplicate-of-core functionality, no unused custom
fields, no DocTypes needing simplification. Two purely cosmetic issues found:
- `hooks.py` carries ~180 lines of inert commented-out Frappe scaffold boilerplate
  (`add_to_apps_screen`, `notification_config`, `override_whitelisted_methods`, `auth_hooks`,
  etc.) — already caused one real syntax bug this session (a stray uncommented line inside
  this dead block broke `bench migrate`).
- `hooks.py`'s `app_description` still reads "Jira feature parity for ERPNext v16" —
  outdated since the 2026-07-12 pivot to cost control/governance (per project memory).

**3. Proposed Solution**
- Delete the unused commented-out hook blocks from `hooks.py` (keep only hooks actually
  wired: `after_install`, `after_migrate`, `doctype_js`, `scheduler_events`, `doc_events`,
  `permission_query_conditions`, `has_permission`).
- Update `app_description` to reflect the actual cost-control/governance purpose.
- Nothing else changes — no custom fields removed, no DocTypes simplified. All 7 custom
  DocTypes and all custom fields on Project/Timesheet Detail/Issue are load-bearing (confirmed
  via grep — every field is read by at least one controller, report, or check).

**4. DocTypes affected**
None (no schema change).

**5. Code files affected**
`apps/sigzen_agile/sigzen_agile/hooks.py` only.

**6. Migration requirement**
None — `hooks.py` is picked up on web/worker restart, no `bench migrate` needed.

**7. Testing checklist**
- `python -m py_compile hooks.py` (or `ast.parse`) — confirms syntax valid.
- `bench --site mysite.in migrate` completes clean.
- `bench --site mysite.in execute sigzen_agile.checks.uat_check.run` — all 66 checks still
  pass (zero functional change expected).

**8. Rollback plan**
Single-file, single-commit change in `apps/sigzen_agile` (its own git repo). `git revert`
the commit — no data/schema impact, trivially reversible.

---

# Phase 1: Role and Permission Architecture

**1. Objective**
Add the 3 genuinely missing roles (Functional Head, Functional Consultant, Team Lead) and
map their doctype/workflow permissions and approval authority. Development Head maps onto
the existing "Scrum Master" role (locked decision — no new role for it).

**2. Current Problem**
`setup.py` `ROLES` = `(Scrum Master, Product Owner, Developer, QA)` + reused core
`Projects Manager`. No Functional Head, Functional Consultant, or Team Lead anywhere.
`Hour Request.DECIDER_ROLES = {System Manager, Scrum Master}` is flat — doesn't distinguish
who should approve a Functional-team hour ask vs a Development-team one. No role has a
"Team Lead Review" gate because that Work Item state doesn't exist yet (Phase 3).

**3. Proposed Solution**
- Add 3 new roles in `setup.py` (`desk_access=1`, idempotent `_upsert` pattern already used):
  `Functional Head`, `Functional Consultant`, `Team Lead`. No "Development Head" role is
  created — that org title maps onto the existing Scrum Master role (see Context).
- Work Item custom perms, **split explicitly by role, not grouped**:
  - **Functional Head**: read+report at permlevel 0 (Epic/Story visibility) and write at
    permlevel 1 (`functional_estimated_hours`) — the estimate-owner, alongside existing
    Product Owner/Scrum Master. **No permlevel 2 access** (Work Item Allocation ledger stays
    Scrum Master/System Manager only, unchanged from today).
  - **Functional Consultant**: read-only at permlevel 0 (Epic/Story visibility) for
    requirement-capture and status-tracking purposes. **No write at any permlevel, no
    Work Item Allocation (permlevel 2) access at all** — this role never touches allocated
    hours, consumed hours, or estimate fields; its only write surface is Epic creation
    itself (Phase 2's `Draft` state, via `reporter`/creation rights, not a Work Item
    permission-level grant).
  - **Team Lead**: same create/read/write (no delete) as Developer, plus the new
    Team-Lead-Review transition right (wired in Phase 3's workflow, not here).

  **Correction (found during Phase 2, 2026-07-14):** the "read-only at permlevel 0, write at
  a higher permlevel" design above does not work in Frappe — `get_role_permissions()` only
  ever consults permlevel-0 DocPerm rows to decide "can this role save the document at all";
  higher permlevels only refine which fields survive once that gate passes. A role with
  level-0 write=0 cannot save ANY field, including ones it holds explicit write on at a
  higher permlevel (confirmed empirically). Functional Head and Functional Consultant both
  now hold level-0 write=1, and `work_item.py::validate_field_restricted_roles()` is the real
  fine-grained enforcement, blocking them from changing any plain (unleveled) field other
  than `approval_status`. Net effect on end users is unchanged — the described restrictions
  still hold — only the underlying mechanism differs from what's written above.
- Hour Request: `DECIDER_ROLES` becomes team-aware in `hour_request.py::validate()` —
  Functional Head decides `team="Functional"` requests, Scrum Master (=Development Head)
  decides `team="Development"` requests; System Manager keeps universal override. This is a
  real code change, not just a permissions-JSON change. Functional Consultant is never a
  decider on either team.
- Change Request: `CR_DECIDER_ROLES` stays Product-Owner-anchored (unchanged) — Functional
  Head's involvement is the upstream "Functional Analysis" step wired in Phase 6, not a
  change to who makes the final approval decision.
- `permission_query_conditions`/`has_permission` on Work Item/Timesheet/Hour Request: add
  Team Lead to the "broad visibility" tier (same as Scrum Master) and Functional Head to a
  Functional-scoped visibility tier. Functional Consultant gets the same self-scoped
  restriction as Developer/QA (own submissions only) — no broad tier.

**4. DocTypes affected**
Work Item, Hour Request, Change Request (permissions blocks + `hour_request.py` logic).

**5. Code files affected**
- `apps/sigzen_agile/sigzen_agile/setup.py` (ROLES tuple, new custom-perm block)
- `apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/work_item/work_item.json` (permissions)
- `apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/hour_request/hour_request.py`
  (`DECIDER_ROLES` → team-conditional check) and `.json` (permissions)
- `apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/change_request/change_request.json`
  (permissions — read access for Functional Head)
- `apps/sigzen_agile/sigzen_agile/overrides/timesheet.py` and doctype `.py` files with
  `permission_query_conditions`/`has_permission` (add Team Lead/Functional Head to scoping)

**6. Migration requirement**
`bench --site mysite.in migrate` (re-runs `setup_phase_1`, idempotent `_upsert` creates the
3 new roles and perms safely on top of existing data).

**7. Testing checklist**
- 3 new roles exist in Role List with `desk_access=1`.
- Functional Head can approve a `team=Functional` Hour Request, blocked from `team=Development`
  (new negative test) — and vice versa for Scrum Master.
- Team Lead has Developer-equivalent Work Item access (no delete).
- Existing UAT checks P8-self-approve, P12-sm-no-cr still pass unchanged.
- Add 3 new UAT personas (`func_head`, `func_consultant`, `team_lead`) to `uat_check.py`'s
  `USERS` dict for use in later phases.

**8. Rollback plan**
Additive and idempotent (`_upsert` never deletes). `git revert` the `setup.py`/JSON commit
and re-migrate. Caveat: Frappe doesn't auto-remove roles when a hook is reverted — a hard
rollback that must also *delete* the 3 roles needs one manual cleanup script
(`frappe.delete_doc("Role", ...)` for each), since role removal isn't itself idempotent-safe
if any document already references the role in a permission or workflow rule.

---

# Phase 2: Requirement Management

**1. Objective**
Model the Client Requirement → Functional Consultant → Functional Head → Product Owner
capture chain, without adding a new DocType.

**2. Current Problem**
Epics are created directly by the Product Owner today (confirmed: UAT check A1-epic — "PO
creates Work Item type Epic"). No field or state records who gathered the requirement, and
there's no gate for Functional Head review or PO approval before an Epic is considered live.

**3. Proposed Solution**
**Reuse Work Item (type=Epic) — no new "Requirement" DocType.** An Epic already has
`subject`, `description`, `project`, and `reporter` (Link→User) — `reporter` already serves
as "who captured this," so no new field is needed there either.

Add ONE new field, Epic-scoped: `approval_status`
(Select: `Draft\nPending Functional Head\nPending PO\nApproved`, `depends_on: eval:doc.work_item_type=="Epic"`).
Gate transitions in `work_item.py::validate()` using the same hand-rolled pattern already
proven in `hour_request.py`/`change_request.py` (immutable-once-decided, role-gated
transition) — **not** a second Frappe Workflow. This matches the app's existing convention
for small linear approval chains and avoids workflow-engine complexity for what's
structurally identical to Hour Request/Change Request's existing pattern.

Flow: Functional Consultant creates Epic → `Draft`. Functional Consultant or Functional Head
moves `Draft → Pending Functional Head` (self-submit) → `→ Pending PO` (Functional Head
only) → `→ Approved` (Product Owner only). Story creation under the Epic (existing
hierarchy-level enforcement) is unaffected — Stories can be planned once the Epic reaches
`Approved`.

**4. DocTypes affected**
Work Item only.

**5. Code files affected**
- `doctype/work_item/work_item.json` (new field, Epic-scoped via `depends_on`)
- `doctype/work_item/work_item.py` (approval-gate `validate()` logic, mirroring
  `hour_request.py`'s `DECIDER_ROLES`/immutability pattern)
- `doctype/work_item/work_item.js` (Desk buttons for Functional Head/PO decisions, mirroring
  `hour_request.js`)

**6. Migration requirement**
`bench --site mysite.in migrate` (new custom field via `setup_phase_1` or a new
`setup_phase_requirements` function).

**7. Testing checklist**
- Functional Consultant creates Epic → `approval_status = Draft`.
- Consultant cannot jump straight to `Approved` (blocked, same pattern as Hour Request's
  role-gate).
- Functional Head moves `Draft → Pending PO`; PO moves `Pending PO → Approved`.
- Approved Epic behaves exactly as today for Sprint planning below Story level.
- New UAT checks (C1–C4) mirroring the existing Hour-Request-decision-pattern checks (A11/A12).

**8. Rollback plan**
Additive, Epic-scoped only. Deleting the field/reverting the commit fully restores today's
direct-PO-creation behavior with zero impact on existing Story/Task/Sub-task records.

---

# Phase 3: Development Delivery Workflow

**1. Objective**
Replace the single generic "In Review" state with distinct Team Lead Review, QA Testing,
and Functional Validation states (Client UAT collapsed into Functional Validation per
locked decision), plus a cross-cutting **Blocked** status — applied at Task/Bug/Sub-task
level only.

**2. Current Problem**
`Work Item Lifecycle` workflow = `To Do → In Progress → In Review → Done`, and only Scrum
Master can move `In Review → Done`. No role owns a QA-specific or Team-Lead-specific gate —
QA today can only be *blocked* from creating Tasks (check P9); it has no transition rights
at all. No functional/client sign-off concept exists. There is also no way to mark a Work
Item stuck (waiting on a client answer, a dependency, an environment issue) — today it just
sits silently in whatever active state it was last in, with no visibility that it's stalled.

**3. Proposed Solution**
Extend the `Work Item Lifecycle` Frappe Workflow (via `setup.py::create_work_item_workflow`,
same idempotent `_upsert_workflow` pattern) to 6 linear states plus 1 cross-cutting state,
applied to Task/Bug/Sub-task level (Epic/Story continue to roll up via existing
`get_hours_rollup`, unaffected):

```
To Do → In Progress → Team Lead Review → QA Testing → Functional Validation → Done
                              ⇅ (any of the 4 active states can flip to/from) Blocked
```

Transition rules (linear path):
- `To Do → In Progress`: Developer (unchanged).
- `In Progress → Team Lead Review`: Developer self-submits (cannot skip ahead).
- `Team Lead Review → QA Testing`: Team Lead only (approve); `→ In Progress`: Team Lead
  (request changes — mirrors existing "Request Changes" pattern).
- `QA Testing → Functional Validation`: QA only (pass); `→ In Progress`: QA (fail, kicks
  back to dev, skipping Team Lead re-review by design — QA failures are dev bugs, not
  design/code-quality issues).
- `Functional Validation → Done`: Functional Consultant or Functional Head (sign-off, this
  state covers both internal functional check and client UAT relay per locked decision);
  `→ In Progress`: Functional Consultant/Head (rejected).
- `Done → To Do`: Scrum Master only (reopen, unchanged from today).

**Blocked status evaluation** (new, cross-cutting):
- Reachable from `In Progress`, `Team Lead Review`, `QA Testing`, or `Functional Validation`
  — any active work state can be marked Blocked. Not reachable from `To Do` (nothing to block
  yet) or `Done` (already finished).
- Who can set it: the role that currently owns the state the item is leaving (Developer from
  In Progress, Team Lead from Team Lead Review, QA from QA Testing, Functional
  Consultant/Head from Functional Validation) — plus Scrum Master/System Manager always.
- A required `blocked_reason` (Small Text) captured on transition — mirrors the existing
  `reason` pattern on Hour Request, so "why" is never silently lost.
- Unblocking returns the item to **the exact state it was blocked from** (not to `To Do`) —
  implemented via a `blocked_from_status` field (Data, hidden) set on entry to Blocked and
  read on exit, since a single Frappe Workflow transition can't parametrize "return to
  wherever you came from" — this one field is the pragmatic way to do it without a second
  workflow.
- Blocked Work Items are excluded from the hour-cap/consumed-hours logic in Phase 5 (no
  Timesheet should normally be logged against a Blocked item, but this is not newly enforced
  here — `enforce_allocation` already only cares about logged hours vs allocation, independent
  of status, so Blocked doesn't need a special carve-out in that function).

**4. DocTypes affected**
Work Item only (status Select options + Workflow states/transitions + one new hidden field).

**5. Code files affected**
- `doctype/work_item/work_item.json` (`status` Select options incl. `Blocked`, new hidden
  `blocked_from_status` field, `blocked_reason` field)
- `setup.py::create_work_item_workflow` (states/transitions/`allow_edit`/`allow_self_approval`
  for the linear path + the Blocked cross-transitions)
- `doctype/work_item/work_item.py` (small controller hook to set/read `blocked_from_status`
  on entry/exit of Blocked — the one piece of this that isn't pure declarative Workflow config)
- `patches/migrate_work_item_review_states.py` (new — see migration note below)

**6. Migration requirement**
`bench --site mysite.in migrate` re-syncs the workflow (idempotent). **Data migration
required**: any live Work Item currently sitting in `In Review` must be mapped to the closest
new equivalent (`Team Lead Review`) via a one-off patch, since `In Review` is being removed
as a status value. This is the one step in the whole roadmap that mutates existing status
data — flagged explicitly.

**7. Testing checklist**
`uat_check.py` currently asserts the 4-state flow directly (A15: `task.status = "In Review"`,
SM-only Done transition) — **this phase must update `uat_check.py`, not leave it broken.**
New checks:
- D1: Developer cannot skip Team Lead Review (`In Progress → QA Testing` blocked).
- D2: Team Lead reject sends back to `In Progress`.
- D3: QA reject sends back to `In Progress` (not Team Lead Review).
- D4: Functional Consultant sign-off required before `Done` (Scrum-Master-direct-to-Done
  blocked, replacing today's A15 assertion).
- D5: existing budget/allocation/consumed-hours logic (keyed off submitted Timesheet, not
  status) is unaffected by the extra states.
- D6: Work Item can be marked Blocked from any of the 4 active states, `blocked_reason`
  required, `blocked_from_status` correctly captured.
- D7: unblocking returns the item to the exact prior state (e.g. blocked from QA Testing →
  unblocked → back in QA Testing, not reset to To Do).
- D8: Blocked is not reachable from `To Do` or `Done` (blocked).

**8. Rollback plan**
Workflow states: revert `setup.py` commit + re-migrate restores the 4-state workflow. The
one-off data-migration patch is **not automatically reversible** (status values get
overwritten) — a full rollback of live data needs a paired down-patch or manual re-mapping.
This is the single genuinely risky rollback in the roadmap; call it out to the user again
before executing this phase.

---

# Phase 4: Developer Execution Layer

**Locked architecture decision, superseding the earlier "ERPNext Task Integration" design**
(revised 2026-07-15, after an architecture review comparing the two — see
`development_plan/phase4_architecture_review_option_a_vs_b.md` for the full comparison this
revision is based on). Sequenced here — immediately after Phase 3 (workflow) and before Hour
Governance — because Phase 5 depends on this phase being complete: hour validation moves from
reading Work Item execution directly to reading ERPNext Task + Timesheet data.

**What changed from the original design**: the original plan kept a Work Item (type=Task) as a
governed 1:1 wrapper around each ERPNext Task, with a Work Item Task/Sub-task hierarchy level
below Story. That's gone. Work Item now stops at Story (and Bug); ERPNext Task is the sole
execution unit, created directly by developers, referencing its governing Story or Bug by a
plain link — not spawned by, or mirrored field-by-field against, a Work Item. This removes the
Task/Sub-task hierarchy levels entirely and, as a direct consequence, removes almost all of the
bidirectional field-sync complexity the original design carried (no more Subject/Assignee/
Priority/Date push from Work Item to Task, no more Status sync from Task to Work Item) — the two
systems are now connected by one reference link plus one one-way hours/cost/progress rollup, not
by mirrored fields on both sides.

**1. Objective**
Make ERPNext Task the execution layer for real dev/QA work, referencing the Story or Bug it
belongs to. Work Item stops at Story/Bug: it owns planning (estimates, allocations) and
governance (the Phase 3 delivery workflow), but developers work, assign, and log time entirely
inside ERPNext Task — Work Item never creates or mirrors individual Task fields.

**2. Current Problem**
Work Item's hierarchy still has Task and Sub-task levels below Story, duplicating what ERPNext
Task already does natively (assignment, dates, dependencies, progress, native Timesheet
integration) inside a second, hand-rolled tracking layer. `Timesheet Detail` already carries
both a core `task` field and this app's custom `work_item` field side by side
(`insert_after: "task"`), but every piece of governance logic (`enforce_allocation`,
`_recompute_consumed`, `set_team`, both hour/cost reports) reads only `work_item` and ignores
`task` entirely — the two systems don't talk to each other, and the app is reinventing
execution tracking ERPNext already provides.

**3. Proposed Solution**

**Revised hierarchy:**
```
Epic (Work Item)
 ↓
Story (Work Item)  ←──── or Bug (Work Item), same pattern
 ↓  (reference_work_item, many:1 — not a tree parent/child)
ERPNext Task
 ↓
Timesheet
 ↓
Actual Hours / Cost / Progress  → aggregated back onto Story/Bug
```

**Work Item types**: only **Epic, Story, Bug** remain. Task and Sub-task are removed from
`setup.py::WORK_ITEM_TYPES` — hierarchy is now Epic (2) → Story (1) → Bug (0), Bug's parent
optional (support-originated Bugs still stand alone, unchanged from today). No type sits below
level 0 any more, so the "Sub-task requires a parent" branch in `validate_hierarchy` simply
never fires again — dead, not broken, no code change needed there.

Removing the Work Item Type *master records* is **not** required and **not** done: `work_item_type`
is a Link, not a Select, so any pre-existing Task/Sub-task-typed Work Item keeps a valid link and
needs no forced data migration. The change is only to what's *newly selectable*: `Task`/`Sub-task`
come out of `validate_work_item_type_permission`'s role→type dict (`work_item.py`) and its JS
mirror (`work_item.js`), so no one can create a new one going forward.

**Archiving legacy Task/Sub-task Work Items (final decision).** mysite.in currently has 4
Task-type Work Items (1 with an allocation row, 0 with logged Timesheet hours). Rather than
leaving them silently active, Work Item gains a new **`disabled` (Check)** field — named
`disabled` specifically to pick up Frappe's standard convention (same fieldname core uses on
Item/Customer/Supplier): a disabled record is automatically excluded from Link-query pickers and
shown greyed out in list views, with zero extra query-filtering code needed anywhere in this
app. A new one-off patch (`archive_legacy_task_work_items.py`, alongside the existing
`backfill_*`/`migrate_*` patches) sets `disabled = 1` on every existing Task/Sub-task-typed Work
Item at migrate time. The field itself is generic (any Work Item can be archived later, not just
this one-time cleanup), but this phase's migration only touches the legacy Task/Sub-task rows.

**New custom field, on core Task** (via `setup.py`, a new `TASK_CUSTOM_FIELDS` dict, mirroring
the existing `CUSTOM_FIELDS`/`HOURS_CUSTOM_FIELDS` pattern):
- `reference_work_item` (Link → Work Item). Query-restricted to `work_item_type in (Story, Bug)`
  via a new whitelisted function in `overrides/task.py`, same shape as
  `work_item.py::parent_type_query` — this scopes the **Desk picker**. **Also explicitly
  server-enforced**, not UI-only: the same `overrides/task.py` `validate` hook that checks the
  role (below) also checks `frappe.db.get_value("Work Item Type", wi.work_item_type,
  "hierarchy_level")` on the referenced Work Item and throws unless it resolves to Story (1) or
  Bug (0) — Epic (2) is rejected server-side even via API/console, not just hidden from the
  dropdown. **Optional at the field level** — a Task with no `reference_work_item` is a plain,
  ungoverned ERPNext Task (e.g. an HR or generic Projects-module task unrelated to Sigzen Agile)
  and is left entirely alone, matching the original design's "a standalone Task created outside
  this chain is not adopted into governance implicitly" rule.

**Role restriction, scoped to governed Tasks only**: the same `overrides/task.py` `validate` hook
enforces that only **Developer or Team Lead** (plus System Manager, the app's standing override
convention) may set `reference_work_item` on a Task — i.e. the restriction applies to *governed*
Task creation, not to ERPNext Task as a doctype generally. This preserves core ERPNext's own
Task permissions (Projects User/Projects Manager, untouched) for anyone using Task outside
Sigzen Agile's governance chain. **Confirmed final** — kept exactly as proposed.

**Timesheet**: `Timesheet Detail.work_item` (existing custom field) is no longer chosen directly
by the employee — it's auto-derived in `overrides/timesheet.py::before_validate` from
`row.task`'s `reference_work_item`, whenever `task` is set and `work_item` is blank. Every
downstream consumer of `Timesheet Detail.work_item` (`enforce_allocation`, `set_team`,
`_recompute_consumed`, both hour/cost reports) needs **zero changes** — only where the value
comes from changes, not how it's used. `work_item.py::log_time` and its "Log Time" dialog
button in `work_item.js` are **removed**: their only prior consumer was Task-type Work Items,
which no longer exist; developers now log time from the ERPNext Task itself, via core's native
Timesheet-from-Task flow.

**Story/Bug aggregation** (new Work Item fields, `depends_on` scoped to
`work_item_type in ("Story", "Bug")`):
- `actual_hours` (Read Only) — sum of submitted Timesheet hours across every Task whose
  `reference_work_item` is this Work Item.
- `actual_cost` (Read Only) — sum of those Tasks' `total_costing_amount` (ERPNext's own
  Task/Timesheet costing, no parallel costing engine).
- `completion_percentage` (Read Only) — **hours-weighted average** of linked Tasks' `progress`,
  weighted by each Task's `expected_time`: `sum(progress * expected_time) / sum(expected_time)`.
  A Task with no `expected_time` set contributes 0 weight (excluded from the weighted sum, not
  treated as a 0-hour task dragging the average down). If every linked Task has `expected_time`
  = 0 (no estimates entered anywhere), falls back to a plain average across them so the field
  never divides by zero or shows blank.
- `last_sync_on` (Datetime) — updates whenever the rollup recomputes.

Recomputed the same way `overrides/timesheet.py::update_consumed_hours` already recomputes
`Work Item Allocation.consumed_hours` today (hooked on Timesheet submit/cancel) — extended to
also walk `Timesheet Detail.task → Task.reference_work_item` and refresh that Work Item's
aggregate fields in the same pass. One-directional only: Task/Timesheet → Work Item. Nothing
flows the other way — Work Item never writes to Task.

**Story allocations and estimates**: unchanged, already work today (`validate_estimate_level`
already permits estimates/allocations at Story, since it only excludes Epic, `level >= 2`).

**Delivery workflow**: unchanged, **zero code change**. `setup.py::create_work_item_workflow`
was never type-scoped — Team Lead Review → QA Testing → Functional Validation → Blocked → Done
already applies to any Work Item regardless of type, so Story (and Bug) travel through the exact
same workflow Task used to, with no modification. This is a usage-convention shift, not an
implementation change: Story is now the unit that gets reviewed/QA'd/signed-off, in one pass,
covering however many ERPNext Tasks were done underneath it. If a Story's Tasks finish at
meaningfully different times and per-Task review gates turn out to be wanted after all, that is
new scope, not something this phase silently drops.

**4. DocTypes affected**
Work Item (5 new fields: `actual_hours`/`actual_cost`/`completion_percentage`/`last_sync_on`
Story/Bug-scoped, plus generic `disabled`; `log_time` API removed), core Task (1 new custom
field, no core file touched), Timesheet Detail (no schema change — `work_item` field's value
source changes only).

**5. Code files affected**
- `setup.py` — `WORK_ITEM_TYPES` (drop Task/Sub-task rows), new `TASK_CUSTOM_FIELDS` dict +
  `create_custom_fields` call, new `setup_phase_execution_layer` (or folded into an existing
  `setup_phase_*`) wiring the above.
- `sigzen_agile/doctype/work_item/work_item.py` / `.json` — drop `Task`/`Sub-task` from
  `validate_work_item_type_permission`'s dict; remove `log_time`; new
  `actual_hours`/`actual_cost`/`completion_percentage`/`last_sync_on`/`disabled` fields.
- `sigzen_agile/doctype/work_item/work_item.js` — mirror the permission-dict change; remove the
  "Log Time" button/dialog.
- New `overrides/task.py` — `reference_work_item` role gate + Story/Bug-only hierarchy check
  (`validate`), the link-query whitelisted function, wired via `doc_events["Task"]` in
  `hooks.py`.
- `overrides/timesheet.py` — `before_validate` gains the `work_item`-from-`task` auto-derive
  step; `update_consumed_hours` extended to also recompute the linked Work Item's rollup fields
  (hours-weighted progress per the formula above).
- New `patches/archive_legacy_task_work_items.py` (+ `patches.txt` entry) — sets `disabled = 1`
  on every existing Task/Sub-task-typed Work Item.
- No changes needed in `hour_request.py`, `change_request.py`, or any of the 4 report scripts
  (confirmed generic/type-agnostic in the architecture review).

**6. Migration requirement**
`bench --site mysite.in migrate` — new custom fields on Task and Work Item, plus the
`archive_legacy_task_work_items` data patch (post_model_sync, same section as the existing
`migrate_work_item_review_states` patch from Phase 3) marking the 4 existing Task-type Work
Items `disabled = 1`.

**7. Testing checklist**
`manual_testing/phase_4_erpnext_task_integration_testing.md`, rewritten for this design — covers
`reference_work_item` creation/role-gating, Timesheet `work_item` auto-derivation, Story/Bug
hours/cost/progress rollup, ungoverned-Task non-interference, and the Story-level delivery
workflow now carrying real Tasks underneath it. Automated checks TBD when this phase is
implemented (per standing instruction, not written proactively).

**8. Rollback plan**
Additive: new fields + one new override file. `git revert` restores the prior state; the
`Timesheet Detail.work_item` auto-derivation reverting just means employees pick it directly
again, no data loss (the field itself never changes shape). The one non-trivial rollback
component is `log_time`'s removal — reverting that commit restores the API/button, but any Story
actual-hours rollup computed in the interim stays as historical data, not undone.

---

# Phase 5: Hour Governance

**1. Objective**
Close the team-split enforcement gap: the hour cap must respect Functional vs Development
allocation independently, not just the aggregate per Work Item. **Assumes Phase 4 (Developer
Execution Layer) is already complete.** Under the revised Phase 4 design, this is simpler than
originally scoped: Phase 4's `overrides/timesheet.py::before_validate` already auto-derives
`Timesheet Detail.work_item` from `row.task`'s `reference_work_item` before this function ever
runs — so `enforce_allocation` keeps reading `Timesheet Detail.work_item` directly, exactly as
it does today. No Task-join is needed inside this phase; Phase 4 already resolved it upstream.

**2. Current Problem**
`overrides/timesheet.py::enforce_allocation` groups `Work Item Allocation` by `parent`
(Work Item) only — confirmed via the actual SQL:
```sql
select parent, sum(allocated_hours) from `tabWork Item Allocation`
where parenttype = 'Work Item' and parent in %(wis)s and employee = %(emp)s group by parent
```
No `team` in the `group by`. An employee holding both a Functional allocation row and a
Development allocation row on the *same* Work Item has their logged hours capped by the sum
of both, not enforced per team — a real gap versus the two-bucket (Functional/Development)
governance model the rest of the app (Hour Request, Work Item Allocation, Timesheet Detail)
already carries via the `team` field. This gap is independent of Phase 4 and exists today.

**3. Proposed Solution**
Change both SQL queries in `enforce_allocation` (`my_allocation`, `already_logged`) to group
by `(work_item, team)` instead of `work_item` alone, reading `team` off each `Timesheet
Detail` row (field already exists) — no other change to the resolution path, since Phase 4
already keeps `work_item` correctly populated regardless of whether the employee logged
against a governed ERPNext Task or (pre-Phase-4-data) directly. Where a row has no `team`
resolved (legacy rows, or an employee holding only one team's allocation — already-existing
fallback logic in `overrides/timesheet.py::set_team`), fall back to the current aggregate
behavior for that row only. The team-split grouping logic
itself is unchanged from the original design — only the join path to reach the Work Item
changes; this is a same-file logic fix, not a re-keying — Phase 4 already keeps `work_item`
correct on every Timesheet Detail row regardless of whether it's populated directly or derived
from a governed Task's `reference_work_item`.

Also lands the team-aware `Hour Request` decider logic designed in Phase 1
(`hour_request.py::validate()` — Functional Head decides `team=Functional`, Scrum Master
decides `team=Development`).

**4. DocTypes affected**
None new — Work Item Allocation and Timesheet Detail schema unchanged (`team` field already
exists on both).

**5. Code files affected**
- `overrides/timesheet.py` (`enforce_allocation`, and by extension
  `enforce_allocation_locked` which calls it — grouping changes only, resolution path unchanged)
- `doctype/hour_request/hour_request.py` (`DECIDER_ROLES` → team-conditional, lands the
  Phase 1 design)

**6. Migration requirement**
None — logic-only change, restart web/worker.

**7. Testing checklist**
- A11-exceeded (existing UAT check) still blocks correctly.
- New check: employee with `Functional` allocation=4h and `Development` allocation=6h on the
  *same* Work Item can log up to 4h Functional AND up to 6h Development independently — not
  wrongly capped at a shared 6h/4h ceiling, nor wrongly allowed past either individual cap.
- New check: Functional Head approves `team=Functional` Hour Request only, blocked from
  `team=Development` (and vice versa for Scrum Master).
- New check: an employee logging time against a governed ERPNext Task (`reference_work_item`
  set) is correctly attributed to that Work Item's allocation, via Phase 4's auto-derived
  `work_item` field.

**8. Rollback plan**
Pure logic revert — `git revert` the `overrides/timesheet.py` + `hour_request.py` commit. No
data migration involved. Note: reverting this phase alone (without also reverting Phase 4)
leaves the Task-mediated data model in place but unused by hour governance — safe, just
inert, not a partial-state risk.

---

# Phase 6: Support Lifecycle

**1. Objective**
Implement the 4-way ticket classification (Bug / Service Request / Change Request /
Enhancement) as genuinely distinct flows, replacing today's setup where Enhancement is
wrongly merged into the Change Request path and "Query" (unused) stands in for Service
Request in name only.

**2. Current Problem**
Seeded Issue Types today: `Bug, Enhancement, Change Request, Query`. `issue.js` wires
`cr_types = ["Enhancement", "Change Request"]` to the *same* Change-Request-doctype button —
Enhancement has no flow distinct from Change Request, despite the target spec giving it a
materially lighter path (`Product Decision → Backlog → Sprint → Development → Delivery` —
no Functional Analysis, no Approval gate, no QA step). "Query" exists but has zero business
logic wired to it (confirmed: UAT check B9-query asserts *no* Work Item spawns for it) — the
closest analog to Service Request, but not named or flowed as one.

**3. Proposed Solution**
- Reseed `Issue Type` in `setup.py` to the 4 target classifications directly:
  `Bug, Service Request, Change Request, Enhancement` (drop `Query` — audit found no live
  tickets on site, pre-production, so a direct rename is safe; if live Query tickets exist
  at execution time, a one-off patch relabels them to Service Request).
- **Bug flow**: unchanged (`make_work_item_from_issue`, Bug-only, dev fix → QA → Done),
  extended with a Client-Confirmation linkage — a `doc_events["Work Item"]["on_update"]`
  handler checking `work_item_type=="Bug" and status=="Done"` (Done now implies Functional
  Validation passed, per Phase 3) prompts/allows the linked Issue to close.
- **Service Request flow**: new, deliberately minimal — Functional Consultant handles
  directly, no Work Item spawned (mirrors today's Query no-op almost exactly). Reuse core
  Issue's existing resolution field if present; add nothing new otherwise.
- **Change Request flow**: existing Change Request doctype stays as-is (its own
  `description`/`functional_estimated_hours` fields already serve as "Functional Analysis"
  content, filled by Functional Consultant before PO's approval — already correct). Narrow
  *creation* rights to Functional Consultant/Support Team (approval stays PO-only,
  unchanged). Split `cr_types` in `issue.js` down to `["Change Request"]` only.
- **Enhancement flow**: new, lighter path — spawns a Work Item (type=Story) **directly** via
  a new whitelisted function analogous to `make_work_item_from_issue`, with no Change Request
  record (the spec's Enhancement path has no Functional-Analysis/Approval artifact to track).
  **The "Product Decision" step from the spec is kept as an explicit authorization gate on
  the spawn function itself** — `make_work_item_from_enhancement` checks the caller holds
  Product Owner (or System Manager), else `frappe.throw`, mirroring the single-role-check
  pattern already used for Bug's `make_work_item_from_issue` (`doc.check_permission("write")`)
  but stricter: any Support/Functional user can *see* an Enhancement ticket, only Product
  Owner can *decide* to turn it into a Story. This is not skipped or implied — it's a real
  `frappe.throw` guard, same rigor as Hour Request/Change Request's decider-role checks.

**4. DocTypes affected**
None new. Issue (Issue Type reseed), Change Request (creation-permission narrowing).

**5. Code files affected**
- `setup.py` (`ISSUE_TYPES` seed tuple)
- `support.py` (new `make_work_item_from_enhancement`, extend `make_work_item_from_issue`
  with the Bug-close linkage)
- `public/js/issue.js` (`cr_types` split, new Enhancement button)
- `doctype/change_request/change_request.json` (permissions — narrow create to Functional
  Consultant/Support Team)

**6. Migration requirement**
`bench --site mysite.in migrate` (Issue Type seed changes via `setup_phase_support`). If live
Query tickets exist, a one-off data patch relabels them.

**7. Testing checklist**
- Rewrite UAT check B9-query into a Service Request check: no Work Item spawned, direct
  Close by Functional Consultant.
- New check: Enhancement spawns a Story directly, with no Change Request record, when called
  by Product Owner.
- New check: `make_work_item_from_enhancement` called by a non-Product-Owner (e.g. Support
  Team, Functional Consultant) is blocked (`frappe.throw`) — confirms the Product Decision
  gate is real, not implied.
- New check: Change Request creation blocked for Developer/QA/random roles, allowed for
  Functional Consultant/Support Team; approval still PO-only (unchanged).

**8. Rollback plan**
Issue Type reseed is additive/renaming — `git revert` the `setup.py` + `support.py` +
`issue.js` commit. If a data patch relabeled Query→Service Request, the patch is a one-way
string rename with negligible risk either way (values are just labels, not schema).

---

# Phase 7: Dashboard and Reporting

**1. Objective**
Role-scoped dashboards per the org chart, replacing today's single shared workspace/dashboard
that shows the same 6 cards to every role.

**2. Current Problem**
One public "Sigzen Agile" workspace + one "Sigzen Agile" Dashboard (6 Number Cards, 3 charts)
shared by all roles, no role-specific views. Existing reports (Project Profitability, Work
Item Hours and Cost, Hour Request Register, Support Ticket Ageing) already carry nearly all
the data needed — this phase is audience-specific composition, not new report logic.

**3. Proposed Solution — reuse existing reports/fields wherever possible, minimal new logic:**
- **Product Owner**: existing Project Profitability report + new "Sprint Progress" Dashboard
  Chart, Work Item count grouped by `sprint` (**not** filtered to "the active sprint" — Frappe's
  Dashboard Chart has no dynamic/session-aware filter mechanism, and "active" isn't even a
  global concept since every Project can have its own Active sprint concurrently; grouping by
  `sprint` is the closest fully-declarative equivalent, no code, PO reads the current one
  visually). Locked decision, see Architecture Decision below.
- **Functional Head**: new Number Card "Pending Functional Head Review" (filters Work Item's
  `approval_status` from Phase 2) + existing Pending Change Requests card.
- **Development Head** (= Scrum Master role): new Dashboard Chart "Developer Workload"
  grouping Work Item Allocation by `employee` (`document_type=Work Item Allocation`,
  `parent_document_type=Work Item` — Dashboard Chart, unlike Number Card, natively supports
  grouping a child table via `parent_document_type`, confirmed against core) + existing Work
  Item Hours and Cost report (`group_by=Employee`).
- **Team Lead**: new Number Card "Pending Team Lead Review" (Work Item.status ==
  `Team Lead Review`, from Phase 3).
- **Developer**: existing "My Open Work Items" card (already tested — A21-my-card) + new
  **Custom-type** Number Card "My Remaining Hours" (sum of `Work Item Allocation.remaining_hours`
  for the session's own Employee only). Locked decision, see Architecture Decision below.
- **QA**: new Number Card "QA Testing Queue" (Work Item.status == `QA Testing`, from Phase 3).
- **Management** (System Manager + Projects Manager — reusing the existing core Projects
  Manager role, no new role per the standing "no custom Project Manager role" decision):
  composed entirely from existing reports (Project Profitability for profitability/cost
  variance, Work Item Hours and Cost for planned-vs-actual via its existing
  `estimate_variance` column) plus the existing "Work Items by Status" chart for project
  progress, the new "Sprint Progress" chart for sprint health, and one new Number Card
  "Blocked Work Items" (Work Item.status == `Blocked`) — no new report logic.

**Architecture Decision — "Sprint Progress" and "My Remaining Hours":**
Two of the cards above cannot be pure zero-code declarative config as originally scoped:
- *Sprint Progress*: resolved by grouping on `sprint` instead of filtering to "active" (no code
  — approved).
- *My Remaining Hours*: `Work Item Allocation` is a child table (`istable: 1`), not
  independently listable the way a plain Number Card's "Document Type" + Sum expects, and the
  needed filter (session User → Employee → `employee` field) isn't expressible via
  `dynamic_filters_json` (which only substitutes `frappe.session.user`, not an Employee
  lookup). Approved as a **Custom-type Number Card** backed by one small whitelisted function
  (`sigzen_agile.dashboards.get_my_remaining_hours`, ~10 lines, reuses
  `hour_request.py::get_session_employee`'s existing resolution pattern) — the only
  Number-Card type that supports session-scoped custom aggregation. Scoped strictly to the
  caller's own Employee; no cost figures, no allocation-editing capability added.

All Number Card/Dashboard Chart additions besides the one Custom card above are pure JSON
config via the existing `_upsert` pattern in `setup_phase_dashboards` — every underlying field
(`status`, `approval_status`, `sprint`, `employee`, `remaining_hours`) already exists after
Phases 1–6. Split the single shared workspace into per-role Workspaces (Frappe Workspaces
support role-based visibility via the `roles` child table) rather than cramming conditional
visibility into one page; the original shared "Sigzen Agile" workspace stays as-is as a
fallback landing page, not replaced.

**4. DocTypes affected**
None (Number Card, Dashboard Chart, Dashboard, Workspace are framework doctypes, config-only).

**5. Code files affected**
- `setup.py::setup_phase_dashboards` (extend `NUMBER_CARDS`/`DASHBOARD_CHARTS`, add a small
  child-table-chart list and a Custom-card list, add per-role Workspace definitions)
- New `sigzen_agile/dashboards.py` — one whitelisted function, `get_my_remaining_hours`
- New `sigzen_agile/sigzen_agile/workspace/<role>_workspace/` JSON files (mirroring the
  existing `workspace/sigzen_agile/sigzen_agile.json`) for Product Owner, Functional Head,
  Scrum Master (Development Head), Team Lead, Developer, QA, Management

**6. Migration requirement**
`bench --site mysite.in migrate` (`setup_phase_dashboards` re-sync).

**7. Testing checklist**
- Log in as each role, confirm the correct workspace/cards render and are scoped correctly
  (e.g. QA's queue count matches actual Work Items in `QA Testing`).
- Confirm "My Remaining Hours" shows only the logged-in Developer's own remaining hours, not
  another employee's, and carries no cost figure.
- Confirm no role sees cost/profitability data it shouldn't — existing `COST_ROLES` gating
  in the reports remains authoritative; dashboard cards must not leak `costing_amount` to
  Developer/QA even indirectly.
- Confirm Management workspace (System Manager, Projects Manager) surfaces profitability,
  planned-vs-actual, cost variance, project progress, blocked items, and sprint health purely
  via existing reports/charts plus the one new "Blocked Work Items" card.

**8. Rollback plan**
Purely declarative — `git revert` the `setup.py` commit, re-migrate. Caveat: stale Number
Card/Workspace records aren't auto-deleted by Frappe on hook removal (same caveat as Phase 1)
— a full rollback needs one manual cleanup pass if the feature must be fully retracted.

---

# Phase 8: Final Cleanup

**1. Objective**
One closing pass after Phases 0–7 are stable, removing anything that became genuinely unused
as a byproduct. Deliberately last — cleaning up early risks removing something a later phase
still needs.

**2. Current Problem**
Not yet known — this phase's "problem" is defined retroactively once Phases 0–7 have shipped.

**3. Proposed Solution**
Re-audit for: any generic Number Card/Chart from before Phase 7 now duplicated by a
role-scoped one (deprecate the old shared ones once role dashboards prove out); confirm no
leftover `Query` Issue Type references anywhere in code/reports after Phase 6's reseed;
confirm Work Item's `status` Select doesn't still list any state removed during Phase 3;
run `pre-commit run --all-files` (ruff/eslint/prettier per `apps/sigzen_agile/pyproject.toml`)
for lint cleanliness; confirm the full UAT suite (66 original + all new checks from Phases
1–7) passes as one run.

**4. DocTypes affected**
Whichever cruft Phases 0–7 actually produce — cannot be enumerated in advance.

**5. Code files affected**
TBD at execution time.

**6. Migration requirement**
TBD — likely none beyond what earlier phases already applied.

**7. Testing checklist**
- `bench --site mysite.in run-tests --app sigzen_agile --skip-before-tests` green.
- `bench --site mysite.in execute sigzen_agile.checks.uat_check.run` green (full suite).
- `pre-commit run --all-files` clean.

**8. Rollback plan**
Standard `git revert` of the cleanup commit if something removed is later found still needed.

---

## Delivery protocol (unchanged, per `apps/sigzen_agile/CLAUDE.md`)

Implement exactly one phase per user approval cycle. Each phase ends with migration steps +
a role-wise manual test script with expected results + automated tests, then wait for
approval before starting the next phase. **No implementation begins until this roadmap file
itself is approved**, and Phase 0 does not start until separately approved.
