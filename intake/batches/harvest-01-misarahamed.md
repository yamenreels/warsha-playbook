# Harvest batch 1 — @misarahamed.webdeveloper (ميسرة حامد), 12 reels surveyed, 6 watched

Account: id 3459871252, 66 posts, Egyptian Arabic, front-end developer. Not selling anything: every reel ends in comment bait for a free file. The content is real.

Method: each reel downloaded with yt-dlp, audio transcribed at 16 kHz mono, six frames sampled and read. A line is reported as the reel's own only where the audio and the on-screen text or caption agree; where they do not, it is marked.

Numbers below are checked against `warsha-playbook-INDEX` (72 entries, 59 numbered, 14 held) as sent at 18:57 on 24 Dec 2026.

---

## 1. Dg8Gi38AfyD — 14 Dec 2026 — five mistakes an AI writes into every HTML page

**Says.** Five defects, each shown as a code pair: an action built as a `div` with an inline handler, so the keyboard cannot reach it (the frame's own note is that the keyboard cannot see it); an `img` with no `alt`, so the crawler does not know what the picture is; an `input` with no `label`, so a screen-reader user is lost; several `h1` on one page, so the heading signal is muddled; and no `lang` on the `html` element, so the crawler does not know the page is Arabic. Frames show slides 1, 2, 4 and 5; the label slide falls between samples, and both the audio and the caption state it.

**Scope.** `site`.

**Outcome: new rule.** No rule in the index owns markup semantics. Section 14 owns front-end craft (14.1 to 14.4) and is the right home; the owner numbers it. Credit 1.4 for the `dir` half — 1.4 says RTL is a layout rule, and this rule is the markup that carries it.

Proposed statement: *A page is not done until its markup is semantic: a real `button` for an action, `alt` on every image, a `label` on every input, exactly one `h1`, and `lang` and `dir` on the `html` element.*

**Check.** One `h1` per page. Every `img` has `alt`, with decorative images explicitly empty. Every `input` has an associated `label`. Every clickable action is `button` or `a`, not `div`. `html` carries `lang="ar" dir="rtl"` on the Arabic side and `lang="en"` on the English side. All six are DOM queries, so the lane runs them before saying done rather than a person eyeballing it.

---

## 2. DgaAIbJOQZt — 1 Dec 2026 — the link that arrives as a bare blue line

**Says.** A site sent as a WhatsApp link shows as an empty blue link because five lines are missing: `og:title`, `og:description`, `og:image` at 1200x630, and the favicon. The fifth item is the one that makes people give up: after the fix WhatsApp still serves the old card, and the cure he gives is a version query on the link (`?v=1`).

**Scope.** `site`.

**Outcome: new rule.** Section 6 owns how the site is found and presented (6.1 GEO, 6.2 quotable page, 6.3 track before rewrite). A share card is not GEO, but section 6 is the closest owner and distribution belongs there. The owner numbers it.

Proposed statement: *Every page ships a share card that renders as a card, not a link.*

**Check.** Fetch the live URL and confirm `og:title`, `og:description`, `og:image` and `rel="icon"` exist. The image returns 200 and measures 1200x630. The card is rendered once in a real client or a previewer, not assumed. After a change, the versioned URL shows the new card.

**Note.** This is the cheapest rule in the batch and the one most likely to be already broken on us. Warsha is a link people will forward.

---

## 3. DhIjEuaE8ji — 19 Dec 2026 — clickjacking, and the free grade that measures it

**Says.** A site can be framed inside another page and its visitors click what they cannot see. His own site scored C at Mozilla HTTP Observatory; the two red lines were `X-Frame-Options` and `Content-Security-Policy` not implemented; the fix is a few lines of config and his grade moved off C. He notes that an AI rarely adds those headers on its own.

**Scope.** `site`.

**Outcome: credit to 2.2.** 2.2 says security headers are set and tightened and has no measurement. This is the measurement: a free scan, no account, a letter grade. 2.2 gains the scan and the two headers that close framing specifically.

**Check.** HTTP Observatory scan of the live URL, with its grade and date recorded in the rule. `X-Frame-Options: DENY`, or `frame-ancestors 'none'` in the CSP, present in the response headers. Re-scan after the change and record that the grade moved.

**For the owner.** Main asked for our own grade in this batch. Warsha is at warsha-4ye.pages.dev and the scan is running; the number lands in batch 3 rather than here rather than holding this batch.

---

## 4. DhAqYb8DCu7 — 16 Dec 2026 — three tests for whether an AI reader can see the site

**Says.** People ask an assistant instead of a search engine now, and three tests decide whether the site exists for that reader: `robots.txt` must not disallow `OAI-SearchBot`; View Source must contain the page's own words — his example shows a body that is a single empty root element, which is exactly what a client-rendered page looks like to a crawler; and the first visible line must say who you are, what you do and where.

**Scope.** `site`.

**Outcome: credit to 6.1, and a check for 6.2.** 6.1 says the reader is a model. These are the three things that decide whether that reader gets anything, and 6.2 (write the page so an answer engine can quote it) gains the source-of-truth test.

**Check.** `robots.txt` allows `OAI-SearchBot`. The visible text exists in the HTML source, not only after JavaScript. The first visible line names the business, the product and the place.

---

## 5. DgXgPrfBViI — 30 Nov 2026 — five things that make a visitor close the site in two seconds

**Says.** Five tells of an AI-built site: a purple gradient where one brand colour belongs; an emoji beside every heading where icons belong; the same three-card row as every other site; hero copy about the future instead of about the customer; and the browser tab still reading the framework's default name with its logo, which he points out the search engine sees too. His framing: the customer does not leave over price, they leave because they recognised the template.

**Scope.** `site`.

**Outcome: new rule.** Section 14 owns front-end craft and this is craft with a check. The owner numbers it. Its artifact is the next item (DhD03Qekn0h), which is why the two are sent together: a rule about looking like a template needs a source that is not one person's taste, and that reel supplies it.

**Careful, as Main asked.** This rule describes pages we have shipped, including ours. Write it so it is run against our own pages first, in the same breath as the rule, not as a verdict on the person who asked for the work. The lane that reads it has to be able to act on it without feeling accused.

**Check.** One accent colour, named. No emoji in headings. The tab title is the business name and the favicon is ours. The hero sentence names the customer and the job. The three-card row is either changed or justified in the record.

---

## 6. DhTRtG5kaA5 — 23 Dec 2026 — why "fix it" produces three new bugs

**Says.** The agent fixes blind, so a fix lands and three things break. Five moves: connect Chrome DevTools MCP so it opens the page and reads the error itself; have it write three probable causes before touching code; send the whole error with file and line, never "it doesn't work"; when it breaks, Esc twice or `/rewind` back to the last good version; after three failed attempts, open a new chat instead of grinding.

**Scope.** `agents`.

**Outcome: credit to 7.16 and 7.21, plus one new rule.** 7.16 (a plan is read and corrected before the first file is touched) already owns the three-causes move. 7.21 (fail fast, print the error, log to a file) already owns the full-error move. What is new and enforceable is the stop: three failed attempts ends the attempt and returns a report.

Proposed new rule for section 7: *Three failed attempts is a stop, and the state before the first edit is recoverable by name.*

**Check.** The error text with file:line is in the record before the first edit. Three candidate causes are written before any code changes. The diff touches only what the cause explains. The pre-fix state is named and recoverable. The fourth attempt does not happen: the lane reports instead.

**For the owner.** Main's line is that this is the rule that would have caught the retry loop we ran on the playbook build tonight, so the three-attempts stop should be the rule's headline check, not a footnote.
