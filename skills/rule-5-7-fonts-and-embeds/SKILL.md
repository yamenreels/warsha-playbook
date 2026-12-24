---
name: rule-5-7-fonts-and-embeds
description: "Rule 5.7 of the Warsha playbook: fonts swap, and a third-party embed loads when the visitor reaches it, not before. Use when a page adds a font, an embed, a widget, a map, a video or a consent script, and when a lane reports that a page is slow and the bytes look small. Carries the render-blocking count, the font-display and preload rules, the facade pattern for embeds, and what our own site still owes."
primary-agent-roles: [task_agent]
---

# Rule 5.7: fonts swap, and a third-party embed loads when the visitor reaches it

**Scope:** [site]
**Door:** instruction, from the Polish batch (PL-1) and from the standing font work on our own pages, read 24 Dec 2026.
**Status:** **owed.** The rule is written; the count of render-blocking resources in the head of our own pages, and the font files with their sizes, do not exist. The artifact that would close it is named in section 8. What is measured today: `/en/` paints its LCP at 328 to 376 ms with the LCP element being a paragraph of text, and `/ar/` at 340 ms with the `H1`, which means the Arabic font is not delaying the first paint badly enough to show - and does not mean the font is self-hosted, subset, or swapped.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Text paints in a fallback font and swaps when the real one arrives, and nothing from a third party loads until the visitor reaches it.** Concretely: every `@font-face` carries `font-display: swap` (or `optional` where a layout shift is worse than a fallback); the fonts are self-hosted and subset to the characters the site uses; the head's render-blocking resources are counted and written down; and every embed - video, map, chat, review widget, consent banner - is either a facade that loads the third party on interaction or a script deferred past the point where it can block the paint.

The rule as a list of what it forbids:

- It is **broken** by a `@font-face` with no `font-display`, which makes the browser hide the text until the font arrives (the invisible-text period) - the single worst experience a font can produce, because the page is there and unreadable.
- It is **broken** by a font loaded from a third-party CDN that the visitor must connect to before the text can paint: a second DNS lookup, a second TLS handshake, and a third party in the critical path of a page that has no other reason to talk to them.
- It is **broken** by shipping a font's full character set when the page uses a fraction of it - and on our site that is a real risk in both directions: a Latin font subset that cannot render Arabic, or an Arabic font carrying glyphs no page uses.
- It is **broken** by a YouTube iframe in the page as the browser finds it: the iframe loads the player, its scripts, its fonts and its cookies before the visitor has decided to watch anything.
- It is **broken** by a chat widget, a map, or a review badge in the head, because each of them is somebody else's script and the visitor pays for it on every page.
- It is **not broken** by a preload of the one font that the first paragraph needs, provided the preload is the same file the CSS uses and the font is subset.
- It is **not broken** by a third-party script that the owner has agreed to - analytics, a payment SDK - as long as it is deferred and its cost is measured rather than assumed.

The one-line form: **fonts <n>, display <swap|optional|block>, self-hosted <yes|no>, subset <yes|no>, blocking head resources <n>, embeds <n> facaded <n of n>**.

## 2. Why it exists

Two things on a page can make text unreadable or late without any error: a font that hides the text while it loads, and a third-party embed that takes the main thread before the visitor has asked for anything. Both are invisible in a byte count, because a font is 20 to 200 KB and an embed is often less - the cost is in the round trips and the blocking, not the size.

The font case is the more subtle of the two. A font file sits between the visitor and the words, so the browser has three choices when it is not yet loaded: hide the text (the default before `font-display` was widely supported, and still what a missing declaration can produce), paint a fallback and swap (the right answer for almost every page), or paint a fallback and never swap (right when the shift is worse than the mismatch, such as a page whose layout depends on the metrics). The rule picks the second as the default because a page whose text appears in a different typeface for 200 ms is a page that is readable, and a page whose text is invisible for 200 ms is a page that is broken.

The embed case is about consent of a different kind: the visitor has not asked for the video, the map or the chat, and each of them is a third party that gets a request, a cookie and a slot in the main thread. The facade pattern - a static image or a styled button that loads the real thing on click - costs one image or no image at all, and moves every byte of the embed to the moment the visitor asks for it.

- **PL-1** - the Polish batch's item: self-host the CSS and the fonts, drop the third-party font loaders, and write down the count of render-blocking resources in the head. That last clause is the check this rule turns into a number.
- **My reading:** the `font-display` default (swap, with `optional` as the named exception), the facade pattern as the shape for every embed, the Arabic/Latin subsetting distinction, and the check are mine. The self-hosting and the render-blocking count are PL-1's.

