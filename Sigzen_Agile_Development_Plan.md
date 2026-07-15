# Sigzen Agile

**Jira Feature Parity on ERPNext v16 — Consolidated Development Plan**

Custom Frappe App: `sigzen_agile` · Version 2.0 · 09 July 2026
Sigzen Technologies Pvt. Ltd. — Internal Engineering Document

---

## 1. Document Control

| Field | Value |
|---|---|
| Document Title | Sigzen Agile — Consolidated Development Plan (Phase-wise) |
| Version | 2.0 — supersedes both source documents |
| Date | 09 July 2026 |
| Target Platform | ERPNext v16 / Frappe Framework v16 |
| Verified Versions | frappe **16.25.0**, erpnext **16.26.2** (read from `__init__.py` on this bench) |
| Custom App | `sigzen_agile` (new custom app; zero core modification) |
| Module | Sigzen Agile |
| Bench | `/home/lalit/frappe/frappe-bench` · site `mysite.in` · installed apps: frappe, erpnext |
| Supersedes (A) | *AgileDesk — Jira Feature Parity for ERPNext v16, Requirement & Architecture* v1.1 |
| Supersedes (B) | *Jira-like Project Management Tool — Feature Specification* v1.0 (`jira_pm`) |
| Audience | Sigzen functional consultants and developers |
| Status | Approved for development. Start at Phase 0. |

---

## 2. Why This Document Exists

Two specifications exist for the same product.

**Document A** (AgileDesk) is the implementation-grade architecture. Every Jira feature is mapped to a named ERPNext or Frappe mechanism. Gaps are stated plainly rather than hand-waved. Service-vs-Product billability is modelled properly. What it lacks is a delivery phasing — it tells you what to build, never in what order.

**Document B** (`jira_pm`) is the broader feature surface. It names scope A never did: human-readable project keys, WIP limits, watchers, release notes, an external portal, an SPA frontend, email-to-issue. It is also the only one with phases. What it lacks is decisions — it closes with five open questions and answers none of them.

This document merges them. It takes A's architectural discipline as authoritative, because A answers every question B leaves hanging. It takes B's extra scope and phase structure, re-cut against A's reuse-first rule.

**And it corrects both.** A fact-check against the actual bench found seven claims that are simply false. Four of them are name collisions that would have stopped Phase 1 dead on the first `bench new-doctype`. That correction, in Section 3, is the reason this document exists.

---

## 3. Corrections to the Source Documents

Every row below was verified by reading the bench, not by memory.

| # | Claim in the source docs | Bench reality | Evidence |
|---|---|---|---|
| C-1 | A new `Issue` doctype is buildable | **COLLISION.** `Issue` already exists in erpnext Support. Frappe doctype names are globally unique. | `apps/erpnext/erpnext/support/doctype/issue/issue.json` |
| C-2 | `Issue Type` is a new master to build | **COLLISION.** Already exists in erpnext Support. | `apps/erpnext/erpnext/support/doctype/issue_type/issue_type.json` |
| C-3 | Reuse `Issue Priority` by Link field | It exists — but reusing it couples agile configuration to the Support module. A support agent editing a priority would change yours. | `apps/erpnext/erpnext/support/doctype/issue_priority/issue_priority.json` |
| C-4 | A new `Version` doctype for fix-versions | **COLLISION.** `Version` is frappe core's audit-trail doctype. | `apps/frappe/frappe/core/doctype/version/version.json` |
| C-5 | "Helpdesk is already installed in this bench — nothing to build" | **Helpdesk is NOT installed.** Only frappe and erpnext are. There is no `HD Ticket` on this bench. | `sites/apps.txt`, `sites/mysite.in/site_config.json` |
| C-6 | frappe 16.12.1 / erpnext 16.10.1 | frappe **16.25.0**, erpnext **16.26.2** (branch `version-16`) | `apps/frappe/frappe/__init__.py`, `apps/erpnext/erpnext/__init__.py` |
| C-7 | Server Scripts are available for automation | **DISABLED.** `server_script_enabled` is not set in site_config or common_site_config. All Phase 3 automation is dead until it is. | `apps/frappe/frappe/utils/safe_exec.py:48` |

### 3.1 Verified reuse targets (confirmed good — no build needed)

