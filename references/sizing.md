# Plan Sizing (phase 2, before Discovery)

Impact says how much rigor. Size says how much volume. Depth (adaptive-depth.md) = rigor. Size = how many rounds and epics the interview needs. They are independent: a `mvp` can be large; a `prod` can be small.

SIZING always runs, at every depth, right after the first exchange confirms objective + result + impact. Minimum = 1 turn. It happens BEFORE Discovery, so the interview budget is known before the first scoping question.

## Procedure
1. Inspect first. Documents, codebase, `.alucidmem/` already answer some signals: state them as facts, ask only the rest. Codebase entry: score the DELTA, not the whole system.
2. ONE turn, max 2 coupled questions, recommendation first. Probe counts, not details:
   - Q1 capabilities + actors: "How many distinct things must the user be able to do, and how many kinds of users?"
   - Q2 integrations + platforms + sensitive data: "Which external systems, which platforms/deliverables, any personal/money/regulated data?"
   A second SIZING turn is allowed only when a signal is still unknown. Never more than 2 turns.
3. Score the 6 signals (below). Compute `size`, `est_epics`, interview budget.
4. SIZING GATE: show ONE block (user's language): size, score, est_epics, budget, estimated turns. User confirms or adjusts. If xlarge (or split recommended): propose the split instead (see Split).
5. Persist: state.md (`size`, `size_score`, `est_epics`, `budget`), plan.md metadata, index row.

## Signals (0-2 each)
| signal | 0 | 1 | 2 |
|--------|---|---|---|
| breadth (distinct capabilities) | <=3 | 4-8 | >=9 |
| actors (roles/audiences) | 1 | 2-3 | >=4 |
| integrations (external systems/APIs) | 0-1 | 2-4 | >=5 |
| data_risk | none | personal data, money, auth | regulated, multi-tenant, irreversible |
| surfaces (platforms/deployables) | 1 | 2 | >=3 |
| unknowns (novel, unclear domain) | mostly known | some | mostly unknown |

Total 0-12 -> `size`:
| score | size |
|-------|------|
| 0-3 | small |
| 4-6 | medium |
| 7-9 | large |
| 10-12 | xlarge |

`est_epics` = rough count of partial functional deliveries (agent estimate, shown as a range). Overrides: est_epics > 12 -> xlarge. Large with est_epics > 8 -> recommend split (user may decline). Never lower size silently (rule: raise-only).

## Interview budget (size x depth)
Soft caps. Depth still decides how strict "no gap" is; size decides volume.

| size | Discovery rounds: light / standard / deep | Epics (soft cap) |
|------|-------------------------------------------|------------------|
| small | 2 / 3 / 4 | 3 |
| medium | 3 / 5 / 7 | 6 |
| large | 4 / 7 / 10 | 10 |
| xlarge | split first; each child plan is sized on its own | - |

Estimated turns T = sizing (1-2) + Discovery cap + Segmentation (2) + Epic detail (est_epics) + Close-out (1). Show T; it is advice, not a promise.

### Floor (minimum, every size and depth)
- SIZING turn always runs.
- Discovery never ends before scope in/out, audience, constraints, and success definition are explicit.
- Minimum Discovery rounds: small 1, medium and large 2. The shortcut "accept all recommendations" does not skip this: it speeds answers, not coverage.

### At the cap
- light, standard: ask once "close Discovery or extend by N rounds?" Leftover gaps follow the depth rule (open-qs on the owning epic).
- deep: one-line notice, continue. "No gap at all" still rules; never close with a gap deep forbids.
- Extend = user says so or a raise trigger fires. Log the new budget in state.md.

### Epic cap
Over the size cap at Segmentation -> propose raising size (and budget) or splitting the plan. Never present more epics than the cap without that confirmation.

## Challenge rule
impact `poc` or `mvp` AND size `large`+: raise ONCE, with a recommendation: cut to the first deliverable, move the rest to a later plan. User decides. Opposite case (`prod`/`strategic` AND small): say it is fine, deep rigor on a small plan is expected.

## Raise-only
- Size and budget can rise later (new signals, epics over the cap, user says so): one line with the reason, update state.md/index/plan.md, then continue.
- Lower only on explicit user confirmation, logged as a decision.
- xlarge discovered mid-interview: stop, propose the split at once.

## Split
Trigger: xlarge, or large + est_epics > 8 + user agrees.
1. Propose 2+ plans in ONE turn: per plan = title, slug, one-line scope, boundary (what is in/out vs siblings), impact (default = parent), rough size, order, deps on sibling plans (`prereq:plan/<slug>`). Order = delivery order; plan 1 must be independently useful.
2. Coverage check: every confirmed scope item lands in exactly one plan or is out of scope. One line.
3. GATE: user approves or adjusts. Rejecting the split = continue as one plan with size `xlarge`, depth at least `standard`, and a logged decision with the risk.
4. On approval: create `.grill/plans/<slug>/` for each plan (state.md + plan.md skeleton + index row). All get `group: <group-slug>`, `order: N`, `siblings: [...]`. Plan 1: `phase: discovery`. Others: `phase: queued`. Resolved glossary/ADR items that apply are copied to each plan that uses them.
5. Interview plan 1 now (its SIZING = the split row, confirm the size of that plan only). Siblings start with `/agrill-skill resume <slug>` later: `queued` -> SIZING of that plan (ask only what changed since the split).
6. Handoff is per plan. The plan record carries `group`, `order`, `siblings` so asdd can see the sequence.

## Not covered here
Per-epic size (`size_hint`, `budget_hint`) = epic-segmentation.md. Plan size never feeds asdd's per-epic sizing: asdd sizes each epic on its own.
