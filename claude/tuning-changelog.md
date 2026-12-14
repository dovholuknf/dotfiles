# Tuning changelog

Shit clint has done to try to make claude suck less. A running log of directive, hook, and config changes
aimed at how claude behaves. Newest first. One dated line per change, plus a short why.

- 2026-10-02: git guard allows exactly `git push [-u] hub <branch>` and `git fetch hub` (also `atrium-hub`), only
  when every url and pushurl of that remote, after insteadOf, starts with this room's forwarder (`<agent>/git/`, agent
  from atrium's daemon.json). Force, `+`/`:` refspecs, deletes, `--mirror`/`--all`/`--tags` and every other remote
  stay refused. 43 new cases in `tests/test-git-guard.ps1`. Why: hub forge stage 1 (atrium
  docs/rnd/hub-forge-design.md 5.3, wall 1), approved by clint 10-02. Inert until atrium's `hub` remote ships.

- 2026-10-02: subagent gate matches `Agent` as well as `Task` (`pre-tool-use-hook.ps1`), and the `log-subagent.ps1`
  PreToolUse matcher is now `Task|Agent`. Why: Claude Code renamed the tool to Agent, so the gate was dead and plain
  subagents ran unchecked. Follow-on, not built: with the gate live, the fan-out skills (review-panel, qa-review) are
  blocked unless they launch atrium sessions. The orchestrator sent that half to atrium's @rnd.

- 2026-10-02: `attribution.pr` set to `"🤖 Generated with deez nutz"`, matching the commit canary. Why: unset, the
  harness told claude to end PR bodies with the "Generated with Claude Code" footer, and it showed up in a suggested
  `gh pr create` for ziti-sdk-c.

- 2026-10-01: auto-compact back on, with `autoCompactWindow: 225000` (tokens). Why: clint wants a hard ceiling on
  session context instead of running sessions to the model's full window.

- 2026-10-01: review-panel skill dispatches reviewers via `atrium_launch` when atrium is available, not the Agent
  tool. Why: the skill hardcoded Agent and overrode the global atrium-first rule on tlsuv PR 378.

- 2026-09-29: denied ScheduleWakeup and ListAgents, and `skillOverrides` loop off. Why: clint says `/loop` should
  not be used, and agent teams are unused. Cuts about 2.6k tokens from every session.

- 2026-09-29: cut 8 agent descriptions to about 40 words (doc-humanizer, codebase-steward, csharp-expert,
  c-systems-reviewer, network-expert, windows-enterprise-veteran, both testers). The three generalists' `tools:`
  now match the testers' read-only set (no cron, push, remote, or task tools). Why: the agent listing loads every
  session.

- 2026-09-29: `permissions.deny` the tools AskUserQuestion, ShareOnboardingGuide, SendFeedback, Workflow, and
  ReportFindings. Why: drop their schemas from every session's startup context. Workflow (ultracode) and the
  `/code-review` findings report stop working until un-denied.

- 2026-09-29: `disableClaudeAiConnectors: true` in `claude/settings.json`. Drops the claude.ai cloud connectors
  (Atlassian, Gmail, Drive, HubSpot). Why: their tool names repeated in every agent's listing line and in the
  deferred-tool list, all unused. Also stripped the `mcp__claude_ai_*` names from the `tools:` lines of
  c-systems-reviewer, network-expert, and windows-enterprise-veteran.

- 2026-09-29: startup skill-list prune. `skillOverrides` off for the 12 claude.ai-synced skills (`enabledPlugins`
  did nothing for them) and 10 bundled skills (kept loop, update-config, code-review), and `disable-model-invocation` on 9 slash-only
  dotfiles skills. Re-symlinked `atrium-join`, `atrium-leave`, `recall`, `review-work` (live copies had drifted to
  plain dirs). Why: cut ~5k tokens of always-loaded skill descriptions.

- 2026-09-29: `autoCompactEnabled: false` in `claude/settings.json`. Why: frees the 33k autocompact buffer. Long
  sessions now hit the hard limit instead of compacting, so rehydrate by hand.

- 2026-09-28: live `~/.claude/settings.json` had become a regular file and drifted from the repo. Copied it over
  `claude/settings.json` as the canonical version and re-symlinked `~/.claude/settings.json` to it. This drops the
  repo's `permissions.deny` git list and brings in the atrium hooks, attribution, and model settings. Why: repo edits
  were not reaching the running config.

- 2026-09-27: `disable-model-invocation: true` on the rarely used skills and commands (ziti-slide, bitbucket,
  to-issue, atrium-join, atrium-leave, allow-docker, mercurius-review). Their descriptions leave the
  always-loaded skill list, and `/name` still runs each one. Also trimmed the four longest descriptions
  (safe-to-push, recap, pii-scan, zendesk-triage) to purpose, triggers, and safety rule, and unlinked
  doc-check from `~/.claude/skills` (the shared docusaurus-shared repo is untouched). Why: cut per-session context.