| Mechanism | Verified behaviour | Evidence |
|---|---|---|
| Kanban Board | Fully generic. `reference_doctype` is a Link→DocType with **no allow-list**; `field_name` targets any Select field. Column moves call `set_value(doctype, card, fieldname, col_name)`. | `apps/frappe/frappe/desk/doctype/kanban_board/kanban_board.json` and `.py` |
| Gantt view | Generic router view for any doctype. No per-doctype opt-in. Works best with start/end date fields. | `apps/frappe/frappe/public/js/frappe/router.js:95` |
| Timesheet Detail | Already carries `project`, `task`, `is_billable`, `billing_rate`, `billing_amount`. | `apps/erpnext/erpnext/projects/doctype/timesheet_detail/timesheet_detail.json` |
| Timesheet → Sales Invoice | Only `is_billable = 1` rows are billed. Non-billable time never enters the invoice. | `timesheet.py:108, 290, 332`; `sales_invoice.py:1388, 1406` |
| Task (as a template) | Nested-set tree: `parent_task` self-link, `lft`, `rgt`, `is_group`, `nsm_parent_field`. Plus the `Task Depends On` child table. Copy this pattern. | `apps/erpnext/erpnext/projects/doctype/task/task.json` |
| Project | Has `project_type`, `customer`, `sales_order`. Has **no** key / abbreviation field — a Jira-style project key is genuinely new. | `apps/erpnext/erpnext/projects/doctype/project/project.json` |
| Project Type | Exists. Seed two records: Service, Product. Zero code. | `apps/erpnext/erpnext/projects/doctype/project_type/` |
| Free doctype names | `Sprint`, `Epic`, `Component`, `Release` — all available, no collision. | Bench-wide grep |

---

## 4. Resolved Decisions

Every open question in Document B §7, closed. Re-opening one changes the phase plan.

| # | Decision | Rationale |
|---|---|---|
| D-01 | App is **`sigzen_agile`**, module **Sigzen Agile**. | Vendor-namespaced. Zero collision risk against anything on the bench or in the ecosystem, now or later. |
| D-02 | The work item doctype is **`Work Item`**, not `Issue`. | `Issue` is taken (C-1). Not negotiable — it is a hard framework constraint, not a preference. |
| D-03 | **Prefix every new master.** `Work Item Type`, `Work Item Priority`, `Work Item Link`. Fix-versions are called **`Release`**, not `Version`. | Avoids C-2, C-3 and C-4 at once, and keeps agile configuration owned by this app rather than shared with Support. UI labels can still read "Type" and "Priority". |
| D-04 | Build a **dedicated `Work Item` doctype**, not an extended `Task`. | `Task` carries ERPNext project-accounting semantics — costing, expense claims, nested-set grouping — that pollute agile fields. A dedicated doctype keeps Jira semantics clean and leaves `Task` usable for non-agile projects on the same bench. |
| D-05 | **Desk UI only.** No SPA. | The Desk gives list, form, Kanban, Gantt, report and permission UI for free. An SPA is the single largest cost line in the build and buys polish, not capability. Deferred to Phase 4, unfunded, uncommitted. |
| D-06 | **Reuse the core Kanban Board.** No `Board` doctype. | Verified generic (§3.1). A new `Board` doctype buys WIP limits and card-colour rules only. Revisit if the team actually asks for WIP limits. |
| D-07 | **Reuse Document Follow for watchers.** No `Watcher` child table. | Already exists on every doctype. Zero code. |
| D-08 | **Server Scripts for automation.** No visual rule builder. | A trigger/condition/action UI with a safe execution sandbox is a product in itself. Named as a gap, not silently dropped. |
| D-09 | **Customer support is out of scope entirely.** | Helpdesk is not installed (C-5) and will not be. If support intake is ever wanted, `bench get-app helpdesk` then — it is not this build's problem. |
| D-10 | **Role + DocPerm for capability; User Permission on Project for visibility.** | Scales to any project count without duplicating data or writing code. |
| D-11 | **No integrations at launch.** Webhook + Server Script glue in Phase 3; Git/Slack/CI in Phase 4. | No integration is on the critical path to "a team can run a sprint". |
| D-12 | **No Jira migration tool.** Frappe's Data Import against Work Item / Sprint / Epic is the supported path. | One-time cost, borne by the rollout consultant, not the product. |

---

## 5. Naming Map

The four collisions, made impossible to re-introduce. Read this table before creating any doctype.

