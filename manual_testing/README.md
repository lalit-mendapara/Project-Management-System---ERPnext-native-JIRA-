# Sigzen Agile — Manual Testing Documentation

Single source of truth for **manual ERPNext UI acceptance testing** of the sigzen_agile
development roadmap (`/development_plan/sigzen_agile_development_roadmap.md`).

## Why manual testing is the acceptance gate

`sigzen_agile.checks.uat_check.run` (the 66-check automated script) is a **secondary
regression tool only**. It is fast and useful for catching accidental breakage, but it logs
in as scripted personas and asserts internal state — it does not verify what a real user
actually sees, clicks, and experiences in the Desk UI. Phase sign-off requires a human
tester to walk every test case in the relevant `phase_N_*.md` file inside the actual
ERPNext Desk UI, on `mysite.in`, logged in as the real role.

**A phase is not approved until every test case in its file is marked Pass**, independent
of automated UAT results.

## Directory contents

| File | Covers |
|---|---|
| `phase_0_architecture_cleanup_testing.md` | hooks.py cleanup — no regressions, app loads clean |
| `phase_1_role_permission_testing.md` | Functional Head / Functional Consultant / Team Lead roles, permission matrix |
| `phase_2_requirement_management_testing.md` | Epic requirement capture chain (`approval_status`) |
| `phase_3_workflow_testing.md` | Extended Work Item lifecycle incl. Blocked status |
| `phase_4_erpnext_task_integration_testing.md` | 1:1 Work Item ↔ ERPNext Task mapping, bidirectional sync, Timesheet/cost reuse |
| `phase_5_hour_governance_testing.md` | Team-split hour cap enforcement, team-aware Hour Request approval (via ERPNext Task) |
| `phase_6_support_lifecycle_testing.md` | Bug / Service Request / Change Request / Enhancement flows |
| `phase_7_dashboard_reporting_testing.md` | Role-scoped dashboards |
| `phase_8_final_cleanup_testing.md` | Post-rollout hygiene pass |

Each file is only testable once its phase is actually implemented — files for
not-yet-built phases are the **acceptance script to run when that phase lands**, written
now so the tester has a ready checklist the moment development finishes.

## Company roles used across all test files

| Role | Frappe Role name | Exists today (post Phase 0) |
|---|---|---|
| Product Owner | `Product Owner` | Yes |
| Functional Head (Functional Scrum Master) | `Functional Head` | No — created in Phase 1 |
| Functional Consultant | `Functional Consultant` | No — created in Phase 1 |
| Development Head (Development Scrum Master) | `Scrum Master` (documented equivalence, no separate role — see roadmap Context) | Yes |
| Team Lead (Senior Developer) | `Team Lead` | No — created in Phase 1 |
| Developer | `Developer` | Yes |
| QA | `QA` | Yes |

Plus reused core roles referenced in test cases: `Support Team`, `Projects Manager`,
`System Manager`.

## Test user accounts

Manual testing uses **real Desk user accounts**, not the automated check's throwaway
`uat-*@test.com` personas. Before testing a phase, create one user per role needed for that
phase's test cases (User List → New), assign the matching Role, and link an Employee record
where the test case logs time (Developer, QA, Team Lead). Suggested naming:
`manual-<role>@sigzen.local` (e.g. `manual-po@sigzen.local`, `manual-func-head@sigzen.local`).
Reuse the same accounts across all phase files — do not recreate per phase.

## Test case ID scheme

`PH<phase>-<AREA>-<seq>`, e.g. `PH1-ROLE-001`, `PH3-WF-004`, `PH4-TASK-007`, `PH6-SUPPORT-002`.

## Format used in every test case

```
# Test Case ID

## Objective
## Role
## Preconditions
## Test Steps
## Expected Result
## Negative Test
## Pass/Fail
## Notes
```

`Pass/Fail` and `Notes` are filled in by the tester during execution — they are left blank
in these files.

## Coverage required per phase (minimum bar)

Every phase file covers, where applicable to that phase's scope:
- Login as every company role relevant to the phase
- Permission validation (who can see / edit / not see / not edit)
- Workflow transitions (valid state changes)
- Approval authority (who may approve/reject/decide)
- Negative scenarios (blocked actions, wrong role, wrong state)
- Hour restrictions (allocation caps, team-split enforcement)
- Support lifecycle (ticket classification and flow, where relevant)

## Relationship to automated UAT

Run `bench --site mysite.in execute sigzen_agile.checks.uat_check.run` after each phase as
a **fast regression smoke test** before starting manual testing — it catches obvious
breakage cheaply. It does **not** replace any test case in these files, and a green UAT run
does not by itself approve a phase. Known pre-existing UAT failures
(`A15-done`, `A15-reporter-notified`, `A21-my-card`, `B4-fix-flow`, confirmed pre-existing
and unrelated to Phase 0 — see Phase 0 implementation report) are tracked separately and are
not fixed as part of this documentation task.
