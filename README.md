# gemini-executor

An Agent Skill for orchestrating Antigravity CLI (`agy -p`) as a bounded, non-interactive execution worker with `--effort high` by default while keeping scoping, permission control, soft-deny inspection, and independent verification in the orchestrator.

## Prerequisites

- [Antigravity CLI](https://antigravity.google/docs/cli/reference) (`agy`) installed and authenticated (`agy --help` and `agy models` work).
- `jq` installed for reading the JSON output envelope (`conversation_id`, `status`, `finished_reason`, `response`, `structured_output`).
- When orchestrating from Antigravity App on macOS, allow outer `command(agy)` execution outside the App's terminal sandbox so `agy` can authenticate and launch its own native Seatbelt sandbox without nested `sandbox-exec` conflicts.

## Install

### Antigravity App (or shared Antigravity config)

Symlink the skill into Antigravity's global skills directory:

```zsh
git clone git@github.com:KKenny0/gemini-executor.git
ln -s "$(pwd)/gemini-executor/skills/gemini-executor" ~/.gemini/config/skills/gemini-executor
```

Recursion prevention is enforced at runtime via session-only `--settings` (`"deny": ["command(agy)"]`), so worker sessions spawned by `agy` cannot invoke `agy` recursively even when sharing `~/.gemini/config/skills/`.

### Codex CLI or Claude Code

```zsh
# Codex CLI
ln -s "$(pwd)/gemini-executor/skills/gemini-executor" ~/.codex/skills/gemini-executor

# Claude Code
ln -s "$(pwd)/gemini-executor/skills/gemini-executor" ~/.claude/skills/gemini-executor
```

### Cross-agent install via `skills` CLI

```zsh
npx skills add KKenny0/gemini-executor -g
```

## Structure

```text
skills/
  gemini-executor/
    SKILL.md
```

## License

[MIT](./LICENSE)
