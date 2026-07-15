# Phase 4 Architecture Review: Option A (current roadmap) vs Option B (revised)

**Status: analysis only. No code changed, no DocTypes modified, no migrations run, no workflow
changed, no roadmap file changed.** This document is the deliverable requested before Phase 4
implementation begins.

## Two contradictory instructions in the request

The request that produced this document also asked to update
`development_plan/sigzen_agile_development_roadmap.md` and
`manual_testing/phase_4_erpnext_task_integration_testing.md` and mark Phase 4 done — while the
same request's deliverable section says "Do NOT modify roadmap files... Stop after the analysis
report." Those two instructions conflict. Nothing has been implemented, so marking Phase 4 done
would put false state into the project's own records. This document does not touch either file;
that decision is still open and needs an explicit call before either file is touched.

---

## Executive summary

**Recommendation: adopt Option B's direction, but not as literally scoped.** The core move —
using ERPNext Task as the real execution unit instead of parallel bookkeeping inside Work Item —
is correct and is actually where the *already-approved* Phase 4 design (locked 2026-07-14) was
already heading. Where Option B as written goes further than that locked design is in deleting
Work Item's Task/Sub-task *level* entirely and going many-ERPNext-Tasks-per-Story. That extra
step has one serious, currently-unaddressed consequence: **Phase 3's per-unit delivery workflow
(Team Lead Review → QA Testing → Functional Validation → Blocked), just built and approved, has
no home left.** A Story can't carry that workflow (four ERPNext Tasks under one Story finish at
different times, by different people — one status field can't represent that). So Option B is
only complete if that workflow is rebuilt one level down, on ERPNext Task itself. That's
buildable (Frappe Workflow doesn't care which doctype it targets), but it's real, not-yet-scoped
work that Option B's write-up doesn't currently account for. See §9 for the concrete design.

Data risk of switching now is low: mysite.in currently has 4 Task-type Work Items, 1 with an
allocation row, 0 Timesheet entries against any Task/Sub-task Work Item. This is pre-production
data — there is no meaningful migration debt yet if the decision is made now rather than after
Phase 4 ships.

---

## 1–2. Should Work Item Task and Sub-task be removed entirely?

**Sub-task: yes, follows automatically.** Sub-task's only reason to exist is "one level below
Task." If Task is removed, Sub-task has no valid parent under the hierarchy rule
(`parent must sit exactly one level above`) unless re-pointed at Story — at which point it
occupies the exact same slot Task used to, making it a redundant duplicate name for the same
level. Removing Sub-task is not really a separate decision once Task is gone.

**Task: this is the real decision**, and it is not "rename a level," it's a cardinality change:

- **Option A (current, locked 2026-07-14):** Work Item (Task) —1:1→ ERPNext Task. Every unit of
  dev work is a *governed* Work Item first (workflow status, role-gated creation, its own
  allocation row) and *executes* through exactly one ERPNext Task.
- **Option B (revised):** Story —1:many→ ERPNext Task, with no governed Work Item in between.
  ERPNext Task links back via `reference_work_item` → Story. Nothing enforces that every Task
  under a Story goes through review/QA/sign-off individually — because nothing per-Task is
  governed unless rebuilt (§9).

This is the crux of the whole decision: **Option A keeps individual governance per unit of dev
work; Option B removes it unless a replacement is built on ERPNext Task.**

## 3–6. What currently depends on Work Item Task/Sub-task, and what breaks?

Full grep/read sweep across the app (setup.py, work_item.py/.js, overrides/timesheet.py, all 4
report scripts, hour_request.py, change_request.py, support.py, checks/):

**Genuinely Task/Sub-task-name-specific (would need real rework):**

| Location | What it does | Rework needed |
|---|---|---|
| `work_item.py:471-478` `validate_work_item_type_permission` | Hardcoded role→type dict: `Scrum Master→[Story,Task]`, `Developer→[Task,Sub-task]`, `Team Lead→[Task,Sub-task]` | Re-point at Story or drop (Story creation may need to open up to Developer/Team Lead, or they stop creating Work Items at all and only create ERPNext Task) |
| `work_item.js:26,29` | Client-side mirror of the same dict | Same edit, in two places |
| `checks/phase1_check.py` (~lines 95-230) | Hierarchy tests: `seed-types`, `subtask-parent-required`, `task-under-story`, `bug-under-task`, `nestedset-depth`, parent-picker tests, parent-field-visibility | Tests the exact structure being removed — needs a rewrite, not a relabel |
| `checks/uat_check.py` cycle A (~lines 140-380) | The entire estimates→allocation→timesheet→hour-request→rollup→reporting proof is built on a Task-type Work Item as the leaf | Needs re-basing onto Story (or Bug) as the leaf, plus new ERPNext-Task-level checks |
| `setup.py:45-51` `WORK_ITEM_TYPES` | Seeds Task (level 0) and Sub-task (level -1) | Delete 2 of 5 rows |

**Confirmed fully generic — untouched either way** (this is the good news, and it's most of the
codebase): `validate_hierarchy`, `validate_estimate_level`, `validate_epic_approved_for_story`,
`validate_epic_approval`, `get_hours_rollup`, `log_time`, `parent_type_query`,
`toggle_parent_field`, the entire Phase 3 Work Item Lifecycle workflow (keyed on `status`, never
on type or level), and **all of `overrides/timesheet.py`** (`enforce_allocation`, `set_team`,
`_recompute_consumed` — none reference `work_item_type` anywhere, they already treat any Work
Item with allocation rows uniformly).

**Reports — zero impact either way.** None of the four report scripts
(`project_profitability`, `work_item_hours_and_cost`, `hour_request_register`,
`support_ticket_ageing`) filter or group by `work_item_type`. `work_item_hours_and_cost` scopes
by Project/Sprint/Epic via the NestedSet `lft/rgt` range, not by level — it would keep working
if the tree has 3 levels instead of 5.

**`hour_request.py` / `change_request.py` — zero impact.** Neither references
`work_item_type` at all; both treat `work_item` as an opaque link. `change_request.py`'s
`spawn_work_item` already hardcodes `work_item_type: "Story"` — it already targets the level
Option B wants to keep.

**`support.py` (Bug flow) — zero impact.** `make_work_item_from_issue` already creates a
**Bug**, never Task/Sub-task. This is the one place the current codebase already does what
Option B's revised type list keeps.

## 7. Would hour allocation get simpler moved to Story + ERPNext Task?

Yes, but the win is conceptual more than code-line-count. Today `Work Item Allocation` can
legally exist at Story, Task, Bug, *and* Sub-task (`validate_estimate_level` only excludes Epic,
`level >= 2`) — so an Epic's total hours can be split across allocations sitting at up to 3
different levels below it, and `get_hours_rollup`'s NestedSet sum has to be level-agnostic to
handle that. Collapsing to "Story only carries allocation, ERPNext Task carries logged hours via
Timesheet" removes an entire axis of double-entry risk (a Task allocation *and* its parent
Story's allocation both existing is possible today; it can't happen if only Story allocates).
The `enforce_allocation` team-split logic itself (Phase 5, already designed to resolve the
Timesheet→Task→Work Item join) doesn't get simpler code, but does get a simpler *mental model*:
one allocation-bearing level, not up to three.

