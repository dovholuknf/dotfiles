---
name: ask-codex
description: >
  Get a second opinion from OpenAI Codex on a question, a claim, or a change, then report where it agrees and where it
  differs. Use for /ask-codex, "ask codex", "does codex agree", "second opinion from codex". Codex runs read-only and
  never sees Claude's own answer.
---

# ask-codex

Run the Codex CLI as an independent reviewer. The value is a read that is NOT anchored on Claude's answer, so the
brief gives Codex the question and the evidence, never the conclusion.

## Safety (non-negotiable)

- Always `--sandbox read-only`. Never pass `--full-auto`, `--dangerously-bypass-approvals-and-sandbox`, or any
  sandbox mode that can write.
- Codex sends the brief and every file it reads to OpenAI. Before running, check that the brief and the listed files
  hold no secrets, tokens, or customer PII (support bundles, Zendesk attachments). If they might, stop and ask.
- Never let Codex fetch, push, or post anything. The brief says so.

## Steps

1. Check the CLI: `(Get-Command codex -ErrorAction SilentlyContinue).Source` and `codex --version`. If missing, say
   so and stop.
2. Write the brief to `build.claude/ask-codex/<yyyyMMdd-HHmmss>-brief.md` in the current repo (git-ignored by the
   global agent ignore). The brief has these parts, in this order:
   - **Context.** What the code or PR is, in plain words. Name repos, PR numbers, and branches.
   - **Question.** One question, phrased so either answer is possible. Write "Is X correct?", not "Confirm X is
     correct".
   - **Files.** The paths Codex may read, with line hints. Say "read-only, do not modify anything".
   - **Reply shape.** Ask for: a verdict (agree / disagree / partly), the evidence as `file:line` quotes, and anything
     the question missed.
   Do NOT include Claude's answer, reasoning, or leaning. If the user asked "does codex agree with you", put Claude's
   claim in the brief as a claim to test, stated neutrally, with no supporting argument.
3. Show the user the brief path and its Question line. Then run, from the repo root:

   ```powershell
   Get-Content $brief -Raw | codex exec --sandbox read-only --ephemeral `
       -C . -o $reply -
   ```

   `$reply` is the same name with `-reply.md`. Add `-i <image>` for each image the question depends on. Use a 10 minute
   timeout. Run it in the background if other work can go on meanwhile.
4. Read `$reply`. Verify each `file:line` Codex cites before repeating it. Codex can be wrong too.

## Report

Keep it short:

- **Verdict:** Codex agrees, disagrees, or partly agrees, in one line.
- **Where it differs from Claude:** each point, with the cited line, and whether the citation checks out.
- **New points:** anything Codex raised that Claude did not.
- **Recommendation:** which answer to trust and why, or what to check to settle it.

Give the reply file path at the end. Never paste the whole Codex reply unless asked.
