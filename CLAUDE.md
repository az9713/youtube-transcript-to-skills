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
  skills/
    claude-md-doctor/SKILL.md    — Audit & improve CLAUDE.md files
    setup-validation/SKILL.md    — Configure build/test/lint loop
    plan-feature/SKILL.md        — Plan before coding
    session-save/SKILL.md        — Save session progress
    session-load/SKILL.md        — Restore session context
    create-skill-from-workflow/  — Turn workflows into skills
    spawn-investigator/SKILL.md  — Isolated codebase investigation
    setup-hooks/SKILL.md         — Configure Claude Code hooks
    setup-mcp/SKILL.md           — Find & install MCP servers
    explore-plugins/SKILL.md     — Discover & install plugins
    youtube-transcript-to-skill/ — Meta-skill: convert AI workflow transcripts to skills
      SKILL.md                   — The 8-step extraction procedure
      selection-criteria.md      — G/V/E evaluation framework reference
  sessions/                      — Saved session files
  plans/                         — Feature plans
```

## Critical Rules
- Never modify a skill's frontmatter `name` field without updating all references
- Skills with `disable-model-invocation: true` must only be invoked by the user
- The `spawn-investigator` skill runs in a forked context — do not expect it to modify files
- Session files in `.claude/sessions/` are append-only; don't modify past sessions
