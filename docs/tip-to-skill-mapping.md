# Tip-to-Skill Mapping

How John Kim's 50 Claude Code tips map to skills and other mechanisms.

## Tips Converted to Skills (19 tips -> 10 skills)

| Tip # | Tip Name | Skill |
|-------|----------|-------|
| 5 | CLAUDE.md critical rules | `claude-md-doctor` |
| 20 | Add critical rules section | `claude-md-doctor` |
| 21 | Teach Claude your lessons | `claude-md-doctor` |
| 23 | Commit CLAUDE.md to git | `claude-md-doctor` |
| 22 | Build/test/lint loop | `setup-validation` |
| 30 | Always verify changes | `setup-validation` |
| 26 | Plan before coding | `plan-feature` |
| 28 | Save session progress | `session-save` |
| 29 | Resume with context | `session-save` + `session-load` |
| 33 | Custom slash commands | `create-skill-from-workflow` |
| 34 | Skills from workflows | `create-skill-from-workflow` |
| 35 | Skill frontmatter | `create-skill-from-workflow` |
| 36 | Test custom skills | `create-skill-from-workflow` |
| 37 | MCP servers | `setup-mcp` |
| 38 | MCP token costs | `setup-mcp` |
| 39 | Subagents for investigation | `spawn-investigator` |
| 47 | Hooks overview | `setup-hooks` |
| 48 | Auto-format hook | `setup-hooks` |
| 49 | Block dangerous commands | `setup-hooks` |
| 50 | Explore plugins | `explore-plugins` |

## Tips NOT Converted (categorized by reason)

### Keyboard Shortcuts / UI (not automatable)
| Tip # | Name |
|-------|------|
| 6 | Shift+Tab toggles modes |
| 7 | Escape interrupts |
| 8 | Double Escape clears input |
| 9 | Double Escape on empty = rewind |
| 10 | Screenshot and drag |
| 11 | Add context to screenshots |
| 42 | iTerm split panes |

### Built-in Commands (already exist)
| Tip # | Name |
|-------|------|
| 12 | /clear resets context |
| 13 | /context shows token usage |
| 15 | /model switches models |
| 16 | /resume recovers sessions |
| 17 | /mcp shows MCP status |
| 18 | /help shows all commands |
| 45 | /chrome connects browser |

### One-time Setup (not recurring)
| Tip # | Name |
|-------|------|
| 1 | Run from root directory |
| 2 | Run /init immediately |
| 3 | CLAUDE.md is hierarchical |
| 24 | --dangerously-skip-permissions |
| 25 | Combine skip with allowlists |
| 43 | Enable notifications |
| 44 | Git worktrees for isolation |

### Philosophy / Mindset (not actionable)
| Tip # | Name |
|-------|------|
| 14 | Let auto-compaction work |
| 19 | Git is your safety net |
| 27 | Fresh context beats bloated |
| 31 | Consider Opus for complex work |
| 32 | Read thinking blocks |
| 40 | Avoid instruction overload |
| 41 | Run multiple instances |
| 46 | Powerful for debugging |

### Better as CLAUDE.md Rules
| Tip # | Name |
|-------|------|
| 4 | Keep CLAUDE.md concise |
| 20 | Add a Critical Rules section |

### Better as Hooks (deterministic automation)
| Tip # | Name |
|-------|------|
| 48 | Auto-format with PostToolUse |
| 49 | Block dangerous commands |

Note: Tips 48 and 49 appear in both the "Better as Hooks" category AND the `setup-hooks` skill. The skill helps you SET UP the hooks; the hooks themselves are the actual mechanism.

Note: Tips 45 and 46 were originally unclassified in this mapping. They were discovered as gaps when the `youtube-transcript-to-skill` meta-skill was run against this transcript as a dogfood test. See [docs/meta-skill-dogfood-test.md](meta-skill-dogfood-test.md) for the full test run.
