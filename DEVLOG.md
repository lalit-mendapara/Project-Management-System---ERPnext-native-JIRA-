# Sigzen Agile — Development Log

Custom app: `apps/sigzen_agile` on Frappe 16.25.0 / ERPNext 16.26.2, site `mysite.in`.
Vision (pivoted 2026-07-12): **ERP-integrated project cost control, estimation governance,
and support management** — not Jira parity. `Sigzen_Agile_Development_Plan.md` is the
outdated original spec.

---

## Final architecture (as of Phase 8, 2026-07-15)

**Delivery:**

```
Epic
 ↓
Story
 ↓
ERPNext Task (reference_work_item -> Story/Bug; sole execution unit)
 ↓
Timesheet (Task-based logging; Timesheet Detail.work_item auto-derived from Task)
 ↓
Cost Measurement (ERPNext Activity Cost / Timesheet costing — no parallel calculation)
```

Work Item hierarchy is **Epic (2) → Story (1) → Bug (0)** only. Task and Sub-task were
removed from the Work Item hierarchy in Phase 4 — execution moved to core ERPNext Task,
governed via `overrides/task.py`. Any pre-Phase-4 Task/Sub-task-typed Work Item was archived
(`disabled = 1`), not deleted.

**Support:**

```
Issue (core ERPNext, customized)
 ↓
Bug / Service Request / Change Request / Enhancement  (issue_type, 4-way classification)
 ↓
Work Item / ERPNext Task execution
  - Bug             -> triaged straight into a Bug Work Item
  - Change Request  -> only new support doctype; approval spawns a Story
  - Enhancement     -> Product Owner decision spawns a Story directly
  - Service Request -> handled on the Issue itself (Functional Consultant), no Work Item
```

`Query` was retired as an Issue Type in Phase 6 (`patches/reseed_issue_types_phase6.py`);
`Service Request` is its replacement.

**Dashboard & reporting:** role-based Workspaces (Product Owner, Functional Head, Scrum
Master, Team Lead, Developer, QA, Management) each surfacing role-scoped Number
Cards/Dashboard Charts, plus a minimal shared "Sigzen Agile" landing workspace for
navigation only. Management workspace reuses System Manager/Projects Manager — no new role.

**Hour governance:** Hour Request status-gated approval → Work Item Allocation (per team:
Functional/Development, capped independently) → Timesheet logging enforced against that
allocation, Task-mediated (`overrides/timesheet.py`). The old direct "Log Time" button on
Work Item is gone as of Phase 4 — Timesheet is created from the governed Task instead.

---

## History (superseded — kept for record only)

The sections below describe the **original 6-phase plan** as it stood on 2026-07-13, before
the Phase 4 pivot (Task/Sub-task removed from Work Item hierarchy, Log Time button removed,
execution moved to ERPNext Task) and the Phase 5-7 rework (per-team hour governance, 4-way
support classification, role-based dashboards). Left in place as a historical record of how
the app evolved — do not use as a description of current behavior; see "Final architecture"
above instead.

### 2026-07-13 — All 6 roadmap phases completed (original plan)

#### Phase 1 — Roles & Workflow Validation
- Roles: Product Owner, Scrum Master, Developer, QA, Support Team (no custom
  "Project Manager" — core **"Projects Manager"** reused).
- Core DocTypes: `Sprint`, `Work Item`, `Work Item Type`, `Work Item Priority`,
  `Work Item Allocation`.
- *(superseded by Phase 4)* Work Item type hierarchy as originally seeded:
  Epic (2) → Story (1) → Task/Bug (0) → Sub-task (−1); parent must sit exactly one level
  above. Task and Sub-task were later removed from this hierarchy — see "Final architecture".
- Workflows and permission matrix per role; `permission_query_conditions` instead of
  `if_owner` DocPerms (Timesheet, Hour Request, Work Item).
- Setup: `setup.setup_phase_1` (idempotent, re-runs every migrate).
- Check: `checks/phase1_check.py` (still exercises the original Task/Sub-task hierarchy —
  see "Known limitations" in the Phase 8 cleanup notes).

#### Phase 2 — Estimation Governance
- **Hour Request** DocType: status-gated approval flow for estimated hours;
  only approved hours become workable allocation.
- Allocation enforcement on Timesheet (`overrides/timesheet.py`): logging blocked beyond
  approved allocation; consumed-hours rollup to Work Item.
