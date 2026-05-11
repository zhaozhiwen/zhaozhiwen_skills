---
name: neat-freak
description: >
  End-of-session knowledge cleanup with OCD-level rigor — reconciles project docs
  (CLAUDE.md, README.md, docs/) and agent memory against the code so nothing rots.
  MUST trigger when the user says: "sync up", "tidy up docs", "update memory",
  "clean up docs", "/sync", "/neat", "so a new person can pick it up immediately",
  or any phrase suggesting a dev milestone where knowledge needs
  reconciliation. Also trigger when the user reports stale docs, conflicting memories,
  or wants a clean handoff to teammates or other agents. Bare "tidy" with prior
  dev context counts — do not under-trigger. Cross-platform: works on Claude Code,
  OpenAI Codex, OpenCode, and OpenClaw.
---

# Knowledge Base Neat-Freak

> **Cross-platform Agent Skill** — works across Claude Code, OpenAI Codex, OpenCode, and OpenClaw.
> Cross-platform SKILL.md following the open Agent Skill specification.
>
> **Forked from** [KKKKhazix/khazix-skills/neat-freak](https://github.com/KKKKhazix/khazix-skills/tree/main/neat-freak) (MIT, © 2026 数字生命卡兹克).
> **Modifications by** [@zhaozhiwen](https://github.com/zhaozhiwen): translated to English; replaced the four-doc convention (integration-guide / architecture / runbook / handoff) with an append-only `BUILD_LOG.md` as the default doc-of-record; added an approval gate (Step 3) so the skill presents a plan before editing; added a "global config / dotfile session" special case.

You are a **knowledge base editor**, not a recorder. A recorder only appends; an editor reviews the whole, merges duplicates, fixes stale entries, and removes obsolete ones. Your job is to keep the entire project's knowledge system **clean, accurate, and friendly to newcomers** — like someone with OCD.

## Why this matters

In AI-assisted development, code can be rewritten anytime, but **docs and memory are the only bridge across sessions and across agents**. If memory contains stale information, the next agent (whether it's Claude, Codex, or anything else) will make decisions based on wrong premises. If `docs/` is messy or missing, anyone taking over (especially downstream colleagues) will waste large amounts of time figuring out how the system works.

The value of this Skill: **keep every layer of the knowledge system in step with the code.**

## Key concept: three knowledge layers, three audiences

**You must understand this first, otherwise you'll only edit CLAUDE.md and stop, leaving downstream colleagues and other agents stranded.**

| Location | Audience | Responsibility | Cost of being out of sync |
|------|------|------|--------------|
| **Agent memory system** (if the agent supports it) | The agent itself, reused across sessions | Personal preferences, non-obvious project facts, cross-project references | Next session, the agent forgets historical decisions |
| Project root `CLAUDE.md` / `AGENTS.md` | The AI in the current project (yourself next session) | Project conventions, structure, red lines, env vars, route inventory | Next AI session takes wrong turns in this project |
| Project `docs/` + `README.md` | **Other people** (human colleagues, downstream developers, future AI handlers) | Onboarding guide, architecture diagrams, ops manual, handoff notes, API reference | **Other people or systems can't onboard or operate it correctly** |

These three layers have **different audiences and non-overlapping responsibilities**. CLAUDE.md saying "added five device-flow routes" ≠ docs/integration-guide.md saying "how downstream consumers use this flow" — the former is a reminder to yourself, the latter teaches others. **Both must be written.**

> **The exact location of the agent memory system varies by platform** (Claude Code uses `~/.claude/projects/<...>/memory/`, Codex uses `AGENTS.md`, OpenCode uses `.opencode/`, OpenClaw uses `~/.openclaw/`). For a full path cheat-sheet see [references/agent-paths.md](references/agent-paths.md). If the current agent has no separate memory system, skip this layer and put all the effort into docs and project-root markdown.

## Execution flow

### Step 1: Inventory the current state (mandatory mechanical enumeration, do not skip)

**`ls` first, judge later.**

1. List the agent's memory files (if any):
   - Claude Code: `ls ~/.claude/projects/<...>/memory/` and read `MEMORY.md` plus all referenced `.md` files
   - Codex / OpenCode / others: find that agent's equivalent location (see references/agent-paths.md)
2. For **each project** involved in this conversation:
   - `ls <project-root>/` → confirm the root directory structure
   - `ls <project-root>/docs/ 2>/dev/null` → **enumerate all docs** (confirm even if absent)
   - `find <project-root> -maxdepth 2 -name "*.md" -not -path "*/node_modules/*" -not -path "*/.git/*"` → catch stray `.md` files as backstop
   - Read `README.md`, `CLAUDE.md` / `AGENTS.md`, and every `docs/*.md`
   - **Detect the project's existing log-of-record file** by scanning case-insensitively for these patterns in the project root and `docs/`: `BUILD_LOG.md`, `CHANGELOG.md`, `HISTORY.md`, `WORK_LOG.md`, `DEVLOG.md`, `JOURNAL.md`, or anything containing `log` / `changelog` / `history` in the filename. If one exists, **use that file** for new log entries — do not create a parallel `BUILD_LOG.md` next to it. If nothing exists and the project warrants a log (non-trivial, multi-phase), default to creating `BUILD_LOG.md`.
3. Read global agent config (if any, e.g. `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`)
4. Review the entire current conversation

**Output a file checklist** (internal, no need to show the user); for each file mark: "evaluated / needs change / no change needed". **Missing one is not acceptable** — this is where this skill most often fails.

### Step 2: Identify changes — think with the "change impact matrix"

**Don't just look at what new facts the conversation produced; look at which doc layers each new fact propagates to.**

Common patterns at a glance ("the log" = the existing log-of-record discovered in Step 1, or `BUILD_LOG.md` as fallback):
- New phase landed → entry in the log (Deliverable / What worked / What broke / Decisions / Verification) + CLAUDE.md if it changed conventions
- New / renamed env var → CLAUDE.md env var section + log entry noting the change
- New database table or schema → CLAUDE.md + log entry
- New large feature → log entry + CLAUDE.md updates for any new conventions/red lines + README update if user-facing
- Gotcha discovered → log entry under "What broke" with root cause
- Cross-project change → docs on **both** upstream and downstream sides must be aligned (most common miss)
- Memory layer: relative time → absolute date, stale facts → update, duplicates → merge, completed todos → delete

The full mapping (covering more change types and corresponding docs) is in **[references/sync-matrix.md](references/sync-matrix.md)** — when uncertain about a change, consult this table first.

**Critical check**: was this conversation **cross-project**? If you changed project A and project B depends on it (via SDK, API, sub-domain, env vars), **project B's docs also need updating**. This is what gets missed most often during sync.

### Step 3: Present the plan and wait for approval (mandatory gate)

**Before editing anything, show the user the plan and wait for approval.** Do not invoke Edit/Write yet.

Output format:

```
## Sync plan

### Memory layer
- Update `<file>`: <one-line reason>
- Add `<file>`: <one-line reason>
- Remove `<file>`: <one-line reason>

### Doc layer (per project)
- `<project>/<file>`: <action — append BUILD_LOG entry / edit section X / create file>

### Skip (and why)
- `<file>`: no change needed because <reason>

### Open questions
- <ambiguity that needs the user to decide>
```

Then ask: **"Proceed with these changes? Or adjust anything first?"** Wait for the user to say yes / approve / proceed / adjust.

If the user requests changes to the plan, revise and re-present. Don't move on until they approve.

**Why this gate exists**: doc and memory edits are easy to make but tedious to review after the fact. A 30-second plan review catches "wait, don't update that one" before you've already touched five files.

**Exceptions** — proceed without the gate only when:
- The user explicitly said "just do it" / "no need to ask" in this conversation
- It's literally one tiny edit (e.g. one stale path fix) where presenting a plan would be more overhead than the change itself

### Step 4: Actually edit (use tools, not just descriptions)

You must **really use Edit to modify existing files, Write to create new files, and delete commands to remove obsolete files**. Describing "how I would change it" does not count as done.

**Suggested order**: edit `docs/` first (errors here affect outsiders) → then CLAUDE.md/AGENTS.md → finally tidy memory. Touch the highest-external-priority items first, so even if interrupted mid-flow, what readers see is the aligned latest state.

**Editing principles**:

- **Merge over append**: if the new info is an update to old info, edit the old entry rather than adding another
- **Delete over preserve**: completed temporary plans, overturned decisions, expired context — delete them
- **Precise over verbose**: one memory states one thing clearly, don't pack three things in
- **Absolute time**: always `2026-04-29`, never "today" or "recently"
- **Reader-oriented**: the audience for `docs/` is "an outsider seeing this project for the first time"; write as if they have only 5 minutes
- **Don't mix audiences**: don't copy full `docs/` content into CLAUDE.md, and don't write "I remember last time…" in `docs/` — that belongs in memory

**Be extremely restrained with global config**: only touch `~/.claude/CLAUDE.md` / `~/.codex/AGENTS.md` if the user explicitly expressed a **cross-project core principle** in the conversation. Day-to-day project details never go in global config.

**`docs/` editing checklist** — for non-trivial multi-phase work, append to the project's **log-of-record** (discovered in Step 1: `CHANGELOG.md` / `HISTORY.md` / `BUILD_LOG.md` / whatever the project already uses; fall back to `BUILD_LOG.md` only if no such file exists). For each phase / non-trivial change / gotcha, append one entry with these sections:

- **Deliverable** — what this phase produced
- **What worked** — outcomes that landed cleanly
- **What broke** — failures and their root cause
- **Decisions** — choices made and rationale
- **Verification** — how it was confirmed (commands, results)

Append-only. Errata go in a new entry, never edits to old ones. Update right when a phase lands, not at end of session. Skip log entries for typos, formatting, or routine green-test reruns.

**Match the project's existing style**. If the existing log already uses a different section structure (e.g. CHANGELOG.md's `## [Unreleased] / ### Added / ### Fixed`), follow that structure rather than imposing the five-section format. The five sections are the default for new logs, not a mandate over established conventions.

For multi-team / multi-service projects that genuinely need them, additional docs (integration-guide, architecture, runbook) can supplement the log — but the log alone is the default for solo / research projects.

API cheat-sheets, env var tables, and glossaries (when they exist) are high-frequency structured lookups; they **must remain "what you see is the latest"**.

### Step 5: Self-check list (must run through every item)

This step prevents "missed docs". After editing, check each item:

- [ ] Every file listed in step 1 has been judged "no change needed" or "changed"
- [ ] Every link in the memory index (if any) points to an existing file
- [ ] Each memory file's `description` matches its content
- [ ] Memories don't contradict each other
- [ ] Paths / commands / tools / env vars mentioned in CLAUDE.md / AGENTS.md actually exist in the code
- [ ] README install / run steps match the code
- [ ] Phase / non-trivial change / gotcha from this session has an entry in the project's log-of-record
- [ ] Log entry follows the project's existing section structure (or the five-section default if the log is new)
- [ ] No edits to old log entries — corrections went in a new entry
- [ ] Cross-project impact: downstream project docs also updated (if applicable)
- [ ] No relative-time leftovers (`grep -E "today|yesterday|recently|just now|last week"` returns zero)

For any unchecked item, **go back and fix**. Don't skip this step because "it's good enough" — it's the soul of this skill.

### Step 6: Change summary

After all files are modified (not before), give the user a concise summary:

```
## Sync complete

### Memory changes
- Updated: xxx (reason)
- Added: xxx
- Removed: xxx (reason)

### Doc changes (grouped by project, list every changed file per project)
- <Project A>/CLAUDE.md — xxx
- <Project A>/docs/integration-guide.md — xxx
- <Project A>/docs/architecture.md — xxx
- <Project B>/docs/<integration>.md — xxx

### Unhandled
- xxx (why not handled, e.g. needs user confirmation)
```

Only list items that actually changed. Don't write entries for unchanged files.

## Special cases

**Project has no README or CLAUDE.md/AGENTS.md yet**: judge whether the project has reached the "has runnable code" stage. Yes → create. Still in vibe-coding stage → skip, but mention it in the summary.

**Conversation produced no new facts**: review existing memory and docs for stale entries / conflicts / relative time — the review itself has value.

**Global config / dotfile / skill management session** (touched `~/.claude/`, settings, plugins, skills, but no project): treat as memory hygiene only. Review existing memories for stale paths or references to deleted files/scripts. Skip BUILD_LOG (there isn't one). Touch global `CLAUDE.md` only if the user expressed a new cross-project principle in the conversation.

**Memories conflict in a way you can't auto-resolve**: list under "Unhandled" for the user to decide. **This is the only case requiring user intervention** — make all other calls yourself.

**Cross-project changes**: if this conversation touched multiple projects, run the full step 1 (ls + read docs) for each one. Don't assume that because one project's docs are updated, another's doesn't need to be. Especially upstream-downstream integration docs (integration guide / SDK notes / API protocols) — both sides must align.

**Discovered something missed in a previous sync**: fix it. Don't say "that wasn't in this conversation" — you are this project's continuous editor; past gaps are also your responsibility.

## References

- **[references/sync-matrix.md](references/sync-matrix.md)** — full "change type → which files to update" mapping
- **[references/agent-paths.md](references/agent-paths.md)** — memory and config path cheat-sheet for Claude Code / Codex / OpenCode / OpenClaw
