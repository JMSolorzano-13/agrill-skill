# agrill-skill — Adaptive Grill Me

agrill-skill turns an idea into a master plan. It asks you questions until the plan has no gaps that matter. The depth of the interview depends on how much the work is worth.

It works as a Principal Solutions Architect and a Senior Product Manager at the same time. It writes no code. It writes no deep specs. It works alone, or it hands its result to [asdd-skill](https://github.com/JMSolorzano-13/asdd-skill) through [alucidmem](https://github.com/JMSolorzano-13/alucidmem).

## Contents

1. [What it is](#what-it-is)
2. [Why it exists](#why-it-exists)
3. [Install](#install)
4. [Concepts](#concepts)
5. [Depth table](#depth-table)
6. [Command reference](#command-reference)
7. [Filesystem layout](#filesystem-layout)
8. [The interview cycle](#the-interview-cycle)
9. [Worked examples](#worked-examples)
10. [How it relates to asdd-skill and alucidmem](#how-it-relates-to-asdd-skill-and-alucidmem)
11. [FAQ](#faq)
12. [Troubleshooting](#troubleshooting)
13. [Repository layout](#repository-layout)
14. [Author and license](#author-and-license)

## What it is

agrill-skill is a skill for AI coding agents. It runs in Claude Code, Cursor, and any tool that reads `SKILL.md` skills.

You give it one of these inputs:

- a short idea, in one sentence
- one or more documents
- an existing codebase where you want to plan a change

It gives you back a plan in a folder named `.grill/`. The plan has:

- one readable document, `plan.md`, with a diagram and a table of epics
- one file per epic, with goals, risks, open questions, and a way to check the result
- a glossary and a list of decisions, written while you talk
- a state file, so you can pause and resume

An epic is one slice of value that you can see working. A plan has between one and many epics.

agrill-skill has four hard limits:

- It asks one or two questions at a time.
- It never writes code.
- It never writes deep specs.
- It never invents an answer. It asks.

## Why it exists

| The pain | What agrill-skill does |
|----------|------------------------|
| The AI starts to code before you know what you want. | It maps what you need. It does not solve it. |
| A small proof of concept gets a heavy interview. | The depth adapts to the impact you state. |
| A production system gets a light interview. | High impact means deep and uncapped questions. |
| You have five half-ideas for one project. | `.grill/plans/` keeps each plan apart. |
| Agreement vanishes when the chat ends. | The glossary and decisions are written when they resolve. |
| The AI assumed something you never said. | Every gap becomes a question. |
| Epics only fit the engineers, or only the product people. | Every epic gets a full Architect pass and a full PM pass. |
| The plan and the real work drift apart. | `update` compares the plan with what was built. |
| The next skill starts from zero. | `handoff` saves epics, terms, and decisions as records. |

## Install

Requirements: none. agrill-skill needs no program besides your agent. `alucidmem` is optional.

### With the skills CLI

```bash
npx skills add JMSolorzano-13/agrill-skill -g -y
```

The skill is now available to your agents on this machine.

Other options:

```bash
# Full URL
npx skills add https://github.com/JMSolorzano-13/agrill-skill

# One tool only
npx skills add JMSolorzano-13/agrill-skill -g -y -a cursor
npx skills add JMSolorzano-13/agrill-skill -g -y -a claude-code
```

### Manual install with symlinks

Clone the repository once. Link it into each tool.

```bash
git clone https://github.com/JMSolorzano-13/agrill-skill.git ~/skills/agrill-skill
mkdir -p ~/.claude/skills ~/.cursor/skills
ln -s ~/skills/agrill-skill ~/.claude/skills/agrill-skill
ln -s ~/skills/agrill-skill ~/.cursor/skills/agrill-skill
```

The repository root is the skill. `SKILL.md` sits at the root. To update, run `git pull` in `~/skills/agrill-skill`.

### Start

```bash
/agrill-skill new "quiero una app para llevar el inventario de mi taller"
/agrill-skill list
/agrill-skill resume <plan-slug>
```

### Optional: alucidmem

Install [alucidmem](https://github.com/JMSolorzano-13/alucidmem) when you want to hand plans to asdd-skill as records. See its README for the install steps. Version 0.2.0 or newer is the target. The commands that agrill-skill calls (`save`, `get`, `search`, `epics`, `pack`) also exist in 0.1.0.

## Concepts

| Term | Meaning |
|------|---------|
| Plan | One interview result. It lives in `.grill/plans/<plan-slug>/`. It has two states: `draft` and `closed`. |
| Epic | One slice of value. It has a goal, a scope, an impact, a size hint, and a priority. It also lists dependencies, touched areas, and a check. |
| Impact | The value of what you plan. One of `poc`, `mvp`, `client-small`, `client-large`, `prod`, `strategic`. The skill asks for it in the first exchange. |
| Caution | An optional feeling: `low`, `normal`, or `high`. High caution raises the depth by one level. |
| Depth | How deep the interview goes. One of `light`, `standard`, `deep`. The skill derives it from the impact. |
| Open question | A question that the interview does not answer. It is work for the next skill. Every epic lists its open questions. |
| Glossary and ADR | A glossary entry fixes the meaning of a term. An ADR records a decision that is hard to reverse. Both are written when they resolve. |
| Handoff | The step that saves epics, terms, and decisions for asdd-skill. Each epic has `handoff: pending` or `handoff: handed`. |
| Record | One unit of memory in alucidmem. A handoff writes records with the owner `agrill`. |
| Budget hint | A proposed effort for an epic, as `rounds=<n> tok=<k>k`. It is only advice. The asdd-skill director sets the final budget. |

### The impact values

| Value | Meaning |
|-------|---------|
| `poc` | A test of an idea. You may throw it away. |
| `mvp` | The smallest useful version for a few users. |
| `client-small` | Work for a small client. Some risk is acceptable. |
| `client-large` | Work for a large client. Failures cost money or trust. |
| `prod` | A system that runs in production. |
| `strategic` | Work that the whole business depends on. |

The question is in your language. The values stay in English.

## Depth table

| Aspect | light | standard | deep |
|--------|-------|----------|------|
| Impact values | `poc`, `mvp` | `client-small` | `prod`, `client-large`, `strategic` |
| Discovery | About 1 to 2 rounds | Until scope, audience, constraints, and success are clear. Soft cap of about 4 rounds. | No cap |
| Epics | 1 to 4 | Soft cap of about 8 | No cap |
| Epic detail | Both lenses, full pass | Both lenses, full pass | Both lenses, full pass |
| Open questions per lens | At most 3 | At most 5 | No cap |
| "No gaps" means | No gap blocks the first epic. No gap touches security or data. | No gap affects the scope, security, data, or integrations of any epic. | No gap at all. |
| Gaps that may remain | They become open questions on the epic. | They become open questions on the epic. | None. |

Rules for depth:

- Depth can go up during the interview. It never goes down unless you confirm it.
- High caution raises the depth by one level.
- An epic can have a higher impact than the plan. That epic gets the deeper pass.
- An old plan without an impact is treated as `standard` until you give an impact.
- In every depth, security, personal data, and money are never left open in silence.

### The shortcut

You can say: "acepto todas las recomendaciones de esta ronda". In English: "accept all recommendations for this round".

- The skill treats each recommendation of the current turn as your answer.
- It logs each one as a decision.
- Items about security, data, or money come back as one line. You must say yes to each.
- The shortcut is valid for one turn only.

## Command reference

| Command | What it does |
|---------|--------------|
| `/agrill-skill new "<idea>"` | Start a new plan. The idea is optional. |
| `/agrill-skill resume <plan-slug>` | Continue an interview from `state.md`. |
| `/agrill-skill update <plan-slug>` | Compare the plan with the real progress. Reopen a short interview for changes. |
| `/agrill-skill handoff <plan-slug> [epic-NNN...]` | Save epics, terms, and decisions for asdd-skill. |
| `/agrill-skill list` | Show every plan of this project. |
| `/agrill-skill close <plan-slug>` | Move a plan from `draft` to `closed`. You must confirm. |

Notes:

- With no command, the skill asks what you want to do.
- A plan never closes by itself.
- `update` never overwrites in silence. It asks first.
- `handoff` without epic numbers hands off every detailed epic that is not yet handed.

## Filesystem layout

```
.grill/
├── index.md                          version header and catalog of plans
└── plans/
    └── <plan-slug>/
        ├── plan.md                   the only human file; your language
        ├── epics/
        │   └── epic-NNN-<name>.md    one file per epic; English shorthand
        ├── glossary.md               English shorthand; written live
        ├── decisions/
        │   └── ADR-NNN-<slug>.md     English shorthand; written live
        ├── state.md                  pause and resume
        ├── handoff.md                only when alucidmem was not available
        └── sources/                  copies and notes of inputs
```

The index looks like this:

```markdown
# .grill/ — Plan Index
version: 0.1.0

| slug | title | status | entry_type | impact | depth | handoff | created | last_updated |
|------|-------|--------|------------|--------|-------|---------|---------|--------------|
| garage-inventory | Garage inventory app | draft | phrase | mvp | light | none | 2026-12-11 | 2026-12-11 |
```

### Language rules

- You talk with the skill in your language.
- Every saved file is in English, except `plan.md`.
- `plan.md` is in the language of the interview. It uses short, plain sentences.
- The other files are short notes for agents. They save tokens.
- No file ever holds a password, a key, or a token.

### An epic file

```
epic: 001
plan: garage-inventory
name: stock-view
status: detailed
handoff: pending

goal: mechanic adds parts and sees current stock per part
delivery-rationale: first usable slice; user sees real stock end to end
scope_in: [add part, edit quantity, list stock]
scope_out: [suppliers, purchase orders, multi-user]

impact: mvp
size_hint: normal
budget_hint: rounds=4 tok=150k
priority: P0
deps: [prereq:base-setup]
touches: [area:storage, area:ui-list, shared:part-model]
eval: add 3 parts, change one quantity, restart app, list shows the same 3 parts with the new quantity

tech:
  facts: [single device, workshop wifi is weak]
  open-qs:
    1. which local storage engine fits a single-device app
product:
  facts: [one mechanic, owner is the only user]
  open-qs:
    1. do parts need photos or only name, code, and quantity

adrs: [ADR-001]
glossary-refs: [work-order]
observed: none
```

## The interview cycle

```mermaid
flowchart TD
  A[Entry: phrase, document, or codebase] --> B[First exchange: objective, result, impact]
  B --> C{Depth}
  C -->|poc, mvp| L[light]
  C -->|client-small| S[standard]
  C -->|prod, client-large, strategic| D[deep]
  L --> E[Discovery: 1-2 questions per turn]
  S --> E
  D --> E
  E --> F[Segmentation: propose epics]
  F --> G{You approve the list?}
  G -->|adjust| F
  G -->|yes| H[Epic detail: Architect pass and PM pass]
  H --> I[Close-out: plan.md, draft status]
  I --> J{Hand off to asdd-skill?}
  J -->|yes| K[handoff: records or handoff.md]
  J -->|later| M[Plan stays draft]
  K --> M
  M --> N[update after real progress]
  N --> E
```

The phases:

1. **Entry.** The skill reads every source first. Then it asks one line: the objective, the expected result, and the impact.
2. **Discovery.** It asks one or two questions per turn. Each question has a recommendation. It writes terms and decisions as they resolve.
3. **Segmentation.** It proposes epics as partial functional deliveries. It checks that the epics cover everything you confirmed. You approve or adjust.
4. **Epic detail.** For each epic, it makes a full Architect pass and a full PM pass. It lists open questions. It does not answer them.
5. **Close-out.** It writes `plan.md`. The plan stays `draft`. It offers the handoff.

Every question has the same shape:

```
Q: <question>
   Recommendation: <answer> — <reason from what the skill read or confirmed>
```

You accept it, change it, or ask for options. The labels appear in your language.

At the end of every turn, the skill states the phase, the depth, what resolved, and what comes next.

## Worked examples

### (a) New project from a one-line idea

You type:

```
/agrill-skill new "quiero una app para llevar el inventario de mi taller mecánico"
```

The skill reads the phrase. It has no document and no code to read. It asks the first exchange:

```
P: ¿Cuál es el objetivo central y el resultado esperado, y qué impacto tiene:
   poc | mvp | client-small | client-large | prod | strategic (cautela opcional: low | normal | high)?
   Recomendación: objetivo = que el mecánico registre refacciones y vea el stock
   actual sin papel; impacto = mvp, porque es una herramienta interna de un solo
   taller; cautela = normal.
Fase: entrada. Profundidad: pendiente. Siguiente: alcance.
```

You answer:

```
mvp, normal. Es solo para mi taller.
```

The skill sets the depth and goes on:

```
Profundidad: light (mvp). Plan: garage-inventory.
P: ¿Usa la app un solo dispositivo, o varios mecánicos la usan a la vez?
   Recomendación: un solo dispositivo en la v1 — el wifi del taller es débil y
   varios usuarios agregan sincronización, que no es parte del objetivo.
Fase: discovery. Profundidad: light. Resuelto: objetivo e impacto. Siguiente: conectividad.
```

You can speed up the next round:

```
acepto todas las recomendaciones de esta ronda
```

The skill logs the accepted answers as decisions. It writes the glossary and the ADR at once. Two rounds later, it proposes epics:

```
Épicas propuestas (cobertura: todo lo confirmado está mapeado):
  001 stock-view        P0  impacto mvp  tamaño normal  eval: agregar 3 refacciones, reiniciar, ver el mismo stock
  002 low-stock-alerts  P1  impacto mvp  tamaño trivial  deps: 001
¿Apruebas la lista o ajustamos?
```

Files produced:

```
.grill/
├── index.md                             1 row, status draft, impact mvp, depth light, handoff none
└── plans/garage-inventory/
    ├── plan.md                          vision, flowchart, epics table, handoff block (in Spanish)
    ├── epics/epic-001-stock-view.md
    ├── epics/epic-002-low-stock-alerts.md
    ├── glossary.md                      work-order, part, minimum-stock
    ├── decisions/ADR-001-offline-first.md
    └── state.md                         phase close-out, accepted-defaults, handoff none
```

At the end, the skill offers: "Quieres pasar este plan a asdd-skill ahora?"

### (b) New plan from an existing document

You type:

```
/agrill-skill new "plan para el portal de clientes, el PRD está en docs/prd-portal.md"
```

The skill reads `docs/prd-portal.md` in full first. Then it:

- copies a short English summary to `sources/prd-portal.md`
- files the objective, the scope, and the constraints from the PRD as facts
- writes terms from the PRD into `glossary.md`, marked `source: doc`
- asks only about gaps and contradictions

The first exchange confirms what the document says and asks the impact:

```
P: El PRD define el objetivo (portal para que clientes vean sus facturas) y el
   resultado (reducir llamadas de soporte). ¿Qué impacto tiene: poc | mvp |
   client-small | client-large | prod | strategic?
   Recomendación: client-large — el PRD menciona 40 clientes corporativos y SLA.
```

Next questions point at the gap:

```
P: El PRD dice "acceso seguro" pero no define cómo se autentican los clientes. ¿Cómo lo resolvemos?
   Recomendación: SSO del cliente si ya lo tienen; si no, cuenta propia con MFA.
```

Result: a `deep` plan. Every epic gets a full pass. Epics list `risk:` open questions for security and data.

### (c) Adapt: a new feature on a project already started

The project has code. It also has `.alucidmem/` or `.sdd-skill/`. You type:

```
/agrill-skill new "agregar exportación de facturas a CSV"
```

The skill does not ask what it can read. It inspects the repository. With `.alucidmem/`, it runs:

```bash
alucidmem pack --role planner --query "factura exportar csv" --budget 1500
alucidmem search factura csv --limit 5
alucidmem epics
```

A pack looks like this:

```
PACK role=planner project=billing budget=1500
[adr-20260920-1a2b3c adr/storage v=2026-09-20] adr
ADR-001 storage: postgres, money as integer cents.
[feature-20261002-4d5e6f spec/invoice-list v=2026-10-02] feature
spec for invoice list: filters by date, status, client
END used=412 budget=1500 dropped=0 items=2
```

With `.sdd-skill/` and no `.alucidmem/`, the skill reads `.sdd-skill/context_ai.md` and the baseline files. It uses them as read-only facts.

The skill states what exists: "El proyecto ya lista facturas con filtros y guarda dinero en centavos." Then it asks about the change only:

```
P: ¿El CSV exporta lo que ve el usuario con sus filtros, o todas las facturas?
   Recomendación: lo filtrado — la lista ya tiene filtros y el usuario espera el mismo resultado.
Fase: discovery. Profundidad: standard. Resuelto: contexto del proyecto. Siguiente: formato del archivo.
```

Details of the adapt case:

- The plan metadata has `linked_alucidmem: .alucidmem/`.
- Epic `touches` use real modules from the code, for example `src/billing/invoices` and `shared:invoice-model`.
- Existing behavior that must not break becomes an input for the `eval` line.
- The skill never writes into `.alucidmem/` or `.sdd-skill/` during the interview.

### (d) Resume

You list the plans:

```
/agrill-skill list
```

```
| slug | title | status | entry_type | impact | depth | handoff | created | last_updated |
|------|-------|--------|------------|--------|-------|---------|---------|--------------|
| garage-inventory | Garage inventory app | draft | phrase | mvp | light | none | 2026-12-11 | 2026-12-11 |
```

You continue:

```
/agrill-skill resume garage-inventory
```

The skill reads `state.md`. It does not read the old chat. A state file looks like this:

```
plan: garage-inventory
skill_version: 0.1.0
phase: epic-detail
depth: light
impact: mvp
caution: normal
handoff: none
epic-in-progress: epic-002
updated: 2026-12-11T20:10:00

last-question: do alerts need a push message or only a list? rec: only a list
pending: [eval:epic-002]
resolved-summary: [offline-first, single device, 2 epics approved]
accepted-defaults: [discovery round 2]
```

The skill continues at the exact question. It also asks for anything flagged in `pending`.

### (e) Update after asdd-skill progress

asdd-skill built epic 001. You run:

```
/agrill-skill update garage-inventory
```

The skill reads the real progress. With `.alucidmem/`, it runs:

```bash
alucidmem epics
alucidmem search garage-inventory --type feature
alucidmem get epic/garage-inventory-001-stock-view
alucidmem search garage-inventory --type adr
```

A reply of `alucidmem epics` can look like this:

```
EPIC garage-inventory-001-stock-view status=done role=tester task="Task 5 restart check" next="" updated=2026-12-12 tok=60
```

The skill maps epic 001 to `observed: done`. It then finds a change. The spec added photos to parts. The plan said no photos. It reopens a short interview about the change only:

```
P: La spec de la épica 001 agregó fotos a las refacciones. El plan las dejaba fuera. ¿Las fotos entran al alcance de la épica 002 también?
   Recomendación: no — 002 solo muestra cantidades; las fotos no cambian la alerta de stock mínimo.
Fase: update. Resuelto: 001 observada como done. Siguiente: confirmar alcance de 002.
```

Then the skill updates `plan.md`, the epic files, and the glossary. Epic 001 had `handoff: handed` and its scope changed. So it now has `handoff: pending`. The skill offers a new handoff.

With `.sdd-skill/` or `.gamedev/`, the skill reads their state and spec files. It reads them only. It never writes there.

### (f) Handoff to asdd-skill

You run:

```
/agrill-skill handoff garage-inventory
```

The skill checks the epics. Each needs impact, size hint, budget hint, priority, dependencies, touched areas, and an `eval`. It asks for missing values. It never invents them.

**With alucidmem.** The skill needs `alucidmem` in your path and a `.alucidmem/` folder in the project. For each record, it first checks the owner:

```bash
alucidmem get epic/garage-inventory-001-stock-view
```

If the record does not exist, the command exits with code 1. Then the skill saves it:

```bash
alucidmem save --type feature --topic epic/garage-inventory-001-stock-view --owner agrill --scope project <<'EOF'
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
EOF
```

Expected reply:

```
SAVED id=feature-20261211-9f2e42 type=feature topic=epic/garage-inventory-001-stock-view status=active tok=118
```

The skill saves the other records the same way:

```bash
alucidmem save --type feature --topic plan/garage-inventory --owner agrill --scope project <<'EOF'
plan: garage-inventory
title: Garage inventory app
vision: single-device app so a mechanic tracks parts stock in the workshop
impact: mvp
depth: light
epic_order: [garage-inventory-001-stock-view, garage-inventory-002-low-stock-alerts]
prerequisites: [base-setup]
epics: 2/2
skill_version: 0.1.0
EOF

alucidmem save --type glossary --topic term/work-order --owner agrill --scope project <<'EOF'
plan: garage-inventory
work-order: one repair job for one vehicle; has parts used and labor lines (source: discovery q2)
EOF

alucidmem save --type adr --topic grill/garage-inventory-adr-001-offline-first --owner agrill --scope project <<'EOF'
plan: garage-inventory
adr: 001
decision: app works offline; sync is out of scope for v1
context: workshop has weak wifi
why: stock counts must never block on network
alternatives: [cloud-only, offline-first with sync]
irreversible-because: storage model differs between offline and cloud-only
epics: [garage-inventory-001-stock-view]
EOF
```

An MCP client can call `mem_save` with the same arguments.

Rules of the handoff:

- Saving the same topic again updates the record. You can run the handoff twice.
- If a record exists and another role owns it, the skill does not overwrite it. It asks you. If you agree, it saves the new version under the topic `<topic>-agrill` with `--supersedes <old-id>`.
- A secret in a body makes alucidmem refuse the save. The skill removes the secret and saves again.
- Each saved epic gets `handoff: handed` in its file.

Check the result:

```bash
alucidmem search garage-inventory --type feature
alucidmem get epic/garage-inventory-001-stock-view
```

**Without alucidmem.** The skill writes `.grill/plans/garage-inventory/handoff.md`. Each record is one block:

```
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
```

Later, you install alucidmem and run `alucidmem init` in the project. Then asdd-skill replays the file:

```
/asdd-skill from-grill garage-inventory
```

You can also replay it yourself. The script below checks the owner before each save:

```bash
f=.grill/plans/garage-inventory/handoff.md; d=$(mktemp -d)
awk -v d="$d" '/^--- save /{n++; print > (d "/" n ".hdr"); next} n{print > (d "/" n ".body")}' "$f"
for h in "$d"/*.hdr; do
  read -r _ _ t k o s _ < "$h"
  t=${t#type=}; k=${k#topic=}; o=${o#owner=}; s=${s#scope=}
  cur=$(alucidmem get "$k" 2>/dev/null | sed -n '1s/.* owner=\([^ ]*\).*/\1/p' || true)
  if [ -n "$cur" ] && [ "$cur" != "$o" ]; then echo "SKIP $k owned by $cur"; continue; fi
  alucidmem save --type "$t" --topic "$k" --owner "$o" --scope "$s" < "${h%.hdr}.body"
done
```

The full format and a full example are in `references/handoff.md`.

## How it relates to asdd-skill and alucidmem

| Pair | Link |
|------|------|
| agrill-skill and asdd-skill | The link is a structured handoff. agrill works without asdd. asdd works without agrill. |
| agrill-skill and alucidmem | alucidmem is optional. With it, the handoff writes records. Without it, the handoff writes a file. |
| asdd-skill and alucidmem | asdd-skill needs alucidmem. |

What each part owns:

- agrill-skill owns the question "what do we build, and in which slices?".
- asdd-skill owns the question "how do we build one slice, with which budget?".
- alucidmem holds the memory between them.

The budget works in two steps. agrill-skill proposes a `budget_hint` for each epic. The asdd-skill director sets the final budget.

The `touches` field helps asdd-skill. It uses the field to check which epics can run in parallel.

Links:

- [alucidmem](https://github.com/JMSolorzano-13/alucidmem)
- [asdd-skill](https://github.com/JMSolorzano-13/asdd-skill)

## FAQ

**Do I need asdd-skill?**
No. A plan is useful alone. You can build from it with any method.

**Do I need alucidmem?**
No. Without it, the handoff writes `handoff.md`. You can replay that file later.

**Why does the first question ask for the impact?**
The impact sets the depth. A proof of concept does not need the same rigor as a production system.

**Can the depth go down?**
Only if you confirm it. The skill never lowers the depth in silence.

**What if I do not know the impact?**
The skill recommends one value and asks once more. If you still do not know, the plan uses `standard` depth and asks again at the epic list.

**Is a light interview a shallow one?**
No. It has fewer rounds and fewer open questions. Every epic still gets both lenses. Security and data gaps are never left open.

**Does the skill write code?**
Never. If you push a solution, the skill logs it as an open question.

**Which language do I use?**
Your own. The skill answers in it. Saved files are in English, except `plan.md`.

**Can one project have several plans?**
Yes. Each plan has its own folder. The index lists them all.

**How do I know a plan is done?**
You decide. Run `/agrill-skill close <plan-slug>`. A plan never closes by itself.

**What does `observed` mean in an epic file?**
`update` writes it. It says what happened to the epic in the real project: `none`, `in-progress`, `done`, or `dropped`.

**Can I edit the files by hand?**
Yes. They are plain text. Keep the field names. The skill reads them on the next command.

**What about plans from the older grill-skill?**
They stay valid. Missing fields get defaults. Missing impact means `standard` depth. Missing `eval` becomes a question at the next resume.

**Are secrets safe?**
The skill never writes secrets to `.grill/` or to records. If you paste a secret, the skill leaves it out and tells you.

## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| The skill does not start. | Check that `SKILL.md` is reachable at `~/.claude/skills/agrill-skill/` or `~/.cursor/skills/agrill-skill/`. Reinstall. |
| `/agrill-skill` is unknown. | Restart the agent after installing. Check the link with `ls -l ~/.claude/skills`. |
| You see a notice about the plan format. | The project was written by another skill version. New fields are optional. Nothing to do. |
| `handoff` wrote `handoff.md` and no records. | `alucidmem` is not in your path, or `.alucidmem/` does not exist. Run `command -v alucidmem`. Run `alucidmem init`. Then replay. |
| alucidmem answers `secret detected`. | A body has a secret. Remove it. Run the handoff again. |
| A record has another owner. | The skill asks to supersede it. Say no to keep the other role's record. |
| `alucidmem get` exits with code 1. | The record does not exist yet. This is normal before the first handoff. |
| The skill asks the same impact again. | The plan has no impact (an old plan). Answer once. The skill saves it. |
| Plan and real work differ. | Run `/agrill-skill update <plan-slug>`. |
| An epic is `pending` and not handed. | The skill hands off only detailed epics. Finish the epic detail first, or confirm. |
| The flowchart does not render. | Your viewer lacks Mermaid support. Open `plan.md` in a Mermaid-aware viewer. |

## Repository layout

```
agrill-skill/
├── SKILL.md                          router and rules; entry point for the skills CLI
├── README.md                         this file
├── DEV_LOG.md                        change history
├── TECH_STACK.md                     requirements and commands
├── ARCHITECTURE_ADR.md               design decisions
├── LICENSE
├── .gitignore
└── references/
    ├── methodology.md                the 11 interview rules
    ├── adaptive-depth.md             impact, depth, caps, shortcut
    ├── entry-points.md               phrase, document, codebase
    ├── epic-segmentation.md          how to split a plan into epics
    ├── handoff.md                    record format, fallback file, replay
    ├── versioning.md                 versions, notice, defaults
    ├── filesystem.md                 .grill/ layout and slug rules
    ├── prompts/
    │   └── interviewer.agent         the single agent prompt
    └── templates/
        ├── index.md   plan.md   epic.md
        └── glossary.md   decisions.md   state.md
```

## Author and license

Juan Manuel Solorzano — [GitHub @JMSolorzano-13](https://github.com/JMSolorzano-13)

MIT. See [LICENSE](LICENSE).
