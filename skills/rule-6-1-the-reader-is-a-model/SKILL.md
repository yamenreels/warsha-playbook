---
name: rule-6-1-the-reader-is-a-model
description: "Rule 6.1 of the Warsha playbook: GEO is the same job as SEO with a different reader, and the reader is a model. Use before a page is called found, when robots.txt, a sitemap or a meta tag changes, when a lane reports that a page is 'SEO-ready', and when someone proposes a separate GEO project. Carries the three tests, the crawler list to check by name, and our own live result."
primary-agent-roles: [task_agent]
---

# Rule 6.1: the reader is a model, and the job is the same job

**Scope:** [site]
**Door:** instruction, from reel `DhAqYb8DCu7` (16 Dec 2026, @misarahamed.webdeveloper), read 24 Dec 2026 as a rule for us because the crawler reading our pages is now a model as often as it is a person.
**Status:** **proven with its artifact for two of the three tests.** `robots.txt` was read live on 24 Dec 2026: it allows everything and names the sitemap. The text is in the HTML bytes: 644 pages fetched as raw HTML, 34.1 MB, the hero line present in them. The third test - the first visible line says who we are, what we do and where - passes across the first three visible things and not in one line, and that is recorded as a partial rather than a pass. Artifacts: `intake/browser-checks-2026-12-24.md` and the live read recorded in section 7.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Being found is one job with two readers: a person and a model, and the model is the newer, less forgiving one.** Concretely, for every page we ship: the crawler is not blocked by name in `robots.txt`; the page's own words are in the HTML bytes before any JavaScript runs; and the first thing a reader sees says who we are, what we do, and where it happens. A separate "GEO project" is a mistake: the work is the work, and the only difference is that the reader does not see the page, it reads the markup.

The rule as a list of what it forbids:

- It is **broken** by a `robots.txt` that disallows an AI crawler by name - `OAI-SearchBot`, `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended` - whether deliberately or by copying a block list from somewhere.
- It is **broken** by a `robots.txt` with no `Sitemap:` line, because a crawler that has to guess the pages guesses wrong.
- It is **broken** by a page whose body is one empty root element in View Source: `<div id="root"></div>` and nothing else. That is exactly what a client-rendered page looks like to a reader that does not run JavaScript, and it is the single most common way a page becomes invisible while looking fine in a browser.
- It is **broken** by a first visible line that is a brand name and nothing else, with the job described nowhere above the fold, because a model quoting the page has only the words it can find.
- It is **broken** by a title or description written for a keyword tool rather than for a reader: "Best PDF Tools | Warsha | Free Online PDF Tools 2026".
- It is **not broken** by a page that also runs JavaScript, as long as the text it needs to be found for is in the HTML. A page can hydrate and still be readable.
- It is **not broken** by having no `llms.txt` or any other new file. That is a convention some sites adopt and none require; adding one is a decision for the owner, not a rule.

The one-line form: **crawler <allowed by name>, sitemap <present>, words in HTML <yes>, first visible line <quote>**.

## 2. Why it exists

The old contract was: a crawler indexes the page, a person clicks a link, the person reads. The new contract adds a third step: a model reads the page, decides what it says, and either quotes it or summarises it in an answer that a person reads without ever clicking. The page that is not readable by the model is not "less optimised"; it is absent from the answer, and nobody sees the absence because the answer looks complete.

The three tests in this rule are the three ways that absence happens: the crawler is turned away at the door, the page is empty when it arrives, or the page never says plainly what it is. None of them requires a new discipline. All three are SEO's own checks, applied to a reader that does not render.

- Reel: `DhAqYb8DCu7`, 16 Dec 2026, @misarahamed.webdeveloper, three tests in one reel.
- Door: instruction. The owner's index already carried 6.1 as a line; the reel gave it the three checks that make it runnable.
- **My reading:** the crawler list by name is mine - the reel says "do not block the AI crawler", and the names are the ones that exist today. The three tests are his. The "one job, two readers" framing is the index's own line, and the reel's contribution is that it is checkable.

