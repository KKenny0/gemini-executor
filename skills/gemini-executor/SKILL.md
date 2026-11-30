---
name: gemini-executor
description: >-
  Orchestrate Antigravity CLI (`agy -p`) as a headless execution worker while
  retaining scoping, permission boundaries, and verification. Trigger when
  delegating bounded implementation, debugging, read-only code review, or
  worktree-isolated edits to `agy` in any project directory.
---

# Gemini Executor

Run Antigravity CLI (`agy`) non-interactively in headless print mode as a bounded execution worker with `--effort high` by default. The orchestrator (such as Antigravity App, Codex, or Claude Code) owns scoping, permission policy, and independent verification; `agy` owns isolated execution inside the granted boundary. Always deny `command(agy)` via session-only `--settings` so worker sessions never recurse into `agy`.

## Workflow

1. **Scope**: Define `target_dir` (defaulting to the current workspace root), task objective, editable file boundary (or read-only scope), dispatch mode, any `--model` / `--effort` override, and the exact verification command (or clean-tree check for read-only tasks).
   - *Done when*: Target directory, allowed paths, permission mode, and pass/fail check are explicit in the brief.
2. **Dispatch**: Write the brief to a temporary file outside tracked source directories (e.g., `/tmp/`). Run `agy` from `$target_dir` on the host (outside any enclosing OS sandbox so `agy` can authenticate and launch its own sandbox) with `--print="$(cat "$brief_path")"`, `--disable-slash-commands`, `--effort high`, `--output-format json`, `--print-timeout 15m`, and session-only `--settings` denying `command(agy)`. Capture `stdout` to `$out_path` and `stderr` to `$err_path`.
   - *Done when*: The `agy` process exits and both `$out_path` and `$err_path` are captured.
3. **Verify**: Check exit status `0`, confirm `.status == "SUCCESS"` and `.finished_reason == null` in `$out_path`, and inspect `$err_path` for headless soft-deny or mode-downgrade warnings (`agy -p` exits `0` even when an unapproved tool call is soft-denied). Then inspect the workspace directly:
   - *Edit tasks*: Check `git status` and `git diff` (or inspect files directly outside Git) and run the verification command yourself in `$target_dir`.
   - *Read-only tasks*: Confirm `git status --porcelain` (or target directory state) is unchanged.
   - *Done when*: No soft-deny/truncation occurred, every modified file is accounted for within scope (or zero files changed for read-only), and the verification command passes after the final edit.
4. **Resume or Clean Up**: When verification reveals gaps, extract `conv_id=$(jq -r '.conversation_id' "$out_path")` and continue that exact session from `$target_dir` with `--conversation "$conv_id"` (never rely on `-c` / `--continue`), passing the same mode and `--settings` flags plus exact failure evidence, then repeat Step 3. Remove all temporary brief, settings, output, and error files (and any temporary `git worktree`) before reporting completion. Optionally prune the finished worker conversation with `agy conversations clean -y "$conv_id"`.
   - *Done when*: Target directory contains only intended changes, temporary files/worktrees are removed, and all checks pass.

## Dispatch Modes

Default to `--effort high` without pinning `--model` (inheriting `agy`'s configured model). Prefer `--mode=accept-edits --sandbox` with `"toolPermission":"proceed-in-sandbox"` over `--mode=auto` for edits, since `auto` is unavailable on business/enterprise accounts and silently downgrades to `default`. Consult `agy --help` and `agy models` for additional options:

| Task shape | Flags / session `--settings` |
| --- | --- |
| Single-task directory edits | `--mode=accept-edits --sandbox --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)"]}}'` |
| Read-only analysis with read-only shell | `--settings "$ro_settings"` (see Read-Only invocation below; hard-blocks writes and soft-denies non-allowlisted commands) |
| Model or effort override | `--model <slug>` (verify via `agy models`); omit `--effort high` when `<slug>` encodes an effort suffix or uses a fixed-effort model |
| Extra directories in workspace | `--add-dir "$extra_dir"` (repeatable) |
| Concurrent edits on same Git repo | Create `git worktree add "$wt_dir" -b "$branch"` first, then dispatch inside `$wt_dir` |
| Scoped unsandboxed command grant | Add exact `command(...)` (or `unsandboxed(...)` on enterprise accounts) entries to `--settings` `permissions.allow`; use `--dangerously-skip-permissions` only when explicitly authorized in an isolated environment (keep `deny: ["command(agy)"]`) |
| Structured machine-readable return | `--json-schema <schema.json>` (read `.structured_output` from `$out_path`) |
| Event-level execution trace | `--output-format stream-json` |

## Shell Invocation (`zsh` / `bash`)

Edit task (`--print=` prevents flag-parsing collisions if the brief starts with `-`; `--disable-slash-commands` prevents `/` prompts from triggering slash commands):

```zsh
(cd "$target_dir" && agy \
  --print="$(cat "$brief_path")" \
  --disable-slash-commands \
  --mode=accept-edits --sandbox --effort high \
  --output-format json --print-timeout 15m \
  --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)"]}}' \
  > "$out_path" 2> "$err_path")
```

Read-only analysis allowing read-only shell inspection (runs in `default` + `request-review` inside the sandbox so unallowlisted commands soft-deny in headless mode, while `deny` hard-blocks all file writes and `agy` recursion; still verify clean `git status` afterward):

```zsh
cat > "$ro_settings" <<'JSON'
{
  "agentMode": "",
  "toolPermission": "request-review",
  "enableTerminalSandbox": true,
  "permissions": {
    "deny": ["write_file(*)", "command(agy)"],
    "allow": [
      "command(git status)", "command(git diff)", "command(git log)",
      "command(git show)", "command(git blame)", "command(git rev-parse)",
      "command(rg)", "command(find)", "command(ls)", "command(wc)"
    ]
  }
}
JSON

(cd "$target_dir" && agy \
  --print="$(cat "$brief_path")" \
  --disable-slash-commands \
  --effort high \
  --output-format json --print-timeout 15m \
  --settings "$ro_settings" \
  > "$out_path" 2> "$err_path")
```

Follow-up iteration on the exact worker session:

```zsh
conv_id=$(jq -r '.conversation_id' "$out_path")
(cd "$target_dir" && agy \
  --conversation "$conv_id" \
  --print="$(cat "$delta_path")" \
  --disable-slash-commands \
  --mode=accept-edits --sandbox --effort high \
  --output-format json --print-timeout 15m \
  --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)"]}}' \
  > "$out_path" 2> "$err_path")
```
