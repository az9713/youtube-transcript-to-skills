# Skill Selection Criteria & Usage Guide

How we decided which of John Kim's 50 Claude Code tips should become skills, and how to use each one in real-world workflows.

---

## Part 1: The Selection Framework

### Why Not Everything Is a Skill

Claude Code has five extension mechanisms, each suited to different problems:

| Mechanism | Best For | Lifecycle |
|-----------|----------|-----------|
| **Skill** | On-demand workflows, reference knowledge, multi-step procedures | Loaded when invoked, then discarded |
| **CLAUDE.md** | Always-on rules, project conventions, tech stack context | Loaded into every single message |
| **Hook** | Deterministic automation that must happen every time | Runs automatically on tool events |
| **MCP Server** | Connecting to external services (databases, APIs, SaaS) | Persistent background process |
| **Subagent** | Isolated parallel work, investigation without context pollution | Spawned and terminated per task |

A tip that says "always run the linter after editing" is a Hook, not a Skill. A tip that says "remember to use snake_case" is a CLAUDE.md rule, not a Skill. A tip that says "press Shift+Tab to toggle modes" is a keyboard shortcut and cannot be automated at all.

### Gate Criteria (All Must Pass)

Every candidate tip was tested against four gates. Failing any one disqualifies it:

**G1 — Automatable**: Can Claude actually execute this? Tips about human observation habits ("read the thinking blocks") or UI interactions ("press Escape twice") fail this gate. Claude cannot press keys for you.

**G2 — Recurring**: Would someone invoke this more than once? One-time setup steps ("run /init on a new project") fail here. You do it once and never again.

**G3 — Not built-in**: Does Claude Code already have a command for this? Tips about `/clear`, `/model`, `/resume` are documenting existing features, not creating new workflows.

**G4 — Best mechanism**: Is a Skill the right tool? If the behavior should happen every single time without being asked (CLAUDE.md), or must run deterministically on every file edit (Hook), or requires a persistent external connection (MCP), then a Skill is the wrong mechanism.

### Value Criteria (At Least One Must Pass)

After clearing all gates, a tip must deliver concrete value through at least one of:

**V1 — Multi-step workflow**: The tip describes a procedure with 2+ steps that benefit from being codified. Humans forget steps; skills don't.

**V2 — Domain knowledge**: The skill carries knowledge Claude wouldn't have by default. Best practices, detection heuristics, structural templates.

**V3 — Error reduction**: The skill prevents a common mistake. Without it, users repeatedly hit the same pitfall.

**V4 — Time savings**: Automating this saves meaningful effort compared to doing it manually each time.

### Exclusion Rules

Even if a tip passes gates and values, it's excluded if:

- **E1**: It's a keyboard shortcut or UI interaction (not automatable)
- **E2**: It's a one-time setup action (not recurring)
- **E3**: It's pure philosophy with no actionable steps (not executable)
- **E4**: It should always apply without being invoked (belongs in CLAUDE.md)
- **E5**: It must happen deterministically every time (belongs as a Hook)
- **E6**: It requires external service connection (belongs as MCP, possibly with a skill wrapper)

---

## Part 2: The 10 Skills — Selection Rationale & Usage

### Skill 1: `claude-md-doctor`

**Source Tips**: 5 (CLAUDE.md critical rules), 20 (add critical rules section), 21 (teach Claude your lessons), 23 (commit CLAUDE.md to git)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can read, analyze, and edit CLAUDE.md files programmatically
- G2 (Recurring): CLAUDE.md drifts over time — rules get stale, sections go missing, the file bloats. Regular audits are needed
- G3 (Not built-in): No existing command audits CLAUDE.md quality
- G4 (Best mechanism): This is an on-demand diagnostic, not an always-on rule or deterministic hook

