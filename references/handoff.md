# Handoff to asdd-skill

`/agrill-skill handoff <plan-slug> [epic-NNN...]`
Coupling = structured records only. agrill works without asdd-skill and without alucidmem. asdd-skill works without agrill. agrill never calls asdd. asdd never reads `.grill/` directly: it reads the records, or replays `handoff.md`.

## Preconditions
- plan exists in `.grill/index.md`
- target epics: `status: detailed` (default = all detailed epics). Epic `pending` -> warn, hand off only if user confirms
- every target epic has impact, size_hint, budget_hint, priority, deps, touches, eval. Missing -> fill by inspection or ask. User may skip -> write `unset`. Never invent
- no secrets in any body. Found one -> drop it, write `[REDACTED]`, tell the user

## Mode detection
```
alucidmem installed (`command -v alucidmem`)  AND  .alucidmem/ exists in project root
  -> MODE records  (CLI; MCP `mem_save` is the equivalent tool, same arguments)
else
  -> MODE file     (.grill/plans/<plan-slug>/handoff.md)
```
Installed but `.alucidmem/` missing -> MODE file; offer once: "run `alucidmem init`, then replay". agrill never runs `alucidmem init` itself (asdd-skill owns that).

## Records written
| record | type | topic | owner | scope |
|--------|------|-------|-------|-------|
| plan index | feature | `plan/<plan-slug>` | agrill | project |
| one per epic | feature | `epic/<epic-slug>` | agrill | project |
| one per glossary term | glossary | `term/<x>` | agrill | project |
| one per ADR | adr | `grill/<plan-slug>-adr-NNN-<slug>` | agrill | project |

`<epic-slug>` = `<plan-slug>-<NNN>-<name>`, max 41 chars, rules in filesystem.md. Read it from the epic file `slug:`; compute and write it on first handoff. `<x>` = term lowercased, kebab-case.
Body = `key: value` lines, English, compact. Lists as `[a, b]`. All values are one line except `open_questions`.

### plan body
```
plan: <plan-slug>
title: <title>
vision: <1-2 lines>
impact: <poc|mvp|client-small|client-large|prod|strategic|unset>
depth: <light|standard|deep>
size: <small|medium|large|xlarge|unset>
group: <group-slug|none>   # present when the idea was split into plans
order: <N|none>
siblings: [<plan-slug>, ...]
epic_order: [<epic-slug>, ...]   # delivery order
prerequisites: [<name>, ...]
epics: <n handed this run>/<n total>
skill_version: <semver>
```
### epic body
```
plan: <plan-slug>
epic: <NNN>-<name>
goal: <1 line>
scope_in: [...]
scope_out: [...]
impact: <value>
size_hint: <trivial|normal|major>
budget_hint: rounds=<n> tok=<k>k   # advisory; asdd director decides
priority: <P0|P1|P2>
deps: [<epic-slug>, prereq:<name>]    # epic ids translated to epic slugs
touches: [...]
eval: <1 line, <=5 min check>
open_questions:
 - tech: <q>
 - product: <q>
glossary: [<term>, ...]
adrs: [<adr topic>, ...]
```
`open_questions` = handoff to asdd, never answered by agrill. Keep all of them (they are the spec-level work). Prefix risky ones with `risk:`.
### glossary body
```
plan: <plan-slug>
<term>: <resolved definition> (source: <phase/doc>)
```
### adr body
```
plan: <plan-slug>
adr: NNN
decision: <1 line>
context: <1 line>
why: <1 line>
alternatives: [...]
irreversible-because: <1 line>
epics: [<epic-slug>, ...]
```

## MODE records — procedure
Per record (order: glossary, adr, epic, plan last):
1. `alucidmem get <topic>`
   - exit 1 (not found) -> step 3
   - found -> read `owner=` in the first output line
2. owner != `agrill` -> the record belongs to another role. Never overwrite. Ask the user once, in the user's language: "<topic> is owned by <owner>. Supersede it with the agrill version?" Yes -> save the agrill version under topic `<topic>-agrill` with `--supersedes <old-id>`. No -> skip and report.
   owner = `agrill` but body `plan:` differs from this plan (term/ADR collision across plans) -> save under `<topic>-<plan-slug>`.
3. save. Same topic + type + scope = update, so re-running is idempotent.
```bash
alucidmem save --type feature --topic epic/<epic-slug> --owner agrill --scope project <<'EOF'
<body lines>
EOF
```
`--body "..."` also works. The heredoc avoids quoting problems. Success line: `SAVED id=<id> type=<t> topic=<k> status=active tok=<n>`.
4. Refused with `secret detected` -> remove the secret from the body and save again. Do not use `--redact` as a shortcut for epic/plan records.
5. After all saves: epic files get `handoff: handed` + `handed-at: <date>` (only epics actually saved). Recompute plan-level handoff (none|partial|full) -> state.md, index.md, plan.md metadata. Check: `alucidmem search <plan-slug>` lists the records.
Never run `alucidmem gc`, `purge-archive`, or `alucidmem handoff` (the active-epic command) from agrill. Never write `active/` epics: asdd opens them.

