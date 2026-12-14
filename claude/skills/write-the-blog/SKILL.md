---
name: write-the-blog
description: >
  Write a blog post with clint the way he wants it written: frame it, prove every claim, draft it short, then work it
  with him in small diffs. Use for /write-the-blog, "write a blog", "draft a post", "write it in my style", or any new
  blog.openziti.io or netfoundry.io post. The rules live in RULES.md next to this file. /blog-review checks a draft
  against the same rules.
---

# write-the-blog

Read `RULES.md` in this folder before you do anything else. Read `claude/agents/voice-clint.md` (blog register) too.
RULES.md wins where they disagree.

## 1. Pin down the post

Settle these in chat before you write. Ask one question per reply.

- **Outlet:** blog.openziti.io (first person, as clint) or netfoundry.io (marketecture, "we" is NetFoundry).
- **Reader and goal:** who reads it, and what they should think or do after.
- **The news hook,** if any: the event this week that makes the post timely.
- **Earlier posts** this one builds on. Read them, and read two of clint's own posts for voice. He names them when he
  asks (for example "read my original blog and my new blog to get style and tone ideas").

Write the answers to a `BRIEF.md` next to the draft, so `/doc-panel` and later sessions reuse them.

## 2. Prove the claims

List every factual claim the post will make. For each one, find a runtime proof: a command run, a handshake watched,
or a test with a negative control. Record the build, version, and host with each result in a state doc (one file, one
writer). A claim you cannot prove leaves the post, or is narrowed to what you tested.

If proof needs a machine, use the ones `atrium resources` lists, and record each machine's starting state before you
change it.

## 3. Frame it

Propose the title (five very different options when he has none) and three to five beats, one line each. Work them
with him one section at a time in chat. Do not write the body until he agrees on the beats.

## 4. Draft

Write the `.md` in the repo the post belongs to. Keep it short. Then check your own draft:

1. Run `clint lint <file>` and fix every error-level hit in text you wrote.
2. Read the draft against RULES.md sections 3 to 7, top to bottom.
3. Give clint the absolute path and a link to the `.md`. Do not render HTML.

## 5. Work it with clint

Follow RULES.md section 10. In short: edit the `.md` directly, one small change per round, real diff hunks in the
reply, his words untouched except for grammar, findings in line order, one question at a time.

## 6. Review when the text settles

When clint says the text is close, offer `/blog-review` first, then `/doc-panel` for facts and cold readers. Do not
run either while he is still editing.

## 7. Images and the PDF

Make the banner and any diagrams once the title is fixed (RULES.md section 9). Render them, look at the PNG, and fix
what looks plain or broken before you show him. Build the PDF only when he asks. Put all assets in one folder and give
absolute paths.

## 8. After publish

Treat the post as a record. Give paste-ready blocks for CMS edits and for the social posts (RULES.md section 11).
Write down anything new you learned in RULES.md, with the quote that taught it.
