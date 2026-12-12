<!-- Write this whole file in the human's interview language. Style: ASD-STE100. Max 20 words per sentence. Active voice. One idea per sentence. One term per thing. -->
<!-- Headings below are English keys. Translate them. Keep the front matter keys in English. -->

---
slug: <plan-slug>
title: <plan title>
status: draft
entry_type: <phrase|document|codebase|mixed>
impact: <poc|mvp|client-small|client-large|prod|strategic>
depth: <light|standard|deep>
size: <small|medium|large|xlarge|unset>
group: <group-slug|none>
order: <N|none>
siblings: <[plan-slug, ...]|[]>
handoff: <none|partial|full>
linked_alucidmem: <".alucidmem/" or "none">
linked_sdd_skill: <".sdd-skill/" or "none">
linked_gamedev: <".gamedev/" or "none">
created: <YYYY-MM-DD>
last_updated: <YYYY-MM-DD>
---

# <Plan Title>

## Vision

<1-2 short paragraphs. What this is. Why it exists.>

## Core objective and expected result

<Confirmed in the first exchange.>

## Impact, depth, and size

Impact: <value>. Depth: <value>. Size: <value>. <1 sentence: what this means for the interview and the delivery.>

<Only when the idea was split: list the sibling plans, their order, and the boundary between them.>

## Scope

In:
-

Out:
-

## Target audience

<Confirmed during Discovery.>

## Known constraints

<Technical, business, time, platform. Only what is known. Never invent.>

## Prerequisites and shared dependencies

<Auth, logging, base setup. These are not epics. Epics use them.>

## Delivery order

```mermaid
flowchart LR
  %% Max 12 nodes. One node per epic. Arrow = "needs first". Translate labels. Keep node ids ASCII.
  E001["001 <name>"] --> E002["002 <name>"]
  E001 --> E003["003 <name>"]
```

## Epics

| # | Epic | Goal (1 line) | Impact | Priority | Open questions | Status |
|---|------|---------------|--------|----------|----------------|--------|
| 001 | <name> | <goal> | <impact> | P0 | <N> | pending/detailed |

Each epic has a file: `epics/epic-NNN-<name>.md`.

## Vocabulary and decisions

Terms are in `glossary.md`. Decisions are in `decisions/`. The interview writes them as they resolve.

## How to hand this plan to asdd-skill

1. Run `/agrill-skill handoff <plan-slug>`. It saves the epics, terms, and decisions as records.
2. With `alucidmem`, the records go to `.alucidmem/`. Without it, they go to `.grill/plans/<plan-slug>/handoff.md`.
3. In the same project, run `/asdd-skill from-grill <plan-slug>`.
4. asdd-skill sets the final budget for each epic. The budget hint here is only advice.
5. You can skip this block. The plan stays valid without asdd-skill.

## Reconciliation notes

<Added only after `/agrill-skill update` ran. What changed. When. Why.>