## MODE file — `.grill/plans/<plan-slug>/handoff.md`
Rewritten whole on each run. Same records, same bodies, same order. Each record = header line + body:
```
--- save type=<t> topic=<k> owner=agrill scope=project ---
<body lines>
```
Rules:
- header line starts with `--- save ` and ends with ` ---`. Fields in exactly that order, `key=value`, no spaces inside values
- body = every line until the next header line or EOF. A body line never starts with `--- save `
- the file may start with one comment line `# handoff <plan-slug> <date> skill_version=<semver>`
- the ownership check cannot run offline. The replayer (asdd `from-grill` or the script below) runs `alucidmem get` before each save and skips records owned by another role
- tell the user: "handoff.md written. Replay it when alucidmem is ready: `/asdd-skill from-grill <plan-slug>`"

### Manual replay (no asdd-skill needed)
```bash
f=.grill/plans/<plan-slug>/handoff.md; d=$(mktemp -d)
awk -v d="$d" '/^--- save /{n++; print > (d "/" n ".hdr"); next} n{print > (d "/" n ".body")}' "$f"
for h in "$d"/*.hdr; do
  read -r _ _ t k o s _ < "$h"
  t=${t#type=}; k=${k#topic=}; o=${o#owner=}; s=${s#scope=}
  cur=$(alucidmem get "$k" 2>/dev/null | sed -n '1s/.* owner=\([^ ]*\).*/\1/p' || true)
  if [ -n "$cur" ] && [ "$cur" != "$o" ]; then echo "SKIP $k owned by $cur"; continue; fi
  alucidmem save --type "$t" --topic "$k" --owner "$o" --scope "$s" < "${h%.hdr}.body"
done
```
After a manual replay, set `handoff: handed` in the replayed epic files by hand (or ask the agent).

## Idempotency
- same topic -> update. Running handoff twice gives the same records
- after an `update` that changed an epic, only epics with `handoff: pending` are re-saved by default. Listing `epic-NNN...` forces specific ones. Plan, glossary, and ADR records are always refreshed
- alucidmem `gc` can archive stale `feature` records after 2x `stale_days`. Re-run handoff or `alucidmem touch <key>` to refresh

## Full example
Plan `garage-inventory`, light depth, 2 epics, 1 term, 1 ADR. Below is the MODE file output (`handoff.md`). MODE records saves the same blocks with the CLI.
```
# handoff garage-inventory 2026-12-11 skill_version=0.2.0
--- save type=glossary topic=term/work-order owner=agrill scope=project ---
plan: garage-inventory
work-order: one repair job for one vehicle; has parts used and labor lines (source: discovery q2)

--- save type=adr topic=grill/garage-inventory-adr-001-offline-first owner=agrill scope=project ---
plan: garage-inventory
adr: 001
decision: app works offline; sync is out of scope for v1
context: workshop has weak wifi
why: stock counts must never block on network
alternatives: [cloud-only, offline-first with sync]
irreversible-because: storage model differs between offline and cloud-only
epics: [garage-inventory-001-stock-view]

--- save type=feature topic=epic/garage-inventory-001-stock-view owner=agrill scope=project ---
plan: garage-inventory
epic: 001-stock-view
goal: mechanic adds parts and sees current stock per part
scope_in: [add part, edit quantity, list stock]
scope_out: [suppliers, purchase orders, multi-user]
impact: mvp
size_hint: normal
budget_hint: rounds=4 tok=150k
priority: P0
deps: [prereq:base-setup]
touches: [area:storage, area:ui-list, shared:part-model]
eval: add 3 parts, change one quantity, restart app, list shows the same 3 parts with the new quantity
open_questions:
 - tech: which local storage engine fits a single-device app
 - product: do parts need photos or only name, code, and quantity
glossary: [work-order]
adrs: [grill/garage-inventory-adr-001-offline-first]

--- save type=feature topic=epic/garage-inventory-002-low-stock-alerts owner=agrill scope=project ---
plan: garage-inventory
epic: 002-low-stock-alerts
goal: mechanic sees which parts are below a minimum quantity
scope_in: [minimum per part, low-stock list]
scope_out: [push notifications, email]
impact: mvp
size_hint: trivial
budget_hint: rounds=1 tok=30k
priority: P1
deps: [garage-inventory-001-stock-view]
touches: [area:ui-list, shared:part-model]
eval: set minimum 5 on a part with quantity 3, the low-stock list shows that part
open_questions:
 - product: should the list also show parts at exactly the minimum
 - tech: is the minimum stored per part or per category
glossary: []
adrs: []

--- save type=feature topic=plan/garage-inventory owner=agrill scope=project ---
plan: garage-inventory
title: Garage inventory app
vision: single-device app so a mechanic tracks parts stock in the workshop
impact: mvp
depth: light
size: small
group: none
order: none
siblings: []
epic_order: [garage-inventory-001-stock-view, garage-inventory-002-low-stock-alerts]
prerequisites: [base-setup]
epics: 2/2
skill_version: 0.2.0
```
The same save in MODE records, for the first epic:
```bash
alucidmem get epic/garage-inventory-001-stock-view   # exit 1: not found, so save
alucidmem save --type feature --topic epic/garage-inventory-001-stock-view --owner agrill --scope project <<'EOF'
plan: garage-inventory
epic: 001-stock-view
goal: mechanic adds parts and sees current stock per part
...rest of the epic body as above...
EOF
# SAVED id=feature-20261211-9f2e42 type=feature topic=epic/garage-inventory-001-stock-view status=active tok=118
```

## Read side (asdd-skill does this, not agrill)
`alucidmem pack --role planner --query "<plan-slug>"`, `alucidmem search <plan-slug> --type feature`, `alucidmem get epic/<epic-slug>`. The planner role receives rule, guardrail, glossary, feature, adr, reference.