**Value Delivered**:
- V1 (Multi-step): Discovers files, checks structure, analyzes health metrics, checks git status, generates report — five distinct steps
- V2 (Domain knowledge): Encodes the four-section best practice (What, Domain, Validation, Critical Rules) that most users don't know about
- V3 (Error reduction): Catches bloated CLAUDE.md files before they degrade Claude's performance. A 500-line CLAUDE.md wastes tokens on every message

**Real-World Usage Examples**:

**Example 1: Onboarding audit on a new project**
You join a team that's been using Claude Code for months. Their CLAUDE.md has grown to 300+ lines with duplicate rules, references to deleted files, and no validation loop defined.

```
You: /claude-md-doctor audit
```

The skill reads the file, flags the bloat (300 lines, target <200), identifies three rules that say the same thing in different words, finds two path references to files that no longer exist, and reports that there's no "Build & Validation" section. You get a structured report with specific recommendations.

**Example 2: Capturing a hard-won lesson**
You just spent an hour debugging because Claude kept using `console.log` for error handling instead of the project's custom logger. You want to prevent this from ever happening again.

```
You: /claude-md-doctor add-rule Always use the AppLogger from src/utils/logger.ts for error logging, never console.log. Console.log output is not captured by our monitoring system.
```

The skill formulates this into a concrete "Never/Always" rule, adds it to the Critical Rules section of CLAUDE.md, and shows you exactly what was added and where.

**Example 3: Pre-PR check**
Before pushing a branch that modifies CLAUDE.md, you want to make sure your changes are sound and the file is committed.

```
You: /claude-md-doctor
```

The skill runs a full audit, confirms the file is tracked by git but has uncommitted changes, and warns you that your teammates won't see the new rules until you commit. It also checks that the line count is still under 200.

---

### Skill 2: `setup-validation`

**Source Tips**: 22 (build/test/lint loop), 30 (always verify changes)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can detect config files, read package.json devDependencies, and write CLAUDE.md sections
- G2 (Recurring): Every new project needs this. Teams also revisit it when they switch test runners or add linters
- G3 (Not built-in): Claude Code doesn't auto-detect your tech stack's validation commands
- G4 (Best mechanism): This is a setup workflow invoked per-project, not an always-on rule

**Value Delivered**:
- V1 (Multi-step): Detect stack, detect build system, detect test runner, detect linter, propose loop, update CLAUDE.md — six steps
- V2 (Domain knowledge): Knows that a Python project with `pyproject.toml` containing `[tool.pytest]` means `pytest`, that `biome` is the modern replacement for `eslint` + `prettier`, that `cargo clippy` is Rust's linter while `cargo fmt` is its formatter
- V4 (Time savings): Manually figuring out the right commands for an unfamiliar project can take 15-30 minutes of reading docs. This does it in seconds

**Real-World Usage Examples**:

**Example 1: New Rust project with no CLAUDE.md**
You clone a Rust project and want Claude to know how to verify its work.

```
You: /setup-validation
```

The skill finds `Cargo.toml`, identifies Rust as the language, proposes: Build = `cargo build`, Test = `cargo test`, Test single = `cargo test <test_name>`, Lint = `cargo clippy`, Format = `cargo fmt`. After you confirm, it creates a CLAUDE.md with a "Build & Validation" section. Now every time Claude makes changes, it knows to run `cargo test` to verify.

**Example 2: Monorepo with multiple tech stacks**
Your project has a `frontend/` (Next.js) and `backend/` (Python FastAPI) directory.

```
You: /setup-validation
```

The skill detects both `frontend/package.json` (with vitest, biome in devDeps) and `backend/pyproject.toml` (with pytest, ruff). It proposes separate validation loops for each and adds both to CLAUDE.md. It also offers to set up a PostToolUse hook so that whenever Claude edits a frontend file, `biome format` runs automatically.

**Example 3: Migrating from Jest to Vitest**
Your team switched test runners but CLAUDE.md still says `npm test` (which pointed to Jest). Claude keeps running the wrong command.

```
You: /setup-validation
```

The skill re-detects the stack, notices `vitest` in devDependencies, and updates the CLAUDE.md validation section from `npx jest` to `npx vitest run`. It also detects the single-file command: `npx vitest run path/to/test.ts`.

