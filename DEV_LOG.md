# DEV_LOG

## [2026-12-11] - agrill-skill 0.2.0: plan sizing before Discovery
Changes:
- New phase SIZING (references/sizing.md): always runs after the first exchange, min 1 turn, max 2; 6 signals (breadth, actors, integrations, data_risk, surfaces, unknowns) -> small|medium|large|xlarge
- Volume now scales with size, rigor with depth: Discovery rounds and epic cap come from a size x depth table; replaces fixed per-depth round/epic caps
- Floor: scope in/out, audience, constraints, success explicit; min Discovery rounds small 1, medium/large 2; caps are soft (light/standard ask close|extend, deep notices and continues)
- xlarge (or large + >8 epics) -> split proposal into 2+ plans with `group`, `order`, `siblings`; siblings wait in phase `queued`; poc/mvp + large -> challenge once
- state.md, index.md, plan.md, handoff plan record gain size/group/order/siblings; versioning defaults for pre-0.2.0 plans
Validation: grep consistency (no stale 1-2 round / ~4 round / epic-cap-by-depth text; versions 0.2.0 everywhere). Not validated: live interview with sizing turn.

## [2026-12-11] - Create agrill-skill 0.1.0 (adaptive grill-skill)
Changes:
- New skill from grill-skill core: 11 rules, dual persona, single agent, live glossary/ADR, draft|closed
- Adaptive depth: first exchange asks objective+result+impact; light|standard|deep; raise-only; shortcut "accept all recommendations for this round"
- Epic template v2: impact, size_hint, budget_hint (advisory), priority, deps, touches, eval, handoff
- `handoff` command: alucidmem records (owner agrill) or `handoff.md` fallback blocks; idempotent, ownership-checked
- `update` reconciles with `.alucidmem/` + read-only `.sdd-skill/`, `.gamedev/`; versioning (skill_version, index `version:`, passive notice)
Validation: replay script run against the sample handoff.md on alucidmem 0.2.0 (5 records saved, planner pack finds them, verify 0 errors); budget_hint aligned to asdd defaults (key `tok`). Not validated: real interviews, Mermaid render.

### Audit matrix vs grill-skill
| Item | Status | Note |
|------|--------|------|
| One-or-two questions, recommendation first | kept | first exchange is one line with a coupled pair |
| Inspect don't ask, no assumptions | kept | sources now include `.alucidmem/` |
| Persistence over neatness | changed | "no gap" defined per depth |
| Live paper trail (glossary, ADR) | kept | same rule at every depth |
| Dual persona full pass per epic | kept | open-q caps per lens by depth |
| Coverage over granularity | kept | + impact/size_hint/deps/touches assigned at segmentation |
| Zero code, zero deep specs | kept | `eval` and `touches` stay 1-line |
| draft or closed only; multi-plan, resume, list, close | kept | index gains impact, depth, handoff, version header |
| English files, plan.md in human language | kept | plan.md now STE100 + flowchart + table + handoff block |
| Epic template | changed | v2 fields; `observed` written by update |
| Impact/depth, shortcut, raise-only | new | references/adaptive-depth.md |
| handoff command and handoff.md fallback | new | references/handoff.md |
| update mode | changed | reconciles `.alucidmem/`; legacy `.sdd-skill/`, `.gamedev/` read-only |
| Stale legacy path in update/entry points | removed | replaced by `.sdd-skill/` |
| Versioning | new | references/versioning.md; no update-skill command |
| Standalone, no hard dependency | kept | asdd and alucidmem both optional |
| external code-graph memory integration | removed | alucidmem is the only memory layer |
| `linked_sdd`, `linked_gamedev` keys | changed | `linked_sdd_skill`, `linked_alucidmem`, `linked_gamedev` |