| Jira term | `sigzen_agile` doctype | Status |
|---|---|---|
| Issue | **`Work Item`** | New. `Issue` is TAKEN by erpnext Support. |
| Issue Type | **`Work Item Type`** | New. `Issue Type` is TAKEN by erpnext Support. |
| Priority | **`Work Item Priority`** | New. `Issue Priority` is TAKEN by erpnext Support. |
| Issue Link | **`Work Item Link`** (child table) | New. Free. |
| Sprint | **`Sprint`** | New. Free. |
| Epic | **`Epic`** | New. Free. |
| Component | **`Component`** | New. Free. |
| Fix Version | **`Release`** | New. `Version` is TAKEN by frappe core (audit trail). |
| Resolution | **`Resolution`** | New. Free. |
| Board | *core `Kanban Board`* | Reused. No new doctype (D-06). |
| Watcher | *core `Document Follow`* | Reused. No new doctype (D-07). |
| Label | *core `Tag`* | Reused. No new doctype. |
| Worklog | *erpnext `Timesheet`* | Reused, plus one new Link field. |
| Workflow | *core `Workflow`* | Reused. Configuration, not code. |
| Audit history | *core `Version`* | Reused as-is. This is why the fix-version doctype had to be renamed. |

---

## 6. Final Scope

### 6.1 In Scope

- `Work Item` doctype with a `Work Item Type` master (Epic, Story, Task, Bug, Sub-task) and sub-task hierarchy.
- Human-readable auto-key per work item (`PROJ-123`), driven by a new `project_key` field on Project.
- Project Type classification (Service vs Product), and billable / non-billable time flowing correctly into Sales Invoice.
- Backlog, `Sprint` doctype, single-active-sprint enforcement, sprint start and complete driven by Workflow.
- Kanban and Scrum boards on the core Kanban Board doctype.
- Story points, original and remaining estimate, Timesheet-backed worklogs, sub-task point roll-up.
- Workflow-governed statuses with role-gated, condition-guarded transitions.
- Tags (native), `Component` and `Release` masters, `Work Item Priority` and `Resolution` masters.
- Roles: Scrum Master, Product Owner, Developer. Project-scoped visibility via User Permission. Per-record sharing via DocShare.
- Notifications, @mentions, watchers (Document Follow), comments, attachments, full field-level change history.
- Sprint Burndown and Velocity script reports; saved filters; a workspace dashboard.
- Epic Gantt roadmap and typed `Work Item Link` (blocks / relates to / duplicates).
- Server-Script automations, both document-event and scheduled.
- Bulk edit, Data Import / Export, audit log — all native, no build.

### 6.2 Out of Scope

| Excluded | Reason | Fallback |
|---|---|---|
| JQL free-text query language | No Frappe equivalent. Building one is a parser-plus-planner project. | List View / Report View filter builder, plus saved filters. Train users on it from day one. |
| Visual no-code automation builder | A product in itself. Server Scripts cover the rules. | One Server Script per rule, intent recorded in the script's description field. |
| Native swimlanes inside one board | Requires custom board JavaScript on top of core Kanban. | List View "Group By", or one board per epic. |
| Customer support intake | Helpdesk is not installed (C-5). | Out of scope. Install Helpdesk later if wanted. |
| Jira marketplace apps and the Jira mobile app | Not reproducible. | Responsive Desk UI. |
| Email-to-issue, Git smart commits, Slack / CI callbacks | Not on the critical path to running a sprint. | Phase 4 candidates, via Webhook + Server Script. |
| Jira data migration tooling | One-time consultant cost, not a product feature. | Frappe Data Import against Work Item / Sprint / Epic. |
| SPA / Vue 3 frontend | Largest single cost line. Buys polish, not capability. | Desk. Phase 4 if ever funded. |

---

## 7. Phase-wise Development Plan

Five phases. Each ships something a real team can use on Monday; no phase exists only to set up the next one. Exit criteria are testable, not aspirational.

---

### Phase 0 — Foundation & De-risking

> **Goal:** prove the two assumptions that can break the whole build, before a line of feature code is written.