---

### Skill 3: `plan-feature`

**Source Tip**: 26 (plan before coding)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can explore code, identify patterns, write structured plans, and save them to files
- G2 (Recurring): Every non-trivial feature benefits from a plan. Used multiple times per week on active projects
- G3 (Not built-in): Claude Code's plan mode is a permission mode, not a structured planning workflow with templates and saved artifacts
- G4 (Best mechanism): An on-demand workflow that structures how Claude approaches a new feature

**Value Delivered**:
- V1 (Multi-step): Understand request, explore codebase, create structured plan, save to file, present for approval, execute after approval — six steps with a hard gate (no code before approval)
- V3 (Error reduction): The number one mistake with AI coding tools is jumping straight to implementation. This forces exploration first, preventing wasted work on wrong approaches
- V4 (Time savings): A 10-minute planning phase can save hours of rework when Claude builds the wrong thing

**Real-World Usage Examples**:

**Example 1: Adding authentication to an Express API**
Your API has no auth. You want to add JWT-based authentication.

```
You: /plan-feature Add JWT authentication with refresh tokens to the Express API
```

The skill explores the codebase: finds the route structure in `src/routes/`, the middleware pattern in `src/middleware/`, the existing user model in `src/models/user.ts`. It creates a plan specifying: which files need a new auth middleware, where the login/refresh endpoints go, what the token schema looks like, how existing protected routes will be wrapped. It identifies the risk that the `user` model has no `passwordHash` field yet. The plan is saved to `.claude/plans/jwt-auth.md`. Only after you approve does implementation begin.

**Example 2: Refactoring a monolith into services**
You want to extract the payment processing logic into its own module.

```
You: /plan-feature Extract payment processing into a standalone module with a clean API boundary
```

The skill traces all payment-related code across the codebase: the Stripe integration in `src/payments/`, the order processing that calls it from `src/orders/`, the webhook handlers in `src/webhooks/stripe.ts`, and the three test files that cover this functionality. The plan identifies the dependency graph, proposes the new module boundary, lists which imports need to change, and flags that the webhook handler has a circular dependency that needs resolution first.

**Example 3: Adding a feature you're unsure about**
You have a vague idea: "make the dashboard load faster."

```
You: /plan-feature Improve dashboard load performance
```

The skill explores the dashboard code, identifies that it makes 12 sequential API calls on mount, that the bundle includes three unused chart libraries, and that images aren't optimized. Rather than guessing, it produces a plan with three ranked approaches: (1) parallelize API calls (highest impact, lowest risk), (2) lazy-load chart libraries (medium impact), (3) add image optimization pipeline (lowest priority). You pick approach 1 first, and Claude implements only that.

---

### Skill 4: `session-save`

**Source Tips**: 28 (save session progress), 29 (resume with context)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can run git commands, summarize its own work, and write structured markdown files
- G2 (Recurring): Every time you end a work session with unfinished tasks, you need this
- G3 (Not built-in): `/resume` recovers the raw conversation but doesn't create a structured summary with TODOs and context notes
- G4 (Best mechanism): An on-demand workflow at session boundaries, not an always-on rule

**Value Delivered**:
- V1 (Multi-step): Gather git state, summarize session, generate structured file with TODOs and resume instructions, confirm save
- V4 (Time savings): Without this, you spend 10-15 minutes at the start of every session re-establishing context. With it, you load a structured summary and immediately know where you left off

**Real-World Usage Examples**:

**Example 1: End of day with a half-finished feature**
You've been working on a search feature all afternoon. The indexing is done but the query API isn't connected to the frontend yet.

```
You: /session-save
```

The skill detects you're on branch `feature/search`, sees 4 modified files and 2 new files. It summarizes: "Completed: Elasticsearch indexing for products and categories. Pending: Connect search API to frontend SearchBar component, add debounced input handling, write integration tests." It saves to `.claude/sessions/2025-06-15-search-feature.md` with the exact next step: "Wire up `src/components/SearchBar.tsx` to call `GET /api/search?q=` with a 300ms debounce."