## 8. Would cost roll-up get simpler?

Yes, and this fixes a live inconsistency, not just a hypothetical one. `Timesheet Detail`
already carries **two** parallel links side by side — core `task` and this app's custom
`work_item` — and every governance function today (`enforce_allocation`,
`_recompute_consumed`, both hour/cost reports) reads `work_item` and **ignores `task`
entirely**, per Phase 4's own "Current Problem" framing already on record. Option B (like the
already-locked Phase 4 design, to be fair — this part isn't new) finally makes `task` the real
link and lets ERPNext's native Task→Timesheet costing (`total_costing_amount`,
`total_billing_amount`, already computed by core) be the source of truth, instead of Sigzen
re-deriving cost off a custom field ERPNext doesn't know about. Option A gets this too, since
Phase 4 as already locked also routes through `erpnext_task`. **This benefit is not
Option-B-specific — it's a Phase 4 benefit either way**, because both options link to ERPNext
Task; they differ in whether a governed Work Item sits above that Task 1:1 or not at all.

## 9. Would Epic → Story → ERPNext Task be cleaner ERPNext-native architecture?

Directionally yes — it's the standard "reuse the platform, don't re-derive it" call the rest of
this app already follows (Timesheet for time, Activity Cost for rates, core Issue for tickets).
Fewer objects per unit of work, native Task views/Gantt/dependencies for free.