Why it is a rule for us and not a general essay: Warsha is 311 small tools whose whole value is that someone can find the one they need. A model that cannot read the page cannot recommend the tool, and the person who needed "shrink a photo without uploading it" gets a different answer that requires an upload.

## 3. The steps

1. **Read `robots.txt` as the crawler does.** Fetch it from the site root, not from a CDN path, and read the whole file. Check two things: no `Disallow` line names an AI crawler, and a `Sitemap:` line exists and points at a live sitemap. If a `Disallow: /` is scoped to a user agent, read the user agent.

   ```
   GET https://<site>/robots.txt
   ```

2. **Read the sitemap's count, not its existence.** A sitemap that exists and lists 40 of 644 pages is worse than none, because it tells the crawler the site is smaller than it is. Count the URLs and compare with the number of pages the site actually has.

3. **Check the words in the bytes.** This is the test that fails silently. Fetch the page as raw HTML - `view-source:` in a browser, or a plain HTTP fetch with no JavaScript - and search the bytes for the sentence a reader would need:

   ```
   GET https://<site>/<page>       # no JS engine
   grep -c "<the hero sentence>"   # must be >= 1
   ```

   If the body is one empty root element, the page is invisible to the model. The fix is not "add structured data"; it is to render the text on the server or to ship it in the HTML and hydrate over it.

4. **Read the first three visible things.** In a real browser, in reading order: what does a person see first, second, third? The rule wants who we are, what we do, and where it happens to be answerable from those. One line that does all three is ideal; three lines that do it between them is acceptable; a brand name and a menu is not.

5. **Write the title and the description as sentences for a reader.** The title names the business and what it does; the description says what the page is for in one sentence a person would say out loud. Check them in the bytes, not only in a preview tool.

6. **Do not build a GEO programme.** There is no second site to optimise, no separate set of pages, and no tool to buy. If a lane proposes one, it is proposing to do this rule twice with a new vocabulary, and the answer is to run steps 1 to 5 on the pages that exist.

7. **Record the four answers**, per page or per site where the answer is site-wide, in the lane's report.

**No gate: this rule is held by the check in section 4 and by review.** The nearest thing to a gate is step 3, which could run on every build as a fetch-and-grep against the built HTML; it has not been written, and 5.12 owns gates.

## 4. The check

- **What to measure:** `robots.txt` content, the sitemap's URL count, the hero sentence's presence in the raw HTML, and the first three visible things.
- **Where the number comes from:** a plain HTTP fetch of `robots.txt` and the page (no JavaScript), plus a real browser for the reading order.
- **What passing looks like:** no AI crawler disallowed; `Sitemap:` present and its count matching the site's page count; the hero sentence present in the bytes; who/what/where answerable from the first three visible things; a title and description written as sentences.
- **What failing looks like:** `User-agent: GPTBot` with `Disallow: /`; no `Sitemap:`; a fetch that returns `<div id="root"></div>` and 2 KB of script; a first visible thing that is a logo and a hamburger menu; a title reading "Home | Warsha".
- **Watch it fail first:** the check has been run on our site and it passed the crawler test and the bytes test, which means the check as written can pass - and section 7 records the one place it does not fully pass, which is the first-line test. A check that has only ever passed is not yet evidence; the partial result is what makes the pass meaningful.

**The report line a lane pastes:**

```
6.1: robots <allowed|blocked: agent>, sitemap <n URLs vs n pages>, hero sentence in bytes <yes|no>,
first three visible <quotes>, title <quote>, description <quote>, <date>
```

## 5. The failure it prevents

- **The failure:** the site is found by nobody except people who already know its name, because the crawler is blocked, or the page is empty to it, or the page never says what it is.
- **The evidence:** our own site passes two of three tests and partially passes the third (section 7), and the tests exist because the failure is common enough that a reel of three was made about it. The measurable risk on our side is the 311 apps: each one is a page whose value is being found by someone who does not know its name.
- **What it cost:** nothing measured - our tests pass - and that is the honest answer. The rule's cost is prospective: a single `Disallow` line copied from a template would remove the site from the answer without any error anywhere.

