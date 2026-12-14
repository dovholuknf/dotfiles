# Blog rules

The shared rule set for `write-the-blog` and `blog-review`. It comes from the December 2026 post-quantum posts: two
blog.openziti.io posts and two netfoundry.io posts, written with clint over about a week. Each rule records a
correction he made, and the quote shows how strongly he made it.

`claude/agents/voice-clint.md` (blog register) also applies. Where the two disagree, this file wins because it is newer.
The known conflicts: TL;DR blocks (fold them into the opener here) and semicolons (none here).

## 1. Know the post before you write it

- **Name the outlet.** blog.openziti.io is first person, mildly educational, and written as clint ("I tested..."). A
  netfoundry.io post is "marketecture": shorter, "we" is NetFoundry, and it ends with a call to action. The two posts
  on one topic stay "separate and distinct", but similar in shape.
- **Keep it short.** "the article needs to be SHORT over all." When it starts to run long, say so and propose cuts.
- **Frame before you build content.** For a new post, agree on the title and the beats (three to five) first, one
  section at a time, in chat. "we are just framing here not building content."
- **Know which register clint wants.** Past asks: "a calm, reassuring 'don't worry, we know what we are doing' post",
  and "'have you wondered how this is done', mildly educational."

## 2. Prove every claim first

- **Test claims at runtime. Never trust a source reading.** Source reading was wrong three times on the PQ posts.
  When clint asks "is this provable right now?", the answer is a handshake someone watched.
- **Run a negative control.** Show that the probe can say "no" (a server without the feature), so its "yes" means
  something.
