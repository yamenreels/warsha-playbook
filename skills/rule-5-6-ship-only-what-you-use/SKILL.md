---
name: rule-5-6-ship-only-what-you-use
description: "Rule 5.6 of the Warsha playbook: ship only the JavaScript the page uses, and never let it block the first paint. Use when a page gains a script, when a build adds a library, when a lane proposes a scroll effect or an animation, and when a page's bytes grow without a feature to show for it. Carries the inventory, the four ways a script blocks, the CSS replacements, and the request and protocol items."
primary-agent-roles: [task_agent]
---

# Rule 5.6: ship only the JavaScript the page uses, and never let it block the first paint

**Scope:** [site]
**Door:** instruction, from the Hindi batch (HI-1) and from reel `DhLjSnjm7A2` (20 Dec 2026) on a scroll effect done in CSS, read 24 Dec 2026.
**Status:** **owed.** The rule is written; no script inventory of our own pages exists. The artifact that would close it is named in section 8: every script on `/en/` and `/ar/`, its bytes, whether it blocks the first paint, and the feature it serves, produced by whoever runs the next build. What is measured today is only the outer edge: `/en/` transfers 11 KB of document, renders 1,565 elements, has an LCP of 328 to 376 ms and produces zero long tasks on a warm load, so the page's cost is not in a script we have found.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A page ships no JavaScript it does not execute on that page, and no script delays the first paint.** Concretely: every script in the document is needed for a feature that page has; every script that is not needed to paint is `defer`red or a module that does not block; the number of requests, the protocol and the redirect chain are written down; and anything a CSS feature can do is done in CSS rather than in a listener.

The rule as a list of what it forbids:

- It is **broken** by a `<script src>` in the `<head>` without `defer`, `async` or `type="module"`, because the parser stops at it and the paint waits.
- It is **broken** by a library imported for one function - a date library for `toLocaleDateString`, a utility bundle for `debounce`, an animation library for a fade.
- It is **broken** by a script that runs on a page where its feature is absent: a chart library loaded on the homepage, a form validator on a page with no form, an editor on an index.
- It is **broken** by a scroll effect that needs a listener and a `requestAnimationFrame` loop when `animation-timeline: scroll()` would do it with no JavaScript at all.
- It is **broken** by a redirect chain between the URL a person types and the page they get: each hop is a request and a round trip, and the chain is invisible in a browser that follows it silently.
- It is **broken** by HTTP/1.1 with a dozen requests, because the requests queue.
- It is **not broken** by a large script on a page whose whole purpose is that script - the PDF editor's engine on the PDF editor's page - as long as it does not block the page that lists the editors.
- It is **not broken** by `defer` on a script that then does a lot of work, provided the work is measured (5.11 owns the main thread and 5.12 owns the budget).

The one-line form: **scripts <n>, blocking <n>, JS <bytes gzipped>, requests <n>, protocol <h2|h3>, redirects <n>**.

## 2. Why it exists

JavaScript is the only asset that can stop the page from painting and then also stop it from responding. An image delays its own pixels; a stylesheet delays the first paint; a script delays everything, and a script that parses a template on the main thread delays the interaction after the paint. That is why the rule is phrased as two clauses - ship only what you use, and never block - rather than as a byte budget: the first clause is about what is in the bundle, the second is about where it sits in the document.

For a site like ours the risk is not a heavy framework on the homepage. It is accumulation: a scroll effect added to the index, a chart on one app page that gets imported into the shared bundle, a polyfill for a browser nobody uses, a font loader that turns into a script, and a redirect from `/en` to `/en/`. Each is small, each is defensible alone, and together they are the reason a page that used to paint in 300 ms paints in 900.

