---
name: blog-review
description: >
  Check a blog draft against clint's blog rules and report the problems in line order, each with the smallest fix.
  Use for /blog-review, "review the blog", "check the post", "does this follow the rules". Report only: it changes
  nothing. For facts and cold readers, run /doc-panel after it.
---

# blog-review

Read `../write-the-blog/RULES.md` and the blog register in `claude/agents/voice-clint.md`. RULES.md wins where they
disagree.

## 1. Read the draft

- Read the whole file fresh. clint edits it in parallel, so never trust an earlier read.
- Read `BRIEF.md` next to it if there is one. Otherwise work out the outlet (blog.openziti.io or netfoundry.io) from
  the path and the text, and say which you assumed.
- If he names a range ("from line 40", "through the section X"), review only that range.

## 2. Check it

1. Run `clint lint <file>` and keep each hit that falls in the range.
2. Go top to bottom against RULES.md sections 3 to 9. Look hardest for these, because they came up most:
   - an overclaim, or a result stretched past what was tested
   - jargon or an undefined term, and abbreviations that are not spelled out
   - semicolons, em-dashes, and headings not in sentence case
   - install steps, Docker, or per-OS lists
   - a TL;DR block, or an opener that says the same thing twice
   - a heading that announces itself instead of naming the content
   - a claim with no link where a standard or earlier post would back it
   - future work with a date, or without a soft "underway"
3. Note which lines clint wrote (from `git log -p` or `git blame` when you can) so you never propose a rewrite of his
   words. For his lines, propose only grammar and typo fixes, or the smallest change that keeps his words.

## 3. Report

One list, in ascending line-number order. Never sort by severity. Each item is one line:

`L<n>: <problem in a few words>. Fix: <the minimal change>`

Quote the exact text when the line is long. Put grammar and typo fixes in the same list. Mark items on text clint
wrote with `(yours)`.

End with at most one question. When the draft is otherwise ready, it is `Run /doc-panel on it?`. Change nothing.