## 3. The steps

1. **Count the render-blocking resources in the head.** For one page, in the browser:

   ```js
   [...document.querySelectorAll('head link[rel="stylesheet"], head script:not([defer]):not([async]):not([type="module"])')]
     .map(el => ({ tag: el.tagName, href: el.href || el.src, blocking: true }))
   ```

   Then check the same page with JavaScript disabled, because a stylesheet injected at runtime is render-blocking too and does not appear in the static HTML. Write the number down; it is the rule's headline number.

2. **List the fonts, with their files and sizes.** From the resource timing entries filtered by `initiatorType === 'css'` and a font extension, or from the network panel: each file, its bytes, whether it is same-origin, and whether the CSS declares `font-display`.

   ```js
   performance.getEntriesByType('resource')
     .filter(r => /\.(woff2?|ttf|otf)$/.test(r.name))
     .map(r => ({ file: r.name.split('/').pop(), KB: Math.round(r.transferSize / 1024) }))
   ```

3. **Self-host every font.** Download the files, serve them from our origin, and remove the third-party loader. The gain is a DNS lookup and a TLS handshake removed from the critical path, plus one fewer party that can see the visitor's IP on every page.

4. **Subset to what the page uses.** A Latin page needs Latin plus the punctuation it uses; an Arabic page needs Arabic plus the Latin digits and letters that appear in it. Subsetting is a build step, and the test is the character set of the actual content, not the language's alphabet.

5. **Declare `font-display` on every face.** `swap` as the default; `optional` where a shift would move a control under the visitor's finger; never leave it unset. If a preload is used, it preloads the same file the CSS references, or the browser downloads the font twice.

6. **Replace every embed with a facade.** A video becomes a poster image with a play button that injects the iframe on click; a map becomes a static image with a "open map" link; a chat widget becomes a button that loads the widget on click; a review badge becomes a rendered number with a link. Each facade is a small amount of HTML and no third-party request.

7. **Defer what cannot be facaded.** Consent tooling and analytics are the two that must load without a click; both can be deferred and both can be measured. The rule does not ask for them to be removed, it asks for their cost to be written down.

8. **Re-measure and record both counts.** The blocking resources, the font bytes, and the number of third-party requests on first load, before and after, with the date.

**No gate yet.** A grep of the built HTML for a `<link>` to a font CDN, and for `font-display` beside every `@font-face`, is the nearest thing to one, and it is not written.

## 4. The check

- **What to measure:** the count of render-blocking resources in the head, the font files with their sizes and origins, the `font-display` value on every face, and the number of third-party requests on first load with how many are facaded.
- **Where the number comes from:** the DOM query in step 1, the resource timing entries in step 2, the CSS itself for `font-display`, and the network panel for third-party origins.
- **What passing looks like:** zero third-party fonts; `font-display` on every face; fonts subset and served from our origin; the only third-party requests on first load are the ones the owner agreed to, and they are deferred; every embed loads on interaction.
- **What failing looks like:** a `<link>` to a font CDN in the head; a `@font-face` with no `font-display`; a 180 KB font for a page that uses 40 characters; a YouTube iframe in the HTML as served.
- **Watch it fail first:** the check has not been run on our own pages, so the rule ships owed. The honest statement of what exists: LCP is 328 to 376 ms with a text element, which means no font is currently blocking the first paint badly enough to show up in that number. That is a reason to check rather than a pass.

**The report line a lane pastes:**

```
5.7: blocking head resources <n>, fonts <n> (<self-hosted|CDN>), display <values>, subset <yes|no>,
font KB <n>, third-party first-load requests <n>, embeds <n> facaded <n>, <page>, <date>
```

## 5. The failure it prevents

- **The failure:** the page's text is invisible for a moment on a slow connection, or the page waits on somebody else's server before it can paint, and neither shows up in a bundle-size report.
- **The evidence:** the two mechanisms are well established - a font without `font-display` produces an invisible-text period, and a third-party embed in the document produces requests the visitor did not ask for. What is not established is our own counts, which is why the status is owed rather than proven.
- **What it cost:** nothing measured. The risk is specific to us: an Arabic site whose font is the largest single asset it has, on pages whose document is 11 KB. If the font is not subset and not self-hosted, it is the most expensive thing the visitor downloads, and nothing in the current record says either way.

## 6. When it does not apply

