# Adaptive Depth

Interview rigor scales with the value of what is being planned. Core rules (methodology.md) never change; the meaning of "no gap" and the open-q caps do. Volume (Discovery rounds, epic cap) scales with plan SIZE, not depth: see sizing.md.

## Impact (asked in the first exchange, always)
Canonical values (English, even when the question is in another language):
`poc | mvp | client-small | client-large | prod | strategic`
Optional caution feeling: `low | normal | high`.
Question = value the planned work generates, not its technical size.

## Depth derivation
| impact | depth |
|--------|-------|
| poc, mvp | light |
| client-small | standard |
| prod, client-large, strategic | deep |

caution=high -> raise depth one level (light->standard, standard->deep). caution low|normal -> no change. Caution never lowers.
impact unknown ("no sé") -> recommend one with reason, ask again once; still unknown -> impact=unset, depth=standard, re-ask at the segmentation gate.

## Table
| aspect | light | standard | deep |
|--------|-------|----------|------|
| Discovery rounds (soft cap) | from sizing.md (size x depth), e.g. medium = 3 | from sizing.md, medium = 5 | from sizing.md, medium = 7; notice at cap, continue until no gap |
| Epics (soft cap) | from sizing.md (small 3, medium 6, large 10) | same | same; above the cap -> raise size or split |
| Sizing turn (before Discovery) | always, min 1 turn | always | always |
| Epic detail | both lenses, full pass | both lenses, full pass | both lenses, full pass |
| Open-qs per lens per epic | max 3 | max 5 | uncapped (surface max 5 per round) |
| "No gap" means | no gap that blocks the first epic or touches security/data | no gap affecting any epic's scope, security, data, integrations | no gap at all |
| Allowed leftover gaps | become open-qs on the owning epic | become open-qs on the owning epic | none |
| Required per epic | impact, size_hint, priority, deps, touches, eval | same | same |
| ADR/glossary live trail | same rule | same rule | same rule |
| Shortcut "accept all recommendations for this round" | allowed | allowed | allowed |
| Shortcut guard | security/data/money items re-confirmed | same | same |

A round = one interviewer turn (<=2 questions, or one segmentation proposal, or one epic-detail summary).

## Hard floors (every depth)
- Dual persona full pass per epic
- No assumptions; inspect before asking
- Anything touching security, personal/sensitive data, money, or irreversible external contracts is never left open silently: resolve now, or record as open-q with owner epic + flag `risk`
- Every epic has `impact`, `eval`, `touches`, `priority`, `size_hint`, `deps` (may be `[]`)
- Zero code, zero deep specs

## Raise-only rule
- Impact/depth can only go up later. Raise triggers: user states higher impact; evidence of security/data/money/multi-user/regulated/contract risk; epic count over the size cap; user sets caution=high.
- Raise = interviewer states it in one line with the reason and applies it immediately; user may object.
- Lower = only on explicit user confirmation ("bajemos a mvp"). Log as a decision. Never lower silently.
- Per-epic impact: default = plan impact; an epic may be higher (never lower than plan without confirmation). Epic detail depth = depth(max(plan impact, epic impact)).
- Every change: update state.md, index.md row, plan.md metadata.

## Shortcut: accept all recommendations for this round
User says it in any language ("acepto todas las recomendaciones de esta ronda").
- Applies to the current turn only: its questions, or its epic list proposal, or its epic-detail summary.
- Interviewer treats each recommendation as the user's answer, writes glossary/ADR/epic updates as usual, appends the round to state.md `accepted-defaults`.
- Items touching security/data/money: echo back in one line, wait for explicit yes (all depths).
- Never extends to future rounds. User must say it again.

## Light interview shape (reference)
1. First exchange (objective + impact [+ caution])
2. SIZING (1-2 turns): size, est_epics, interview budget, split proposal if xlarge (sizing.md)
3. Discovery within the size budget (scope, audience, constraints, success)
4. Segmentation within the epic cap, gate
5. Per epic: both lenses, max 3 open-qs each, plus the required fields
6. Close-out, offer handoff
Deep: same shape, same sizing, "no gap at all" instead of caps.

## Missing impact in old plans
Plans written without impact -> treat as standard depth; ask impact at next resume. See versioning.md.