**Example 2: Interrupted by a production incident**
You're mid-refactor when a P0 alert fires. You need to context-switch immediately.

```
You: /session-save
```

The skill captures your current state in 10 seconds: which files are modified, what you were in the middle of doing, and what decision you made about the refactor approach. When the incident is resolved hours (or days) later, your context is preserved.

**Example 3: Handing off work to a teammate**
You started a feature but need to hand it off because you're going on vacation.

```
You: /session-save
```

Your teammate can run `/session-load` in their Claude Code session to pick up exactly where you left off — they get the branch name, the list of what's done vs. pending, the key architectural decisions you made, and the specific next step to work on. No 30-minute sync meeting needed.

---

### Skill 5: `session-load`

**Source Tip**: 29 (resume with context)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can list files, read markdown, check git branch state, and present summaries
- G2 (Recurring): Every time you start a session that continues previous work
- G3 (Not built-in): `/resume` loads raw conversation history; this loads structured context with TODOs and next steps
- G4 (Best mechanism): On-demand context restoration, not always-on

**Value Delivered**:
- V1 (Multi-step): Find sessions, load selected session, verify current state matches, present context, offer to continue
- V4 (Time savings): Eliminates the "what was I working on?" problem that costs 10-15 minutes at the start of every continued session

**Real-World Usage Examples**:

**Example 1: Monday morning cold start**
It's Monday. You were deep in a feature on Friday afternoon and have no idea where you left off.

```
You: /session-load
```

The skill lists your saved sessions:
```
1. 2025-06-13-search-feature.md
2. 2025-06-12-auth-refactor.md
3. 2025-06-10-ci-pipeline.md
```
You pick #1. It loads the context, checks that you're still on the `feature/search` branch, and tells you: "The next step was wiring up the SearchBar component to the search API with debounced input. Ready to continue?" You say yes, and Claude picks up exactly where Friday left off.

**Example 2: Switching between multiple features**
You're juggling two features across different branches. You just finished a chunk on Feature A and want to switch to Feature B.

```
You: /session-save
[switch branches]
You: /session-load feature-b-api-migration.md
```

The skill loads the Feature B session, notices you're on the wrong branch, and asks: "This session was on branch `feature/api-v2` but you're on `feature/search`. Switch branches?" You confirm, and you're immediately back in context for Feature B.

**Example 3: Resuming after a `/clear`**
You ran `/clear` to free up context space, but you still need the high-level context of what you were doing.

```
You: /session-load
```

Unlike `/resume` (which replays the full conversation), this loads only the structured summary: what's done, what's pending, key decisions, and next steps. Claude has fresh context space but still knows what to work on.

---

### Skill 6: `create-skill-from-workflow`

**Source Tips**: 34 (skills from workflows), 35 (skill frontmatter), 36 (test custom skills)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can review conversation history, extract patterns, and write SKILL.md files
- G2 (Recurring): Every time you find yourself repeating a multi-step workflow
- G3 (Not built-in): The community `skill-creator` exists but this version is tailored to the project's conventions and the specific structure from Kim's tips
- G4 (Best mechanism): An on-demand meta-skill for creating new skills

**Value Delivered**:
- V1 (Multi-step): Identify workflow, determine properties, extract steps, write SKILL.md, verify installation — five steps
- V2 (Domain knowledge): Knows SKILL.md frontmatter options (`disable-model-invocation`, `argument-hint`, `context: fork`), proper file placement, and what makes a good vs. bad skill
- V4 (Time savings): Writing a well-structured SKILL.md from scratch takes 20-30 minutes. This does it in under a minute by extracting from what you just did

**Real-World Usage Examples**:

**Example 1: Turning a database migration workflow into a skill**
You just walked through a careful 6-step process: check current schema, write migration file, run migration against dev, verify schema, run affected tests, update the schema documentation. You know you'll do this again.