- Sources:
  - **HI-1** - the Hindi batch's checklist, three items of which were missing from 5.6 and are credited here: limit the number of HTTP requests, serve over HTTP/2 or 3, and no redirect chains. The rest of its checklist was already covered by 5.5 to 5.8 and is credited there rather than duplicated here.
  - **`DhLjSnjm7A2`** - 20 Dec 2026, @misarahamed.webdeveloper, the zero-JS scroll effect: fix the element, write the keyframes, `animation-timeline: scroll(root)`, and the ordering gotcha that it does nothing if the `animation-timeline` line is written before the `animation` shorthand, because the shorthand resets it.
- **My reading:** the inventory procedure, the four blocking modes in section 3, the check and the report line are mine. The three request items are HI-1's; the CSS scroll technique is the reel's.

## 3. The steps

1. **Inventory the scripts, per page.** For one URL, in the browser, list every script the document loads, with its bytes and whether it is parser-blocking:

   ```js
   [...document.querySelectorAll('script')].map(s => ({
     src: s.src || '(inline)',
     module: s.type === 'module',
     defer: s.defer, async: s.async,
     inHead: !!s.closest('head'),
     bytes: s.src ? (performance.getEntriesByName(s.src)[0] || {}).transferSize : s.textContent.length
   }))
   ```

   Then the same for the resources that are not scripts but behave like them - preloads, font loaders, third-party tags - from `performance.getEntriesByType('resource')`.

2. **For each script, name the feature it serves on that page.** A script with no answer is removed. A script whose answer is "the whole app" belongs on the app's page and not in the shell.

3. **Move every script that is not needed to paint out of the blocking path.** `defer` for scripts that need the DOM and must run in order; `type="module"` for anything that can be a module (deferred by default); `async` only for a script that is genuinely independent, because `async` runs whenever it arrives and can execute before the DOM it expects.

4. **Replace what CSS can do.** A scroll effect is `animation-timeline: scroll(root)` with the `animation` shorthand written **first** and the timeline second; a hover state is `:hover`; a disclosure is `<details>`; a sticky header is `position: sticky`. Each of those removes a listener, a `requestAnimationFrame` loop and the library that came with them.

5. **Count the requests, and the protocol.** From the browser's network panel or the resource timing entries: how many requests the first load makes, and whether the response came over HTTP/2 or HTTP/3 (`nextHopProtocol` on the navigation entry). A dozen requests over HTTP/1.1 queue; the same dozen over HTTP/2 do not.

6. **Follow the URL a person would type.** `curl -sIL https://<site>/<path>` and count the hops. Each 301 or 302 is a round trip before the first byte, and a chain of two is a chain to fix at the edge rather than in the page.

7. **Re-run step 1 and record both inventories.** The before and the after, on the same page, from the same script. A rule that is not measured before and after is a preference.

8. **Write the numbers into the release record.** Scripts, blocking scripts, gzipped bytes, requests, protocol, redirects. One line, dated.

**No gate yet.** 5.12 owns the budget that fails a build; the closest gate here is a check that no script in the built HTML lacks `defer`, `async` or `type="module"` in the head, and it is one grep. It has not been written, and this file says so rather than implying a gate exists.

## 4. The check

- **What to measure:** the number of scripts, the number that block, the gzipped bytes, the request count, the protocol, and the redirect chain.
- **Where the number comes from:** the DOM query in step 1 on the live page, `performance.getEntriesByType('resource')` for the transfer sizes, the navigation entry's `nextHopProtocol`, and `curl -sIL` for the redirects.
- **What passing looks like:** zero parser-blocking scripts in the head; every script has a named feature on that page; the bytes are the ones the feature needs; requests are few enough that the protocol carries them; no redirect chain longer than one hop.
- **What failing looks like:** `<script src="/app.js">` in the head with no `defer`; a 240 KB bundle on a page whose only script use is a menu toggle; a `scroll` listener with a `requestAnimationFrame` loop for a fade; three hops from `http://` to the canonical URL.
- **Watch it fail first:** the check has not been run on our own pages, so the rule is owed rather than proven. What has been run is the outer measurement: 11 KB of document, 1,565 elements, LCP 328 to 376 ms, zero long tasks. That is a page that passes the *outcome* of this rule without anyone having run the rule, which is the state a check exists to convert into evidence.