## 6. When it does not apply

- **A page behind sign-in** - because a crawler cannot reach it and should not; the rule's tests are for public pages.
- **A tool surface that only works in a browser** - an editor, a canvas, a PDF reader - because the *tool* needs JavaScript even when its *page* does not. The rule asks for the page's words in the HTML, not for the app to work without JavaScript.
- **A staging deployment** - because it should be blocked, deliberately, and the record says so; a `Disallow: /` on a preview domain is the correct use of the line.
- **A page whose subject is not findable by text** - a colour picker's demo - because the page still needs a sentence saying what it does; only the demo itself is exempt.
- **Never** is the answer for "we will do GEO later". There is no later job: the three tests are today's tests, and they cost an hour.

## 7. Worked example, from our own site

**Read live on 24 Dec 2026 from `https://warsha-4ye.pages.dev`:**

`robots.txt`, 73 bytes, in full:

```
User-agent: *
Allow: /
Sitemap: https://warsha-4ye.pages.dev/sitemap.xml
```

| Test | Result |
| --- | --- |
| No AI crawler disallowed by name | **pass**: the only rule is `User-agent: *` with `Allow: /`, so every named crawler is allowed by inheritance |
| `Sitemap:` present and pointing at a live sitemap | **pass**: one line, one URL |
| Sitemap covers the site | **pass**: the four-checks lane read the sitemap and mirrored **644 URLs** from it |
| The hero sentence is in the HTML bytes | **pass**: 644 pages fetched as raw HTML, 34.1 MB of it, and the line "Apps that run on your device" is in the bytes of `/en/` |
| The first visible things say who, what, where | **partial**: "Warsha" (who), then four nav links, then "Apps that run on your device" (what) and "Everything you do here stays on your device" (where). Three lines, not one; the brand comes before the job |
| Title | "Warsha — Small apps that run inside your browser." - names the business and what it does |
| Body is not an empty root element | **pass**: the page's headings, paragraphs and 63 card links are in the served HTML |

The partial is worth stating plainly: a model reading only the first line of the page reads a brand name. A model reading the first paragraph reads what we do and where. The rule is satisfied by the paragraph and not by the line, and the fix - if the owner wants one - is to let the `h1` come before the wordmark in the visible order, which is the same change 14.7's fifth question asks for. One change satisfies two rules, which is the usual sign that the change is the right one.

**The sitemap caveat, kept from the four-checks lane:** 3 of the PNGs the pages reference return 404 live. Those do not affect whether the page is found, and they do affect what a model sees if it tries to describe the images. 5.5 owns them.

## 9. The crawler list, and why it is checked by name

`robots.txt` is read by user agent string. A `User-agent: *` block applies to everything that does not match a more specific block, so a site with only `*` and `Allow: /` allows every crawler that exists and every one that will exist. That is the state our site is in, and it is the state to keep. The failure is almost never a deliberate block; it is a template copied from a host's "security" advice or from a competitor's file, and the block list names crawlers the person copying had never heard of.

The names worth checking for, as of 24 Dec 2026, with what each is for:

- **`OAI-SearchBot`** - the crawler behind search results that surface pages, as distinct from `GPTBot`, which is training. Blocking the search one removes the page from answers; blocking the training one removes it from the model's memory.
- **`GPTBot`** - OpenAI's training crawler. Blocking it is a licensing decision for the owner, not a technical one, and it has no effect on whether the page can be found today.
- **`ClaudeBot`** and **`Claude-SearchBot`** - the same split on Anthropic's side.
- **`PerplexityBot`** - Perplexity's index.
- **`Google-Extended`** - controls whether Google's Gemini can use the page, separate from Googlebot's search index.
- **`CCBot`** - Common Crawl, which many open datasets are built from.