| | |
|---|---|
| **Deliverables** | `bench new-app sigzen_agile`; `bench --site mysite.in install-app sigzen_agile`. Empty module and Workspace. Site config flag set. Two spikes green. |
| **New doctypes** | None. |
| **New custom fields** | None. |
| **Reused** | App scaffold, Workspace, Kanban Board (spike only). |
| **Configure** | Set `"server_script_enabled": true` in `sites/mysite.in/site_config.json`. **Without this, every Phase 3 automation silently does nothing** (C-7). |
| **Build (code)** | **Spike 1:** a throwaway doctype in `sigzen_agile` with a Select field renders on a core Kanban Board, and drag-drop persists the field. Kanban Board is generic per its JSON, but `quick_kanban_board` hardcodes a Task/project filter example (`kanban_board.py:199`) — prove custom-app behaviour, don't assume it.<br>**Spike 2:** a saved `sprint` filter on a Kanban Board survives a page reload. The Scrum board depends entirely on this. |
| **Exit criteria** | App installs *and uninstalls* cleanly on a fresh site. Both spikes green. `frappe.conf.server_script_enabled` returns `True` in `bench console`. Naming Map (§5) reviewed and signed off by the developer who will write Phase 1. |

---

### Phase 1 — MVP: Plan, Board, Close a Sprint

> **Goal:** a team migrating off Jira can plan a sprint, work the board, and close it. Nothing more.

| | |
|---|---|
| **Modules** | Work Item core · Project Type & Billability · Backlog & Sprints · Boards · Workflows & Statuses · Permissions |
| **New doctypes** | `Work Item`, `Work Item Type`, `Work Item Priority`, `Sprint` |
| **New custom fields** (Customize Form — not core edits) | `Project.project_key` — Data, unique, mandatory<br>`Project.is_billable` — Check, default derived from `project_type`<br>`Work Item.billable` — Check, `fetch_from: project.is_billable`, editable |
| **Reused as-is** | Kanban Board, Workflow, Role, DocPerm, User Permission, DocShare, Tag, Comment, File, Version (audit), Project Type, Timesheet |
| **Configure** | Seed `Work Item Type`: Epic, Story, Task, Bug, Sub-task — tick `is_subtask` on Sub-task only.<br>Seed `Work Item Priority`: Highest, High, Medium, Low, Lowest.<br>Seed `Project Type`: Service, Product.<br>Workflow on `Work Item`: To Do → In Progress → In Review → Done.<br>Workflow on `Sprint`: Future → Active → Completed, transitions gated to Scrum Master.<br>Roles: Scrum Master, Product Owner, Developer — with DocPerm rows (§9).<br>One Kanban Board document per project: `reference_doctype = Work Item`, `field_name = status`, filter `project = <project>`. Scrum board adds `sprint = <active sprint>`. |
| **Build (code)** | `work_item.py` → `autoname()`: `{Project.project_key}-{counter}` producing `PROJ-123`.<br>`work_item.py` → `validate()`: a `Work Item Type` with `is_subtask` set requires `parent_work_item`.<br>`work_item.json`: nested-set tree — copy `parent_task` / `lft` / `rgt` / `is_group` / `nsm_parent_field` from `task.json`.<br>`sprint.py` → `validate()`: reject a second Active `Sprint` on the same Project, with a clear message.<br>`work_item.js`: `assignee` and `reporter` default to the session user; `billable` fetched from Project on project change.<br>Custom field default: `Project.is_billable` checks when `project_type = Service`, unchecks when Product. |
| **Exit criteria** | Starting a second Sprint on one Project is rejected with a clear validation error.<br>Dragging a card to a status the user's role cannot reach is rejected by the Workflow's standard permission error — not by a custom check.<br>A user with a User Permission on Project X sees only Project X work items and sprints, with **zero custom code**.<br>A Timesheet row logged against a non-billable Work Item is excluded from Sales Invoice generation.<br>A new work item auto-names as `PROJ-123`. |

---

### Phase 2 — Agile Depth: Estimate, Measure, Group

> **Goal:** the sprint the team just ran can now be measured, and work groups the way Jira groups it.