**The report line a lane pastes:**

```
5.6: scripts <n> (blocking <n>), JS <KB gzip>, requests <n>, protocol <h2|h3>, redirects <n>,
every script's feature named <yes|no>, CSS replacements made <n>, <page>, <date>
```

## 5. The failure it prevents

- **The failure:** the page waits for a script it did not need, on a page whose feature would have worked without it, and the wait is invisible because the browser does not complain.
- **The evidence:** the rule's own sources - a checklist that names request count, protocol and redirects because each of them is a round trip - and the CSS scroll technique, which exists because a scroll effect was being done in JavaScript on pages that had no other use for a script.
- **What it cost:** nothing measured on our site yet, and that is the honest answer. The cost is prospective: the shell is shared by 644 pages, so one library added to the shell is one library on every page, and the app list is already 1,565 elements on the homepage and 5,865 on the about pages. The page has no room for a script nobody needed.

## 6. When it does not apply

- **An app page whose product is the script** - the PDF editor, the image compressor, the SVG editor - because the script is the feature. The rule then applies to the page that *lists* the apps, which must not carry the editors' engines.
- **A script that must run before paint** - a theme switch that would otherwise flash, a consent gate the law requires before anything else - because the alternative is worse. Inline it, keep it tiny, and that is 5.9's rule.
- **A third-party tag the owner has agreed to** - analytics, a payment SDK - because the decision is his; the rule then asks that it be deferred and measured, not removed.
- **A polyfill for a browser the owner has decided to support** - because the decision is a product decision; the rule asks that it be loaded only for the browsers that need it.
- **Never** is the answer for "we will optimise the bundle later". The shell is the bundle, the shell is on every page, and later is a release.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `https://warsha-4ye.pages.dev/en/`**, cloud browser, desktop, warm load:

| Measurement | Value | What it says |
| --- | --- | --- |
| document transferred | 11 KB | the HTML is small |
| elements | 1,565 | the DOM is the cost, not the bytes |
| LCP | 328 to 376 ms over three loads | the first paint is not waiting for a script |
| LCP element | `P.lede` (a paragraph) | nothing script-dependent is the largest paint |
| long tasks | 0 | no script blocks the thread at load |
| `/ar/` LCP | 340 ms, `H1` | the same on the other side |

**What that means:** the page passes the *outcome* this rule protects - a fast first paint with nothing blocking it - and the reason is probably that the shell is small and its script is deferred or module-scoped. That is a hypothesis, not a finding, because **no script inventory exists**: nobody has listed the scripts on `/en/`, their bytes, or their position in the head. The next lane's first job is that inventory, and it is ten minutes of work in a browser console.

**The one technique worth taking from the reel now:** a scroll effect on the index would today be written as a listener plus a `requestAnimationFrame` loop, which is a script, a listener and a main-thread cost. The CSS version is:

```css
@keyframes rise { from { opacity: 0; translate: 0 12px } to { opacity: 1; translate: 0 } }
.card { animation: rise linear both; animation-timeline: scroll(root); animation-range: entry 10% cover 30%; }
```

The shorthand comes first and the timeline second; written the other way round the timeline is reset and the effect silently does nothing, which is the gotcha the reel spends half its length on. Zero JavaScript, zero listeners, and the browser does it off the main thread.

## 12. What the shell's script should look like on our site

The shell is the part that loads on all 644 pages, so it is the only part where this rule has real leverage. Five properties, each checkable:

1. **One module, deferred.** `<script type="module" src="/shell.js">` in the head is deferred by default, so it does not block. No second script, no inline bootstrap beyond 5.9's tiny deciding script.
2. **No engine in it.** The PDF parser, the image codec, the editor cores load on their own pages. If a module is imported by one page and by the shell, it is in the wrong file.
3. **The app list is not rendered by it.** The 625-child sheet is the largest cost on every page (5.10). If the list is rendered by the shell's script on every page, then every page pays for 311 items it does not show; if it is rendered on open, the shell's script is small and the list's cost is paid by the visitor who asks for it.
4. **The search filter is the only interaction it must own**, and 5.11 measured that as 24 ms with no long task, so it is within budget today.
5. **Nothing in it needs a polyfill** for browsers the owner has not chosen to support, because a polyfill in the shell is a polyfill on 644 pages.

