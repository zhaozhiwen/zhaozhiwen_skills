# zhaozhiwen_skills

A small collection of AI agent skills I use day to day. Cross-platform — works with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenAI Codex](https://github.com/openai/codex), [OpenCode](https://opencode.ai), and [OpenClaw](https://github.com/openclaw). Follows the [Agent Skills](https://agentskills.io) open standard.

## Skills

| Skill | What it does |
|---|---|
| [neat-freak](./neat-freak) | End-of-session knowledge cleanup — reconciles project docs (CLAUDE.md, README.md, `docs/BUILD_LOG.md`) and agent memory against the code so nothing rots. Asks for approval before editing. |

## Install

**Claude Code** (also picked up by OpenCode):

```bash
git clone https://github.com/zhaozhiwen/zhaozhiwen_skills.git
cp -r zhaozhiwen_skills/neat-freak ~/.claude/skills/
```

**OpenClaw**:

```bash
cp -r zhaozhiwen_skills/neat-freak ~/.openclaw/skills/
```

**Codex** (global or per-project):

```bash
cp -r zhaozhiwen_skills/neat-freak ~/.codex/skills/
# or for a single project:
cp -r zhaozhiwen_skills/neat-freak <project-root>/.codex/skills/
```

Restart the agent (or reload skills) and the skill will appear in the available-skills list.

## License

MIT — see [LICENSE](./LICENSE). `neat-freak` is forked from [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) (MIT, © 2026 数字生命卡兹克) with substantial modifications; see the attribution block at the top of `neat-freak/SKILL.md` for details.
