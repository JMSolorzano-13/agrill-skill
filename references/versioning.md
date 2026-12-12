# Versioning

## Where the version lives
- `SKILL.md` frontmatter: `skill_version: 0.2.0` (source of truth for the skill)
- `.grill/index.md` header line: `version: <skill_version that last wrote the file>`
- `state.md` per plan: `skill_version:` (same meaning, per plan)
No `update-skill` command exists. Versioning is passive.

## Passive notice
On any command, after reading `.grill/index.md`:
- project index version < skill_version (semver compare) -> print ONE line in the user's language, once per session, then continue:
  "Plans in this project use format <old>; the skill is <new>. New fields are optional. Nothing to do."
- project index version > skill_version -> one line: "This project was written by a newer agrill-skill (<v>). Update the skill; reading continues in best-effort mode." Do not downgrade the header.
- version line missing (plan from grill-skill) -> treat as 0.0.0, notice as above
The header is rewritten to the current skill_version only when a command writes to `.grill/` anyway. Reading never writes.

## Compatibility contract
- New fields are additive. Old plans stay valid. No migration command. No file is renamed.
- Unknown fields from a newer version are preserved on write, never dropped.
- A change that breaks reading old plans = major version bump + migration note in DEV_LOG.md + ADR.

## Defaults for missing fields (old plans, or plans written before a field existed)
| missing | treat as | action |
|---------|----------|--------|
| plan/epic `impact` (and `depth`) | standard depth, impact `unset` | ask impact at next `resume`; then derive depth (adaptive-depth.md) |
| epic `eval` | none | ask at next `resume`; add `eval:epic-NNN` to state.md `pending`; hand off with `unset` only if the user skips |
| epic `size_hint`, `budget_hint`, `priority`, `touches` | blank | fill by inspection or ask when the epic is next touched, and always before `handoff` |
| epic `handoff` | `pending` | none |
| plan `handoff` | `none` | none |
| plan `size`, `size_score`, `est_epics`, `budget`, `group`, `order`, `siblings` (before 0.2.0) | `unset`, blank, blank, depth-only caps (old behavior), `none`, `none`, `[]` | run SIZING at next `resume` before more Discovery; never re-run on a plan already past Segmentation unless the user asks |
| index columns `impact`, `depth`, `size`, `group`, `handoff` | `unset`, `standard`, `unset`, `none`, `none` | add columns on first write; keep existing rows |
| `linked_sdd` / `linked_gamedev` keys (grill-skill) | `linked_sdd_skill` / `linked_gamedev` | rename on first write of plan.md |
## Bumping rules (for maintainers)
- patch: wording, bug fix in a prompt, no field change
- minor: new optional field, new command, new reference
- major: removed/renamed field, changed meaning of a value
Each bump: update `skill_version` in SKILL.md, `version:` examples in references/filesystem.md and templates/index.md, DEV_LOG.md entry.