| | |
|---|---|
| **Modules** | Estimation & Time Tracking · Components, Releases, Resolutions · Search & Reports · Collaboration |
| **New doctypes** | `Epic`, `Component`, `Release`, `Resolution`, `Work Item Link` (child table) |
| **New custom fields** | `Timesheet Detail.work_item` — Link → Work Item, mirroring the existing `task` Link |
| **Reused as-is** | Timesheet, Tag, Notification, Document Follow, Filter, Dashboard Chart, Number Card, Version (for history) |
| **Configure** | Notification on `Work Item` assignee change → recipient is the assignee, email carries a direct link.<br>Saved filters on the Work Item list.<br>Sigzen Agile Workspace: burndown chart, velocity chart, number cards. |
| **Build (code)** | `Work Item` fields: `story_points` (Float), `original_estimate` and `remaining_estimate` (Duration — renders Jira-style `2d 4h`), `epic` (Link), `components` (Table MultiSelect), `fix_release` (Link → Release), `resolution` (Link → Resolution).<br>**`Work Item.resolved_on` (Datetime), stamped on the Done transition.** Do *not* infer it from `Version` change-history the way Document A proposed — see R-02.<br>Server Script: roll child sub-task `story_points` up onto the parent Work Item.<br>Script Report **Sprint Burndown**: remaining points per day of the active sprint, actual line vs straight-line ideal. Reads `resolved_on`.<br>Script Report **Velocity**: committed vs completed points per closed Sprint, filtered by project and sprint count.<br>`Sprint` form: read-only *Committed Points*, computed from its linked Work Items. |
| **Exit criteria** | Moving a work item to Done mid-sprint drops the burndown line by exactly that item's `story_points`, from that day forward.<br>Velocity accepts a project + sprint-count filter and reports **committed and completed points separately**.<br>Story Points is a visible column in both the Backlog and the Board.<br>Sub-task points roll up to the parent and the parent's total is correct after a sub-task is deleted. |

---

### Phase 3 — Roadmap, Automation & Release

> **Goal:** planning past the current sprint, and the machine doing the chores.

| | |
|---|---|
| **Modules** | Roadmap & Timeline · Automation Rules · Releases · Workflow post-functions |
| **New doctypes** | None. |
| **New custom fields** | `Epic.start_date`, `Epic.end_date` (Date) |
| **Reused as-is** | Gantt view, Server Script, `scheduler_events` in `hooks.py`, Webhook, Data Import / Export, Activity Log |
| **Configure** | Workflow transition condition on `Work Item`: block Story → Done while any sub-task is open. |
| **Build (code)** | `Work Item Link` child table on Work Item: `link_type` = Blocks / Relates to / Duplicates, plus the target Work Item. The reverse relationship shows automatically on the linked record. Copy the `Task Depends On` pattern from `apps/erpnext/erpnext/projects/doctype/task_depends_on/`.<br>Server Script (doc event, After Save): notify the reporter when a Work Item reaches Done.<br>Server Script (Scheduler Event, Daily): tag work items untouched for 30 days as stale; surface them on a dedicated report.<br>Query Report **Release Notes**: resolved Work Items grouped by `fix_release`. |
| **Exit criteria** | Gantt renders on the Epic list from each Epic's start/end dates, with no extra configuration.<br>Attempting Story → Done with an open sub-task is blocked by the workflow condition, not by a custom button.<br>A stale work item appears on the stale report the morning after its 30th untouched day.<br>Every Server Script carries its intent in its `description` field — there is **no** automation audit trail like Jira's, and that is a known, accepted gap. |

---

### Phase 4 — Ecosystem *(a menu, not a commitment)*

> Each item is independently scoped, independently priced, independently cancellable. Nothing here is promised.

| Candidate | Cost driver |
|---|---|
| Frappe UI / Vue 3 SPA board experience | Largest single line item. Buys polish, not capability — the Desk already boards. |
| Native swimlanes inside one board view | Custom board JavaScript on top of core Kanban Board. |
| Visual no-code automation rule builder | Trigger/condition/action UI plus a safe execution sandbox. A product in itself. |
| JQL-equivalent free-text query language | Parser and query planner over Work Item / Sprint / Epic. **Not recommended.** |
| WIP limits and card-colour rules | Requires the `Board` and `Board Column` doctypes deferred at D-06. |
| Git smart commits, Slack / Teams, CI status | Webhook + Server Script glue, one per integration. |
| Email-to-issue intake | Inbound Email Account plus a parser. |
| External reporter portal | Web Form + portal pages. |
| Cross-project Advanced-Roadmaps-style timeline | Beyond the single-project Gantt. |
| Helpdesk install + support/agile split | `bench get-app helpdesk`. Only if support intake is ever wanted (D-09). |

---

## 8. Phase Summary

| Phase | Ships | New doctypes | Ends when |
|---|---|---|---|
| **0** | App scaffold, config flag, two de-risking spikes | 0 | App installs clean; both spikes green |
| **1** | Plan, board and close a sprint | 4 — Work Item, Work Item Type, Work Item Priority, Sprint | A real team runs a real sprint on it |
| **2** | Estimate, measure, group | 5 — Epic, Component, Release, Resolution, Work Item Link | Burndown and velocity are trusted |
| **3** | Roadmap, automation, release notes | 0 | Epics render on a Gantt; chores are automated |
| **4** | Ecosystem | Board, Board Column — only if funded | Never. This is a menu. |