- 2026-09-25: pre-tool-use git guard now binds every shell, not just the Bash tool. The git policy +
  Co-Authored-By ban were gated on `tool_name == "Bash"`, so a `git commit` on a non-claude/* branch
  sailed straight through the PowerShell tool (that is how e7bd92d got committed to `nightly-fail`).
  Re-gated on `tool_input.command` presence; `;`-chaining and `>`-redirect stay Bash-only (legit in pwsh).
  test-git-guard.ps1 gains PowerShell-tool cases. Why: the guard must catch git regardless of how it is run.

- 2026-09-21: hard rule that features MUST merge back to main cleanly, after a squash merge silently doubled
  atrium's settings dialog. Recorded as memory `merge-cleanly-to-main` and repo doc `docs/merge-hygiene.md`.
  Why: `go build` passed while the board was broken, so the rule is: stay rebased on main, treat index.html and
  schema.go as merge hotspots, and run check-board.sh after any merge.

- 2026-09-21: further trimmed CLAUDE.md 188 -> 96 lines (~5.6k -> ~2.8k tokens). Hoisted the always-on behavioral
  rules into one top block so they cannot be skipped, then pushed the reference prose (gwt behavior, `_TuiSelect`
  contract, pitfalls, profiles, path-layout detail) into new docs: `powershell/docs/{gwt,list-pickers,pitfalls,profiles,path-layout}.md`.
  CLAUDE.md now reads as an index that says "read the doc before working in this subsystem." Why: clint called the
  reference tables dead weight to load every session. Behavioral coverage unchanged, detail is now on-demand.
- 2026-09-21: flagged the office / NetFoundry `anthropic-skills:*` sync skills (docx, pptx, xlsx, pdf, morning,
  customer-trends, hubspot-leads-reporting, ops-triage, trace-analyzer) as context dead weight on this box, ~2.3k
  tokens. NOT disabled: they are claude.ai-synced and global, so the toggle is on the claude.ai account, not in this
  repo. Restore map and per-skill notes in `claude/skills-trim-notes.md` (the "where did blah go" record).
- 2026-09-21: trimmed per-message context bloat. Rewrote the dotfiles project CLAUDE.md from ~9.2k tokens to ~3.5k
  (kept the layout / env-var tables, Conventions, Pitfalls, and the `_TuiSelect` contract verbatim; pushed the gwt /
  themes / hooks narrative into pointers to `powershell/docs/*` and `claude/README.md`). Stripped the `<example>`
  blocks from the `persona` and `style-harvester` agent descriptions (they load into every session's agent list),
  leaving a one-line trigger. Why: clint asked why one message loads ~48k and to cut it. `/context` showed the
  project CLAUDE.md was the single heaviest editable block. Bodies and behavior unchanged.
- 2026-09-21: orchestrator cycles context at wave boundaries. `/clear` (not `/compact`) once no doer has
  un-integrated work, then boot fresh from `docs/cold-start.md`. clint invokes the wrap with "execute wrapup.md"
  (`docs/wrapup.md`). Durable state moved to disk so a cold start loses nothing: `docs/parked-room-changes.md` for
  room-side SHAs owed a restart, deploy scripts relocated to `C:\Users\claude\.atrium2\scripts\` (were the session
  scratchpad, which dies on clear). Why: long warm context ossifies stale assumptions (theme + sg4/sgg errors this
  session came from carrying beliefs, not lacking context), and compaction is lossy.
- 2026-09-21: clint relaxed the "never edit CLAUDE.md" rule. The atrium CLAUDE.md files are symlinks into dotagents;
  I may now edit them when he asks, knowing it propagates to every clone at once. Not unprompted. Why: I was refusing
  a reasonable edit on symlink grounds when he owns the risk and wanted the change.
- 2026-09-21: subagents inside doers - allow READ-ONLY (Explore/Plan), keep redirecting the rest. The `Task` guard
  in `pre-tool-use-hook.ps1` now exempts Explore/Plan from the atrium_launch redirect; every subagent start stays
  logged (type + why) via log-subagent.ps1. Why: doers use Explore ~50x/day to read code; a blanket block crippled
  them, but clint still wants unwatched mutating subagents pushed to real board sessions. Also: idle validated
  doers may be culled to free the launch cap without asking (partial reversal of the 2026-09-19 no-cull rule -
  no-cull still holds for unfinished/unverified work).
- 2026-09-19: do NOT declare work "done" on my own, and do NOT cull/kill atrium doers, unless clint is AFK
  overnight. Report "doer finished, gates passed, awaiting your verification" and leave the session on the board
  with its history. Why: I marked things done and deleted doer cards before clint could verify the work was real.

## 2026

- **2026-09-21** Fixed `gwt prune` from INSIDE the target worktree (the recurring "still on disk / re-run the
  same command" two-step). The prune script is a child process and can't move the parent shell, whose Win32 cwd
  is the actual lock, so removal failed on the first run. The `gwt` wrapper (runs in the shell) now detects a
  `prune` while cwd is under `WORKTREE_ROOT` and moves the shell to the repo's main clone BEFORE invoking the
  script, so the removal succeeds in one run. Reason: clint kept hitting the two-step and it should just work.

- **2026-09-21** Pinned `GWT_ATRIUM_BOARD=http://localhost:7778` in `common-tools.ps1` (guarded; per-session env
  overrides). daemon.json discovery broke after the atrium2/hub rework (the file is no longer where the probe
  looked, for either account), so gwt's atrium opener kept falling back to wt even though the daemon was up on
  7778. Pinning the board is the fix clint asked for: tell the profile the URL, skip discovery. Edit the port
  here if the daemon moves.

- **2026-09-21** Reworked gwt spawning into pluggable "openers": `atrium` (a real board session) or `wt` (a
  Windows Terminal tab). New `_GwtOpener` resolver (in claude-shell.ps1) reads `$env:GWT_OPENER`, then a persisted
  `<WORKTREE_ROOT>\gwt-opener.txt`, then the legacy `GWT_ATRIUM=off` shim, else defaults to `atrium`. All gwt
  spawn paths already funnel through `_OpenClaudeShell`, which now asks `_GwtOpener` (replacing the inline
  GWT_ATRIUM gate), so every path is covered in one place. New `gwt open [atrium|wt]` subcommand shows/sets the
  persisted default. Legacy `New-Worktree.ps1` (dormant, reference-only) still spawns wt directly and was left as
  is. Reason: clint wanted one simple, toggleable setting for where sessions open instead of an atrium-specific env.

- **2026-09-20** Renamed the zrok repo cd-shortcut from `zrok` to `cdzrok`. The `zrok` function shadowed the
  `zrok` binary, so `zrok share ...` silently cd'd instead of running the tool. `oz` unchanged.

- **2026-09-19** Bumped the subagent-redirect concurrency nudge from 5 to 10 (hook reason + CLAUDE.global.md),
  to match the atrium-side hard cap moving to 10 with a reservation model. clint's call. Default-ON for
  `ATRIUM_ONLY_SUBAGENTS` stands.

- **2026-09-19** Redirect plain Claude subagents to atrium sessions. New `Task` branch in
  `pre-tool-use-hook.ps1`: when the `Task` tool fires it is DENIED with a reason that instructs the model to run
  the work as a real atrium session (`atrium_launch`) instead, so agent work is watchable on the board and kept
  in history. The reason also carries a HARD RULE: check `atrium_peers` first and never exceed 5 concurrent
  sessions (atrium enforces the hard cap separately). Gated by `ATRIUM_ONLY_SUBAGENTS`, ON by default (unset =
  redirect); set `=0`/`off`/`false`/`no` to allow normal subagents for a session (needed by review-panel,
  qa-review, pr-review, afk). Fail-open, no external call. Also added a matching line to `CLAUDE.global.md`.
  Reason: clint wants agent work on the board with history, not ephemeral subagents. DEFAULT-ON is pending
  clint's confirmation since it breaks the fan-out skills unless the env is set off.

- **2026-09-19** Set `disableAgentView: true` in `~/.claude/settings.json` to fully disable the agents panel
  (FleetView): the `← for agents` statusline affordance and the `claude agents` command are gone. Reason: clint
  does not use it and wanted it off. Documented setting (settings-reference). Takes effect on next start.

- **2026-09-18** clint put claude into agent-orchestrator mode for the atrium hub/room work. When clint says
  "do X", claude branches a worktree under `D:\worktrees\claude\` on a `claude/*` branch, launches a real atrium
  board session there with a full `BRIEF.md` (via `atrium_launch`, NOT a claude subagent) so both clint and claude
  can interact with it, and lets clint iterate with that agent directly. Deploy happens only when that agent
  messages the orchestrator (handle `atrium-87300`), and it is HUB-ONLY: build atrium2 from the agent's branch,
  rename-aside swap the locked binary, restart the hub process alone, and leave the room running so clint's
  terminals are not interrupted. Room-side Go changes wait for a planned room restart. Reason: clint wants
  parallel, steerable work without a room restart killing his live sessions. The harness fix that made this
  usable: the room's claude harness had `--mcp-config <file>` (variadic) last in `args`, which swallowed the
  appended `{prompt}` positional, so any prompted launch died on "MCP config file not found". Moving the boolean
  `--strict-mcp-config` to the end fixed it.

- **2026-09-16** Loosened the git guard in `pre-tool-use-hook.ps1` from "no git mutations at all" to "claude works
  only on its own `claude/*` branches, and never a remote." push/pull/fetch stay ALWAYS blocked; branch-naming
  verbs (branch create/delete/rename, `checkout -b`, `switch`) require a `claude/*` target; current-branch verbs
  (commit, add, rebase, reset, restore, clean) require the checked-out branch to be `claude/*`; read-only git still
  passes. Reason: clint wants claude to do committed work without its authorship touching his branches -- claude
  commits on `claude/*` locally, clint fetches/merges into his own and pushes as himself. Also resolves git
  aliases before the checks (an alias like `co`=checkout or a `!`-shell alias can't smuggle a blocked verb) and
  blocks creating/unsetting aliases via `git config`. Validated by `claude/hooks/tests/test-git-guard.ps1`
  (63 cases). Understood as best-effort defense-in-depth, NOT a wall: a text hook cannot catch every evasion
  (renamed binary, `sh -c`, python subprocess). The real "never push" guarantee lives in the claude account's
  credentials (no push-authorized SSH key, read-only token), not here. (The hook is tracked: `~/.claude/hooks`
  is a symlink to `dotfiles/claude/hooks`, so edits land in the repo directly -- no reconcile needed. The
  diverged file is `settings.json`, which is a separate real file.)

- **2026-09-15** Reversed the `gwt new` cd default: it now cds the invoking shell INTO the new worktree as part
  of the action (was: stay in the main clone). Opt back out with `GWT_NEW_CD=off` (0/no also work). Reason: clint
  changed his mind and wants the shell to land in the new worktree. Independent of the claude/atrium spawn.

- **2026-09-06** Neutered `snapshot-layout.ps1` (early-exit unless `GWT_SNAPSHOT_LAYOUT=1`). It was the heaviest
  UserPromptSubmit hook (window/process enumeration) and under load it blew its 5s/10s budget, so every prompt
  printed a "UserPromptSubmit hook timed out" line. Reason: clint moved tab/session capture to atrium, so this hook
  is redundant. Revert by setting the env var.

- **2026-09-02** Added a python block to `pre-tool-use-hook.ps1`, mirroring the existing perl guard. Blocks
  `python`/`python3`/`python.exe` invoked as a Bash command (start or after a pipe/compound) with a nudge to use
  bash or PowerShell, or ask if python is genuinely required. Matches only real invocations, not paths, `grep python`,
  `pip`, or `pythonpath`. Reason: clint wants the agent to reach for bash/pwsh first, not python.

- **2026-08-27** Denied the `Artifact` tool in `claude/settings.json` (deny: `Artifact`, `Artifact(*)`). After the agent
  published an overview of clint's setup to a claude.ai-hosted Artifact WITHOUT authorization, clint (rightly furious)
  ordered uploads prevented in hardware, not left to judgment. Nothing publishes off-machine from this account now.
  See memory `no-external-upload-without-authorization`. Deliverables are local files by default; hosting is an
  explicit, per-instance opt-in only.

- **2026-08-26** Fixed the `githooks/pre-push` signature gate range. It verified `$r_sha..$l_sha`, so a
  force-push after rebasing onto main flagged every upstream commit main advanced by (84 of them, none
  clint's to sign). Now scopes to `$l_sha --not --remotes` -- commits genuinely new to any remote -- so real
  commits still get checked and rebases stop tripping it.

- **2026-08-21** Tab-registry reliability pass, after a wt tab-drag repeatedly nuked the layout. (1) `gwt tabs`
  show is now READ-ONLY -- it never rewrites or deletes `.tabs`; dead-pid tabs are shown marked `dead`, not
  stripped. Only `prune`/`clean` may remove entries. (2) The SessionEnd hook (`_UnregisterClaudeSession`) no
  longer strips the `.tabs` line on clean exit -- it just zeroes the ledger PID, so the layout stays
  restorable. (3) New `gwt tabs rebuild` reconstructs `.tabs` from the ledger (newest session per existing
  worktree, active in the last 18h, grouped by window) and marks them Saved so `restore` keeps them. (4) New
  hook `claude/hooks/snapshot-layout.ps1` on UserPromptSubmit: every ~10 min it appends the current
  window->tabs layout to a rolling 1-day history at `D:\worktrees\watch\layout-history.jsonl` (throttled via a
  stamp file), so the layout is restorable to any recent point even after the live registry churns. Why: the
  registry self-destructed on read and on every clean exit, so a drag-kill lost everything.

- **2026-08-19** Subagent activity now shows in `agent-log`. New hook `claude/hooks/log-subagent.ps1` writes
  a `subagent` line on PreToolUse(Task) and a `sub-done` line on SubagentStop into the same `state.log`,
  under the parent session's terminal group. `agent-log` learned the two states (magenta `SUBAGENT` /
  `sub done`). Why: subagents fire no SessionStart/Stop, so a spawned agent's work was invisible and the
  parent just sat on `thinking` until it returned.

- **2026-08-19** Added a `/recap` skill (`claude/skills/recap/`, symlinked into `~/.claude/skills/`). Writes
  a session after-action into `D:\worktrees\history\`, led by a FALSE FINISHES section (every time claude
  said "done" and it reopened) and tagging the filename `--REOPENED` when there were any. Why: clint wanted
  a "you thought this shit was done" marker for sessions, invoked on demand before exit, not auto-run on end
  (a restart looks identical to a real exit, so auto-capture would fire on every restart).

- **2026-08-19** Installed a `Terse Engineer` output style (fetched from CLBRITTON2/windows-dev), real file in
  `claude/output-styles/`, symlinked into `~/.claude/output-styles/`. Testing whether an output style is a
  cleaner home for the terse/no-filler register than the CLAUDE.md chat directives.

- **2026-08-18** Added a CMake-preset guard to the pre-tool-use hook: blocks bare `cmake --build` / bare
  configure in any repo that has presets, forcing `--preset`. Why: a bare cmake reconfigures with the shell
  env, drops `VCPKG_BINARY_SOURCES` and the shared installed dir, and rebuilds every vcpkg port from source
  into the wrong cache. Cost clint a 13-minute rebuild.

- **2026-08-14** Added a Simplified-Technical-English register to the chat directives (active voice, present
  tense, one meaning per word, short sentences). Goal: tighter, clearer replies. Set as a preference, not a
  hard rule, so meaning is never contorted to obey it.

- **2026-09-04** Added the `afk` skill, after two nights of handing over a queue of work and re-explaining the
  same nuances each time. Captures the contract (never block, decide and record), the snapshot-and-diff patch
  harness that exists because `git commit` is hook-blocked, reviewing the plan before writing any code,
  verifying migrations against a COPY of the live database, and the three artifacts to leave behind: report,
  demo, replay proof. Also the bash tool's refusals, which cost real time to rediscover twice. Goal: `/afk`
  plus a task list, with nothing else to say.

- **2026-09-15** Set `includeCoAuthoredBy: false` in global settings, at clint's request to stop seeing the
  Claude attribution trailer on his commits. The setting suppresses harness-generated attribution entirely
  rather than swapping one line for another, and a hook now blocks attribution trailers outright, so any
  custom line has to come from a git `prepare-commit-msg` hook or `commit.template` rather than from me.

- **2026-09-15** Corrected the entry above. `includeCoAuthoredBy` is deprecated. The current key is
  `attribution.commit`, a string holding the exact trailer text, with an empty string to hide it. Set to
  clint custom line. No git hook or commit template needed, and the harness emits the line rather than me.
- **2026-09-23** The 10-session cap counts only sessions I launched (my `saNN:` workers), never clint's own cards. Why: his sessions blocked two dispatches.
- **2026-09-23** State and filler hooks: timeout 5s to 15s, `hook-timing.ps1` logs runs over 5s and 10s and ones that never finished to `D:\worktrees\watch\hook-timing.log`. set-session-state parses only ledger files that mention the session, and no longer writes hook-debug.log. Why: prompt hooks timed out under load.
- **2026-09-24** The git guard reads `rebase-merge/head-name` (or `rebase-apply`) when HEAD is detached, so `git add`
  and `rebase --continue` mid-rebase of a `claude/*` branch pass. Five cases in `test-git-guard.ps1`. Why: a rebase
  conflict could not be resolved without handing it back.
- **2026-09-24** Cap wording in `CLAUDE.global.md` and the Task-hook block now says "sessions you launched". Why: the
  old "sessions running" text contradicted the 2026-09-23 rule.
- **2026-09-24** ziti-sdk-c memory `feedback_no_starting_docker_desktop`: never launch Docker Desktop, report a down
  daemon and wait. Why: I started it unasked after `/allow-docker`.
- **2026-09-28** `claude/settings.json` `spinnerTipsEnabled: false`: hide the spinner tips. Why: they are noise under
  the hook-progress line.
- **2026-09-28** `claude/hooks/atrium-perm-hook.ps1`: MCP tool calls now go through atrium's permission gate. Why:
  the `mcp__*` skip was left over from Mode A, which atrium removed.
- **2026-09-29** atrium memory `ask-once-dont-repeat.md`: ask an open question once, never re-append it. Why:
  I re-asked the same question on four routine notices and wasted output tokens.
- **2026-09-30** `claude/settings.json`: the first PreToolUse gate is now `atrium.exe hook --event permission`, not
  `atrium-perm-hook.ps1`. Why: f-006 replace, the Go gate ships with the binary and dedups on `tool_use_id`.
- **2026-09-30** sg4 Defender exclusions (atrium build.claude, D:\worktrees, claude's go-build and go\pkg, go.exe,
  chrome-headless-shell.exe) and `GOTMPDIR` for claude under go-build\tmp. Why: MsMpEng used 103%+ CPU scanning
  builds and test binaries. See atrium docs/user-guide.md Pattern 13.
- **2026-10-01** @review never asks for a whole board suite run before landing: touched sections plus bootClean,
  each alone, and the whole suite runs after landing. Why: clint found the pre-landing whole run far too slow.
- **2026-10-02** settings.json autoCompactWindow 225000 to 253000. Why: Claude compacts ~33k under the window, so 225k
  fired at ~190k, before atrium clears at 200k. 253k puts compaction at ~220k (limit plus 10%), as clint asked.
- **2026-10-05** settings.json autoCompactEnabled true to false. Why: Opus 5.5 sessions run a 200k window, so
  autoCompactWindow 253000 cannot apply and they compacted every ~30 min; clint wants no auto-compaction at all.
- **2026-10-05** settings.json autoCompactEnabled back to true, autoCompactWindow stays 253000 (compacts ~220k). Why:
  the 200k "window" behind the disable was the statusline's hardcoded denominator, not the model; 1M sessions are fine.
- **2026-10-05** statusline ctx denominator is a flat 300000 everywhere. Why: clint wants one fixed scale for now, not
  the model window or an atrium-specific limit.
- **2026-10-06** new skill `/clintify`: rewrites pasted LLM output into clint's preferred form, or with no paste sets the
  session style. Why: rules mined from ~20k of his prompts, shareable with others whose LLM output he reads.
- **2026-10-06** atrium runners on every room (sg4-control, claude-sg4, m1mini, sg3, sgg) no longer pass
  `--autocompact`: the claude row's autocompact template is cleared. Why: claude's own autocompact setting governs.
- **2026-10-06** voice-clint.md gains a "posted-as-clint" register: lowercase, casual, imprecise PR/review replies. Why:
  clint rejected a precise, capitalized PR reply draft; promoted from a project memory.
- **2026-10-06** agents/comments.md bans LLM-cadence comments by name, and /code-audit takes an optional path to audit
  beyond the diff. Why: clint wants a "stupid comment" detector that catches LLM tells and can sweep whole files.
- **2026-10-06** voice-clint.md shared rules flip from "long, comma-heavy sentences" to plain word order, few commas, no
  inversion, no "carries"; comments.md gains lowercase, no restating easy code, no trailing pointers. Why: clint's
  comment review on a PR showed that is how clint writes everywhere.
- **2026-10-06** pull-requests.md commit rule: lead with the behavior change and why users care, one plain sentence,
  small ride-along changes may go unmentioned. Why: clint approved a commit rewrite in that shape over a mechanism list.
- **2026-10-06** UserPromptSubmit hook `clint.exe rw`: a prompt starting with `rw:` saves the last reply and clint's
  rewrite of it as a training pair in pairs-rw.jsonl and is blocked, so it never reaches Claude. Why: rewrites made in
  the moment are the best training data clint can get, and capturing them should cost no tokens.
- **2026-10-07** new agent `web-security-reviewer` (JS/TS, Node/Express, proxies, browser clients). review-panel
  routes js/mjs/ts/html to it, always adds nonfunctional-tester when a diff adds a server, proxy, session store,
  cache, rate limit or retry, installs deps with `--ignore-scripts` before dispatch, tells verifiers to weigh PR intent
  over docs the PR makes stale, and has the critic list new attack surface first. The two testers hand security to
  "the language's security reviewer". Why: the PR 967 panel had no web persona, skipped nonfunctional-tester on a new
  server, could not quote dependency source, and a verifier trusted a stale doc. The critic alone found 7+ misses.
- **2026-10-07** pre-tool-use-hook: the hub-remote exception accepts one leading `cd`/`sl`/`Set-Location`/`pushd`
  (newline or `&&`) and checks the hub remote in that dir. The path must mean the same dir to the hook and the shell
  (no `$`, backtick, glob, `~`, `cd -`, bare relative). Why: a card in one repo could not fetch its sibling repo's hub
  branch and had to ask clint. Same change closes three ways past the remote block: an alias after a newline was not
  expanded, only the first `git <word>` was, and aliases were looked up only in the session's repo, not one the
  command changes into. A `git <word>` in command position that is neither a git command nor a resolved alias is now
  blocked (external `git flow` publishes), and `git lfs push/pull/fetch` is a remote op.
- **2026-10-07** pre-tool-use-hook: `git branch claude/x <start>` passes. Only the new name must be `claude/*`, the
  start point is any commit-ish made of ref characters. Rename, delete, copy and upstream forms still check every name.
  Why: orchestrator-sg4-control could not branch from a sha or tag because the start point was read as a branch name.
- **2026-10-08** atrium .git/hooks commit-msg and pre-push refuse a commit naming claude or anthropic as author,
  committer or co-author. Global git identity on sg4 and m1mini set to dovholuknf. resign-and-push.ps1 rewrites claude
  identities and takes -From to rewrite commits already on main. Why: claude@sg4.local on 6463fc35 put Claude on the
  GitHub contributor list.
- **2026-10-08** voice-clint splits text under clint's name into professional, terse and informal registers, and
  /clintify adds "vague over specific" and test-every-word. Why: a blind bake-off showed the old all-lowercase rule was
  wrong for replies to users, and that drafts lost on word count.
- **2026-10-08** /clintify is linked into ~/.claude/skills and `clint.exe` is on PATH from C:\Users\claude\apps\clint
  (sg4 only). Why: other sessions can now draft in clint's voice and gate it with `clint check`.
- **2026-10-08** Orchestrator memory no-inflight-recaps: worker reports and watch-ended notices get no reply text, only
  milestones, blockers and decisions. Why: clint flagged intra-agent and nuisance chattiness during f-room-spec.
- **2026-10-09** pre-tool-use-hook: `2>&1`, `>&2` and `>&-` pass the Bash redirect rule, `git -c k=v <verb>` is read as
  `<verb>` by every git check, and the `git -C` rule no longer fires on `-c` (it used a case-blind match). `git -c` and
  `git --config-env` now have their own explicit block that points to `GIT_EDITOR=true git ...`. The `;` message names
  `&&`. Why: an ops session lost calls to `2>&1 | tail`, and the 7-day hook report shows 293 redirect blocks and 28
  "not a git command" blocks. `-c` was only blocked by accident before, and config values like core.pager,
  core.sshCommand and alias.x=!cmd run programs.
- **2026-10-09** settings.json: `leftArrowOpensAgents: false`. Why: Left on an empty prompt backgrounded clint's session
  into agent view mid-conversation. `disableAgentView` was already set but atrium cards skip user settings
  (`--setting-sources project,local`), so atrium's own `--settings` needs the same key (r-runner-settings-no-agent-view).
- **2026-10-09** agents/principles.md, coding.md, code-review.md: scope fixes to the failing path, minimal diff vs main,
  a self-review checklist (DRY, reuse existing helpers, dead code), test rules, and reviewer replies that give context.
  Why: PR 1166 (win32crypto e2ee) shipped slop clint missed in review, and ekoby caught it.
- **2026-10-09** memory review-screen-fit (sdk-golang): review messages fit one screen, else open with a
  `SCROLL BACK TO HERE` marker line. Why: a 90-line diff message was too much to read at once.
- **2026-10-09** dotagents: scoped AGENTS.md for ziti-sdk-c (`library/e2ee`, `tests`, branch-only
  `scripts/fips-windows`), tlsuv `src/win32crypto`, sdk-golang e2ee-tls branch, ziti controller build flags, ZDEW
  fips Q2. Why: FIPS_MODE, e2ee interop and matrix lessons from PR 1166 lived only in untracked worktree notes.
- **2026-10-09** agents pack: follow the project's established patterns without asking (`coding.md`), answer "why"
  in one sentence first (`communication.md`), what counts as churn (`code-review.md`). Why: lessons from the
  sdk-golang PR 1040 self-review.
- **2026-10-09** gate: the drive-root guard checks NotebookEdit's `notebook_path` too, and the hook suite covers the
  non-git rules under 5.1 and pwsh 7. Why: the guard read only `file_path`, so notebook writes skipped it.
- **2026-10-10** gate: removed the Bash `;` and `>`/`>>` rules, dropped them from the agents pack and docs, and started
  `claude/hooks/docs/gate-decisions.md` (decision, why, evidence per rule) with `tests/hook-blocks.ps1` to recount
  blocks from transcripts. Why: 1,154 of about 2,000 blocks in 7 days, none protective, since `&&` and `tee` pass.
- **2026-10-10** githooks: attribution gate (`githooks/lib/attribution.sh`) refuses any commit naming claude or
  anthropic as author, committer or co-author. `githooks/agent/` (claude's commit-msg, pre-push and chain stubs) and
  clint's `githooks/pre-push` run it. clint's profile wraps `git` with `-c core.hooksPath=` so a repo-local hooksPath
  cannot replace it. Why: claude@sg4.local on 6463fc35 forced recreating github.com/dovholuknf/atrium.
- **2026-10-10** githooks: set the claude account's global `core.hooksPath` to `githooks/agent`, so the attribution gate
  runs on every claude commit and push. Why: layer 3 was written but inactive until this config was set.
- **2026-10-11** gate: branch rules read each git command's own arguments, and `git branch` list mode passes. Why: 17
  blocks in 23 hours, most of them reads like `git branch --show-current` followed by another command.
- **2026-10-12** skills: `/slop-review`, a thin pointer that loads `claude/review/slop-review-process.md` and the
  operator's five standing asks. Why: "self-review" alone got a one-shot summary, and clint had to paste the full ask.
- **2026-10-13** skills: folded the slop-review process into `/slop-review`'s SKILL.md and moved the retro beside it
  as `retro.md`. `claude/review/` is gone. Why: the skill was a pointer to docs that only it uses.
- **2026-10-13** cleanup: dropped `hooks/tests/hook-blocks.ps1` for `usage/Get-HookReport.ps1`, moved the stray
  `claude/agents/communication.md` (not an agent) reading-level rules into `agents/communication.md`, and linked the
  `atrium-batch` and `zendesk-triage` skills. Why: duplicate tooling, a rules file loaded as a subagent, and two
  committed skills that never loaded.
- **2026-10-13** cleanup: versioned the `ziti-repro` skill (it lived only in `~/.claude/skills`), and removed the
  unwired `no-compound-cd.ps1`, the unused `terse-engineer` output style, a stale copy of atrium's architecture-v2
  doc, and the pack's "Pending review items" section (its `handoff.md` is gone). Why: dead or unversioned config.
2026-10-12: worker briefs file an efficacy report to the hub 'reports' dept; @minion keeps notes/WORK-LEDGER.md. Why: clint could not see dispatched work or its cost.
2026-10-12: @minion launches, watches and drives every worker (tagged atrium:director for atrium_launch); the orchestrator hears only decisions and "verified, ready to merge/deploy". Why: worker chatter burned the orchestrator's context.
2026-10-13: pre-tool-use hook lets a card delete its own hub branch (--delete claude/<branch> to the hub remote). Why: cards free their own hub branches on close.
2026-10-13: subagent gate exempts specialist types defined in ~/.claude/agents (reviewers, testers). Why: PR cards could not fan out to the review specialists and ran every review themselves.
2026-10-13: review-panel report items get per-section ids (correctness-01, fit-and-consistency-01, ...). Why: clint wants to answer a report by id.
2026-10-14: moratorium on sg4-control deploys without clint's explicit go and agreed steps (memory deploy-rules). Why: a deploy run inside sg4-control killed the hub and claude-sg4, clint restarted from wt.exe.
2026-10-14: no new work on sg4-control, including inline work by minion or the orchestrator (memory no-work-on-sg4-control). Why: clint wants sg4-control reserved for coordination.
2026-10-15: review-panel writes high.md / medium.md / low.md tables (id, area, problem, impact, linked file:line), puts pre-existing and possible gaps in high.md with a severity column, and walks the user through one tier at a time. Why: the lane-grouped chat report buried the PR 1180 finding that mattered and dumped 17 items at once.
2026-10-15: /clintify Never item 1 allows exclamation points sparingly in blog and chat (lint still warns). Why: clint uses them, just sparingly, and the blanket ban flagged his own blog sentence.
2026-10-15: CLAUDE.global.md question rule: each item asks one thing with one answer shape, never "X, or Y?" that "yes" answers. Why: "Put the full draft together now, or stop here?" got "yes", which fits both.
2026-10-16: voice-clint.md shared rule: people are the subject and tools the means, with a carve-out for an opening "Using X," phrase when the main-clause person uses X. Why: clint rewrote "The policy advisor shows..." as "Using policy advisor, we can see...", and the inverted-clause rule would have flagged his version.
2026-10-16: voice-clint.md adds "state the condition" and "say why a surprising result is correct", and drops "Honest"/"genuine" (lint hits). Why: clint's enroll-with-no-groups rewrite restored the 'if' an LLM cut and named least privilege as the reason, and rule files teach their own vocabulary.
2026-10-16: voice-clint.md moves the blog-learned rules (people as subject, state the condition, say why) from shared to the blog register and adds qualify, define-before-use, caveat-as-behavior, not-a-catch and no self-inflicted errors. /clintify gets hard rule 9 ("blah blah" = obvious only) and Never item 10 (empty sentences). Why: clint's edits in the ziti-doc add-by-url blog session, scoped to the register they came from.
2026-10-17: python gate passes 'python -m venv <...>build.claude/<dir>' and the venv's interpreter called by path. Bare python stays blocked. Why: sessions asked clint every time they needed python for real work (openziti SDK tests).
2026-10-17: atrium orchestrator memory ask-once-dont-repeat: a pending question is asked once in full, and each later reply ends with one 'Still open: <few words>' line. Why: clint expected an unanswered question to stay visible, and the board's ?N chip shows only a count.
2026-10-17: filler-guard (UserPromptSubmit) also prints the clock, and onpath/handoff.ps1 reads or appends HANDOFF.md in one call. Why: the orchestrator spent 32 of 1000 calls on bare date reads and about 60 on hand-rolled HANDOFF.md reads and prepends.
2026-10-19 claude-slim runner: orchestrator with no shell or edit tools, so merges and tests go to throwaway minions (clint caught me merging inline)
2026-10-19: removed dead allow rule Bash(curl -s --max-time * http://localhost:*) from atrium .claude/settings.local.json. Why: it never matched and every session in that checkout, @slim included, started with a warning about it.
2026-10-21 hooks: ATRIUM_GUARD on, dead hooks cut (PermissionRequest, snapshot-layout, set-tab-title, Stop matcher), 5s timeouts, tool-end and tool-failed async. The Go gate does NOT replace pre-tool-use-hook.ps1 yet: it lacks the git -C / --git-dir block. Why: pwsh hooks hit their timeouts under load and the ps1 gate failed open.
2026-10-22: lean orchestrator card (alias orchestrator) runs from D:\worktrees\orch\bootstrap.md, no AGENTS.md/memory/skills/agents/Bash. Why: the old one started at ~40k tokens.
2026-10-22: QA and rnd tagged atrium:lean, each role's rules in <worktree>\bootstrap.md loaded via CLAUDE.local.md; atrium MEMORY.md cut to 27 shared facts (rest in memory\archive). Why: one shared MEMORY.md loaded every role's rules into every session.
2026-10-22: open-question choices use letters (a)/(b) only for two or more real alternatives, and a single go/no-go stays a yes/no item. Why: Claude padded a yes/no into a fake choice with a straw-man (b) ("skip the local verification").
2026-10-22: a yes/no open question names one action and carries (recommended) inline. "Keep it", "skip it", and "stop here" are the no answer, never a lettered (b). The (b) stop-here example is gone. Why: sessions kept asking "(a) rename (recommended) or (b) keep?" and the rule's own example taught that shape.
2026-10-23: lettered open-question choices no longer end with "Answer a or b." Why: clint does not want the answer prompt, and the rule's own example taught it.
2026-10-23: worker notices that need nothing from clint get no relay, and the Open Questions block goes only on replies to clint's messages and one batch summary. Why: six reviewer notices each re-printed the same unchanged 8-question block.
2026-10-23: reverted the no-relay rule above. Why: clint was fine with per-notice relays once he knew a review panel was reporting back.
2026-10-25: added a `Do This Now:` block (same shape as Open Questions) for actions clint must take, and an empty Open Questions block is now left out instead of saying "None." Why: asks for action got buried in prose, and sessions printed `Open Questions: --- None.`
2026-10-28: filler-guard drops the per-turn "cut filler" reminder and keeps only the clock. CLAUDE.global.md names the subagent tool `Agent` and anchors the changelog path to `$env:DOTFILES`. Why: the reminder repeated a CLAUDE.global.md rule on every turn, `Task` is the old tool name, and the relative path pointed nowhere outside dotfiles.
2026-10-29: added the `k8s-helm-reviewer` agent and a review-panel mapping for Helm charts and Kubernetes manifests. Why: a Helm review had no specialist on the panel, so chart diffs got only generic reviewers.
2026-10-29: `agents/load.md` paths are now relative to the pack, and a slash-only `/me` skill loads it. Why: the hardcoded D: paths failed on m1mini and other rooms, and clint wanted a short way to say "read about me".
2026-10-31: set GIT_ROOT, GH_ROOT, DOTFILES, DOTFILES_PWSH, ON_PATH, WORKTREE_ROOT as User env vars on the claude account. Why: they lived only in ~/.profile.ps1, which atrium-launched claude never loads, so agents had no `$env:DOTFILES` and skipped the changelog rule.
2026-10-31: added build.claude/ and BRIEF.md to the global gitignore (C:\Users\claude\.gitignore_global). Why: these files showed as untracked in every room.
2026-11-03: codex config.toml trusts d:\git\github\netfoundry\zdas. Why: atrium codex cards stalled on the trust prompt (the trust write failed), which killed the zdas review second opinion.
2026-11-03: review-panel skill step 4: at the atrium worker cap, launch on another room, never Agent. Reviewers get repo+branch, not the conductor cwd. Why: zdas panel silently fell back to subagents and hit one-card-per-dir refusals.
2026-11-03: the agent's git hooks (githooks/agent pre-commit and pre-merge-commit, via githooks/lib/branch.sh) refuse commits off claude/* branches, and the gate blocks --no-verify, 'commit -n' and core.hooksPath changes. Why: clint shares his worktrees with agents to edit but not commit, and the gate reads only command text, so it checked the session's folder and missed git run from a script or another dir.
2026-11-03: the claude account's git config moved into dotfiles as claude/agent.gitconfig. Each machine's ~/.gitconfig includes it and keeps only hooksPath and the signing key. Why: clint wants the same agent git setup (identity, signing, hooks, aliases) on every machine he runs.
2026-11-03: ~/.gitignore_global on the claude account is now a symlink to claude/agent.gitignore_global. Why: clint wants the agent's global ignores (build.claude/, BRIEF.md, .atrium/) on every machine.
2026-11-03: the claude account's ~/.profile.ps1 is now a symlink to powershell/claude.profile.ps1. Why: clint wants the agent environment reproducible on any machine, and its tokens already load from the untracked ~/.profile.secrets.ps1.
2026-11-03: Claude Code memories (projects/*/memory, agent-memory) moved to dotagents/claude-memory and are symlinked back. windows/bootstrap-agent.ps1 rebuilds the agent account on a new machine. Why: clint wants the environment built over months reproducible, and memories had no backup.
2026-11-03: `git sland <branch>` (powershell/onpath/git-sland, a bash script) copies an agent's claude/* branch into clint's worktree unstaged, so he reviews the files and commits them as his own. It can be rerun, and it lists leftover untracked files. It replaces the sland alias and git-sland.ps1. The gate blocks agents from running it, even in a command that only names it. Why: agents commit only to claude/* branches, and each agent change must pass clint's review and his signed commit before it lands.
2026-11-03: pruned atrium, openziti-ziti and desktop-edge-win memory: merged duplicates, cut global-CLAUDE.md repeats and closed discourse notes (why: less stale noise in recall).
- 2026-11-04: cut memories atrium-work-paused, openziti-ziti bash_only_no_interpreters (conflicts with PowerShell pref), and 5 stale desktop-edge-win VPN-plugin notes; why: stale or contradicting guidance.
- 2026-11-04: CLAUDE.global.md atrium rule: with no atrium_launch tool, use Agent subagents without asking; why: a launched review card stopped its own review-panel subagents to ask permission.
- 2026-11-04 pre-tool-use hook: reviewer subagents blocked, use atrium cards (atrium_launch or atrium_need). Why: reviews watchable on the board and kept in history.
- 2026-11-05 pre-tool-use hook: subagent gate applies only inside atrium (ATRIUM_TASK_ID set). CLAUDE.global.md says "outside atrium, use Agent subagents without asking". Why: the hook and the doc disagreed, and anyone using these hooks without atrium had every subagent blocked.
- 2026-11-05 doc-panel skill plus doc-fact-checker, cold-reader, doc-editor, seo-aeo-reviewer agents. Why: docs had no review panel, and a blog agent asked clint questions a fact-checker or a brief should have settled.
- 2026-11-09 CLAUDE.global.md: agents hand off claude/* branches via `git sland` in clint's worktree, never push or PR commands, except in repos with their own landing path (atrium's ci-loop). Why: a docpreview session handed clint push and PR commands for its own claude/* branches, because sland was documented nowhere an agent reads.
- 2026-11-09 githooks attribution.sh: "deez nutz" added to ATTR_MSG_RE. Why: the harness now asks for attribution trailers with that text, which named neither claude nor anthropic and so passed the gate.
- 2026-11-09: atrium orch owns batch PR CI (watch, fix, re-push); QA stops watching CI. Why: QA only reported and waited.
- 2026-11-10 CLAUDE.global.md: Do This Now items must name a concrete action and what it changes, never "Run the block below", and commands follow item order. Why: about 10 replies in one day gave pointer items such as "In a clint pwsh tab, run the block below" instead of the action.
- 2026-11-10 CLAUDE.global.md: every proposed file edit, even one line, is shown in /slop-review form (real diff plus CHANGE/SUMMARY footer), never as the new text alone. Why: a rule edit was proposed as a bare replacement block, and clint had to ask for the diff.
- 2026-11-10: orch publishes every mock as a PNG /d/ link while clint is on mobile (127.0.0.1 mocks do not reach the phone).
- 2026-11-12 CLAUDE.global.md: Do This Now keeps one command block only when the commands run back to back. An item that needs clint to look, wait, or decide gets its own block under it. Why: a six-step mock-dashboard walkthrough put every command at the end, detached from its step.
- 2026-11-12 claude/git-handoff.md: added a doc agents read before giving clint git steps. It covers gwt new or cd into the target worktree first, then git sland, with every command spelled out. Why: a handoff said "into your worktree" with no command to get there.
- 2026-11-12 CLAUDE.global.md: agents read claude/git-handoff.md before giving clint any git steps. Why: handoffs come from any repo, so the pointer sits next to the global sland rule.
- 2026-11-12 gwt new/twig: refuse any branch name containing "claude", and allow "/" with a flat folder (feat/x -> feat-x). Why: agent branches reach clint only through git sland, and "/" was blocked only because it nested the worktree folder.
- 2026-11-12 CLAUDE.global.md + claude/agentwsl.md: agents use `ssh agentwsl` (their own WSL distro under the Windows claude account) for docker and Linux, never cdwsl. Why: the claude user in clint's distro could sudo to root, read and write C:\Users\clint through /mnt/c, and run Windows programs as sg4\clint through interop.
- 2026-11-12 pre-tool-use-hook.ps1: the web-fetch agent passes the atrium subagent gate, like Explore and Plan. Why: it is read-only and only stands in for WebFetch (clint's decision 2026-11-10); the first fix was lost.
- 2026-11-14 CLAUDE.global.md + git-handoff.md: Do This Now is one fenced block, each item a `# N.` comment above its commands, wait/decide steps flagged in the comment. Why: clint wants to copy the whole section in one go, with the instructions riding along.
- 2026-11-16 pre-tool-use-hook.ps1: dropped the compound-cd block (cd then a chained command), plus its doc and pack lines. Why: clint has moved past it, and remote git ops stay gated by the hub check on their own.
- 2026-11-21: memory multi-step-asks-go-in-a-script: hand clint one logged script, read the log myself (cull paste loops failed three times).
- 2026-11-23: orch bootstrap now loads clint-todo.md (deferred atrium items) on every context; memory was the wrong place for it.
- 2026-11-24: memory compare-mock-side-by-side: a/b mocks show only the piece, side by side, ringed callouts, one sentence each (clint loved the mic compare page).
- 2026-11-30 pre-tool-use-hook.ps1: bare python allowed, only global pip install blocked (venv pip by path passes). Why: clint does not care if the agent runs python, only that installs stay out of the shared Python312.
- 2026-11-30: memory ask-once-dont-repeat: no Open Questions block on agent/notice turns, re-show only on clint's own message. Why: orch repeated one question 7 times on merge/deploy notices.
- 2026-11-30: memory feedback-slide-item-format: slide summaries and questions are "N. change", sub-bullet description, link last. Why: clint found link-first prose items hard to scan.
- 2026-12-01 settings.json: dropped the pwsh session-state, subagent-log, and session-bootstrap hooks, the dead `_ATRIUM_PERM_GATE` env, duplicate and dead allows, modelPicker, and junk. Deleted those hooks plus the unwired atrium-*, set-tab-title, and snapshot-layout scripts, `gwt watch`, and `agent-log`. Why: atrium's hooks cover session state now, and orch confirmed nothing in atrium reads the old ledger state or state.log.
- 2026-12-01 agents/environment.md, agents/tooling.md: removed the no-python rule. Why: the gate allows python now, so the rule no longer matched what is enforced.
- 2026-12-01 settings.json: PreToolUse runs `atrium.exe hook --event pre-tool-use` (the Go guard) in place of `pre-tool-use-hook.ps1`. Why: the pwsh gate matched text and blocked git verbs inside strings, and atrium's guard parses the command. Asked orch to drop atrium's `no-python` rule to match.
- 2026-12-03 memory do-this-now-waits-in-code: put waits in Do This Now blocks as Start-Sleep, since clint pastes whole blocks and a wait comment got skipped.
- 2026-12-08 memory (ziti-doc) feedback_fetch_before_branch replaces feedback_no_git_fetch: agents fetch origin and branch from origin/main. Why: sland copies the whole tree, so a stale base reverts newer files, and asking clint to fetch is wasted work in atrium.
- 2026-12-08 memory (ziti-doc) feedback_fetch_before_branch: corrected; the atrium gate blocks git fetch origin, so agents check origin/main staleness at branch time and ask clint to fetch up front. Why: the first version told agents to fetch, which the gate rejects.
- 2026-12-09 skills/write-the-blog (SKILL.md, RULES.md) and skills/blog-review: blog writing process and rules from the Dec 2026 post-quantum posts, one shared RULES.md. Why: clint wants any agent to "write the blog right" from the corrections he made on those posts.
- 2026-12-10 settings.json permissions.defaultMode = auto. Why: clint approved /doctor check 9; new sessions start in auto mode, normal mode with a notice when auto is unavailable.
- 2026-12-11 dotfiles AGENTS.md: dropped the 33-line List pickers section, the Conventions rule now points at the _TuiSelect header. Why: /doctor found it duplicates that header and costs ~480 tokens every session.
- 2026-12-11 settings.json: 14 hook timeouts 5 s -> 15 s. Why: since the Dec 11 Windows update, background process starts on sg4 spike past 5 s and prompt hooks time out.
- 2026-12-13 new skill ask-codex, linked into ~/.claude/skills. Why: "ask codex" was improvised per session; the skill pins a read-only sandbox, a neutral brief without Claude's answer, and a PII check before sending.