- Setup: `setup.setup_phase_hours`; patch `setup_phase_hours.py`;
  check `checks/phase_hours_check.py`.

#### Phase 3 — Costing & Profitability
- Rates from ERPNext **Activity Cost**; time logging originally via a direct
  *(superseded)* "Log Time" button on Work Item, feeding core **Timesheet** (rows get
  sequential from/to windows — core submit demands them). This button was removed in
  Phase 4 once ERPNext Task became the execution layer — Timesheet is now created from the
  governed Task instead.
- **Project Profitability** report (`report/project_profitability/`).
- **Work Item Hours and Cost** report (`report/work_item_hours_and_cost/`).
- Budget alerts against `Project.estimated_costing` (`overrides/project.py`);
  billable default on Project validate; patch `backfill_project_billable.py`.

#### Phase 4 — Support Lifecycle (original scope, later reworked in Phase 6)
- Support tickets = **core ERPNext Issue customized** (custom fields: `billable`,
  `work_item`, `change_request`; Issue Types seeded) — not a new doctype.
- **Change Request**: the only new support doctype; Hour-Request-style status gate;
  approval spawns a Story Work Item.
- Lifecycle logic in `support.py`; Desk buttons on Issue via `public/js/issue.js`
  (`doctype_js`).
- Setup: `setup.setup_phase_support`.
- *(Note: the roadmap's later "Phase 4" — Developer Execution Layer — is a different,
  subsequent phase that removed Task/Sub-task from the Work Item hierarchy. Phase numbering
  was reused/renumbered across the pivot; see the roadmap doc for the authoritative
  numbering from Phase 4 onward.)*

#### Phase 5 — Dashboards, Reports & Notifications (original scope, later reworked in Phase 7)
- Reports: **Hour Request Register**, **Support Ticket Ageing**.
- Notifications in `notify.py`; daily scheduler job `notify_overdue_tickets`.
- Number cards / dashboards via `setup.setup_phase_dashboards`.

#### Phase 6 — UI
- Per-project **Kanban board** auto-created on Project `after_insert`
  (backfill for existing projects in `setup.setup_phase_ui`).
- Original single shared **Sigzen Agile workspace** (`sigzen_agile/workspace/`), later
  trimmed to a minimal landing page in Phase 8 once role-scoped workspaces existed.
- Native **ToDo assignment sync** on Work Item.

#### Verification
- **15 passing automated tests** across DocType test modules
  (`test_sprint`, `test_work_item_type`, `test_work_item`, `test_hour_request`,
  `test_change_request`).
- **`checks/uat_check.py`** — 66-check automated UAT mirroring
  `Sigzen_Agile_Manual_Testing_Guide.docx`: creates `UATX` project +
  `uat-*@test.com` role users, walks Cycle A (delivery), Cycle B (support), and the
  permission matrix as each role. Re-runnable; cleans its own data first. Still references
  the retired "Query" Issue Type in one case — not updated as of Phase 8 (manual testing is
  the acceptance criteria; automated checks are out of scope for cleanup passes).
- Fixed `hooks.py` syntax error (stray uncommented line in commented-out
  `add_to_apps_screen` block).

---

## Key design decisions (locked)

- Support = core Issue + custom fields; Change Request is the only new support doctype.
- No custom "Project Manager" role — reuse core "Projects Manager"; no custom "Management"
  role either — Management workspace reuses System Manager/Projects Manager.
- Rates from Activity Cost; time logging via core Timesheet, created from a governed
  ERPNext Task (sequential from/to windows — core submit demands them).
- Work Item hierarchy is Epic → Story → Bug only; Task/Sub-task removed from it in Phase 4.
- `has_permission` hooks must explicitly `return True` — returning None = DENY in this
  frappe v16 (`has_controller_permissions`: falsy → blocked).
- `if_owner` DocPerms kill doctype-level report rights — `permission_query_conditions`
  used instead.
- All configuration (custom fields, workflows, perms, seeds, dashboards) lives in idempotent
  `setup.setup_phase_*` functions wired to `after_migrate` — every migrate re-syncs.

## How to run

```bash
bench --site mysite.in migrate                                        # apply + re-sync setup
bench --site mysite.in run-tests --app sigzen_agile --skip-before-tests
bench --site mysite.in execute sigzen_agile.checks.uat_check.run      # 66-check UAT
```