---

## 9. Data Model

### 9.1 Relationships

`Project` (erpnext) 1—* `Epic` 1—* `Work Item`, with `Work Item` self-referencing through `parent_work_item` for sub-tasks.

`Project` 1—* `Sprint` 1—* `Work Item`, where `sprint` is nullable — an empty `sprint` **is** the Backlog.

`Project` 1—* `Component` and 1—* `Release`.

`Work Item` *—1 `Work Item Type`, *—1 `Work Item Priority`, *—1 `Resolution`, *—1 `Release` (as `fix_release`), and *—* `Component` through a Table MultiSelect child table.

`Project` *—1 `Project Type` (Service or Product), which drives the default of `Project.is_billable` and, through it, the default of each `Work Item.billable` flag.

### 9.2 New doctypes

| Doctype | Phase | Purpose |
|---|---|---|
| `Work Item` | 1 | Core work item: name (`PROJ-123`), subject, description, work_item_type, project, epic, sprint, parent_work_item, status, priority, assignee, reporter, story_points, estimates, components, fix_release, resolution, resolved_on, billable |
| `Work Item Type` | 1 | Master: Epic, Story, Task, Bug, Sub-task. Fields: name, icon, color, `is_subtask` |
| `Work Item Priority` | 1 | Master: Highest, High, Medium, Low, Lowest. Owned by this app, not shared with Support |
| `Sprint` | 1 | Time-boxed commitment per Project: start_date, end_date, goal, status, committed_points |
| `Epic` | 2 | Groups related Work Items. Colour, status, start_date, end_date (for Gantt) |
| `Component` | 2 | Project-scoped sub-system label |
| `Release` | 2 | Project-scoped release / fix-version: release_date, released |
| `Resolution` | 2 | Master: Fixed, Won't Fix, Duplicate, Cannot Reproduce |
| `Work Item Link` | 2 | Child table: typed cross-reference (`link_type` + target work item) |

### 9.3 New custom fields (Customize Form only — no core file edits)

| Field | Phase | Purpose |
|---|---|---|
| `Project.project_key` | 1 | Unique short key (`PROJ`) prefixing every work item name |
| `Project.is_billable` | 1 | Defaults from Project Type — Service checked, Product unchecked. Overridable by a Projects Manager |
| `Project.is_billable` patch | 1 | One-time patch populating the flag on all *existing* Projects (R-04) |
| `Work Item.billable` | 1 | `fetch_from: project.is_billable`. Overridable per work item |
| `Timesheet Detail.work_item` | 2 | Link → Work Item, mirroring the existing `task` Link |
| `Epic.start_date` / `Epic.end_date` | 3 | Gantt rendering |

### 9.4 Reused unchanged

Kanban Board · Workflow · Timesheet · Timesheet Detail · Project · Project Type · Tag · Comment · File · Document Follow · Role · DocPerm · User Permission · DocShare · Notification · Gantt view · Filter · Dashboard Chart · Number Card · Server Script · Webhook · Data Import / Export · Version (audit) · Activity Log

### 9.5 File structure

```
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/work_item/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/work_item_type/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/work_item_priority/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/work_item_link/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/sprint/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/epic/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/component/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/release/
apps/sigzen_agile/sigzen_agile/sigzen_agile/doctype/resolution/
apps/sigzen_agile/sigzen_agile/sigzen_agile/report/sprint_burndown/
apps/sigzen_agile/sigzen_agile/sigzen_agile/report/velocity/
apps/sigzen_agile/sigzen_agile/sigzen_agile/report/release_notes/
apps/sigzen_agile/sigzen_agile/fixtures/          # Work Item Type, Priority, Workflow, Roles
apps/sigzen_agile/sigzen_agile/patches/           # backfill Project.is_billable
apps/sigzen_agile/sigzen_agile/hooks.py           # scheduler_events, doc_events
```

### 9.6 Sprint Burndown — core algorithm

```
for each day D in [sprint.start_date .. sprint.end_date]:
    remaining = 0
    for wi in Work Item where wi.sprint == sprint.name:
        if wi.resolved_on is None or wi.resolved_on.date() > D:
            remaining += wi.story_points
    plot(D, remaining)          # actual line
    plot(D, ideal_burn(D))      # straight line from total committed points
```

