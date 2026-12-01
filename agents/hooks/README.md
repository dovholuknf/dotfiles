# hooks/

The machine-enforced versions of the rules in the prose modules. Prose can be ignored by an agent
that's having a confident day; a hook returning `{decision: "block"}` cannot.

## What's where

The actual hook scripts live under `../../claude/hooks/` (one directory up, then into `claude/hooks/`).
They are NOT duplicated here. This README explains which hook enforces which rule and how to wire them
into your `~/.claude/settings.json`.

## The hooks

### `pre-tool-use-hook.ps1`

Blocks Bash footguns. Maps to rules in `../tooling.md`:

- `git -C <path>` or `git --git-dir=<path>` -> blocked.
- bare `find ...` -> blocked.
- `gh api` that doesn't start with `gh api -X GET` -> blocked (PR inline-comments endpoint is the
  documented exception).
- inline-env-prefixed docker (`FOO=bar docker ...`) -> blocked. Pass env via `-e`, compose, or
  `--env-file`.

### `atrium.exe hook`

Not a script here. The atrium binary routes permission requests to my private multi-agent hub and
reports session, turn, and tool state to its board. It replaced the old pwsh session-state and
atrium hooks.

## How to wire them

The wiring lives in `../../claude/settings.json` (which is symlinked into `~/.claude/settings.json`).
The full file is checked in; if you adopt this, copy `claude/settings.json` from this repo into your
own dotfiles, adjust the file paths under `hooks/...` to match where you put the scripts, and
symlink it into your `~/.claude/settings.json`.

Hooks that match one event run in parallel. The static guards in `pre-tool-use-hook.ps1` still win:
an atrium-approved `FOO=bar docker ...` is still blocked.

## How to adapt for your own setup

If you fork this template:

1. Decide which Bash patterns YOU want blocked. The list above is mine. Yours may differ.
2. Edit `pre-tool-use-hook.ps1` to add / remove regex patterns. Each pattern returns a
   `{decision: "block", reason: "<your message>"}` JSON object.
3. Skip the `atrium.exe` hooks unless you also adopt atrium (they're pointless without the hub).

## Why hooks beat prose

I've watched many agents read "don't use `;` to chain commands" and then run `cd /path && cmd ;
other-cmd` thirty minutes later. The hook is the authoritative answer; prose is the explanation. Ship
both.
