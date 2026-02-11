# Claude Code 50 Tips -> Skills

A curated set of **10 Claude Code skills** distilled from [John Kim's "50 Claude Code Tips from 6 Months of Daily Use"](https://www.linkedin.com/pulse/50-claude-code-tips-from-6-months-daily-use-john-kim-cfa-cqf-frm-klknc/) (Staff SWE at Meta).

Not every tip should be a skill. Of the 50 tips, 19 were converted into 10 skills. The rest were categorized as keyboard shortcuts, built-in commands, one-time setup, philosophy, CLAUDE.md rules, or hooks. See [docs/tip-to-skill-mapping.md](docs/tip-to-skill-mapping.md) for the full breakdown.

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **claude-md-doctor** | `/claude-md-doctor` | Audit & improve CLAUDE.md files |
| **setup-validation** | `/setup-validation` | Configure build/test/lint loop |
| **plan-feature** | `/plan-feature <desc>` | Plan before coding |
| **session-save** | `/session-save` | Save session progress |
| **session-load** | `/session-load` | Restore session context |
| **create-skill-from-workflow** | `/create-skill-from-workflow <name>` | Turn workflows into skills |
| **spawn-investigator** | `/spawn-investigator <question>` | Isolated codebase investigation |
| **setup-hooks** | `/setup-hooks` | Configure Claude Code hooks |
| **setup-mcp** | `/setup-mcp <service>` | Find & install MCP servers |
| **explore-plugins** | `/explore-plugins` | Discover & install plugins |

## Installation

Copy the `.claude/skills/` directory into your project:

```bash
cp -r .claude/skills/ /path/to/your/project/.claude/skills/
```

Or install individual skills by copying specific skill directories.

## How Skills Were Selected

Each of John Kim's 50 tips was evaluated against a decision framework:

**Gate criteria** (all must pass): Is it automatable? Recurring? Not built-in? Best as a skill (vs CLAUDE.md/Hook/MCP)?

**Value criteria** (at least one): Multi-step workflow? Domain knowledge? Error reduction? Time savings?

**Exclusions**: Keyboard shortcuts, one-time setup, pure philosophy, always-on rules (CLAUDE.md), deterministic automation (Hooks).

## Project Structure

```
.claude/
  skills/           <- 10 custom skills + 18 community symlinks (28 total)
  sessions/         <- Session save/load storage
  plans/            <- Feature plan storage
.agents/
  skills/           <- 18 community skills (canonical source, installed by skills.sh)
.cursor/, .cline/, .windsurf/, ...
                    <- 18 community symlinks each (created by skills.sh for other tools)
docs/
  tip-to-skill-mapping.md  <- Full 50-tip classification
CLAUDE.md           <- Project conventions
```

## How Skills Are Organized (Why the Counts Differ)

Running `npx skills add` installs community skills into `.agents/skills/` (18 skills from `anthropics/skills` + `vercel-labs/skills`). The installer then creates **symlinks** from every supported AI tool's skill directory back to `.agents/skills/`:

```
.agents/skills/frontend-design/          <- real files (canonical source)
.cursor/skills/frontend-design/          <- symlink -> .agents/skills/frontend-design/
.cline/skills/frontend-design/           <- symlink -> .agents/skills/frontend-design/
.claude/skills/frontend-design/          <- symlink -> .agents/skills/frontend-design/
... (same for ~27 other tool directories)
```

This means every tool directory gets the same 18 community skills via symlinks.

`.claude/skills/` has **28** entries because it contains both:
- **18 community skill symlinks** (pointing to `.agents/skills/`)
- **10 custom skill directories** (the ones we built, stored as real files)

`.cursor/` and all other tool directories have only **18** entries because they only contain the community symlinks — our custom skills are Claude Code-specific and were created directly in `.claude/skills/`.

| Directory | Count | Contents |
|-----------|-------|----------|
| `.agents/skills/` | 18 | Community skills (real files, canonical source) |
| `.claude/skills/` | 28 | 18 community symlinks + 10 custom skills |
| `.cursor/skills/` | 18 | 18 community symlinks |
| `.cline/skills/` | 18 | 18 community symlinks |
| All other tool dirs | 18 | 18 community symlinks |

To install only the 10 custom skills into another project, copy the real directories (not the symlinks):

```bash
for skill in claude-md-doctor setup-validation plan-feature session-save \
  session-load create-skill-from-workflow spawn-investigator setup-hooks \
  setup-mcp explore-plugins; do
  cp -r .claude/skills/$skill /path/to/your/project/.claude/skills/
done
```