`resolved_on` is a stored Datetime, stamped on the Done transition. Document A read this from the `Version` change-history instead; that is wrong (R-02).

---

## 10. Security & Permissions

| Role | Work Item | Sprint | Epic |
|---|---|---|---|
| System Manager | Full | Full | Full |
| Scrum Master | Full | Full | Full |
| Product Owner | Create / Read / Write | Create / Read / Write | Create / Read / Write |
| Developer | Create / Read / Write | Read | Read |

Project-scoped visibility — *"only see work items in your project"* — is layered on top via **User Permission** and applies identically to all four roles. It restricts which Project-linked records are visible; it is entirely independent of the create/read/write/delete matrix above. It requires no custom code: it applies automatically to any Link field pointing at Project.

A single Work Item can be shared outside a user's normal permissions via **DocShare** — the standard Share button on every form.

---

## 11. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Upgrade safety | Every artefact lives inside `sigzen_agile`. Zero modification of frappe or erpnext core files. All custom fields via Customize Form / fixtures. |
| Multi-project scoping | Every new doctype (Sprint, Epic, Component, Release) carries a Project link. Nothing is implicitly shared across projects. |
| Performance | Board and Backlog stay responsive at 10,000+ work items per project, via standard Frappe list pagination and indexed Link fields. |
| Data migration | Historical Jira data is importable through Frappe's Data Import tool against Work Item, Sprint and Epic. |
| Accessibility | Standard Frappe Desk keyboard navigation and focus states apply. No custom UI bypasses them. |
| Internationalisation | Field labels are translatable through Frappe's standard translation wrapper. |
| Auditability | `track_changes` is enabled on Work Item from day one. Full field-level history on every record. |

---

## 12. Risks

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| **R-01** | `Issue`, `Issue Type`, `Issue Priority` and `Version` are all taken. Both source documents instruct you to build them. | Phase 1 stops on the first `bench new-doctype`. | Resolved by D-02 and D-03. §5 Naming Map makes re-introduction impossible. **Read §5 before creating any doctype.** |
| **R-02** | Document A infers the Done timestamp from `Version` change-history. Wrong if `track_changes` is off or history is purged; also slow at scale. | Burndown is silently incorrect. | Store `resolved_on` on the Done transition (Phase 2). Cheaper and exact. |
| **R-03** | Server Scripts are disabled on this bench. | Every Phase 3 automation silently does nothing. Hardest class of bug to spot: no error, no effect. | `"server_script_enabled": true` in site_config — a **Phase 0** task, not a Phase 3 surprise. |
| **R-04** | `Project.is_billable` defaulting from `project_type` will not fire on records that already exist. | Existing projects roll out with a blank flag. Time silently mis-bills. | Ship a one-time patch populating `is_billable` on all existing Projects from their Project Type, at rollout. |
| **R-05** | `Kanban Board.quick_kanban_board` hardcodes a Task/project filter example (`kanban_board.py:199`). Custom-doctype behaviour is unproven. | Scrum board fails; forces the deferred `Board` doctype into Phase 1. | Phase 0, Spike 1 and 2. Prove it before scheduling any board work. |
| **R-06** | Users expect JQL and will not find it. | Adoption risk, not a build risk. | Name the gap in user training. Ship saved filters and the Report View filter builder in **Phase 1**, not Phase 2. |

---

## 13. Assumptions & Dependencies

- ERPNext v16 and Frappe v16 are installed on this bench — **verified: frappe 16.25.0, erpnext 16.26.2**.
- The target site is `mysite.in`. Installed apps are frappe and erpnext only.
- `developer_mode` is on. `server_script_enabled` is **not** set and must be, in Phase 0.
- Helpdesk is **not** installed and is not a dependency. Customer support is out of scope (D-09).
- `Service` and `Product` are seeded as the two Project Type records. Existing Project data needs `is_billable` populated at rollout (R-04).
- Billability is a **default, not a lock.** A Projects Manager can override `is_billable` or `billable` on any Project or Work Item — for a fixed-bid Service engagement billed outside Timesheet, or a sponsored Product feature.
- Phases 0 through 3 are the committed build. Phase 4 is a menu, priced item by item.
- The existing erpnext `Task` doctype remains untouched and usable for non-agile projects on the same bench (D-04).

---

*End of Document — Sigzen Technologies Pvt. Ltd. | Internal Engineering Document*
