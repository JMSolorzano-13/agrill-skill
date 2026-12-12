# Epic Segmentation Heuristic

## Default: Partial Functional Deliveries
Each epic = cohesive, demoable slice of value, not a technical layer. A finished epic = something a person can see working end-to-end, even if small.

Prefer:
- Epic 1: "User can register and view basic inventory"
- Epic 2: "User gets low-stock alerts"
- Epic 3: "Reports and export"

Avoid:
- Epic 1: "Backend and database"
- Epic 2: "Frontend"
- Epic 3: "Integrations"

Horizontal (layer) slices only if the user explicitly overrides and states a reason (e.g. hard platform migration with no vertical slice).

## Coverage Over Granularity
Epics need not be even or small; fine sizing is spec-level (asdd-skill/sdd-skill/gamedev-skill). Non-negotiable: the epic set covers 100% of what Discovery confirmed.
Coverage check before closing Segmentation: walk every confirmed Discovery item (scope, constraint, glossary term, ADR); each maps to >=1 epic, or is explicitly out of scope. Never unassigned. Show the user the mapping result in one line.

## Segmentation also assigns (per epic, proposed with the epic list, confirmed at the gate)
- impact: default = plan impact; higher only with a reason (e.g. one epic handles payments in an mvp plan)
- size_hint: trivial | normal | major — by understanding and risk, never by file count. trivial = obvious, one area, reversible. major = several areas, new surface, or irreversible parts.
- priority: P0 (needed for the first usable delivery) | P1 | P2
- deps: other epics (`epic-NNN`) or `prereq:<name>`; no cycles; if a cycle appears, the slicing is wrong — resplit
- touches: modules/areas/shared surfaces the epic is expected to touch. Existing code: name real paths/modules from inspection. Greenfield: logical areas (`area:auth`, `shared:db-schema`). asdd-skill uses it for lane preflight, so list shared surfaces (schema, config, routing, public contracts) honestly
- eval: how to check the result in <=5 min; observable, measurable ("run X, see Y"). Cannot define yet -> open-q + `pending: eval:epic-NNN`, never invent
- budget_hint: `rounds=<n> tok=<k>k`, advisory. asdd director sets the final budget
  starting guide (adjust by touches count, open-q count, impact):
  trivial rounds=1 tok=30k | normal rounds=4 tok=150k | major rounds=8 tok=400k
  deep-depth plans: raise one step when the epic touches shared surfaces or has `risk` open-qs

## Order
Delivery order = topological order of deps, then priority. P0 chain first. Parallel-friendly epics = no dep path between them and disjoint `touches` (state it in plan.md, do not decide lanes: asdd director decides).

## Cross-Cutting Concerns
Auth, logging, core setup = not epics by default. Flag as prerequisites in plan.md; reference from the first epic that needs them (`deps: [prereq:<name>]`). Promote to an epic only if the user confirms it is substantial.

## Epic count and size
Soft cap comes from plan size (sizing.md): small 3, medium 6, large 10. Over the cap -> propose raising size or splitting the plan (sizing.md, Split). Depth does not change the cap.

## Awareness Across Phases
Segmentation decisions stay visible in: plan.md (flowchart + table), every epic file, state.md, and the handoff records. `update` reflects reality back (split/merge/drop) — never let one document drift from another.
