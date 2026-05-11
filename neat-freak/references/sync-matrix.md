# Change Impact Matrix

When you're unsure "which files this change should sync to", consult this table.

## Code-layer change → doc-layer change

The default doc-of-record is the project's **log-of-record** — the existing log file detected during Step 1 (commonly `CHANGELOG.md`, `HISTORY.md`, `BUILD_LOG.md`, `WORK_LOG.md`, `DEVLOG.md`, or similar). If the project has none and warrants one, default to creating `BUILD_LOG.md`. In the table below, "the log" refers to whichever file is in use.

CLAUDE.md captures conventions and red lines. README captures user-facing setup. Anything else is optional and only used when the project genuinely needs it.

| What happened in this conversation | Files to update |
|---|---|
| New phase / milestone landed | Log entry + CLAUDE.md if conventions changed |
| New / renamed env var | CLAUDE.md env var section + log entry noting the change |
| New database table / column / schema | CLAUDE.md + log entry |
| New / changed user flow | README CLI examples + log entry |
| New large feature | Log entry + CLAUDE.md if new conventions/red lines + README if user-facing |
| Gotcha / non-obvious bug discovered | Log entry under "What broke" (or the equivalent section in the project's existing log style) with root cause |
| New term / renamed concept | Global search-and-replace of the old term + log entry if it affects callers |
| Deployment / infrastructure change | CLAUDE.md deployment section + log entry |
| Downstream project integration changed | Downstream project's docs/integration notes + upstream log entry |
| New API / route (only for projects that expose APIs) | CLAUDE.md route inventory + log entry |
| Global config / dotfile / skill management session (no project touched) | Memory hygiene only — review existing memories for stale paths/scripts/refs; no log entry needed. Touch `~/.claude/CLAUDE.md` only if the user expressed a new cross-project principle |

## Log entry format

**Match the project's existing style first.** If the log already follows Keep-a-Changelog (`## [Unreleased] / ### Added / ### Fixed / ### Changed`), continue that style. If the log uses freeform dated entries, match that.

**Default five-section format** (for new logs, or logs that don't already have a structure):

- **Deliverable** — what this phase produced
- **What worked** — outcomes that landed cleanly
- **What broke** — failures and their root cause (this is where gotchas live)
- **Decisions** — choices made and rationale
- **Verification** — how it was confirmed (commands run, results observed)

**Append-only.** Errata always go in a new entry, never edit old ones. Update right when a phase lands, not at end-of-session. Skip log entries for typos, formatting tweaks, or routine green-test reruns.

## Memory-layer changes

| Situation | How to handle |
|---|---|
| Stale fact | Edit the memory file, also update the index (e.g. MEMORY.md) description |
| Relative time ("today", "recently") | Convert all to absolute dates (`2026-04-29` instead of "today") |
| Duplicate records (multiple entries about the same thing) | Merge into one, update the index |
| Completed todos | Delete — the knowledge base is not a historical archive |
| Overturned decisions | Delete the old entry, keep the new decision |
| One-shot context only used once across sessions | Delete |

## Cross-project impact check

The most commonly missed scenarios:

- **Upstream API changed → downstream consumer docs**: protocol changes must align on both sides
- **Shared sub-domain / route / env var changed → setup docs of every consumer project**
- **Auth platform changed → integration notes of every connected app**
- **Shared component / infrastructure upgraded → version-numbered references in every project**

How to judge: does this change involve an SDK, a sub-domain, shared config, or a cross-process protocol? If yes, search every dependent project for docs mentioning it.

## When the log alone is not enough

For most solo / research projects, log + CLAUDE.md + README is sufficient. Add separate docs only when there's a real audience for them:

- **Multiple human contributors** → may want a separate `architecture.md` or onboarding doc
- **External API consumers** → may want a separate `integration-guide.md` with curl / SDK examples
- **Production deployment with on-call** → may want a separate `runbook.md` with smoke commands and troubleshooting

Don't pre-create these for hypothetical future readers. If they don't exist yet, the log absorbs all of it.