- **Record the exact build** with each result: binary, version, OS, and config files.
- **Get version numbers and product names from their owner.** The NetFoundry versions ("7.1.6, 8.1.6, or 2.0.0 and
  later") came from the release owner, not from OpenZiti tags.
- **Keep the scope you tested.** If the tests covered router links and tunnelers, the post says that. Never extend a
  result to a path nobody tested.

## 3. Framing and tone

- **Be ahead of the game.** Never "people have asked". Write "you might be wondering where your OpenZiti overlay
  stands."
- **Calm, not chest-thumping.** Use "Good news: **it's already there.**" Bold the one line that answers the reader.
- **Use the week's news as the lede** when there is one (an industry statement, a competitor release). Link it.
- **Refer to earlier posts by title and link.** Call back to the opening later in the post ("remember that Discourse
  post that started this?").
- **Do not overclaim.** Rejected examples: "the device has no open inbound ports" ("we can't make that claim"), "both
  ends of the post-quantum leg are ours" (it is one leg plus the fabric), "Migrate to PQC" (only key exchange changed).
- **State the honest limit once, in the reader's terms.** "Best you can do is make sure when it leaves your local
  segmented LAN that it's PQ." Do not give it a heading such as "Honest limits".
- **Explain why, not only what.** When the product allows something the reader might not expect (such as non-ML-KEM
  connections), say why. Replace "You can see it yourself by..." with the reason.
- **Make future work soft and dateless.** Write "already underway" or "coming soon", with discreet links to the pull
  requests on those words. No dates and no "TBD".
- **Soften asks.** "Plan to upgrade" became "if you care about this, plan to upgrade."
- **Leave out what does not help the reader.** Drop a caveat that is true but moot, for example a "not PQ yet" note for
  a layer that runs on top of a PQ connection. Never put a "this part is fine" line inside a "what is not done yet"
  section ("it's fucking dumb").

## 4. Words

- **Simple words.** Rejected: "hybrid", "classical", "static build", "ziti line". If a term is needed, define it or
  link it the first time.
- **Spell out abbreviations** the way the rest of the post does (post-quantum, not PQ).
- **No LLM words.** "i don't like the llm words." Write it the way a person would say it.
- **No semicolons. No em-dashes.** Split a comma splice into two sentences.
- **Headings in sentence case.** "they all should have been sentence case tbh, that's the thing nowadays."
- **Headings name the content.** Rejected: "How OpenZiti Gets It", "Honest limits".
- **Exact product names.** "NetFoundry Console", "NetFoundry API". Never the generic "management API".

## 5. Reader and commands

- **No install steps.** No Docker, no Windows/macOS/Linux install lists. "leave installing shit up to the reader."
  Assume the tool: "you probably have openssl on your path already." State the version need in one line ("You can
  check for yourself with openssl 3.5+").
- **Real commands, real output, real hosts.** Run the command yourself. Show its actual output against a public host
  the project owns (blog.openziti.io), not an invented one.
- **No noise in commands.** Drop flags and redirects that only save seconds. Put related commands in one block.
- **Explain a surprising output.** Example: a certificate error printed after the negotiated group. Say what to read
  and what to ignore. If unsure, build a reproduction and show clint the real output.
- **Defaults go in a parenthetical.** "(1280 is the default for the controller's client and management API ...)".

## 6. Links

- **Link the standards and the background,** not only the product: NIST ML-KEM, the IETF draft, store-now-decrypt-later,
  "what is a ClientHello", the project's version policy.
- **Put links on existing words.** Do not add a sentence only to hold a link.
- **Do not overload.** "Informational, without going overboard." Do not link every brand mention ("no link there").
- **Prefer neutral sources.** A NIST or IETF page beats a vendor blog.

## 7. Tables

- **Two columns when you can** (Part | Post-quantum by default?). A version matrix was "too complex".
- **Give a table a header that says where it matters and why.**
- **Comparison tables** name each competitor and date the claims ("as of December 3"). Separate "announced" from
  "shipped" and "opt-in" from "default".

## 8. Titles

- **When asked, give five titles that are very different** in style, not five rewordings. Do the same for section
  headings.
- **Never change a title or a heading silently.** If you change one, say so. Keep the history so you can answer "how
  has the title changed?"
- **Avoid US-centric wordplay** ("Mind your P's and Q's").

## 9. Images

- **Every post gets a banner.** A NetFoundry post uses the NetFoundry logo, an OpenZiti post the OpenZiti logo.
- **It must look good, not merely correct.** "make sure it's fucking sexy." "that's boring." Render it, open the PNG,
  and judge it before you report. A crooked mesh, a small logo, or empty top space fails.
- **Make light and dark variants** of every banner and diagram.
- **Use the logo large** (about a third of the banner width) and a display font for the title (Russo One on NetFoundry).
- **Use short file names** (`nf-pq-for-legacy`, not a slug of the full title). Put every asset for marketing in one
  folder, and give its absolute path.
- A visual spec for this style exists: `tools/deck/STYLE.md` on the tangents `claude/ml-kem` branch.

## 10. Working with clint

- **Edit the `.md` directly** and show the real `git diff` hunks in the reply, then a CHANGE/SUMMARY footer. Never
  summarize a diff. Never ask "apply this?" for a change he asked for.
- **Make one small change per round.**
- **"Preview" means a link to the `.md`.** Never render HTML for a draft unless he asks for HTML or a PDF.
- **Give absolute paths** to every file he should open or edit.
- **Do not rewrite his words.** Fix his grammar and typos without asking. For anything more, propose the smallest
  change that keeps his words, then wait. Rewrites are fine only for text you drafted.
- **"make no change", "review", "evaluate", "just read and tell me" mean report only.** Change nothing.
- **"Reread and format line N"** means: read the file again (he edits it in parallel), then reflow and fix only that
  part. Leave line wrapping until the end unless he asks.
- **Put findings in line-number order,** with line numbers, so he can read the file top to bottom alongside them.
- **When he says "go line by line"**, show one minimal change per line, collect his decisions, and apply them all at
  once at the end.
- **Ask one question per reply.** "I haven't reviewed it yet, so just stop asking."
- **Run reviews after the text settles.** A doc panel or a Codex review on churning text goes stale in an hour. When he
  asks for a reviewer's changes, keep the current file and write the changes to a `-v2` copy.

## 11. After publishing

- **The published post is a record.** He edits the live text in the CMS. Give paste-ready text blocks, not repo edits.
- **Social posts link the live post.** X: one post, not a thread. Bluesky: 300 characters or fewer. Reddit: a short
  title. Hacker News and Discourse versions are also needed. The opener can be informal: "Everyone's talking
  post-quantum this week. Here's the OpenZiti response."
- **Keep the build tools in git** (the PDF and banner renderers), not in `tmp/`.
