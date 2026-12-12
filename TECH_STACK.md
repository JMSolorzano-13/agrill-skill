# TECH_STACK

## Infrastructure
- Pure skill: Markdown + one agent prompt (`references/prompts/interviewer.agent`). No server, no build, no runtime.
- Repo root = skill root (`SKILL.md`). Remote: https://github.com/JMSolorzano-13/agrill-skill (branch main)
- Project data: `.grill/` (plans) in the user's project. Optional: `.alucidmem/` records written by `handoff`

## Requirements
- Mandatory: none (an agent that reads `SKILL.md` skills)
- Optional: `alucidmem` >= 0.2.0 (target contract). Commands used by agrill: `save`, `get`, `search`, `epics`, `pack`. Verified on 0.1.0-dev on 2026-12-11
- Optional: `asdd-skill` (consumer of the handoff: `from-grill`)
- Read-only legacy sources when present: `.sdd-skill/`, `.gamedev/`

## Supported tools
- Claude Code (`~/.claude/skills/`), Cursor (`~/.cursor/skills/`), any tool supported by the skills CLI
- alucidmem access by CLI (shell) or MCP (`mem_save` equivalent)

## Authentication
- None. No network calls. No credentials in any file or record (alucidmem also refuses detected secrets)

## Database
- None. Files are the state: `.grill/index.md` (header `version:`), per-plan `state.md`

## Common Commands
```bash
npx skills add JMSolorzano-13/agrill-skill -g -y        # install
/agrill-skill new "<idea>" | resume <slug> | update <slug> | handoff <slug> [epic-NNN...] | list | close <slug>
alucidmem save --type feature --topic epic/<epic-slug> --owner agrill --scope project <<'EOF' ... EOF
alucidmem get <topic>                                   # ownership check before save
alucidmem pack --role planner --query "<idea words>"    # adapt scenario
alucidmem epics | search <words> [--type T]              # update scenario
```

## Versioning
- `skill_version` in SKILL.md frontmatter (0.1.0); `version:` in `.grill/index.md`. Rules: references/versioning.md
