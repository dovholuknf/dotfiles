# claude/

claude-code configuration tracked in version control. Symlinked into `~/.claude/` so changes are committable.

It assumes [atrium](https://github.com/dovholuknf/atrium) runs every session. `settings.json` calls
`C:/Users/claude/.atrium/bin/atrium.exe` on every hook event (see "Hook flow" below). Without atrium installed, each of
those hooks errors.

## Layout

```
claude/
  hooks/
    pre-tool-use-hook.ps1     # the gatekeeper: blocks a handful of footguns
    filler-guard.ps1          # UserPromptSubmit check for filler phrasing
    hook-timing.ps1           # dot-sourced by hooks, logs a run over 5s
  agents/
    persona.md                # claude-code subagent that reads the agents/ pack at runtime
                              # symlinked into ~/.claude/agents/persona.md
  settings.json               # permissions, hook bindings, statusline
```

## How it's wired in

After cloning the dotfiles repo, run (in a pwsh shell where the symlink target is writable; Developer Mode or
elevation required):

```powershell
$dst = "$env:DOTFILES\claude"
New-Item -ItemType SymbolicLink -Path $HOME\.claude\hooks         -Target "$dst\hooks"
New-Item -ItemType SymbolicLink -Path $HOME\.claude\settings.json -Target "$dst\settings.json"
```

After that, edits to either side resolve through the link. `git status` in the dotfiles repo will show your changes.

## Hook flow

`settings.json` wires these events. Every `atrium.exe` hook reports to the atrium board, which tracks session and turn
state.

| Event | Hooks fired |
| --- | --- |
| `PreToolUse` (every tool call) | `atrium.exe hook --event permission`, `pre-tool-use-hook.ps1`, `atrium.exe hook --event tool-start` |
| `PostToolUse` / `PostToolUseFailure` | `atrium.exe hook --event tool-end` / `tool-failed` (async) |
| `UserPromptSubmit` | `filler-guard.ps1`, `atrium.exe hook --event prompt`, `clint.exe rw` |
| `Stop` | `atrium.exe turn --event end` |
| `Notification` | `atrium.exe hook --event notification` |
| `SessionStart` / `SessionEnd` | `atrium.exe session --event start` / `end` |
| `SubagentStart` / `SubagentStop` | `atrium.exe hook --event subagent-start` / `subagent-end` |
| `PreCompact` | `atrium.exe session --event compact` |

## What `pre-tool-use-hook.ps1` blocks

On `Bash` tool calls, the hook emits `{decision: "block", reason: "..."}` for:

- `git -C <path>` or `git --git-dir=<path>`. Run `cd` first.
- bare `find ...`. Use glob patterns.
- `gh api` that does not start with `gh api -X GET`. The only exception is the PR inline-comments endpoint.
- inline env-prefixed docker: `FOO=bar docker ...`. Pass env via `docker run -e VAR=val`, a compose block, or
  `--env-file`. Allows `sudo docker`, `time docker`, `docker run -e FOO=bar` and other prefixes that are not
  bash variable assignments.

## Adding a new hook

1. Drop the script in `claude/hooks/`.
2. Wire it under the right event in `claude/settings.json`. Use the same `pwsh -NoProfile -File ...` invocation
   pattern the existing hooks use, with a `"timeout"` in seconds.
3. Hooks share stdin with claude's payload (JSON). Read with `[Console]::In.ReadToEnd()` and parse. Anything you
   write to stdout that is valid JSON with a `decision` key is interpreted by claude. Anything else is logged but
   not acted on.
4. Hooks must exit `0`. A non-zero exit is treated as an error and may surface to the user.

## Safety

- `settings.json` is committed. Audit it for tokens or per-user secrets before pushing if you ever paste anything in.
  At time of writing it only contains permission lists, hook commands, and the statusline pointer.
- The `permissions.deny` block forbids destructive git, `.env*` reads, secrets dirs, `~/.aws/`, and the `E:` drive
  (a separate mount this user keeps off-limits to claude).
