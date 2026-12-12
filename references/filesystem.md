# Filesystem Reference — `.grill/`

```
.grill/
├── index.md                       # version header + catalog
└── plans/
    └── <plan-slug>/
        ├── plan.md                # HUMAN-FACING — human's language, STE100 prose
        ├── epics/
        │   └── epic-NNN-<name>.md # AI shorthand, English
        ├── glossary.md            # AI shorthand, English — live
        ├── decisions/
        │   └── ADR-NNN-<slug>.md  # AI shorthand, English — live
        ├── state.md               # AI shorthand, English — pause/resume
        ├── handoff.md             # ONLY when alucidmem is unavailable at handoff time (see handoff.md)
        └── sources/               # copies/notes of docs, codebase findings (English shorthand)
```

## Language & Format (every file)
- English for every saved file EXCEPT `plan.md`.
- `plan.md` = human's interview language, ASD-STE100-style plain prose. Contains one mermaid flowchart (epic deps + delivery order, max 12 nodes), epics table (impact, open questions), and a short asdd-skill handoff block.
- All other files = compact AI-to-AI shorthand: key:value, short fragments, no connective prose.
- No secrets anywhere. `sources/` never holds `.env`, keys, tokens, credentials: summarize and redact.
- Recommended: commit `.grill/` to Git.

## `index.md`
```markdown
# .grill/ — Plan Index
version: 0.2.0

| slug | title | status | entry_type | impact | depth | size | group | handoff | created | last_updated |
|------|-------|--------|------------|--------|-------|------|-------|---------|---------|--------------|
| garage-inventory | Garage inventory app | draft | phrase | mvp | light | small | none | none | 2026-12-11 | 2026-12-11 |
```
- `version:` = skill_version that last wrote the file (versioning.md)
- `status`: draft | closed (nothing else)
- `entry_type`: phrase | document | codebase | mixed
- `impact`: poc | mvp | client-small | client-large | prod | strategic | unset
- `depth`: light | standard | deep
- `size`: small | medium | large | xlarge | unset (sizing.md)
- `group`: slug shared by plans born from one split, else `none`
- `handoff`: none | partial | full (epic-level: pending | handed)
Created header-only the first time `.grill/` is created. Row appended on `new`; updated on every change of status/impact/depth/size/handoff/last_updated.

## `plans/<plan-slug>/`
- `plan.md`: vision, objective/result, impact+depth+size, scope, audience, constraints, prerequisites, delivery-order flowchart, epics table, handoff block, reconciliation notes. Template: templates/plan.md
- `epics/epic-NNN-<name>.md`: one per epic; NNN zero-padded, sequential per plan. Template: templates/epic.md
- `glossary.md`: chronological, one line per term.
- `decisions/ADR-NNN-<slug>.md`: one per one-way decision; NNN sequential per plan.
- `state.md`: phase, depth, impact, caution, size, budget, rounds used, group/order/siblings, handoff, last question, pending, epic in progress. Makes `resume` work without chat history.
- `handoff.md`: record blocks for later replay (handoff.md reference). Rewritten whole on each handoff run (idempotent).
- `sources/`: copies/notes of inputs.

## Slug Rules
- `<plan-slug>`: kebab-case, English even if interview is not, generated after the core objective is confirmed. Unique in `.grill/plans/`; collision -> `-2`, `-3`.
- `epic-NNN` and `ADR-NNN`: independent numbering per plan, start at 001.
- Epic record slug (used in alucidmem topics): `<plan-slug>-<NNN>-<name>`, charset `a-z0-9-`, max 41 chars. If longer: plan-slug part cut to its first 20 chars, then `<name>` cut to fit; trim trailing `-`; NNN is never cut. Written once to the epic file `slug:` at first handoff; never recomputed.
