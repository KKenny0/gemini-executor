---
name: gemini-executor
description: >-
  Orchestrate Antigravity CLI (`agy -p`) as a headless execution worker while
  retaining scoping, permission boundaries, and verification. Trigger when
  delegating bounded implementation, debugging, read-only code review, or
  worktree-isolated edits to `agy` in any project directory.
---

# Gemini Executor

Run Antigravity CLI (`agy`) non-interactively in headless print mode as a bounded execution worker with `--effort high` by default. The orchestrator (Antigravity App, Codex, or Claude Code) owns scoping, permission policy, and independent verification; `agy` owns isolated execution inside the granted boundary. Never invoke this skill from inside an `agy -p` worker session, and always deny `command(agy)` and `command(regex:.*/agy)` via session-only `--settings`.

## Workflow

1. **Scope**: Define `target_dir` (defaulting to the current workspace root), task objective, editable file boundary (or read-only scope), any `--model` / `--effort` override, and the exact verification command (or clean-tree check for read-only tasks). Record a pre-dispatch `git status --porcelain` baseline if the tree already has uncommitted edits. Include two headless rules in every brief: *do not pause to ask confirmation*, and *if an offline sandbox blocks a command, report the exact error instead of looping*.
   - *Done when*: Target directory, allowed paths, headless rules, baseline state, and pass/fail check are explicit in the brief.
2. **Dispatch**: Create an isolated per-run directory (`run_dir=$(mktemp -d "${TMPDIR:-/tmp}/agy-exec.XXXXXX")`) and write `$run_dir/brief.md` (and `$run_dir/ro.json` for read-only runs). Run `agy` on the host (outside any enclosing OS sandbox so `agy` can authenticate and start its own sandbox; keep prep, `jq` parsing, and verification in separate steps). Mount `$run_dir` with `--add-dir "$run_dir"` and pass `--print="Read and execute $run_dir/brief.md"` (avoids `ARG_MAX` and `$(...)` command-substitution breaks in outer prefix-matching rules), along with `--disable-slash-commands`, `--sandbox`, `--effort high`, and `--output-format json`. Omit `--print-timeout` by default so `agy` waits until the turn completes while the orchestrator monitors asynchronously. Capture `stdout` to `$run_dir/out-1.json` and `stderr` to `$run_dir/err-1.txt`.
   - *Done when*: The `agy` process exits and its exit status, `out-1.json`, and `err-1.txt` are captured.
3. **Verify**: Check exit status `0`, confirm `.status == "SUCCESS"` and `.finished_reason == null` in `$run_dir/out-1.json`, read the worker answer via `jq -r '.response // empty' "$run_dir/out-1.json"`, and inspect `$run_dir/err-1.txt` for mode-downgrade warnings or fatal errors. Then verify the workspace directly against the pre-dispatch baseline:
   - *Edit tasks*: Check `git status` and `git diff` (or inspect files outside Git), revert or remediate any out-of-scope edits, confirm no unexpected soft-deny blocked the objective, and run the verification command yourself in `$target_dir`.
   - *Read-only tasks*: Confirm `git status --porcelain` matches the pre-dispatch baseline (soft-denies on non-allowlisted shell commands are expected in read-only mode and do not fail verification if `.response` answered the brief).
   - *Done when*: Status is `SUCCESS` without truncation or mode downgrade, every change matches scope (or matches baseline for read-only), and the verification command passes after the final edit.
4. **Resume or Clean Up**: When verification reveals gaps (cap at 2 follow-up turns before escalating), extract `conv_id=$(jq -er '.conversation_id // empty' "$run_dir/out-1.json")` and continue that exact session via `--conversation "$conv_id"` (never rely on `-c` / `--continue`), writing `$run_dir/delta-2.md` and capturing `$run_dir/out-2.json` / `$run_dir/err-2.txt` so earlier turn logs stay intact, then repeat Step 3. Remove `$run_dir` (and any temporary `git worktree`) before reporting completion. Optionally delete the finished worker conversation with `[ -n "$conv_id" ] && agy conversations clean -y "$conv_id"`.
   - *Done when*: Target directory contains only intended changes, `$run_dir` and temporary worktrees are removed, and all checks pass.

## Dispatch Modes