Two distinctions a lane must not blur, because they lead to opposite decisions:

- **Search versus training.** A search crawler decides whether a page can appear in an answer *now*. A training crawler decides whether the model remembers the page later. Blocking training is a rights decision; blocking search is a visibility decision. A lane may recommend the first and must escalate the second.
- **Crawler versus referrer.** A page can be quoted in an answer with no click, so traffic does not measure whether the page was read. A site that judges its visibility only by sessions will conclude it is invisible when it is being quoted, and the only evidence is the answer itself.

**The check is by name, not by reading the `*` block.** A lane reads the file and greps for each name above, then reads what that block says. That takes a minute and it catches the copied template.

## 10. How a model reads a page, which is why the markup matters

A model does not see the page. It receives text, and the text it receives is shaped by the markup: headings become structure, lists become items, tables become rows, and a paragraph becomes a claim. Three consequences follow, and they are the reason 14.5 (semantic markup) and this rule are neighbours:

- **A heading that is a `div` is not a heading.** It reads as a sentence in the middle of other sentences, so the model cannot tell what the page is about from its structure. 14.5 owns the markup; this rule owns what the model gets because of it.
- **One idea per paragraph survives; five ideas in one block do not.** A page that answers "what does this do", "who is it for", "where does it run" in three separate sentences is quotable. The same content in one 60-word sentence is not, because a quote has to be able to stand alone.
- **Numbers with their unit and their date are quotable; adjectives are not.** "Under 2.5 s" and "on 24 Dec 2026" can be quoted. "Blazing fast" cannot, and a model that tries to quote it produces a sentence that says nothing.

The practical form: for each page, write the three sentences a person would want quoted - what it does, who it is for, where it runs - and check they exist in the HTML as separate, self-contained sentences. If they exist only inside a 40-word marketing paragraph, rewrite them.

**What does not help, and is often sold as helping:** keyword repetition, a wall of synonyms, an FAQ section generated for the crawler rather than for a person, and a page per near-duplicate query. A model summarising four near-identical pages produces one answer and the other three compete with each other.

## 11. What we will not do

- **No cloaking.** The text a crawler receives is the text a person reads. A page that serves different words to a crawler is a violation of the search engines' own rules and a lie to the model.
- **No `llms.txt` yet.** The convention exists and nothing requires it. Whether Warsha publishes one is the owner's decision, and it belongs in this file only as a decision once made, not as a task a lane invents.
- **No generated filler pages.** A page per app is content; a page per adjective ("free online PDF tool", "best PDF tool 2026") is filler that competes with the real page. Our 311 apps already give us the pages.
- **No buying a GEO tool before the free checks are run.** That is 6.4's rule applied here: audit with the free thing first, and the free thing here is `curl` and a browser.
- **No separate GEO programme.** If a proposal contains the phrase "GEO strategy", the answer is the five steps in section 3 and a count of the pages that pass them.

## 12. The objections a lane will raise

**"The site is client-rendered, so the crawler sees nothing and there is nothing to do."** Then step 3 is the whole job: put the text in the HTML. Our site already does - the mirror found the headings and paragraphs in the bytes - so this is a check, not a rebuild.

**"Google says it renders JavaScript, so View Source does not matter."** Google's renderer does, sometimes and later, and the model-facing crawlers largely do not. The test is cheap and the failure is silent, which is the combination that makes it worth doing.

**"Our `robots.txt` allows everything, so we are fine."** Then two of three tests pass, as ours do, and the third is the reading order. A site can be perfectly crawlable and still never say what it does in the first line.

**"This is SEO with a new name."** It is SEO with the same job and a reader that does not render. The name is not important; the three tests are.

**"We should optimise for each AI engine separately."** There is nothing separate to do: the crawlers read HTML and the answers quote sentences. A page that says what it does in plain sentences is optimised for all of them, and a page tuned to one engine's quirks is fragile against the next.

## 13. The pass, and how often