- **A page whose subject is the font** - a specimen, a type tester - because the font is the content; the rule then asks that it be loaded as the content and that the page still paint something first.
- **An embed the visitor came for** - a page whose whole purpose is a video, a map, a document viewer - because the embed is the page. The rule then asks for it to be deferred behind a poster and a click, which is also better for the visitor.
- **A consent banner the law requires before any other script** - because the order is the law's, not ours; it stays tiny and inline, which is 5.9's rule.
- **A third-party font a licence requires** - some foundries licence webfonts only through their own serving; then the cost is recorded, the `font-display` is set, and the licence is the owner's decision.
- **Never** is the answer for "the font is only 60 KB". The size is not the problem; the round trip before the text can paint is.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `https://warsha-4ye.pages.dev/en/` and `/ar/`**, warm loads:

| Measurement | `/en/` | `/ar/` | What it says |
| --- | --- | --- | --- |
| LCP | 328 to 376 ms | 340 ms | the first paint is early on both sides |
| LCP element | `P.lede`, a paragraph | `H1` | the largest paint is text, in both languages |
| document | 11 KB | - | the HTML is small |
| long tasks | 0 | 0 | nothing on the main thread at load |

**What that establishes:** whatever the font situation is, it is not currently producing an invisible-text period long enough to push the LCP past a third of a second on a warm load. **What it does not establish:** whether the font is self-hosted, whether it is subset, whether it declares `font-display`, and how many third-party requests the first load makes. None of those four questions has an answer in this repository, and all four are one browser session away.

