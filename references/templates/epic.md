epic: NNN
plan: <plan-slug>
name: <short-name>
status: pending|detailed
handoff: pending|handed
slug: <epic-slug>  # set at first handoff: <plan-slug>-<NNN>-<name>, max 41 chars, never changes after
handed-at: <YYYY-MM-DD>  # set on handoff; keep on later changes

goal: <1-line functional summary — what partial delivery this epic represents>
delivery-rationale: <1-line — why this is a valid vertical slice, not a layer>
scope_in: [<what this epic covers>]
scope_out: [<what it explicitly does not cover>]

impact: poc|mvp|client-small|client-large|prod|strategic  # default = plan impact; may only raise it
size_hint: trivial|normal|major
budget_hint: rounds=<n> tok=<k>k  # advisory; asdd director sets the final budget
priority: P0|P1|P2
deps: [<epic-NNN>, prereq:<name>]  # other epics or plan.md prerequisites
touches: [<module|area|shared surface the epic is expected to touch>]  # asdd uses it for lane preflight
eval: <how to check the result in <=5 min — observable, measurable>

tech: # Principal Solutions Architect lens
  facts: [<inspected/confirmed facts only>]
  open-qs:
    1.
    2.

product: # Senior Product Manager lens
  facts: [<inspected/confirmed facts only>]
  open-qs:
    1.
    2.

adrs: [ADR-NNN, ...]
glossary-refs: [<term>, ...]
observed: none|in-progress|done|dropped  # written by update only (source: alucidmem / legacy folders), with date