**The one-line test:** open `/en/` with the network panel recording and answer "which of these requests would the visitor miss if the feature were gone". A request with no answer is a deletion, and on a shared shell a deletion is worth 644 pages of improvement.

## 13. Requests and protocol, measured rather than assumed

The three items HI-1 added are all measurable in one browser call, and the measurement is worth writing down because the assumptions are usually wrong:

```js
const nav = performance.getEntriesByType('navigation')[0];
const res = performance.getEntriesByType('resource');
({
  protocol: nav.nextHopProtocol,                 // 'h2', 'h3', 'http/1.1'
  requests: res.length + 1,
  redirects: nav.redirectCount,                  // 0 is the target
  transferKB: Math.round(res.reduce((a, r) => a + (r.transferSize || 0), 0) / 1024),
  byType: res.reduce((a, r) => (a[r.initiatorType] = (a[r.initiatorType] || 0) + 1, a), {})
});
```

Three things this catches that a byte total does not:

- **`redirectCount` above 0.** The browser followed a hop and the visitor paid a round trip. On a Cloudflare-fronted site the usual cause is `http://` to `https://`, or a trailing-slash redirect, or a `www` to apex hop.
- **`nextHopProtocol` of `http/1.1`.** Every request beyond the first six waits. The fix is at the edge, and it is one setting.
- **`initiatorType` counts.** Sixteen `script` requests is a different problem from sixteen `img` requests, and the totals look identical.

**What to do with the numbers:** write them into the release record with the date, and compare the next release against them. A request count that grew by four between two releases is the accumulation this rule exists to catch, and it is invisible in a bundle-size report because four small requests can be 4 KB and four round trips.

## 14. The redirect test, which takes ten seconds

```bash
curl -sIL -o /dev/null -w '%{num_redirects} redirects, final %{url_effective}, %{time_total}s\n' https://warsha-4ye.pages.dev/en
```

Run it three times: for the apex domain, for the path without a trailing slash, and for `http://`. Each of the three is a way a person can arrive, and each can carry a chain. The target is zero redirects for the canonical URL and at most one for the other two, resolved at the edge rather than in the page.

**Why it belongs in this rule and not in 5.3:** a redirect is a request the page did not need, and this rule is about the requests a page needs. 5.3 measures how long they took; this rule decides which of them should exist.

## 15. The four-line summary a lane keeps

If everything else in this file is forgotten, four lines remain:

1. **Every script names its feature on that page**, or it is removed.
2. **Nothing in the head blocks**: `defer`, a module, or a tiny inline script with a reason.
3. **If CSS can do it, CSS does it** - and the shorthand goes before the timeline.
4. **Requests, protocol, redirects are written down** with the date, because a page that is fast today is fast by accident until someone counts.

Those four lines are the rule. The rest of the file is what each one means when a lane tries to satisfy it.

## 8. Provenance

