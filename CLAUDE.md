# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Frappe bench (frappe 16.25.0, erpnext 16.26.2) with one site, `mysite.in`. The actual project is the custom app **`apps/sigzen_agile`**: ERP-integrated project **cost control, estimation governance, and support management** on top of ERPNext (sprints, work items, hour requests, change requests, profitability reporting). `apps/frappe` and `apps/erpnext` are the framework/ERP and must never be modified; all customization goes through `sigzen_agile` (hooks, custom fields, doc_events, custom DocTypes).

Note: `Sigzen_Agile_Development_Plan.md` at the bench root is the *original* spec ("Jira parity") and is outdated on priorities — the project pivoted to cost control. `Sigzen_Agile_Manual_Testing_Guide.docx` is the manual UAT guide, mirrored by the automated check in `sigzen_agile/checks/uat_check.py`.

`Frappe_Claude_Skill_Package/` is a vendored standalone repo (its own git) of Frappe skills — not part of the bench app code.

## Commands

All bench commands run from the bench root (`/home/lalit/frappe/frappe-bench`).

```bash
bench start                                  # run all processes (web :8000, workers, socketio, redis) via Procfile
bench --site mysite.in migrate               # apply schema changes AND re-run idempotent setup_phase_* functions
bench --site mysite.in console               # IPython with frappe initialized on the site
bench --site mysite.in clear-cache
bench build --app sigzen_agile               # rebuild JS/CSS assets
```

Tests (site data collides with ERPNext's test bootstrap, so `--skip-before-tests` is required):

```bash
bench --site mysite.in run-tests --app sigzen_agile --skip-before-tests
bench --site mysite.in run-tests --skip-before-tests --module sigzen_agile.sigzen_agile.doctype.work_item.test_work_item
```

New test modules must declare `IGNORE_TEST_RECORD_DEPENDENCIES = ["Project", ...]` at module level and create their own data in `setUpClass` — importing ERPNext test record generators seeds fiscal years that collide with real data on mysite.in.

Full-app UAT self-check (66 checks, walks delivery + support cycles + permission matrix as each role; re-runnable, cleans its own `UATX`/`uat-*@test.com` data first):

```bash
bench --site mysite.in execute sigzen_agile.checks.uat_check.run
```

Lint/format (config lives in `apps/sigzen_agile/pyproject.toml` — ruff, line-length 110, target py314):

```bash
cd apps/sigzen_agile && pre-commit run --all-files    # ruff, eslint, prettier, pyupgrade
```

Creating a new DocType from the Desk UI requires `developer_mode: 1` in `sites/mysite.in/site_config.json` (currently off). Creating one from code (writing the `.json` + `.py` pair by hand, then `bench --site mysite.in migrate`) works either way.

## Git layout

The bench root git repo is empty/untracked scaffolding — do not commit here. Each app under `apps/` is its own git repo; commit `sigzen_agile` work inside `apps/sigzen_agile`.

## Architecture

**Bench layout**: `apps/` holds the code, `sites/mysite.in/` holds the database config and files for the one site, `sites/common_site_config.json` holds bench-wide config (ports, redis, default site).

**sigzen_agile structure** (`apps/sigzen_agile/sigzen_agile/`):

- `setup.py` — idempotent `setup_phase_*` functions (roles, custom fields on core doctypes, property setters, workflows, seed masters, custom perms). Wired to `after_install` and `after_migrate` in hooks, so **every migrate re-syncs configuration** — new custom fields/workflows/perms belong here, not in one-off patches. The Work Item type hierarchy (Epic 2 → Story 1 → Task/Bug 0 → Sub-task -1; parent must sit exactly one level above) is defined here.
- `sigzen_agile/doctype/<name>/` — each DocType pairs `<name>.json` (schema) with `<name>.py` (controller) plus optional `.js` (Desk form) and `test_<name>.py`. Read JSON and controller together. Current DocTypes: `sprint`, `work_item`, `work_item_type`, `work_item_priority`, `hour_request`, `change_request`, `work_item_allocation`.
- `sigzen_agile/report/` — script reports: `project_profitability`, `work_item_hours_and_cost`, `hour_request_register`, `support_ticket_ageing`.
- `overrides/` — `project.py` and `timesheet.py` hold doc_event handlers for core Project/Timesheet (billable default, Kanban board on `after_insert`, allocation enforcement, consumed-hours rollup, budget alerts) — wired via `doc_events`, not class overrides.
- `support.py` / `notify.py` — support-ticket lifecycle (core ERPNext **Issue**, customized) and notifications; daily `notify_overdue_tickets` scheduler job.
- `public/js/issue.js` — Desk buttons on Issue via `doctype_js`.
- `checks/` — re-runnable verification scripts run via `bench execute` (per-phase checks + `uat_check.py`).
- `hooks.py` — the single integration point: `after_migrate` setup chain, `doc_events`, `doctype_js`, `permission_query_conditions`, `has_permission`, scheduler.

**Change flow**: edit DocType JSON, `setup.py`, or a patch → `bench --site mysite.in migrate`. Controller-only Python changes need a web/worker restart (`bench start` picks them up on restart; `live_reload` is on for assets).

## Design decisions and gotchas (locked, don't re-litigate)

- Support tickets are **core ERPNext Issue with custom fields** (billable, work_item, change_request), not a custom DocType. `Change Request` is the only new support doctype; approval spawns a Story.
- No custom "Project Manager" role — reuse core **"Projects Manager"**.
- Rates come from ERPNext **Activity Cost**; time logging feeds core **Timesheet**, and rows need sequential from/to time windows (core submit demands them).
- In this frappe v16, a `has_permission` hook returning **None is treated as DENY** (`has_controller_permissions`: falsy → blocked). Hooks must explicitly `return True` to defer to role permissions.
- `if_owner` DocPerms kill doctype-level report rights — use `permission_query_conditions` instead (done for Timesheet, Hour Request, Work Item).

## Delivery protocol

Implement exactly one phase/feature per user approval cycle. End each with: migration steps, a role-wise manual test script with expected results, and automated tests — then wait for approval.
