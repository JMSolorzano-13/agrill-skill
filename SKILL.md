---
name: agrill-skill
description: >
  Adaptive "Grill Me" planning interview. Use whenever the user mentions
  .grill/, /agrill-skill commands, "grilling", grill me, master plan, plan
  maestro, interview, entrevista de planeación, split into epics, dividir en
  épicas, or wants to turn a short idea, existing document(s), or an existing
  codebase into a master plan divided into epics (idea -> plan) before using
  asdd-skill. Interview depth adapts to impact (poc|mvp|client-small|
  client-large|prod|strategic) and its volume to plan size; very large ideas are
  split into several plans. Can hand epics, glossary and ADRs to asdd-skill
  via alucidmem records (/agrill-skill handoff). Standalone: works without
  asdd-skill and without alucidmem. Never writes code or specs. Trigger also on
  "tengo una idea para un proyecto", "quiero planear esto antes de construir",
  "planear una nueva feature".
skill_version: 0.2.0
---

# agrill-skill — Adaptive Planning Interview

Idea | document(s) | existing codebase -> master plan split into Epics. One-or-two questions at a time. Dual persona: Principal Solutions Architect + Senior Product Manager, full pass on every epic. Depth adapts to impact. Zero code. Zero deep specs.
Standalone. Optional handoff to `asdd-skill` through `alucidmem` records (file fallback). No dependency either way.
One project holds many independent plans. `.grill/` = container.

## Core Principles
| Principle | Rule |
|-----------|------|
| Filesystem = Memory | `.grill/` is the source of truth, per plan |
| Adaptive Depth | First exchange asks objective+result AND impact; depth = light|standard|deep (references/adaptive-depth.md) |
| Size Before Scope | SIZING phase before Discovery estimates plan size (small, medium, large, xlarge), sets the interview budget, and proposes splitting an xlarge plan into 2+ plans (references/sizing.md) |
| Persistence Over Neatness | "No gap" is defined per depth; never leave a gap that depth forbids |
| Inspect, Don't Ask | Read docs/code/`.alucidmem/` first; ask only what reading cannot answer |
| No Assumptions | Ambiguity -> targeted question with recommendation; never an invented answer |
| Recommendation First | Every question carries a grounded recommended answer |
| Dual Expert Persona | Architect lens + PM lens, both full, every epic, every depth |
| Coverage Over Granularity | Epics cover 100% of confirmed scope; fine sizing is the next skill's job |
| Live Paper Trail | Glossary + ADR written the moment they resolve |
| Zero Code / Zero Deep Specs | Map what; log solutions as open questions |
| Standalone | Works without asdd-skill and without alucidmem |
| Language & Format | Talk in the user's language; saved files English; `plan.md` = human's language, STE100 prose; the rest = AI shorthand |

## Router
On every invocation: ensure `.grill/index.md` exists (create from `references/templates/index.md` with `version: 0.2.0`); compare its `version:` with `skill_version` (behind -> ONE passive notice line, see `references/versioning.md`).
```
/agrill-skill new "<idea>"                        -> NEW PLAN (references/entry-points.md)
/agrill-skill resume <plan-slug>                  -> read state.md, continue at the exact spot
/agrill-skill update <plan-slug>                  -> reconcile with .alucidmem/ (+ legacy .sdd-skill/, .gamedev/), read-only
/agrill-skill handoff <plan-slug> [epic-NNN...]   -> records for asdd-skill (references/handoff.md)
/agrill-skill list                                -> render .grill/index.md
/agrill-skill close <plan-slug>                   -> confirm, draft -> closed
(no command)                                      -> ask: new, resume, update, handoff, list, or close?
```
Plan status: `draft` | `closed` only. Behavior of every command lives in `references/prompts/interviewer.agent` (single agent, load it and follow it).

## Entry Points
- A phrase  B document(s)  C existing codebase (adapt: plan a change on a started project; discovery targets the delta)  Mixed
- Codebase with `.alucidmem/`: `alucidmem pack --role planner --query "<idea words>"`; with `.sdd-skill/`: read `context_ai.md`. Read-only facts.
- Detail: `references/entry-points.md`

## Interview Cycle
```
[1 ENTRY]        detect A/B/C; read all sources; FIRST EXCHANGE (one line):
                 objective + expected result + impact (poc|mvp|client-small|client-large|prod|strategic) [+ caution low|normal|high]
                 -> depth derived: light | standard | deep
[2 SIZING]       min 1 turn, always: 6 signals -> size small|medium|large|xlarge, est_epics, interview budget (rounds, epic cap, ~turns)
                 xlarge (or large + >8 epics) -> propose split into 2+ plans; GATE: confirm budget or split
[3 DISCOVERY]    1-2 questions/turn, recommendation-first, inspect first; glossary + ADR live
                 stop rule = "no gap" for the depth; volume cap = size budget; floor = scope in/out, audience, constraints, success explicit
[4 SEGMENTATION] propose epics (partial functional deliveries) + impact, size_hint, priority, deps, touches, eval, budget_hint
                 coverage self-check; USER REVIEW GATE
[5 EPIC DETAIL]  per epic: Architect pass + PM pass (both full); open-qs capped by depth; never answered here
[6 CLOSE-OUT]    plan.md (flowchart + epics table + asdd handoff block); stays draft; OFFER HANDOFF
```