Default to `--effort high` without pinning `--model` (inheriting `agy`'s configured model). Prefer `--mode=accept-edits --sandbox` with `"toolPermission":"proceed-in-sandbox"` over `--mode=auto` for edits, since `auto` is unavailable on business/enterprise accounts and silently downgrades to `default`. Consult `agy --help` and `agy models` for additional options:

| Task shape | Flags / session `--settings` |
| --- | --- |
| Single-task directory edits | `--mode=accept-edits --sandbox --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)","command(regex:.*/agy)"]}}'` |
| Read-only analysis with read-only shell | `--sandbox --settings "$run_dir/ro.json"` (guardrail for trusted repos; for untrusted repos or strict zero-touch guarantees, run inside a disposable `git worktree --detach`) |
| Model or effort override | `--model <slug>` (verify via `agy models`); omit `--effort high` when `<slug>` encodes an effort suffix or uses a fixed-effort model |
| Extra workspace directories | `--add-dir "$extra_dir"` (repeatable) |
| Concurrent edits on same Git repo | Create `git worktree add "$wt_dir" -b "$branch"` first, then dispatch in `$wt_dir` |
| Scoped unsandboxed command grant | Add exact `command(...)` (or `unsandboxed(...)` on enterprise accounts) entries to `--settings` `permissions.allow` |
| Structured machine-readable return | `--json-schema <schema.json>` (read `.structured_output` from `$run_dir/out-1.json`) |
| Event-level execution trace | `--output-format stream-json` (emits NDJSON lines, not a single JSON object; extract `conversation_id` from `select(.event=="init")` and final payload from `select(.event=="result")`) |
| Hard wall-clock cap (CI / synchronous callers) | `--print-timeout <duration>` (default `0s` waits until completion; omit when monitored asynchronously) |

## Shell Invocation (`zsh` / `bash`)

Create a per-run directory first (inside your normal shell, separate from the unsandboxed `agy` call) and write `$run_dir/brief.md`:

```zsh
run_dir=$(mktemp -d "${TMPDIR:-/tmp}/agy-exec.XXXXXX")
```

Edit task (run directly when already in `$target_dir`; prefix with `cd "$target_dir" &&` only when switching directories—avoid subshell `(` and `$(...)` to preserve outer `command(agy)` prefix matching):

```zsh
cd "$target_dir" && agy \
  --add-dir "$run_dir" \
  --print="Read and execute $run_dir/brief.md" \
  --disable-slash-commands \
  --mode=accept-edits --sandbox --effort high \
  --output-format json \
  --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)","command(regex:.*/agy)"]}}' \
  > "$run_dir/out-1.json" 2> "$run_dir/err-1.txt"
```

Read-only analysis allowing read-only shell inspection (omits `--mode` because `--mode=default` is invalid in `agy`; `"agentMode": ""` + `request-review` keeps default mode so unallowlisted commands soft-deny, while `write_file(*)` blocks all built-in file edits; omits `find` and `rg` since built-in search tools cover them without `-exec`/`--pre` risks):

```zsh
cat > "$run_dir/ro.json" <<'JSON'
{
  "agentMode": "",
  "toolPermission": "request-review",
  "enableTerminalSandbox": true,
  "permissions": {
    "deny": ["write_file(*)", "command(agy)", "command(regex:.*/agy)"],
    "allow": [
      "command(git status)", "command(git diff)", "command(git log)",
      "command(git show)", "command(git blame)", "command(git rev-parse)",
      "command(ls)", "command(wc)"
    ]
  }
}
JSON

cd "$target_dir" && agy \
  --add-dir "$run_dir" \
  --print="Read and execute $run_dir/brief.md" \
  --disable-slash-commands \
  --sandbox --effort high \
  --output-format json \
  --settings "$run_dir/ro.json" \
  > "$run_dir/out-1.json" 2> "$run_dir/err-1.txt"
```

Follow-up iteration on the exact worker session (write `$run_dir/delta-2.md` first, capture to `out-2.json` / `err-2.txt`):

```zsh
conv_id=$(jq -er '.conversation_id // empty' "$run_dir/out-1.json")
cd "$target_dir" && agy \
  --conversation "$conv_id" \
  --add-dir "$run_dir" \
  --print="Read and execute $run_dir/delta-2.md" \
  --disable-slash-commands \
  --mode=accept-edits --sandbox --effort high \
  --output-format json \
  --settings '{"toolPermission":"proceed-in-sandbox","permissions":{"deny":["command(agy)","command(regex:.*/agy)"]}}' \
  > "$run_dir/out-2.json" 2> "$run_dir/err-2.txt"
```
