# Study Agent — Claude Code entry point

This repo is shared between GitHub Copilot and Claude Code. The source of truth lives in `.github/`; this file only imports it. Skills are exposed to Claude Code through the `.claude/skills` symlink to `.github/skills`.

@.github/copilot-instructions.md
@.github/agents/study-agent.agent.md

## Claude Code tool mapping

The instructions above were written for Copilot. In Claude Code, read them as:

- `#tool:vscode/askQuestions` → use the `AskUserQuestion` tool.
- `#tool:agent/runSubagent` → use the `Agent` tool (one subagent per chapter/part, ask it to return only a short digest).
- Copilot tool names in frontmatter (`read`, `edit`, `search`, `execute`, `web`) → `Read`, `Edit`/`Write`, `Grep`/`Glob`, `Bash`, `WebFetch`/`WebSearch`.
- "Skills" and slash commands map to Claude Code skills of the same name (e.g. `/start-study`, `/quiz-me`).
