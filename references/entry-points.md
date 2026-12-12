# Entry Points — How a New Plan Starts

`/agrill-skill new "<optional idea>"` accepts 3 starting materials (+ mixed). Detect which applies before asking; never make the user declare it if obvious.

FIRST EXCHANGE (all entries): ONE line, user's language, carrying:
1. core objective + expected result (skip the part already answered by source material; confirm it instead)
2. impact: poc | mvp | client-small | client-large | prod | strategic (canonical English values; question text in user's language)
3. optional caution feeling: low | normal | high
With a recommendation for each, grounded in what was read. Impact is asked even when sources exist. Depth is derived from it: adaptive-depth.md.
No epic breakdown before objective/result/impact are explicit and confirmed. After the first exchange comes SIZING (sizing.md), then Discovery. Source material (document, codebase) pre-fills SIZING signals as facts.

## A — Short Phrase / Idea
Input: one sentence or less ("quiero una app para llevar el inventario de mi taller").
1. Do not fill gaps. Every unknown = Discovery fuel.
2. First exchange as above.
3. Everything else branches from that answer.

## B — Existing Document(s)
Input: PRD, notes, spec, deck, README, etc.
1. Read fully before the first question.
2. Extract stated objective, scope, constraints, decisions. File into `glossary.md`/`decisions/` marked `source: doc`. Do not re-ask.
3. Copy/summarize into `sources/` (English shorthand notes). Never copy secrets.
4. Discovery targets ONLY ambiguous/missing/contradictory points; cite the gap ("The doc says X but not Y — how do we resolve it?").
5. Doc implied but not attached -> ask for it. Do not guess contents.

## C — Existing Codebase (adapt scenario)
Input: project with code, planning a change/feature on a project already started. Discovery targets the DELTA only: what is added/changed/planned on top of what exists.
1. Inspect directly: structure, README, manifests. Never ask what can be read.
2. Memory/context as facts (read-only):
   - `.alucidmem/` exists and `alucidmem` installed -> `alucidmem pack --role planner --query "<idea words>" --budget 1500`; then `alucidmem search <words>`; `alucidmem get <key>` for hits; `alucidmem epics` for in-flight work
   - `.sdd-skill/` exists -> read `.sdd-skill/context_ai.md`, `baseline/TECH_STACK.md`, `baseline/ARCHITECTURE_ADR.md`, `state.md`, `specs/*/spec.md` headers
   - `.gamedev/` exists -> read `.gamedev/game_context.md`
   - none -> plain inspection
3. State a working picture of what exists (facts, with source) before asking anything.
4. Note which folders exist in `sources/` and in `plan.md` metadata (`linked_*`). Read-only reference. Zero dependency: the plan must make sense if those folders vanish.
5. Never write into `.alucidmem/`, `.sdd-skill/`, `.gamedev/` except via the `handoff` command (alucidmem records only).
6. Existing behavior that the new work must not break = candidate `touches` + `eval` inputs.

## Mixed Entry
Any combination valid. Merge all sources into one Discovery pass; never one interview per source.
