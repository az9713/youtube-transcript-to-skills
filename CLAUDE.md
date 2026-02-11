# Claude Code 50 Tips — Skills Project

## What
A curated set of Claude Code skills distilled from John Kim's "50 Claude Code Tips from 6 Months of Daily Use." Each skill encodes a reusable workflow that improves Claude Code effectiveness.

## Domain
- Platform: Claude Code CLI
- Skills format: SKILL.md files in `.claude/skills/<name>/`
- Session persistence: `.claude/sessions/` for session save/load
- Hooks: `.claude/settings.json` under `hooks` key
- Plans: `.claude/plans/` for feature plans

## Structure
```
.claude/
  skills/                        — 28 total: 10 custom (real dirs) + 18 community (symlinks)
    claude-md-doctor/SKILL.md    — [custom] Audit & improve CLAUDE.md files
    setup-validation/SKILL.md    — [custom] Configure build/test/lint loop
    plan-feature/SKILL.md        — [custom] Plan before coding
    session-save/SKILL.md        — [custom] Save session progress
    session-load/SKILL.md        — [custom] Restore session context
    create-skill-from-workflow/  — [custom] Turn workflows into skills
    spawn-investigator/SKILL.md  — [custom] Isolated codebase investigation
    setup-hooks/SKILL.md         — [custom] Configure Claude Code hooks
    setup-mcp/SKILL.md           — [custom] Find & install MCP servers
    explore-plugins/SKILL.md     — [custom] Discover & install plugins
    frontend-design/             — [symlink -> .agents/skills/] community skill
    skill-creator/               — [symlink -> .agents/skills/] community skill
    ...16 more community symlinks
  sessions/                      — Saved session files
  plans/                         — Feature plans
.agents/
  skills/                        — 18 community skills (canonical files, installed by skills.sh)
.cursor/, .cline/, etc.          — 18 community symlinks each (for other AI tools)
```

### Why .claude/skills/ has 28 but .cursor/skills/ has 18
`npx skills add` installs community skills as real files in `.agents/skills/` and creates
symlinks into every supported tool directory. `.claude/skills/` has 28 because it also
contains our 10 custom skills (real directories). All other tool directories only contain
the 18 community symlinks. Only the 10 custom skill directories are committed to git;
community symlinks are gitignored and can be reinstalled with:
`npx skills add anthropics/skills --yes && npx skills add vercel-labs/skills --yes`

## Critical Rules
- Never modify a skill's frontmatter `name` field without updating all references
- Skills with `disable-model-invocation: true` must only be invoked by the user
- The `spawn-investigator` skill runs in a forked context — do not expect it to modify files
- Session files in `.claude/sessions/` are append-only; don't modify past sessions