```
You: /create-skill-from-workflow db-migrate
```

The skill reviews your conversation, identifies the 6 steps, generalizes them (replaces the specific table name with a parameter), adds error handling notes ("if migration fails, run rollback before retrying"), and creates `.claude/skills/db-migrate/SKILL.md`. Next time: `/db-migrate add-user-preferences-table`.

**Example 2: Codifying a release process**
Your team's release process involves: bump version in `package.json`, update `CHANGELOG.md`, create a git tag, push to trigger CI, verify the CI pipeline passes, then create a GitHub release. You just did it manually with Claude's help.

```
You: /create-skill-from-workflow release
```

The skill extracts the process, sets `disable-model-invocation: true` (releases should only happen when explicitly requested), adds `argument-hint: [version-number]`, and creates the skill. Future releases: `/release 2.4.0`.

**Example 3: Standardizing a code review prep workflow**
Before opening a PR, you always: run the full test suite, check for lint errors, review your own diff for TODOs and debug statements, write a PR description. You want Claude to do this automatically.

```
You: /create-skill-from-workflow pr-prep
```

The skill creates a workflow that runs tests, runs lint, searches the diff for `TODO`, `console.log`, `debugger`, and `FIXME`, then generates a PR description from the commit history. Future use: `/pr-prep` before every PR.

---

### Skill 7: `spawn-investigator`

**Source Tip**: 39 (subagents for investigation)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can spawn Task subagents with the Explore type
- G2 (Recurring): Broad "how does X work?" questions come up constantly during development
- G3 (Not built-in): Claude Code has subagents but doesn't have a predefined pattern for scoped investigation with concise reporting
- G4 (Best mechanism): A skill that wraps subagent spawning with investigation-specific instructions

**Value Delivered**:
- V1 (Multi-step): Formulate question, spawn isolated subagent, collect results, report concisely
- V3 (Error reduction): Without this, developers ask broad questions in the main context, Claude reads 20 files to answer, and the context window fills up with file contents that aren't needed for the actual task. This is the #1 cause of premature context compaction
- V4 (Time savings): The investigation happens in parallel without blocking the main conversation

**Real-World Usage Examples**:

**Example 1: Understanding a legacy codebase before making changes**
You need to modify the notification system but have no idea how it works.

```
You: /spawn-investigator How does the notification system work? What triggers notifications, how are they dispatched (email, push, in-app), and where is the configuration for notification preferences?
```

An Explore subagent searches the codebase, reads the relevant files, traces the code path from trigger to delivery, and returns a concise summary: "Notifications are triggered via `NotificationService.send()` in `src/services/notifications/`. Three dispatchers exist: EmailDispatcher, PushDispatcher, InAppDispatcher. User preferences are stored in `user_notification_preferences` table, queried via `PreferenceRepository`. Key files: [list]." Your main context stays clean for the actual modification work.

**Example 2: Tracing a bug across multiple files**
An error is happening somewhere in the request pipeline but you don't know where.

```
You: /spawn-investigator Trace the full request lifecycle for POST /api/orders. What middleware runs, what validation happens, what database queries are executed, and where could a 500 error originate?
```

The investigator follows the route definition through middleware, validation, service layer, and database calls. It returns the full chain with each file path, and flags two locations where unhandled exceptions could produce a 500. You can now fix the bug with surgical precision without having read 15 files in your main context.

**Example 3: Evaluating a dependency before adopting it**
You want to understand how deeply a library is integrated before deciding whether to replace it.

```
You: /spawn-investigator How is the `moment.js` library used across the codebase? List every import, what functionality each usage relies on (formatting, parsing, duration, timezone), and whether day.js could be a drop-in replacement for each case.
```

The investigator scans all imports, categorizes usage patterns, and returns a migration feasibility report — all without polluting your main context with the contents of every file that imports moment.

---

### Skill 8: `setup-hooks`