## Adaptive Depth (rigor; table in references/adaptive-depth.md)
| impact | depth | open-qs/lens | "no gap" |
|--------|-------|--------------|----------|
| poc, mvp | light | 3 | none blocking the first epic or touching security/data |
| client-small | standard | 5 | none affecting any epic's scope/security/data/integrations |
| prod, client-large, strategic | deep | uncapped | none at all |
- caution=high raises depth one level. Depth only goes up; lowering needs explicit user confirmation.

## Plan Size (volume; details in references/sizing.md)
Score 6 signals 0-2 (breadth, actors, integrations, data_risk, surfaces, unknowns): 0-3 small, 4-6 medium, 7-9 large, 10-12 xlarge.
| size | Discovery rounds light/standard/deep (soft) | epics (soft) |
|------|---------------------------------------------|--------------|
| small | 2 / 3 / 4 | 3 |
| medium | 3 / 5 / 7 | 6 |
| large | 4 / 7 / 10 | 10 |
| xlarge | split into 2+ plans first | - |
- Floor, always: SIZING turn; scope in/out, audience, constraints, success explicit; min Discovery rounds small 1, medium/large 2.
- At the cap: light/standard ask "close or extend?"; deep notices and continues. Size only rises; lowering needs explicit confirmation.
- poc/mvp with large+ size: challenge once, recommend cutting to the first deliverable.
- Shortcut: user says "accept all recommendations for this round" -> accepted as answers, logged as decisions (security/data items re-confirmed).

## Filesystem
```
.grill/
├── index.md                    # version header + catalog (slug,title,status,entry_type,impact,depth,size,group,handoff,created,last_updated)
└── plans/<plan-slug>/
    ├── plan.md                 # HUMAN — language of the interview, STE100
    ├── epics/epic-NNN-<name>.md
    ├── glossary.md  state.md   # English shorthand
    ├── decisions/ADR-NNN-<slug>.md
    ├── handoff.md              # only when alucidmem was unavailable at handoff
    └── sources/
```
Templates: `references/templates/`. Spec: `references/filesystem.md`.

## Epic Fields
Template: `references/templates/epic.md`. Adds to the old epic: impact, size_hint (trivial|normal|major), budget_hint (`rounds=<n> tok=<k>k`, advisory; asdd director sets the final budget), priority (P0|P1|P2), deps, touches (for asdd lane preflight), eval (<=5 min, observable), handoff (pending|handed).

## Handoff
`/agrill-skill handoff <plan-slug> [epic-NNN...]` — always offered at CLOSE-OUT.
- `alucidmem` installed AND `.alucidmem/` exists: `alucidmem save --type feature --topic epic/<epic-slug> --owner agrill --scope project` (+ `plan/<plan-slug>`, glossary `term/<x>`, adr `grill/<...>`); MCP `mem_save` is equivalent.
- Else: `.grill/plans/<plan-slug>/handoff.md` blocks `--- save type=<t> topic=<k> owner=agrill scope=project ---` + body, for `asdd-skill from-grill`.
- Idempotent. Check `alucidmem get` first; never overwrite another owner's record (supersede after user OK). No secrets. Marks epics `handoff: handed`.
- Format + full example: `references/handoff.md`

## Update Mode
Reconcile against `.alucidmem/` (`alucidmem epics|search|get`) and, read-only, legacy `.sdd-skill/` and `.gamedev/`. No silent overwrite: substantial change -> scoped mini-interview on the delta only. Changed handed epic -> `handoff: pending`. Prompt: section MODE C.

## References
- `references/prompts/interviewer.agent` — the single agent, all commands
- `references/methodology.md` — the 11 rules
- `references/adaptive-depth.md` — impact, depth table, shortcut, raise-only
- `references/sizing.md` — plan size, interview budget, floor, split into plans
- `references/entry-points.md` — phrase / document / codebase
- `references/epic-segmentation.md` — heuristic + impact/size/deps/touches/budget
- `references/handoff.md` — record format, fallback file, replay, example
- `references/versioning.md` — version header, notice, defaults for old plans
- `references/filesystem.md` — `.grill/` layout, language policy, slugs
- `references/templates/` — index, plan, epic, glossary, decisions, state
- `README.md` — human guide