- **Sources:** HI-1 (the Hindi batch's checklist: request count, HTTP/2 or 3, no redirect chains) and reel `DhLjSnjm7A2` (20 Dec 2026, @misarahamed.webdeveloper, the CSS scroll effect and its ordering gotcha). Both read 24 Dec 2026 by the batch lane; the reel was watched with audio and frames.
- **Transcript status:** the reel is a machine transcript checked against its burned-in caption; the CSS property names were read from the code on screen, not from the audio.
- **What is mine:** the inventory query, the four blocking modes, the check, the report line, the boundary with 5.5 and 5.11, and the outer measurement of our own page on 24 Dec 2026. The three request items and the scroll technique are theirs.
- **Where the claim was checked:** the outcome was measured on our own page (11 KB, LCP 328 to 376 ms, zero long tasks); the rule itself was not, because no inventory exists.
- **Owed:** the script inventory for `/en/` and `/ar/`; the request count and `nextHopProtocol` for a first load; the redirect chain from the apex domain and from `http://`; and the gzipped byte count of whatever the shell loads.

## 9. What "blocking" actually means, in four modes

A lane that only looks for `<script>` without `defer` will miss three of the four ways a script delays a page. All four are worth naming because the fix differs:

**Parser-blocking.** A `<script src>` in the head without `defer` or `async`. The HTML parser stops, fetches, executes, then continues. Nothing paints until it is done. The fix is `defer`, a module, or moving it to the end of the body.

**Render-blocking by proxy.** A stylesheet that a script depends on, or a font loader that injects a `<link>` at runtime. The script is deferred and the page still waits, because the browser will not paint text in a font it has been told is coming. The fix is 5.7's: self-host, `font-display: swap`, and no runtime injection of a stylesheet.

**Main-thread-blocking after paint.** A deferred script that then does 300 ms of work: parsing a 200 KB JSON, hydrating a large tree, computing a layout. The page painted and then froze. This is 5.11's territory and it is still this rule's problem, because the script is the one that did it.

**Queue-blocking.** Twelve requests over HTTP/1.1, each waiting for a connection. No single request is slow and the page is slow, because the requests are serialised. The fix is fewer requests, HTTP/2 or 3, and no redirect chain - which is exactly the three items HI-1 added.

A lane's inventory should classify each script into one of these four, because "blocking: yes" without the mode produces a fix that does not work: `defer` on a script that then blocks the main thread for 300 ms has moved the problem, not solved it.

## 10. The bundle question, which is where most of the bytes go

The rule says "ship only what the page uses", and on a site with 644 pages that is a bundling question rather than a discipline question. Three shapes, with the trade-off of each:

- **One bundle for the whole site.** Simplest to build, worst for the visitor: the homepage downloads the PDF engine because one app page needs it. Only defensible when the shared code is genuinely shared and small.
- **One bundle per page.** Best for the visitor, worst for the cache: every page downloads its own copy of the shared parts, so a visitor who opens three apps downloads the framework three times. Defensible when the shared part is small.
- **A shared bundle plus per-page chunks.** The default of every modern bundler, and the right answer for us: the shell's code is cached once, and each app's engine loads on the app's page. The cost is a build that has to be configured, and the failure mode is a chunk that silently gets pulled into the shared bundle by one import.

**The check that catches the failure:** after a build, list the shared bundle's contents and look for a module that only one page uses. On our site the test is concrete - the shared bundle must not contain a PDF parser, an image codec, or an editor - and it is a grep of the build output rather than a judgement.

## 11. The objections a lane will raise

**"It is only 40 KB."** On a page that paints in 330 ms, 40 KB of parse and execute is a measurable share of the first second on a mid-range phone. The question is not the size, it is the feature: name it, and if the answer is "it might be useful", remove it.

**"The framework needs it."** The framework needs what it uses. A tree-shaken import of one function from a utility library is not the library; if the build is pulling the whole thing, the import style is the problem.

**"`async` is faster than `defer`."** `async` runs as soon as it arrives, which can be before the DOM exists, and it can run out of order with other scripts. It is right for an independent tag and wrong for anything that touches the page.

**"The CSS version does not work in Safari."** Then the CSS version is the enhancement and the script is the fallback, loaded only where `CSS.supports('animation-timeline: scroll()')` is false - which is a two-line inline check, and that is 5.9's shape.

**"Nobody uses HTTP/1.1 any more."** Then it costs nothing to confirm with `nextHopProtocol`, and the confirmation is the difference between a claim and a measurement.

**"The redirect is at the host, not in our code."** Then it is still a round trip the visitor pays, and the fix is a host setting. Our own URL shape - `/en/` with a trailing slash - is exactly where a chain hides.

## 16. What the shell's script must not become

One more failure is worth naming because it is the shape this rule takes on a site with a shared shell: the shell's script grows a feature that belongs to one page. It starts as a helper - a modal, a toast, a date formatter, a fetch wrapper - and within a month every app page's behaviour depends on it, so it can never be removed and never be split. The shell is then 60 KB, on 644 pages, for features that three pages use.

**The test, and it is one question:** if this module were deleted, which pages would break? If the answer is one page, the module belongs to that page. If the answer is every page, it belongs in the shell and must be small. The middle answer - "eleven pages" - is the dangerous one, because it is the answer that makes a lane put it in the shell "to avoid duplication", and duplication of 4 KB across eleven pages is cheaper than 4 KB across 644.

**How to enforce it without a build system:** a comment at the top of the shell's entry file listing the features it owns, one line each, with the date the feature was added. A module that cannot be listed there is a module that does not belong, and the comment is reviewable in a diff - which is 7.18's rule applied to the shell's own contents. It is not a gate; it is the cheapest thing that catches the growth before a build tool does.

**And the reason this is in the speed section rather than in an architecture guide:** every one of those modules is bytes on every page and work on the main thread of every page, and the visitor who pays for it is the one who came for a single tool. The shell's job is to get them to the tool; the tool's job is the tool.

## 17. The measurement that would close this rule

Two numbers, both cheap, both owed: the count of scripts in the head of `/en/` that lack `defer`, `async` or `type="module"` (target: zero), and the gzipped bytes of everything the shell loads on a first visit (target: whatever the features justify, written down). A lane can produce both in one browser session, and until it does, this file's status line stays "owed" rather than "proven" - because the outcome is good and the inventory that would prove the rule was followed does not exist.

## 18. Where this rule sits against the other four in the section

- **5.5 owns images**, which are the largest bytes on most sites and, on ours, absent: the LCP element on both language sides is text.
- **5.6 is this rule**: which scripts exist and where they sit in the document.
- **5.7 owns fonts and third-party embeds**, which are the two things that behave like scripts without being written as scripts - a font loader is a script, and an embed is somebody else's script.
- **5.8 owns whose device is being measured**, because every number in 5.5 to 5.7 is a lab number until it is a field one.
- **5.9 owns the one script that must run before paint**, which is the exception this rule's "nothing blocks" clause has to allow and bound.

A lane asked to make a page faster reads them in that order and reports against the one that owns the finding. The most common mistake is to treat 5.6 as "remove JavaScript", which produces a page that ships a script anyway, in a font loader, and calls the bundle smaller.

## 19. The two sentences a lane carries out of this file

**Every script names its feature on that page, and nothing in the head blocks.** Those are the rule; the requests, the protocol, the redirects and the CSS replacements are how a lane keeps it while the page grows. A page that satisfies both sentences and adds a scroll effect in CSS is a page this rule is happy with, and it will still be happy with it in two years, which is more than can be said for any byte budget a lane might pick instead.

## 20. A note on the word "only"

"Ship only the JavaScript the page uses" is not an argument for a small bundle; it is an argument for a bundle whose contents can each be traced to a feature. A 90 KB shell whose every module is used on every page satisfies the rule; a 12 KB shell with one unused helper does not, and the second is the harder conversation because the number looks fine. That is why the inventory in section 3 asks for the feature beside each script rather than for the total: the total is a symptom and the feature list is the diagnosis.

And a last practical note for whoever runs the inventory first: do it on the built site, not on the source, because the source shows the imports a lane wrote and the build shows the modules that survived tree-shaking, the polyfills that were injected, and the chunks that were split. The two lists disagree, and the one the visitor downloads is the built one.

Both lists belong in the release record, and when they disagree the difference is the finding.

**And when the difference is a polyfill injected by the build for a browser the owner never chose to support**, that is not a small discrepancy: it is a feature nobody asked for, on every page, forever, until someone reads the two lists side by side. The inventory is cheap and the drift is not, which is the same argument every rule in this section makes in a different currency.