**Source Tips**: 47 (hooks overview), 48 (auto-format hook), 49 (block dangerous commands)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can detect formatters/linters, write JSON config, create script files
- G2 (Recurring): Every project needs hooks configured. Also needed when changing formatters or adding new safety rules
- G3 (Not built-in): Claude Code supports hooks but has no wizard to set them up
- G4 (Best mechanism): A setup workflow for configuring Hooks (the skill creates the hooks; the hooks themselves are the deterministic mechanism)

**Value Delivered**:
- V1 (Multi-step): Present options, detect tools, configure selected hooks, install to settings.json, create helper scripts, verify
- V2 (Domain knowledge): Knows the hook event types (PreToolUse, PostToolUse, Notification, Stop), the correct JSON structure, how to match tool names, and dangerous command patterns worth blocking
- V4 (Time savings): Writing hook configuration from scratch requires reading docs and getting the JSON structure right. This does it interactively in under a minute

**Real-World Usage Examples**:

**Example 1: Auto-formatting a Python project**
Your team uses `ruff` for formatting and you want every file Claude edits to be auto-formatted.

```
You: /setup-hooks
> Select: 1 (Auto-format after edits)
```

The skill detects `ruff` in your `pyproject.toml`, creates a PostToolUse hook that runs `ruff format $CLAUDE_FILE_PATH` after every `Edit` and `Write` tool call, and adds it to `.claude/settings.json`. Now every file Claude touches is automatically formatted to your team's style.

**Example 2: Preventing dangerous commands on a production database project**
Your project connects to a real database. You want to block any destructive SQL commands.

```
You: /setup-hooks
> Select: 2 (Block dangerous commands)
```

The skill creates a PreToolUse hook with a blocking script that pattern-matches against `DROP TABLE`, `DROP DATABASE`, `DELETE FROM` (without WHERE), `TRUNCATE`, `rm -rf`, and `git push --force`. It installs the script to `.claude/hooks/block-dangerous.js` and registers it in settings. Now if Claude ever tries to run a destructive command, it gets blocked before execution.

**Example 3: Combined safety setup for a new team**
Your team is adopting Claude Code and you want sensible defaults for everyone.

```
You: /setup-hooks
> Select: 1,2,3 (Auto-format, Block dangerous, Lint on save)
```

The skill sets up all three hooks: Biome auto-formats TypeScript files after edits, dangerous commands are blocked, and ESLint runs after every file write to catch issues immediately. The entire safety net is configured in one interaction. Commit `.claude/settings.json` and every team member gets the same protections.

---

### Skill 9: `setup-mcp`

**Source Tips**: 37 (MCP servers), 38 (MCP token costs)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can search for MCP servers, write config JSON, and guide credential setup
- G2 (Recurring): Each new external service integration needs an MCP server. Teams add new services regularly
- G3 (Not built-in): `/mcp` shows status but doesn't help you find, install, or configure new servers
- G4 (Best mechanism): An on-demand discovery and installation workflow

**Value Delivered**:
- V1 (Multi-step): Identify service, search for servers, evaluate options, present choices, install, configure auth, verify, warn about costs — eight steps
- V2 (Domain knowledge): Knows the MCP server ecosystem: official vs. community servers, common installation patterns (npx, Docker), authentication approaches, and the critical caveat about token cost that most users learn the hard way
- V4 (Time savings): Finding the right MCP server, figuring out the config format, and getting it working typically takes 30+ minutes of documentation reading

**Real-World Usage Examples**:

**Example 1: Connecting Claude to your PostgreSQL database**
You want Claude to query your development database directly instead of you copying query results into the chat.

```
You: /setup-mcp postgres
```

The skill finds the official `@modelcontextprotocol/server-postgres` package, shows its stats (official, well-maintained), and installs it. It asks for your connection string, warns you not to store it in settings.json directly, and shows how to set the `POSTGRES_CONNECTION_STRING` environment variable instead. After setup, Claude can query your dev database directly.

