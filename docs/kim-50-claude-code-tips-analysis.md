# Transcript Analysis: 50 Claude Code Tips from 6 Months of Daily Use

**Source**: YouTube transcript (plain text)
**Author**: John Kim (Staff Software Engineer, Meta)
**Topic**: Claude Code tips and workflows from 6 months of daily use
**Tips extracted**: 50
**Skills generated**: 10 (from 19 skill-worthy tips)

---

## Extracted Tips

| # | Short Name | Description |
|---|-----------|-------------|
| 1 | Run from root directory | Launch Claude Code from project root for correct context loading |
| 2 | Run /init immediately | Auto-generate initial CLAUDE.md from codebase analysis |
| 3 | CLAUDE.md is hierarchical | Rule files cascade: project root, subdirectories, user-global |
| 4 | Keep CLAUDE.md concise | Aim for ~300 lines max; bloat degrades performance |
| 5 | Structure: What, Domain, Validation | CLAUDE.md should contain architecture, domain context, and validation commands |
| 6 | Shift+Tab toggles modes | Keyboard shortcut for plan/accept-edits mode switching |
| 7 | Escape interrupts | Press Escape to interrupt and course-correct |
| 8 | Double Escape clears input | Double-tap Escape to clear long input |
| 9 | Double Escape on empty = rewind | Double-tap Escape on empty to rewind to checkpoint |
| 10 | Screenshot and drag | Drag screenshots into Claude Code for visual context |
| 11 | Add context to screenshots | Annotate screenshots for better AI comprehension |
| 12 | /clear resets context | Clear context when switching tasks |
| 13 | /context shows token usage | Visualize and audit token consumption |
| 14 | Let auto-compaction work | Trust auto-compaction; don't manually compact |
| 15 | /model switches models | Switch between Sonnet, Opus, etc. |
| 16 | /resume recovers sessions | Recover killed or closed sessions |
| 17 | /mcp shows MCP status | View installed MCPs; be cautious of token inflation |
| 18 | /help shows all commands | Discover all slash commands |
| 19 | Git is your safety net | Use git commits as checkpoints over built-in rewind |
| 20 | Add a Critical Rules section | Never/always rules with examples, priority top-to-bottom |
| 21 | Ask Claude to update rules | Have Claude update CLAUDE.md when it makes mistakes |
| 22 | Use workflow triggers | Put build/validation commands in CLAUDE.md as trigger keywords |
| 23 | Commit CLAUDE.md to git | Share rules with team via version control |
| 24 | dangerously-skip for throwaway envs | Skip permission prompts in disposable environments only |
| 25 | Combine skip with allowlists | Pair skip with /permissions to block destructive mutations |
| 26 | Start features in Plan Mode | Plan first, iterate on plan, then execute |
| 27 | Fresh context beats bloated | Build good initial context; avoid accumulating "try this" bloat |
| 28 | Persist before ending sessions | Save progress (todos, decisions, next steps) before ending |
| 29 | Lazy load context | Load saved context on-demand, not all upfront |
| 30 | Give verification commands | Define build/test/lint loops for AI self-verification |
| 31 | Consider Opus for complex work | Use Opus when affordable; parallelize to offset speed |
| 32 | Read thinking blocks | Monitor thinking for assumptions; interrupt to course-correct |
| 33 | Four composability primitives | Skills, commands, MCPs, and hooks are composable building blocks |
| 34 | Skills = recurring workflows | Save workflows as skills by asking Claude after doing them once |
| 35 | Commands = quick shorthand | Slash commands and skills are now interchangeable |
| 36 | Never create commands manually | Always ask Claude to create/update skills |
| 37 | MCPs = external service docs | MCPs teach Claude about third-party services |
| 38 | Ask Claude to install MCPs | Let Claude handle MCP installation and config |
| 39 | Subagents = isolated context | Use subagents for parallel work without context pollution |
| 40 | Avoid instruction overload | Keep context condensed and fresh via lazy-loading |
| 41 | Run multiple instances | Juggle multiple Claude Code instances simultaneously |
| 42 | iTerm split panes | Use iTerm2 split panes for multi-instance management |
| 43 | Enable notifications | Configure notifications for when instances finish |
| 44 | Git worktrees for isolation | Clone branches for multi-instance editing of same project |
| 45 | /chrome connects browser | Use /chrome for browser automation and scraping |
| 46 | Powerful for debugging | Chrome enables navigation, forms, and UI testing |
| 47 | Hooks intercept actions | Pre/post hooks run before/after tool execution |
| 48 | Auto-format with PostToolUse | PostToolUse hooks for auto-formatting edited files |
| 49 | Block dangerous commands | PreToolUse hooks to block destructive commands |
| 50 | Explore the plugin ecosystem | Browse and install community plugin combinations |

---

## Evaluation Results

### Skill-worthy (19 tips)