**But it is not free, and the write-up doesn't currently price this in.** Phase 3
(`setup.py::create_work_item_workflow`, approved and shipped last phase) put Team Lead Review /
QA Testing / Functional Validation / Blocked on *Work Item*, generically, regardless of type —
confirmed by the dependency sweep, this workflow has no type/level condition anywhere. It works
today because Task-type Work Items are the thing that flows through it. Remove Task, and nothing
flows through it except Bug (which Option B keeps as a Work Item type) — Story can't, for the
reason in §1–2 (one status field, many concurrently-in-different-states child Tasks).

If Option B is adopted, the honest scope includes **rebuilding Phase 3's workflow one level
down, on ERPNext Task**, which means:

- A Frappe Workflow can target any doctype, including core Task — this doesn't require
  modifying `apps/erpnext` (forbidden anyway), just a Workflow *document* + property setters,
  exactly the pattern `setup.py` already uses for Work Item.
- It should **not** hijack Task's own native `status` field. Core ERPNext already drives that
  field automatically (auto-marking `Overdue` past `exp_end_date`, `Completed`/`closing_date`
  logic in Task's own controller). Reusing it for Sigzen's review states would fight core
  behavior. A new field (e.g. `delivery_status`) with its own Workflow is the safer read of
  "don't touch core, extend through hooks" — the same rule this app already follows everywhere
  else.
- Team Lead Review / QA Testing / Functional Validation / Blocked, `blocked_reason` /
  `blocked_from_status`, the mandatory-reason server-side check, the `before_workflow_action`
  dialog in `work_item.js` — all of it gets re-implemented against Task, in a new
  `overrides/task.py`, not reused from Work Item as-is.
- This is not a trivial re-point. It's most of Phase 3's actual implementation weight, done a
  second time against a different doctype, immediately after finishing it once.

## 10. Reasons NOT to adopt Option B as scoped

1. **Phase 3 sunk cost with no stated landing spot.** The single biggest cost of Option B is the
   one its own write-up doesn't mention: the per-unit delivery workflow just shipped needs a new
   home, and nothing in the revised architecture names one. Approving Option B without also
   approving "and rebuild the review workflow on Task" leaves a real functional gap — a Story
   moves from Backlog to Sprint but nothing tracks "this piece is in QA, that piece is blocked."
2. **Governance asymmetry with Bug.** Option B keeps Bug as a Work Item type with full Phase 3
   governance (1:1 to ERPNext Task, same as today), while ordinary feature work
   (Story→many ERPNext Tasks) loses that same per-unit governance unless §9 is built. Bug fixes
   would get tighter tracking than feature delivery — worth a deliberate call, not a byproduct.
3. **Team Lead / Developer permission model needs re-deciding, not just re-pointing.**
   `validate_work_item_type_permission` currently grants Developer/Team Lead create-rights on
   Task/Sub-task specifically *because* those are governed, role-gated Work Items. Under Option
   B, developers create ERPNext Tasks directly — a doctype core ERPNext already lets "Projects
   User" create freely. Deciding who is allowed to spawn ERPNext Tasks under a Story, and
   whether that gate lives in a new `overrides/task.py` `before_insert`/`validate` hook
   (checking `reference_work_item` points to an Approved Story, mirroring
   `validate_epic_approved_for_story`), is new design work, not a mechanical rename.
4. **Two open items already flagged in the locked Phase 4 design remain open either way**:
   the Sub-task-per-config-flag question and the Expected Start/End Date source question. Option
   B doesn't resolve either — Sub-task disappears as a *type* under Option B, so that config
   question evaporates (moot, not answered), and dates still need a place to live on whichever
   level ends up carrying planning info (Story, under Option B).

## Reasons TO adopt Option B (for balance)

1. Matches the "reuse the platform, don't re-derive it" principle already governing the rest of
   this codebase.
2. Removes the live `task`/`work_item` dual-field inconsistency on Timesheet Detail cleanly,
   same as Option A's already-locked Phase 4 design does.
3. Fewer objects per unit of work for Product Owner / Functional roles, who never need to see
   individual dev tasks — matches the "Functional Consultant has no technical/allocation
   permissions on Work Item" principle already locked in Phase 1: dev-level execution detail
   arguably shouldn't be Work-Item-shaped at all.
4. Simpler allocation mental model (§7) and forces the Timesheet dual-field cleanup (§8) that's
   arguably overdue regardless of which option wins.
5. If your company's actual working pattern is "one Story, several developers touching several
   ERPNext Tasks in parallel, no formal per-task review gate wanted" — i.e., if Phase 3's
   Team-Lead/QA/Functional-Validation gating was never meant to apply at the individual-task
   granularity in the first place — then §9's "missing home" isn't a gap, it's the correct
   outcome, and this whole concern dissolves. Worth confirming directly: **was Phase 3's review
   workflow meant to gate every individual Task, or was Task always meant to be a lighter unit
   than that?** That answer decides whether §9 is required work or a non-issue.

---

## Migration complexity

Current mysite.in data (checked live): **4 Task-type Work Items, 1 carries an allocation row, 0
Timesheet Detail rows reference any Task/Sub-task Work Item.** No Sub-task records exist at all.

This is close to zero migration debt. If the decision to switch is made now — before Phase 4
ships and before real project data accumulates on Task-type Work Items — the cost is:
delete/relabel 4 records (or leave them as harmless orphaned history, docstatus doesn't apply to
Work Item), no Timesheet data to re-key, no Task/Sub-task allocation totals to reconcile into
Story-level allocations. Waiting until after Phase 4 ships and teams start logging real hours
against Task-type Work Items would make this materially more expensive later — from a pure
timing standpoint, now is the cheap moment to decide.

---

## Recommended path

1. **Decide §9 first, explicitly**, via the question at the end of "Reasons TO adopt Option B":
   was per-Task review gating (Team Lead/QA/Functional Validation) meant to be that granular, or
   is Story-level tracking with ungated ERPNext Tasks underneath actually the intended model?
   This single answer determines whether Option B is "adopt as scoped" or "adopt + rebuild
   Phase 3 on Task."
2. If per-unit gating is still wanted: adopt Option B **plus** the Task-level workflow rebuild
   in §9, scoped as its own reviewed sub-phase (own migration steps, own manual test script,
   same delivery protocol as every other phase) — not folded silently into Phase 4.
3. If per-unit gating was over-scoped in Phase 3: adopt Option B as written. Phase 3's workflow
   then applies only to Bug (still a Work Item type) and Epic/Story's own states stay simple —
   which is a smaller, cleaner Phase 3 in hindsight, but worth saying out loud since it changes
   what was just approved.
4. Either way, update `sigzen_agile_development_roadmap.md`'s Phase 4 section and
   `manual_testing/phase_4_erpnext_task_integration_testing.md` to reflect whichever option is
   chosen **before** implementation starts — not after, and not automatically as part of this
   review, per the contradiction noted at the top of this document.