**Example 2: Adding GitHub integration for PR workflows**
You want Claude to create issues, read PR comments, and check CI status directly.

```
You: /setup-mcp github
```

The skill finds the GitHub MCP server, installs it, and walks you through creating a GitHub personal access token with the right scopes. It also warns: "GitHub's MCP server adds 15+ tools to Claude's context, which increases token usage by roughly 2-3K tokens per message. Consider disabling it when you're not doing GitHub-related work."

**Example 3: Evaluating multiple options for a service**
You want to add web search capability but aren't sure which provider to use.

```
You: /setup-mcp web-search
```

The skill finds multiple options: Brave Search (official MCP, free tier), Tavily (AI-optimized search), and SerpAPI (Google results). It presents each with stats, pricing implications, and pros/cons. You pick Brave for the free tier, and the skill handles the rest.

---

### Skill 10: `explore-plugins`

**Source Tip**: 50 (explore plugins)

**Why It Passes the Gates**:
- G1 (Automatable): Claude can detect tech stack, search registries, and install packages
- G2 (Recurring): Useful at project start, when adding new capabilities, or periodically to check for new useful skills
- G3 (Not built-in): No built-in plugin browser or recommendation engine
- G4 (Best mechanism): An on-demand discovery workflow

**Value Delivered**:
- V1 (Multi-step): Detect stack, search multiple registries, categorize recommendations, install selected, verify
- V4 (Time savings): Manually browsing GitHub repositories, checking compatibility, and figuring out installation takes significant time. This curates based on your actual tech stack

**Real-World Usage Examples**:

**Example 1: Setting up a new React project**
You just initialized a Next.js project and want to know what skills would help.

```
You: /explore-plugins
```

The skill detects Next.js + React + TypeScript from your `package.json` and `tsconfig.json`. It recommends: `frontend-design` (for building polished UI components), `webapp-testing` (for Playwright-based testing), and `find-skills` (for discovering more skills later). You install all three with a single confirmation.

**Example 2: Periodic capability check**
You've been using Claude Code for a month and wonder if new useful skills have been published.

```
You: /explore-plugins
```

The skill searches the latest registries, compares against what you already have installed, and shows only new options relevant to your stack. It highlights a recently published "api-documentation" skill that would help with your REST API project.

**Example 3: Setting up skills for a team**
You're the team's Claude Code champion and want to standardize which skills everyone uses.

```
You: /explore-plugins
```

The skill detects your Python + FastAPI + PostgreSQL stack. It recommends project-specific skills and shows the installation commands. You can add these to the project's setup documentation so every team member installs the same set.

---

### Skill 11: `youtube-transcript-to-skill` (Meta-Skill)

**Source**: Not from Kim's tips — this skill was created to automate the process that produced skills 1-10.

**Why It Exists**:

Creating the 10 domain skills from Kim's 50-tip video was a multi-hour manual process: reading the transcript, extracting tips, evaluating each against the G1-G4 / V1-V4 / E1-E6 framework, categorizing non-skill tips by reason, grouping related tips into skills, writing SKILL.md files, and documenting every decision. The meta-skill automates all of it so any YouTube transcript about Claude Code (or AI coding tools) can be processed into skills with full transparency.

**Scope**: This skill is designed for transcripts about **AI coding tools and developer workflows** — Claude Code, Cursor, Copilot, Windsurf, agentic coding patterns, etc. It is not a general-purpose transcript processor. Feeding it a cooking tutorial will produce zero skills (and the skill will explain why at Step 1).

**Why It Passes the Gates**:
- G1 (Automatable): Claude can read transcripts, extract tips, evaluate criteria, generate SKILL.md files, and write analysis reports
- G2 (Recurring): Every new AI workflow video or article is a potential input. The Claude Code ecosystem produces new content weekly
- G3 (Not built-in): No existing command processes transcripts into skills
- G4 (Best mechanism): An on-demand, user-invoked pipeline that produces artifacts (SKILL.md files + analysis reports)