| Tip | Name | Gates | Values | Target Skill |
|-----|------|-------|--------|-------------|
| 5 | Structure: What, Domain, Validation | G1-G4 pass | V1, V2, V3 | `claude-md-doctor` |
| 20 | Add a Critical Rules section | G1-G4 pass | V2, V3 | `claude-md-doctor` |
| 21 | Ask Claude to update rules | G1-G4 pass | V2, V4 | `claude-md-doctor` |
| 23 | Commit CLAUDE.md to git | G1-G4 pass | V3 | `claude-md-doctor` |
| 22 | Use workflow triggers | G1-G4 pass | V1, V2, V4 | `setup-validation` |
| 30 | Give verification commands | G1-G4 pass | V1, V2, V4 | `setup-validation` |
| 26 | Start features in Plan Mode | G1-G4 pass | V1, V3, V4 | `plan-feature` |
| 28 | Persist before ending sessions | G1-G4 pass | V1, V4 | `session-save` |
| 29 | Lazy load context | G1-G4 pass | V1, V4 | `session-load` |
| 34 | Skills = recurring workflows | G1-G4 pass | V1, V2, V4 | `create-skill-from-workflow` |
| 35 | Commands = quick shorthand | G1-G4 pass | V2 | `create-skill-from-workflow` |
| 36 | Never create commands manually | G1-G4 pass | V3 | `create-skill-from-workflow` |
| 37 | MCPs = external service docs | G1-G4 pass | V1, V2, V4 | `setup-mcp` |
| 38 | Ask Claude to install MCPs | G1-G4 pass | V4 | `setup-mcp` |
| 39 | Subagents = isolated context | G1-G4 pass | V1, V3, V4 | `spawn-investigator` |
| 47 | Hooks intercept actions | G1-G4 pass | V1, V2, V4 | `setup-hooks` |
| 48 | Auto-format with PostToolUse | G1-G4 pass (dual: also Hook E5) | V4 | `setup-hooks` |
| 49 | Block dangerous commands | G1-G4 pass (dual: also Hook E5) | V3, V4 | `setup-hooks` |
| 50 | Explore the plugin ecosystem | G1-G4 pass | V1, V4 | `explore-plugins` |

### UI/Shortcut — 7 tips (failed G1: not automatable, E1)

| Tip | Name | Failed Gate |
|-----|------|------------|
| 6 | Shift+Tab toggles modes | G1 — keyboard shortcut |
| 7 | Escape interrupts | G1 — keyboard shortcut |
| 8 | Double Escape clears input | G1 — keyboard shortcut |
| 9 | Double Escape on empty = rewind | G1 — keyboard shortcut |
| 10 | Screenshot and drag | G1 — OS interaction |
| 11 | Add context to screenshots | G1 — human annotation |
| 42 | iTerm split panes | G1 — iTerm-specific UI |

### Built-in — 7 tips (failed G3: already exists)

| Tip | Name | Built-in Command |
|-----|------|-----------------|
| 12 | /clear resets context | `/clear` |
| 13 | /context shows token usage | `/context` |
| 15 | /model switches models | `/model` |
| 16 | /resume recovers sessions | `/resume` |
| 17 | /mcp shows MCP status | `/mcp` |
| 18 | /help shows all commands | `/help` |
| 45 | /chrome connects browser | `/chrome` |

### One-time Setup — 7 tips (failed G2: not recurring, E2)

| Tip | Name | Why One-time |
|-----|------|-------------|
| 1 | Run from root directory | Done once per session launch |
| 2 | Run /init immediately | Done once per new project |
| 3 | CLAUDE.md is hierarchical | Learned once (informational) |
| 24 | dangerously-skip for throwaway envs | Per-session flag |
| 25 | Combine skip with allowlists | One-time permissions config |
| 43 | Enable notifications | One-time setting change |
| 44 | Git worktrees for isolation | One-time setup concept |

### Philosophy / Mindset — 9 tips (failed G1: not executable, E3)

| Tip | Name | Why Philosophy |
|-----|------|--------------|
| 14 | Let auto-compaction work | Advice about not fighting a built-in feature |
| 19 | Git is your safety net | Mindset about using git as backup |
| 27 | Fresh context beats bloated | Principle about context quality |
| 31 | Consider Opus for complex work | Model selection advice |
| 32 | Read thinking blocks | Requires human reading of UI |
| 33 | Four composability primitives | Conceptual framing, no executable steps |
| 40 | Avoid instruction overload | Principle about context management |
| 41 | Run multiple instances | Human workflow pattern |
| 46 | Powerful for debugging | Use-case description, not a technique |

### CLAUDE.md Rule — 1 tip (E4: should always apply)

| Tip | Name | Recommended Rule |
|-----|------|-----------------|
| 4 | Keep CLAUDE.md concise | "Keep CLAUDE.md under 300 lines" |

