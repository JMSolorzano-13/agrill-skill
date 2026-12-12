# DEV_LOG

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
