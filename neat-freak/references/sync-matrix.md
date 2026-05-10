# Change Impact Matrix

When you're unsure "which files this change should sync to", consult this table.

## Code-layer change → doc-layer change

The default doc-of-record is **`docs/BUILD_LOG.md`** (append-only, one entry per phase / non-trivial change / gotcha). CLAUDE.md captures conventions and red lines. README captures user-facing setup. Anything else is optional and only used when the project genuinely needs it.

| What happened in this conversation | Files to update |
|---|---|
| New phase / milestone landed | `docs/BUILD_LOG.md` entry + CLAUDE.md if conventions changed |
| New / renamed env var | CLAUDE.md env var section + BUILD_LOG entry noting the change |
| New database table / column / schema | CLAUDE.md + BUILD_LOG entry |
| New / changed user flow | README CLI examples + BUILD_LOG entry |
| New large feature | BUILD_LOG entry + CLAUDE.md if new conventions/red lines + README if user-facing |
| Gotcha / non-obvious bug discovered | BUILD_LOG entry under "What broke" with root cause |
| New term / renamed concept | Global search-and-replace of the old term + BUILD_LOG entry if it affects callers |
| Deployment / infrastructure change | CLAUDE.md deployment section + BUILD_LOG entry |
| Downstream project integration changed | Downstream project's docs/integration notes + upstream BUILD_LOG entry |
| New API / route (only for projects that expose APIs) | CLAUDE.md route inventory + BUILD_LOG entry |
| Global config / dotfile / skill management session (no project touched) | Memory hygiene only — review existing memories for stale paths/scripts/refs; no BUILD_LOG needed. Touch `~/.claude/CLAUDE.md` only if the user expressed a new cross-project principle |

## BUILD_LOG entry format

Every entry should have these five sections:

- **Deliverable** — what this phase produced
- **What worked** — outcomes that landed cleanly
- **What broke** — failures and their root cause (this is where gotchas live)
- **Decisions** — choices made and rationale
- **Verification** — how it was confirmed (commands run, results observed)

**Append-only.** Errata always go in a new entry, never edit old ones. Update right when a phase lands, not at end-of-session. Skip BUILD_LOG entries for typos, formatting tweaks, or routine green-test reruns.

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

## When BUILD_LOG.md is not enough

For most solo / research projects, BUILD_LOG.md + CLAUDE.md + README is sufficient. Add separate docs only when there's a real audience for them:

- **Multiple human contributors** → may want a separate `architecture.md` or onboarding doc
- **External API consumers** → may want a separate `integration-guide.md` with curl / SDK examples
- **Production deployment with on-call** → may want a separate `runbook.md` with smoke commands and troubleshooting

Don't pre-create these for hypothetical future readers. If they don't exist yet, BUILD_LOG.md absorbs all of it.