### Hook (dual classification) — 2 tips (E5: deterministic automation)

| Tip | Name | Note |
|-----|------|------|
| 48 | Auto-format with PostToolUse | Skill sets up the hook; the hook runs deterministically |
| 49 | Block dangerous commands | Skill sets up the hook; the hook runs deterministically |

---

## Classification Summary

| Category | Count | Tip Numbers |
|----------|-------|-------------|
| Skill-worthy | 19 | #5, #20, #21, #22, #23, #26, #28, #29, #30, #34, #35, #36, #37, #38, #39, #47, #48, #49, #50 |
| UI/Shortcut | 7 | #6, #7, #8, #9, #10, #11, #42 |
| Built-in | 7 | #12, #13, #15, #16, #17, #18, #45 |
| One-time | 7 | #1, #2, #3, #24, #25, #43, #44 |
| Philosophy | 9 | #14, #19, #27, #31, #32, #33, #40, #41, #46 |
| CLAUDE.md | 1 | #4 |
| Hook (dual) | 2 | #48, #49 |

**Total**: 50 tips classified (some appear in dual categories)

---

## Skill Grouping

| Skill | Tips | Grouping Rationale |
|-------|------|--------------------|
| `claude-md-doctor` | #5, #20, #21, #23 | Shared domain: all about CLAUDE.md structure, rules, and maintenance |
| `setup-validation` | #22, #30 | Sequential: detect build system then configure validation |
| `plan-feature` | #26 | Standalone: complete explore-plan-approve-execute workflow |
| `session-save` | #28 | Paired: save side of session persistence |
| `session-load` | #29 | Paired: load side of session persistence |
| `create-skill-from-workflow` | #34, #35, #36 | Shared domain: creating, structuring, managing skills |
| `setup-mcp` | #37, #38 | Sequential: discover MCP then install/configure |
| `spawn-investigator` | #39 | Standalone: wraps subagent with investigation instructions |
| `setup-hooks` | #47, #48, #49 | Setup + usage: hook concepts + concrete hook types |
| `explore-plugins` | #50 | Standalone: plugin ecosystem discovery |

---

## Generated Skills

All 10 skills already exist at their correct paths (not regenerated per user instruction):

- `.claude/skills/claude-md-doctor/SKILL.md`
- `.claude/skills/setup-validation/SKILL.md`
- `.claude/skills/plan-feature/SKILL.md`
- `.claude/skills/session-save/SKILL.md`
- `.claude/skills/session-load/SKILL.md`
- `.claude/skills/create-skill-from-workflow/SKILL.md`
- `.claude/skills/setup-mcp/SKILL.md`
- `.claude/skills/spawn-investigator/SKILL.md`
- `.claude/skills/setup-hooks/SKILL.md`
- `.claude/skills/explore-plugins/SKILL.md`

---

## Non-Skill Recommendations

### For UI/Shortcut tips (#6-11, #42):
Add to project README or onboarding documentation as a "Claude Code keyboard shortcuts" quick reference.

### For Built-in command tips (#12-13, #15-18, #45):
Reference in onboarding docs. No custom work needed — just point users to `/help`.

### For One-time setup tips (#1-3, #24-25, #43-44):
Include in a "Getting Started with Claude Code" onboarding guide for the project.

### For Philosophy tips (#14, #19, #27, #31-33, #40-41, #46):
Consider adding key principles to the top of CLAUDE.md as context-setting preamble, or capture in a team's engineering practices doc.

### For CLAUDE.md rule tip (#4):
Add as a CLAUDE.md rule: "Keep CLAUDE.md under 300 lines to avoid context bloat."

### For Hook tips (#48-49):
These are already handled by the `setup-hooks` skill which helps users configure them. The hooks themselves are the actual enforcement mechanism.

---

## Comparison with Manual Analysis

This automated analysis produced results **highly consistent** with the original manual analysis:

| Metric | Automated | Manual | Match? |
|--------|-----------|--------|--------|
| Tips extracted | 50 | 50 | Exact |
| Skills generated | 10 | 10 | Exact |
| Skill-worthy tips | 19 | 19-20 | Near-exact |
| Skill groupings | Identical | Identical | Exact |
| Skill names | Identical | Identical | Exact |

### Minor divergences:

1. **Tip 33** ("Four composability primitives"): Automated classified as Philosophy (E3 — conceptual framing). Manual classified as skill-worthy → `create-skill-from-workflow`. Both defensible; automated is stricter about requiring executable steps.

2. **Tips 45-46** (/chrome, debugging): Automated classified as Built-in (G3) and Philosophy (E3) respectively. Manual analysis did not classify these two tips (gap in existing mapping).

3. **Tip 32** (Read thinking blocks): Automated classified as Philosophy/UI. Manual classified as Philosophy only. Minor distinction.

---

*Generated by `/youtube-transcript-to-skill` meta-skill*
