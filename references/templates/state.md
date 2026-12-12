plan: <plan-slug>
skill_version: <semver of the skill that last wrote this file>
phase: entry-detection|sizing|queued|discovery|segmentation|epic-detail|close-out
depth: light|standard|deep
impact: poc|mvp|client-small|client-large|prod|strategic|unset
caution: low|normal|high|unset
size: small|medium|large|xlarge|unset
size_score: <0-12|unset>
est_epics: <range e.g. 4-6|unset>
budget: discovery=<rounds> epics=<cap> turns=<~T>
rounds-used: <n>
group: <group-slug|none>   # set when the idea was split into several plans
order: <N|none>
siblings: [<plan-slug>, ...]
handoff: none|partial|full
epic-in-progress: <epic-NNN|none>
updated: <YYYY-MM-DDTHH:MM:SS>

last-question: <exact text of last question + recommendation given>
pending: [<topic>, ...]  # also: eval:epic-NNN for epics missing eval
resolved-summary: [<short fragment>, ...] # not a duplicate of glossary/decisions, just enough to resume
accepted-defaults: [<round/topic accepted via "accept all recommendations">, ...]
