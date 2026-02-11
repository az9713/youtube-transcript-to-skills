# Skill Selection Criteria

Reference document for evaluating whether a tip/technique should become a Claude Code skill.

## What a Skill IS

A Skill is an on-demand workflow loaded when the user invokes it via `/skill-name`. It carries multi-step procedures, domain knowledge, or structured templates that Claude wouldn't have by default. Skills are discarded after use — they don't persist in context.

## What a Skill is NOT

- **Not an always-on rule** — that's CLAUDE.md
- **Not deterministic automation** — that's a Hook
- **Not an external service connection** — that's an MCP Server
- **Not a one-time setup** — that's documentation or a README
- **Not a UI interaction** — Claude can't press keys or click buttons for the user

## Gate Criteria (All Must Pass)

| Gate | Question | Fails If... |
|------|----------|-------------|
| **G1 — Automatable** | Can Claude execute this programmatically? | The tip requires human observation (reading thinking blocks), UI interaction (pressing keys), or visual judgment (looking at screenshots) |
| **G2 — Recurring** | Would someone invoke this more than once? | It's a one-time setup step (run `/init`, enable notifications, configure permissions) |
| **G3 — Not built-in** | Does Claude Code already have a command for this? | The tip documents `/clear`, `/model`, `/resume`, `/mcp`, `/help`, or other existing commands |
| **G4 — Best mechanism** | Is a Skill the right tool for this? | The behavior should always apply (CLAUDE.md), must run deterministically on every event (Hook), or requires persistent external connection (MCP) |

## Value Criteria (At Least One Must Pass)

| Value | Question | Example |
|-------|----------|---------|
| **V1 — Multi-step workflow** | Does it involve 2+ steps that benefit from codification? | A planning workflow with explore-plan-approve-execute phases |
| **V2 — Domain knowledge** | Does it carry knowledge Claude wouldn't have by default? | Best practices for CLAUDE.md structure, hook event types, MCP server ecosystem |
| **V3 — Error reduction** | Does it prevent a common mistake? | Forcing planning before coding prevents wasted implementation work |
| **V4 — Time savings** | Does automating it save meaningful effort each time? | Auto-detecting tech stack validation commands vs. reading docs manually |

## Exclusion Rules

Even if a tip passes gates and values, exclude it if:

| Exclusion | Condition | Redirect To |
|-----------|-----------|-------------|
| **E1** | It's a keyboard shortcut or UI interaction | Documentation / README |
| **E2** | It's a one-time setup action | Documentation / onboarding guide |
| **E3** | It's pure philosophy with no actionable steps | Blog post / CLAUDE.md preamble |
| **E4** | It should always apply without being invoked | CLAUDE.md rule |
| **E5** | It must happen deterministically every time | Hook (possibly set up via a skill) |
| **E6** | It requires external service connection | MCP Server (possibly with a skill wrapper for discovery/install) |

## Classification Categories

When evaluating tips, classify each into one of these categories:

| Category | Description | Action |
|----------|-------------|--------|
| **Skill-worthy** | Passes all gates + at least one value + no exclusions | Generate a SKILL.md |
| **UI/Shortcut** | Requires human UI interaction (E1) | Document only |
| **Built-in** | Already exists as a Claude Code command (G3) | Reference existing command |
| **One-time** | Done once per project, not recurring (G2/E2) | Setup documentation |
| **Philosophy** | Mindset/approach with no executable steps (E3) | Blog post or CLAUDE.md preamble |
| **CLAUDE.md** | Should always apply without invocation (E4) | Add as a CLAUDE.md rule |
| **Hook** | Must run deterministically on events (E5) | Configure as a Hook |
| **MCP** | Requires external service connection (E6) | Install as MCP Server |

## Grouping Heuristic

After evaluation, skill-worthy tips often cluster into natural groups:

1. **Shared domain** — Tips about the same subsystem (e.g., multiple CLAUDE.md tips -> one `claude-md-doctor` skill)
2. **Sequential workflow** — Tips that form a natural sequence (e.g., save + load session -> paired skills)
3. **Setup vs. usage** — A tip about configuring something and a tip about using it may be one skill (e.g., hooks overview + auto-format hook + block dangerous -> one `setup-hooks` skill)

Prefer fewer, more capable skills over many tiny ones. A skill with 3-6 steps is ideal. A skill with only 1 step probably belongs as a CLAUDE.md rule or inline instruction.
