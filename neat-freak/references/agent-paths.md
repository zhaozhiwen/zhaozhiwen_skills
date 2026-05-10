# Agent Memory & Config Path Cheat-Sheet

Different agent platforms keep memory and project config in different places. When running step 1 of the inventory, look up the table for whatever platform you're on.

## Claude Code

| Purpose | Path |
|---|---|
| Cross-session memory (global) | `~/.claude/projects/<encoded-project-path>/memory/` |
| Memory index file | `~/.claude/projects/<...>/memory/MEMORY.md` |
| Global instructions | `~/.claude/CLAUDE.md` |
| Project-level instructions | Project root `CLAUDE.md` (can nest hierarchically) |
| Skills directory | `~/.claude/skills/<name>/SKILL.md` |

Memory files use YAML frontmatter: `name`, `description`, `type` (user / feedback / project / reference).

## OpenAI Codex

| Purpose | Path |
|---|---|
| Cross-session instructions (global) | `~/.codex/AGENTS.md` or `$CODEX_HOME/AGENTS.md` |
| Project-level instructions | Project root `AGENTS.md` (can nest hierarchically) |
| Project-level override | `AGENTS.override.md` (if present, overrides the same-directory AGENTS.md) |
| Skills directory | `~/.codex/skills/<name>/SKILL.md` or per-project `.codex/skills/<name>/` |

Codex has no separate "memory file + index" mechanism; all cross-session info goes directly in `AGENTS.md`. When syncing, put the "project facts" portion uniformly in AGENTS.md.

If a project has `TEAM_GUIDE.md` or `.agents.md`, also check those — these are Codex's fallback filenames.

## OpenClaw

| Purpose | Path |
|---|---|
| User-level skills | `~/.openclaw/skills/<name>/SKILL.md` (auto-created on first run) |
| Project-level skills | `.openclaw/skills/<name>/SKILL.md` (under repo root) |
| Workspace skills | `skills/` directory of the current workspace |

**Load priority**: workspace > project-agent > personal-agent > managed/local > bundled > extra dirs. Same-named skills at higher priority override lower priority.

OpenClaw has no separate "memory file + index" mechanism; cross-session info can be placed in project-root markdown (CLAUDE.md / AGENTS.md / equivalent), following the Codex pattern. Frontmatter supports a `metadata.openclaw` field for load-time gating (filtering by OS, env vars, binary deps), but this is not required for neat-freak.

## OpenCode

| Purpose | Path |
|---|---|
| Global config | `~/.config/opencode/` |
| Project config | `.opencode/` |
| Skills directory (project) | `.opencode/skills/`, `.claude/skills/`, `.codex/skills/` are all scanned |
| Skills directory (global) | `~/.config/opencode/skills/`, `~/.claude/skills/`, `~/.codex/skills/` |

OpenCode reads both Claude Code and Codex directories, so a skill installed under `~/.claude/skills/` is recognized by all three. OpenClaw uses its own `~/.openclaw/skills/` and needs a separate install (or a symlink).

## If the current agent has no separate memory system

Skip the "memory" layer and put all the effort into:
- Project-root markdown (CLAUDE.md / AGENTS.md / the platform's equivalent)
- README.md
- docs/

Sync is still effective — memory is a nice-to-have; docs are the minimum guarantee for project knowledge.

## Cross-platform coexistence strategy

If a project is used by both Claude Code and Codex users, recommended:

- **Place both `CLAUDE.md` and `AGENTS.md` at the project root**, content can be symlinked or maintained in parallel
- Or one canonical content file plus a one-line `See CLAUDE.md` pointer in the other
- `docs/` and README are platform-neutral; no need for two copies