**The Arabic side is the one to check first.** The type family on the site is a single Arabic-and-Latin family (14.7's palette measurement recorded "one font, WarshaArabic"), and an Arabic font that is not subset is typically several hundred kilobytes - an order of magnitude more than the document. If it is served from our origin and subset to the characters the pages use, the site is doing the right thing and the record should say so. If it is not, the largest asset on the site is invisible in every report we have.

**What a lane should do next time:** run steps 1 and 2 on `/ar/` first, because that is where the font cost is, and write the four answers into the release record before touching anything else.

## 11. The third-party inventory, which is the part nobody keeps

Every page that talks to a third party should have a list of them, and almost none does. The list is short to make and it answers questions that otherwise get answered by a lawyer after an incident:

| Origin | What it loads | On which pages | On first load | Facaded |
| --- | --- | --- | --- | --- |

Four columns, filled from the network panel, and one rule about the table: **an origin that appears on first load must have an owner's decision behind it.** A font CDN, an analytics tag, a chat widget and a video embed are all decisions; the difference is that three of them can be deferred or facaded and one of them (analytics) usually cannot. The table makes that visible, and it is the artifact a privacy question is answered from.

**How to fill it in one pass:** open the page, filter the network panel by "Third-party", group by domain, and write down the domain, the request types and the total bytes. Then repeat with the page loaded normally rather than from cache, because a cached third party is a third party that already ran.

**What the table is not:** it is not a consent record. Consent is a legal question with its own requirements, and the table's job is to tell the person answering it what is actually being loaded, on which pages, before the visitor has clicked anything.

## 12. What "when the visitor reaches it" means, precisely

The rule's phrase is doing work that is easy to lose. "When the visitor reaches it" is not "when the page loads", it is not "on scroll" for something at the top of the page, and it is not "after five seconds" - it is the moment the visitor's attention or action arrives at the thing.

Three implementations, in order of preference:

1. **On interaction.** The facade in section 10. The visitor clicks, the third party loads. This is the only version that also solves consent by design, and it is the right default for video, maps, chat and badges.
2. **On approach.** An `IntersectionObserver` that loads the embed when it is within a viewport of the scroll position. Right for an embed the visitor is scrolling toward and will certainly see, wrong for anything at the top of the page - where the observer fires immediately and the deferral is imaginary.
3. **On idle.** `requestIdleCallback` after the first paint, for a script that must run without an interaction and does not matter for the first second. Right for a non-critical analytics tag; wrong for anything the visitor is looking at.

**The failure to avoid:** a facade that loads the embed on scroll for an embed at the top of the page, which is a deferral that fires in the first second and looks like a solution in the code review. The test is the network panel on a fresh load: if the third-party request is there before the visitor has done anything, the deferral did not happen.

## 13. Measuring the trade-off instead of arguing about it

A lane will meet an objection to both halves of this rule - "the brand font is the brand" and "the chat widget is how customers reach us" - and the answer in both cases is a measurement rather than a preference:

- **For the font:** load the page with the font blocked (DevTools, request blocking) and measure the LCP and the CLS. That is the cost of the font, and it is the number to put beside the brand argument. If the difference is 40 ms, the font stays and nobody argues. If it is 600 ms, the conversation is about subsetting and preload rather than about removing it.
- **For the embed:** load the page with the third-party origin blocked and measure the same two numbers, plus the count of requests. That is the cost of the widget on every page, including the pages where nobody uses it, and it is usually larger than the person who asked for the widget expects.
- **For both:** count how many pages carry it. A widget on one page is a different decision from a widget in the shell on 644.

**The discipline:** the measurement is made by the lane that wants the change and the result is written into the release record, whichever way the decision goes. A rule that only produces measurements when it wins is a rule that gets ignored the first time it loses.

## 14. The objections a lane will raise

**"The brand font is the brand."** It is, and the brand does not require the text to be invisible while it loads. `font-display: swap`, a subset, a self-hosted file and one preload keep the brand and remove the cost.

**"Google Fonts is faster than our server."** For the font file, sometimes; for the page, no, because it is a second origin in the critical path. Self-hosting removes a DNS lookup and a TLS handshake, and the file is the same file.

**"The embed is part of the design."** The facade is part of the design too, and it is the part the visitor sees before they ask for anything. A poster image can be designed; an iframe's chrome cannot.

**"The chat widget has to be there when they need it."** Then it loads on the click that opens it, which is the moment they need it. A widget that loads on every page load is a widget that is there for the visitors who do not use it.

**"We cannot control the consent banner."** The banner's order is the law's; its size and its blocking are ours. An inline script under 1.5 KB that sets a class is 5.9's rule, and it does not need a vendor's 200 KB bundle to run before anything else.

**"Nobody has complained."** The invisible-text period and the third-party delay are exactly the failures nobody complains about, because the visitor does not know what caused them and leaves instead.

## 15. Where this rule sits against its neighbours

- **5.5 owns images**, which on our site are absent - the LCP element is text on both language sides.
- **5.6 owns scripts and where they sit**, which is the mechanism a font loader and a third-party tag both use.
- **5.7 is this rule**: fonts and embeds, the two things that behave like scripts without being written as ours.
- **5.9 owns the one inline script that must run before paint**, which is the only legitimate exception to "nothing blocks".
- **5.8 owns whose device the numbers came from**, because every count above is a lab count until it is a field one.

**One boundary that matters in practice:** a font loader is a script, so a lane reading only 5.6 would remove it and a lane reading only 5.7 would set `font-display`. Both are needed: the loader goes, the font stays, and the swap is declared. A rule that is read alone produces half a fix, which is why the section is read as a section.
## 16. Provenance

- **Sources:** PL-1 (the Polish batch: self-host CSS and fonts, drop third-party font loaders, count the render-blocking resources in the head), read 24 Dec 2026 by the batch lane.
- **Transcript status:** a written source read rather than transcribed; no audio claim is made.
- **What is mine:** the `font-display` default and its exception, the facade pattern as the shape for every embed, the subsetting distinction between Latin and Arabic, the check and the report line, and the warm-load measurement of our own pages.
- **Where the claim was checked:** the outcome (LCP 328 to 376 ms with a text element on both sides) on our own pages; the rule's own counts are not measured.
- **Owed:** the render-blocking count in the head of both language sides; the font files, sizes, origin and `font-display`; the subsetting check; the third-party request count on first load; and, if any embed exists on the site, its facade.

## 9. Fonts in detail, because they are the largest asset we might have

**The invisible-text period.** With no `font-display`, the browser may hide text for up to three seconds before giving up and painting a fallback. On a slow connection that is a blank page with a loaded stylesheet, and it is indistinguishable to the visitor from a broken site. `font-display: swap` paints the fallback immediately and swaps on arrival; the cost is a visible reflow, which is why the fallback should be metrically close to the real font.

**The metric mismatch.** A fallback that is much wider or narrower than the real font produces a layout shift when the swap happens, and a shift under a click is worse than a mismatch. Three ways to reduce it, in order of cost: choose a fallback with similar metrics; use `size-adjust` and `ascent-override` in a `@font-face` for the fallback; or use `font-display: optional`, which allows the browser to skip the swap entirely on a slow connection and keep the fallback for that visit.

**Arabic and Latin in one family.** A single family covering both scripts can be one file with both ranges, or two files split by `unicode-range`. The split is usually better: the Latin page downloads only the Latin subset, the Arabic page only the Arabic one, and the browser fetches the second only if the page contains characters from it. The test is the content's character set, not the language code.

**Preload, used once.** `rel="preload"` on the one font the first paragraph needs is a real improvement, and it is easy to get wrong in two ways: preloading a file the CSS does not reference (two downloads), and preloading three fonts (three downloads in the critical path). One preload, same URL, subset file.

**The `font-display` audit, as a query.** There is no DOM API for it, so the check is a read of the CSS:

```bash
grep -o '@font-face{[^}]*}' site.css | sed 's/.*font-family:\([^;]*\).*/\1/' 
grep -c '@font-face' site.css; grep -c 'font-display' site.css
```

If the two counts differ, some face has no declaration, and that face is the one that will hide text.

## 10. Embeds in detail, and the facade pattern

The facade is three lines of HTML and one click:

```html
<button class="video-facade" data-src="https://www.youtube-nocookie.com/embed/ID?autoplay=1">
  <img src="/poster/ID.webp" alt="Video: how to add blank pages" width="640" height="360">
  <span class="sr-only">Play the video</span>
</button>
<script>
document.querySelectorAll('.video-facade').forEach(b => b.addEventListener('click', () => {
  const f = document.createElement('iframe');
  f.src = b.dataset.src; f.allow = 'autoplay; encrypted-media'; f.allowfullscreen = true;
  b.replaceWith(f);
}, { once: true }));
</script>
```

Four properties that make it worth the code: no third-party request until the click; no third-party cookie until the click, which is also the consent question answered by design; a poster image that can be sized and served like any other image (5.5); and a link that still works when the embed is blocked by a privacy extension.

The same shape works for a map (a static image with a link to the map), a chat widget (a button that injects the script), a review badge (a number rendered from our own build, with a link), and a payment SDK (loaded on the checkout page, not on the product page).

**What a facade must not do:** it must not pretend to be the embed. If the poster is a screenshot of the player, the visitor clicks a picture of a play button and gets a video; if the poster is a photograph, the button says "play the video" and the interaction is honest. The rule's spirit is that the visitor chooses the third party, so the facade has to be visibly a choice.

## 17. The release-record template

One block per release, in the record the site lane already keeps, and it is the artifact that turns this rule from advice into a check:

```
5.7 fonts and embeds - <page>, <date>

blocking head resources:   <n>  (stylesheets <n>, scripts <n>)
fonts:                     <n>  files <list>, <KB each>, <self-hosted|CDN>, subset <yes|no>
font-display:              <swap|optional|block> on <n of n> faces
preloads:                  <n>  (same URL as the CSS <yes|no>)
third-party origins on first load: <n>  <list>
embeds:                    <n>  facaded <n>, deferred <n>, none
LCP <ms> / CLS <value> with the third parties blocked: <ms> / <value>
```

Two lines in that block do the work of the whole rule: **`font-display` on n of n faces** - because a single face without it is the one that hides text - and **third-party origins on first load** - because that number is the one that grows without anyone deciding it should.

A lane that fills this block honestly will usually discover one thing it did not know: that a font is being served from somewhere it did not expect, or that a script the team forgot about is still in the head. Both are cheap to fix and both are invisible without the block.

## 18. What the rule asks of a page that has no fonts of its own

Our pages use one type family, which is a decision rather than a default, and a page that uses a system font stack has already satisfied the font half of this rule: no file, no round trip, no invisible text. That is worth stating because it is the cheapest version of compliance and it is often the right one for a utility page whose subject is a tool rather than a brand.

**The test:** if the page would look the same in the system stack, use the system stack. If the family is carrying the identity - the wordmark, the headings, the Arabic text - then the family is doing work and it has to be paid for properly: subset, self-hosted, swapped, preloaded once.

**And the half that does not go away:** a page with no fonts still has embeds, and a page with no embeds still has whatever the shell loads. The rule's second half applies to every page we ship, and the count of third-party origins on first load is a number worth knowing even when it is zero - especially when it is zero, because that is a property worth protecting.

## 19. The one-paragraph version, for a lane that has read the rest

Text paints in a fallback and swaps to the real font when it arrives; fonts are self-hosted, subset and declared; the head's blocking resources are counted; and nothing from a third party loads until the visitor reaches it, which for an embed means a click and for a script that must run means a deferral past the first paint. The numbers that prove it are five: blocking head resources, font files and their display value, third-party origins on first load, embeds facaded, and the LCP measured with the third parties blocked. Every one of them is a browser session away, none of them exists in our record yet, and that is why this file says owed rather than proven - a rule whose numbers are missing is a rule nobody has followed, however well it is written.

A lane that runs the five numbers once, writes them down, and re-runs them after the next release has done this rule properly; a lane that writes a page about fonts and embeds without running them has written a paragraph, which is the thing the floor in the template exists to prevent.

Which is also why the status line at the top of this file will change the day someone runs the five numbers, and not before.

Until then, the five numbers above are the five questions a lane should be able to answer about any page it ships, and answering them is the work.