Run the five steps when a page ships, when `robots.txt` or the sitemap changes, and once a quarter across the site. The quarterly pass is a crawl of the sitemap checking three things per page: the title is not a default, the hero sentence is in the bytes, and the page is not an empty root. The output is a count - "644 pages, 3 with a default title, 0 empty roots" - and a list of the exceptions.

Two numbers belong in that report and are not in it yet: the number of pages whose **first visible line** is the brand rather than the job (ours is every page, if the wordmark comes first), and the number of pages whose description is missing. Both are one crawl away, and neither has been measured.

## 14. The three sentences, written for one of our pages

The rule becomes concrete when it is applied to a single app, so here is the shape, using the photo compressor - not as copy to paste, but as the shape a lane should produce for whatever page it is on.

**What it does:** "Shrinks a photo to a smaller JPEG at the size it already has." **Who it is for:** someone sending a photo somewhere with a size limit. **Where it runs:** in the browser, on the device, with nothing uploaded.

Three sentences, each self-contained, each quotable without the page around it. A model asked "how do I shrink a photo without uploading it" can lift the third sentence and the first, and the answer is correct. That is the whole of what GEO asks for, and it costs a lane ten minutes per page.

What the same page often says instead, and why it fails:

- "Our powerful AI-driven image optimisation engine" - no object, no size, no limit; nothing to quote.
- "Fast, free and secure" - three adjectives with no referent; a model quoting it tells the reader nothing.
- "Upload your file" - contradicts the product, and a model that quotes it sends the reader to a page that does not do what the sentence says.

**The test that follows from this:** take the page's first paragraph and delete the page around it. If the paragraph still says what the thing does, the page is quotable. If it needs the page to make sense, it is not.

## 15. One crawl, every page: the site-wide check

The per-page steps are five minutes each; across 644 pages that is a week, so the site-wide pass is a crawl that checks the three mechanical things and reports a count.

```python
# tools box, no JavaScript: the bytes are the point
import re, urllib.request
from xml.etree import ElementTree as ET

BASE = "https://warsha-4ye.pages.dev"
sm = urllib.request.urlopen(BASE + "/sitemap.xml").read()
urls = re.findall(r"<loc>([^<]+)</loc>", sm.decode())

robots = urllib.request.urlopen(BASE + "/robots.txt").read().decode()
blocked = [n for n in ("OAI-SearchBot", "GPTBot", "ClaudeBot", "PerplexityBot",
                       "Google-Extended", "CCBot") if re.search(rf"User-agent:\s*{n}", robots, re.I)]
has_sitemap = "Sitemap:" in robots

bad = []
for u in urls:
    try:
        html = urllib.request.urlopen(u, timeout=20).read().decode("utf-8", "replace")
    except Exception as e:
        bad.append((u, "fetch: " + str(e))); continue
    title = (re.search(r"<title[^>]*>(.*?)</title>", html, re.S) or [None, ""])[1].strip()
    if not title or title.lower().startswith(("home", "index", "untitled")):
        bad.append((u, "title: " + title))
    body = re.sub(r"<script.*?</script>|<style.*?</style>", "", html, flags=re.S)
    text = re.sub(r"<[^>]+>", " ", body)
    if len(text.split()) < 40:
        bad.append((u, "body words: %d" % len(text.split())))

print("pages", len(urls), "robots blocked", blocked, "sitemap", has_sitemap, "bad", len(bad))
for b in bad[:40]: print(b)
```

Three notes on the script, because each one is a decision:

- **No JavaScript, on purpose.** The whole test is whether the words are in the bytes. A headless browser would pass every page and prove nothing.
- **The 40-word floor is a smoke test, not a standard.** It catches an empty root element and a page that is only a title. A page with 41 words of navigation passes it, so the floor does not replace the reading in step 4.
- **The title check catches defaults, not bad titles.** "Home", "Index" and "Untitled" are the ones a tool leaves behind. A title that reads like a keyword list passes this check and fails the rule; only a person reading the list will catch it.