**Value Delivered**:
- V1 (Multi-step): 8-step pipeline — load/validate, extract tips, load criteria, evaluate, classify, group, generate, write — with user checkpoints between stages
- V2 (Domain knowledge): Carries the full selection framework (gates, values, exclusions) and skill-writing conventions that took significant effort to develop
- V3 (Error reduction): Systematic evaluation makes it impossible to silently skip or misclassify a tip. The dogfood test proved this by catching 2 tips the manual analysis missed
- V4 (Time savings): Reduces a multi-hour manual process to a single invocation

**Supporting File**: The skill loads `.claude/skills/youtube-transcript-to-skill/selection-criteria.md` at Step 3 — a reference document containing the full G/V/E framework. This keeps the SKILL.md focused on procedure while the criteria live in their own file.

**Real-World Usage Examples**:

**Example 1: Processing a new Claude Code tips video**
A new YouTube video drops with 30 tips about Claude Code workflows. You grab the transcript.

```
You: /youtube-transcript-to-skill docs/new-video-transcript.txt
```

The skill loads the transcript, extracts 30 tips, evaluates each against the selection criteria (showing verdicts as it goes), classifies them into categories, proposes skill groupings, generates SKILL.md files for qualifying tips, and writes an analysis report. You see every decision and can intervene at each checkpoint.

**Example 2: Processing a blog post about AI-assisted development**
Someone writes a detailed article about their Cursor-to-Claude-Code migration with practical techniques.

```
You: /youtube-transcript-to-skill docs/migration-article.md
```

The skill detects it's about AI coding workflows, extracts the actionable techniques, evaluates them. Some tips are Cursor-specific (fail G1 for Claude Code automation), some are universal workflow patterns (pass all gates). The analysis report explains exactly which tips transferred and which didn't.

**Example 3: Testing with unrelated content**
You accidentally point it at a cooking transcript.

```
You: /youtube-transcript-to-skill docs/pasta-recipe.txt
```

At Step 1, the skill detects the topic mismatch: "This transcript appears to be about Italian cooking techniques, not about Claude Code or AI-assisted development workflows. No skills can be extracted. Would you like me to proceed anyway?" If you proceed, it extracts zero skill-worthy tips and writes an analysis report explaining why.

**Dogfood Test**: The meta-skill was validated by running it against the original Kim transcript. It reproduced all 10 skills and discovered 2 unclassified tips that the manual analysis missed. The full test run is documented at [docs/meta-skill-dogfood-test.md](meta-skill-dogfood-test.md).

---

## Part 3: Quick Reference

### When to Use Each Skill

| Situation | Skill |
|-----------|-------|
| "Our CLAUDE.md is a mess" | `/claude-md-doctor` |
| "Claude doesn't verify its work" | `/setup-validation` |
| "I want to build X" (non-trivial) | `/plan-feature X` |
| "I'm done for the day" | `/session-save` |
| "Where did I leave off?" | `/session-load` |
| "Let's make this a repeatable process" | `/create-skill-from-workflow name` |
| "How does X work in this codebase?" | `/spawn-investigator question` |
| "Set up auto-formatting / safety guards" | `/setup-hooks` |
| "I need Claude to talk to [service]" | `/setup-mcp service` |
| "What plugins would help this project?" | `/explore-plugins` |
| "I watched an AI workflow video — extract skills from it" | `/youtube-transcript-to-skill path` |

### What's NOT a Skill (And Where to Look Instead)

| Need | Mechanism | Example |
|------|-----------|---------|
| "Always use snake_case" | CLAUDE.md rule | Add to Critical Rules section |
| "Auto-lint every file edit" | Hook | PostToolUse hook (set up via `/setup-hooks`) |
| "Connect to Postgres" | MCP Server | Install via `/setup-mcp postgres` |
| "Switch to Opus model" | Built-in command | `/model` |
| "Undo the last change" | Keyboard shortcut | Escape (interrupt) or git |
| "Run tests after every edit" | Hook | PostToolUse hook for test runner |
