# ARCHITECTURE_ADR

## ADR-001 — Adaptive depth
Status: accepted (2026-12-11)
Decision: first exchange asks objective+result and impact (poc|mvp|client-small|client-large|prod|strategic). Depth light|standard|deep derives from impact; caution high raises one level; depth only rises unless the user confirms lowering. "No gap" is defined per depth; epic detail always keeps both lenses.
Why: one rigor for all work over-interviews pocs and under-interviews production. grill-skill's >90% success came from persistence and dual lens; both stay, only caps and the gap definition scale.
Alternatives: fixed depth (old behavior); user-chosen depth flag (rejected: users misjudge value; impact is a question they can answer).
Risk: light plans leave gaps. Mitigation: blockers and security/data gaps are never left open; leftovers become open-qs.

## ADR-002 — Handoff contract via alucidmem records, file fallback
Status: accepted (2026-12-11)
Decision: `handoff` writes `feature` (plan, epic), `glossary`, `adr` records with owner `agrill`, scope `project`, via CLI/MCP when `alucidmem` is installed and `.alucidmem/` exists; otherwise `.grill/plans/<slug>/handoff.md` blocks (`--- save type= topic= owner= scope= ---` + body) replayed by asdd `from-grill` or a documented script. Idempotent by topic; `alucidmem get` before save; other owners are superseded only with user OK.
Why: asdd needs structured input, but agrill must stay standalone. alucidmem `save` on an existing topic overwrites body and owner, so the ownership check is mandatory.
Alternatives: asdd reads `.grill/` directly (couples both skills); agrill requires alucidmem (breaks standalone).

## ADR-003 — budget_hint is advisory
Status: accepted (2026-12-11)
Decision: agrill proposes `budget_hint: rounds=<n> tok=<k>k` per epic from size_hint, touches, open-qs, impact. The asdd director sets the final budget.
Why: agrill lacks execution data (code reality, lanes, quality profile); asdd has it. A hint still saves a cold start.
Alternatives: no budget in agrill; binding budget (rejected).

## ADR-004 — Standalone preserved
Status: accepted (2026-12-11)
Decision: agrill works without asdd-skill and without alucidmem. asdd works without agrill. Coupling only by structured handoff. alucidmem is the only memory layer; no other code-graph integration. Legacy `.sdd-skill/` and `.gamedev/` are read-only reference.
Why: preserves grill-skill's zero-dependency property; keeps failure modes local.
Alternatives: hard dependency on alucidmem for update/handoff (rejected).

## ADR-005 — Plan sizing before Discovery; split oversized ideas
Status: accepted (2026-12-11)
Decision: a SIZING phase runs after the first exchange at every depth. Six 0-2 signals give size small|medium|large|xlarge. Size x depth sets soft caps for Discovery rounds and epics; a floor (explicit scope, audience, constraints, success; min rounds) never drops. xlarge ideas are split into 2+ plans (group, order, siblings); the user may refuse, at least standard depth then applies. Size only rises unless the user confirms lowering.
Why: depth alone capped volume by impact, so a large mvp was cut short and a small prod over-interviewed. Counting first shows the cost before the interview and prevents one endless plan. Mirrors asdd sizing (budget before work).
Alternatives: depth-only caps (0.1.0 behavior); size as user flag (users misjudge, counts are answerable); hard caps (rejected: would force closing with a gap).
Risk: score gaming or wrong early counts. Mitigation: size raises mid-interview on new evidence; gate shows the budget for confirmation.