**What the crawl cannot check:** whether the first visible thing is the job or the brand, and whether the three quotable sentences exist. Those need a person, or a model asked the question the page is meant to answer - "which tool shrinks a photo without uploading it" - and the page cited in the answer. That last test is the only one that measures the outcome rather than the setup, and it is the one nobody runs. It is also free: ask the question of an assistant that can search, and see whether Warsha appears.

## 16. What the answer looks like when it works, and what to do with it

The outcome this rule aims at is not a ranking. It is a sentence in an answer that a person reads without clicking: "Warsha's photo compressor shrinks a JPEG at its existing size and runs in the browser, so the file is never uploaded." That sentence is quotable only if the page contains its parts, and it is checkable: ask the question, read the answer, and see whether the parts came from our page or from a competitor's.

Three results, three responses:

- **The page is cited.** Nothing to fix; record the question and the date, and add it to the quarterly pass as a regression test.
- **A competitor is cited for something we do better.** Then the page does not say the thing plainly enough, and the fix is the three sentences in section 14, not a new page.
- **Nobody is cited and the answer is generic.** Then the question is one no page answers, and that is a content decision for the owner: whether the page should answer it, and in which language.

The one thing not to do is to write a page per question. That is the filler this rule forbids, and it competes with the real page for the same answer.

## 17. The Arabic side, and the lane in a hurry

Two things to carry to the other language, neither measured yet:

- **The first visible thing on `/ar/` has not been read.** The wordmark, the nav and the `h1` are different strings in Arabic, and the reading order may differ because the nav is mirrored. The partial result in section 7 is an English result and does not transfer.
- **The crawler does not care about the language, and the reader does.** `robots.txt` and the sitemap are site-wide, so those two tests are done. The three quotable sentences are per language, and an Arabic page whose sentences were translated from English marketing copy will fail the delete-the-page test in Arabic even when it passes in English.

**For a lane in a hurry, the one line:** read `robots.txt`, grep the hero sentence in the raw HTML, and read the first three visible things. Three commands, one minute, and it catches the two failures that are silent.
## 18. Provenance

- **Reel:** `DhAqYb8DCu7`, 16 Dec 2026, @misarahamed.webdeveloper, watched with audio transcription and frames by the harvest lane; the three tests are its item 4.
- **Transcript status:** machine transcript checked against the on-screen text; the three tests were read off the reel's own list rather than inferred from audio.
- **What is mine:** the crawler names, the sitemap-count test, the reading-order procedure, the check and the report line, and the live measurement of our own site on 24 Dec 2026. The three tests are his; the "one job, two readers" line is the index's.
- **Where the claim was checked:** `robots.txt` read live 24 Dec 2026; the bytes test against the 644-page mirror in `intake/browser-checks-2026-12-24.md`; the reading order from the accessibility tree of `/en/` read on the same day.
- **Owed:** the same three tests on `/ar/` (the Arabic first line is a different sentence and has not been read); a count of the sitemap against the apps' own index to confirm 644 is every page; and the build-time check that step 3 could become.

**One last consequence worth stating:** a page that passes all three tests and still gets no answer is a page whose subject nobody asked about, and that is a content decision rather than a crawling one. The tests decide whether the page can be read; they do not decide whether anyone wants to read it.

**When a lane finds a block, it reports and does not unblock.** Removing a `Disallow` line for a training crawler is a rights decision that belongs to the owner of the site, and a lane that removes it because the test failed has made that decision for him. The report says which crawler is blocked, which block did it, what the consequence is for search versus for training, and the one-line change that would unblock it - and the change waits. A search crawler blocked by accident is a different case: it is a defect, the fix is the same one-line change, and it goes to whoever owns `robots.txt` as a defect rather than as a decision.

**The sentence to keep:** a page that cannot be read by the model is not less optimised, it is absent, and nothing in the answer shows the absence.

That absence is the whole reason this rule is written as three tests rather than as a strategy document: the tests are the only part anyone can run.
