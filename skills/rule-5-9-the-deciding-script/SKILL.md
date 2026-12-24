---
name: rule-5-9-the-deciding-script
description: "Rule 5.9 of the Warsha playbook: a script that decides what to load is inline in the head, tiny, and measured. Use when a page needs to choose between two assets, set a class before paint, load a polyfill conditionally, or pick a font or image variant by capability - and when someone proposes a loader script for it. Carries the 1.5 KB and 5 ms bounds with their source and their limit, the no-JS baseline, and the four ways a deciding script goes wrong."
primary-agent-roles: [task_agent]
---

# Rule 5.9: a script that decides what to load is inline in the head, tiny, and measured

**Scope:** [site]
**Door:** instruction, from the English batch (EN-8), read 24 Dec 2026: Harry Roberts on Obs.js, 27 Aug 2025.
**Status:** **owed.** The rule is written and its bounds are cited; no deciding script of ours has been measured, and the repository does not record whether the site has one. The artifact that would close it is named in section 8: the script's source, its gzipped byte count, its position in the head, and its duration on a throttled device, for each page that has one.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A script whose job is to decide what to load runs inline in the head, before anything that depends on its decision, weighs under 1.5 KB gzipped, and takes under 5 ms on a low-end device.** Anything larger is a loader, and a loader defeats the thing it was written to save: a separate file to decide whether to fetch a separate file is a round trip before the round trip.

The rule as a list of what it forbids:

- It is **broken** by a deciding script served as an external file, because the browser must fetch it before it can decide what to fetch.
- It is **broken** by `async` or `type="module"` on a deciding script, because both defer execution past the point where the decision is needed - a module is deferred by definition, so a module that sets a class before paint sets it after the paint.
- It is **broken** by a deciding script over 1.5 KB gzipped, because at that size it has become a framework for deciding.
- It is **broken** by a deciding script whose execution is not measured, because a 4 KB script that takes 40 ms on a mid-range phone is worse than the asset it avoided loading.
- It is **broken** by a decision the page cannot survive if the script fails: if the deciding script does not run, the page must still render, with the default asset and no JavaScript.
- It is **broken** by a deciding script that ships a polyfill to every visitor instead of to the browsers that need it.
- It is **not broken** by an inline script that sets a class on `<html>` from `localStorage` for a theme, provided it is small and it degrades to the default.
- It is **not broken** by using a CSS media query instead of a script, which is the better answer whenever the decision is about viewport or input type rather than about a capability the browser must be asked about.

The one-line form: **inline <yes|no>, in head before dependants <yes|no>, gzip <bytes>, run time <ms on <profile>>, no-JS fallback <yes|no>**.

## 2. Why it exists

There is a real problem the deciding script solves: a page that wants to load one of two things depending on something the server cannot know - the visitor's connection, the browser's support for a feature, a stored preference - and that must make the choice before the first paint, because choosing after the paint means a flash of the wrong thing.

The naive solution is a loader: fetch `loader.js`, which reads the condition and injects the right `<script>` or `<link>`. It is a request to make a request, and on a slow connection the loader's round trip is often the most expensive part of the page - the page waited 200 ms to be told it could skip a 40 KB file. The rule's answer is to inline the decision, keep it under a size where it cannot become a program, and measure it, because an inline script is not free either: it runs on the main thread before paint, and 40 ms there is 40 ms of blank page.

- **EN-8** - Harry Roberts, on Obs.js, 27 Aug 2025: inline in the head before anything that depends on it, under 1.5 KB gzipped, under 5 ms on a low-end device. **Those numbers are his measurement of his own library, not a universal budget, and this file says so wherever it uses them.** What transfers is the shape: inline, before the dependants, small, measured.
- Source: https://csswizardry.com/2025/08/obs-js-context-aware-web-performance/
- **My reading:** the four failure modes in section 3, the no-JS baseline, the "CSS first" preference, the check and the report line are mine. The bounds and the shape are his.

## 3. The four ways a deciding script goes wrong

**It becomes a loader.** The script grows a registry, a queue, a retry, a timeout - and now it is 6 KB and it is doing what the browser does. The fix is to reduce the decision to the smallest form: one condition, two outcomes, no state beyond a class or a `src`.

**It blocks the paint for longer than it saves.** An inline script runs before the page can paint. A 2 KB script that parses JSON and writes three attributes can take 15 ms on a mid-range phone; a 6 KB one can take 40. The saved asset has to be worth more than the block, and the only way to know is to measure on a throttled profile.

**It makes the page depend on JavaScript.** If the deciding script fails - blocked by an extension, blocked by a CSP the site later tightens, or simply broken by a syntax error - the page must still render with the default. That means the default is in the HTML and the script only upgrades: `<html>` starts with the default class, and the script changes it.

**It decides wrongly and cannot be undone.** A capability check that misfires loads the wrong asset for a visitor who cannot re-choose. The mitigation is that the decision is conservative: when the check is uncertain, take the cheap path, because the expensive path is the one that fails on the device that needed the cheap one.

## 4. The steps

1. **Write down the decision in one sentence.** "If the visitor has saved the dark theme, set `data-theme=dark` on `<html>` before paint." "If the browser supports AVIF, use the AVIF image; otherwise the WebP." If the sentence needs an "and", it is two decisions and probably two scripts.
2. **Check whether CSS can make it.** A media query covers viewport, orientation, colour scheme, reduced motion, hover capability and resolution. `@supports` covers feature support. Between them, most decisions do not need a script at all - and a CSS decision costs nothing on the main thread.
3. **If it must be a script, write it inline in the head**, before any element that depends on it, with no `async`, no `defer` and no `type="module"`:

   ```html
   <html lang="en" class="no-js">
   <head>
     <script>
       document.documentElement.classList.remove('no-js');
       try { var t = localStorage.getItem('theme'); if (t) document.documentElement.dataset.theme = t; } catch (e) {}
     </script>
     <!-- stylesheets and dependants after this point -->
   ```

4. **Keep it under 1.5 KB gzipped.** Measure the gzipped size of the inline block, not the pretty version: `printf '%s' "$(sed -n '/<script>/,/<\/script>/p' page.html)" | gzip -c | wc -c`.
5. **Measure its run time on a low-end profile.** The honest way is a performance mark before and after, read in a 4x or 6x CPU-throttled run:

   ```js
   performance.mark('decide-start');
   /* the decision */
   performance.mark('decide-end');
   performance.measure('decide', 'decide-start', 'decide-end');
   ```

   Then read `performance.getEntriesByName('decide')[0].duration`. On a desktop this will read 0 to 1 ms and mean nothing; on a 6x throttle it is the number that matters.
6. **Make the default work without it.** Remove the script and load the page: it must render, with the default asset, and with no layout that depends on the class the script would have set.
7. **Record the four numbers** - inline, position, gzipped bytes, run time - in the release record.
8. **Re-measure after any change to it**, because the script is the kind of thing that grows by a line a month.

**No gate yet.** A build could fail when the inline block's gzipped size exceeds a limit, and that is a real gate - 5.12's mechanism applied to one number. It is not written.

## 5. The check

- **What to measure:** whether the script is inline and in the head before its dependants; its gzipped bytes; its measured duration on a throttled profile; and whether the page renders without it.
- **Where the number comes from:** the built HTML for the first two, the performance measure for the third, and a load with JavaScript disabled for the fourth.
- **What passing looks like:** an inline block under 1.5 KB gzipped, in the head, before the stylesheet or the asset it chooses, with a `no-js` default class in the HTML and a duration under 5 ms on a low-end profile.
- **What failing looks like:** `<script src="/decide.js" async>`; a module that sets a theme class after paint; a 6 KB inline block that reads `navigator.connection` and picks between four image sizes; a page that renders blank with JavaScript off.
- **Watch it fail first:** the rule's own numbers come from the source's measurement of his library, not from ours. The check has not been run on our pages, because the repository does not record a deciding script on them - which is itself a result: either the site has none, in which case the rule is satisfied by absence and the record should say so, or it has one that nobody has measured.

**The report line a lane pastes:**

```
5.9: <page>, inline <yes|no>, head before dependants <yes|no>, gzip <bytes>, run <ms> on <profile>,
no-JS renders <yes|no>, decision <one sentence>
```

## 6. The failure it prevents

- **The failure:** the page fetches a script to decide what to fetch, and the deciding costs more than the thing decided - the classic case being a loader that adds a round trip to avoid a 40 KB file on a connection where the round trip is 300 ms.
- **The evidence:** the shape is well documented by the source (inline, before dependants, small, measured), and the arithmetic is simple enough to state: one round trip on Slow 4G is 150 ms of RTT before the request even starts. A loader that saves 40 KB on the visitors who do not need it costs every visitor that round trip.
- **What it cost:** nothing measured on our site. The risk is prospective and specific to a site whose shell is on 644 pages: a deciding script in the shell is paid by every page, and a deciding script that grows into a loader is paid twice.

## 7. Worked example, from our own site

**What the repository records:** nothing. There is no deciding script named in any artifact, no measurement of one, and no note saying the site has none. That is the honest state of the evidence, and the rule ships owed because of it.

**What the site's shape suggests, as a hypothesis rather than a finding:** a static shell with two languages, one font family and a theme, if it has a theme, is exactly the shape that wants one tiny deciding script - a theme class read from storage before paint, which is the classic flash-of-wrong-theme fix. If the site has one, it is probably inline already and probably under the size limit; if it has none and the theme is applied after paint, a visitor with a saved preference sees a flash on every navigation.

**The one thing a lane can check today, in a minute:** open `/en/` with the network panel recording and look for a request that happens before the stylesheet and whose only job is to choose something. If there is one, it is a loader and the rule is broken. If there is not, the page either has no decision or has an inline one, and the second case is one `view-source` away from being recorded.

## 12. What the inline block may and may not contain

A block under 1.5 KB gzipped is not a style guide, but the boundary is worth drawing because every line added to it is paid before paint.

**It may:** read `localStorage` or a cookie inside a `try` block; set one attribute or class on `document.documentElement`; check one capability with `'x' in document.createElement('canvas')` or a one-line `CSS.supports`; remove the `no-js` class; write one `<link>` or `<script>` tag when the decision is genuinely about a capability the markup cannot express.

**It may not:** fetch anything; parse JSON larger than a few hundred bytes; loop over a list; define a function used by the rest of the page; register a service worker; set up analytics; contain a polyfill; or call `await`. Each of those turns the block into a program, and a program in the head is a program on the critical path of every page.

**The test a lane can apply in review:** read the block aloud. If it takes more than fifteen seconds to read, it is over the limit regardless of its byte count, because the limit is a proxy for "a person can hold this in their head and see what it does before paint".

**What to do when the decision does not fit:** move it. A decision that needs three conditions is usually two decisions, and the second one can happen after paint if the default is right. The default is right if the page looks and works correctly with the decision not made - which is the no-JS baseline in section 10 applied to the partial case.

## 13. Measuring the block on a low-end profile, without a device farm

The 5 ms bound is a low-end number, and most lanes will measure on a fast laptop where the block takes under a millisecond and the measurement proves nothing. Three ways to get a number that means something, in increasing order of effort:

1. **CPU throttling in DevTools.** Performance panel, the CPU dropdown, 4x or 6x. Record a reload and read the block's duration in the main-thread flame chart, or use the `performance.measure` from section 4 and read the entry.
2. **`npx lighthouse <url> --preset=desktop` against `--throttling.cpuSlowdownMultiplier=6`.** A scripted run gives a number per build, and the number is comparable between builds because the profile is fixed.
3. **A real low-end device, once.** A five-year-old Android phone on a real network, loaded once, with the same `performance.measure` read from the console. It is the only measurement that includes the device's actual memory and thermal state, and once is enough to know whether the first two are lying.

**What the number should be read against:** not 5 ms as a law, but the asset the decision saves. If the block takes 8 ms on a 6x throttle and avoids a 200 KB script for the visitors who do not need it, the trade may still be right - and the record should say so in those terms rather than pretending the bound was met.

**The failure the measurement catches:** a block that reads `navigator.connection.effectiveType`, parses a device list and writes four attributes. On a desktop it is invisible; on a throttled phone it can be 30 ms, which is a visible delay before the page paints anything, on every navigation.

## 14. The theme flash, worked through in code

The most common legitimate deciding script on a modern site is the theme read, and it is worth writing out because the failure mode - a white flash for a visitor who chose dark - is exactly the kind of thing a lane will otherwise fix with a 4 KB loader.

```html
<!doctype html>
<html lang="en" class="no-js">
<head>
  <meta charset="utf-8">
  <script>
    (function () {
      var d = document.documentElement;
      d.classList.remove('no-js');
      try {
        var t = localStorage.getItem('theme');
        if (t === 'dark' || t === 'light') d.setAttribute('data-theme', t);
        else if (matchMedia('(prefers-color-scheme: dark)').matches) d.setAttribute('data-theme', 'dark');
      } catch (e) {}
    })();
  </script>
  <link rel="stylesheet" href="/site.css">
</head>
```

Four properties, each of which the rule asks for: it is **inline** and in the head, before the stylesheet; it is **under 400 bytes gzipped**, well inside the limit; it is **wrapped in `try`** so a blocked `localStorage` does not break the page; and the HTML's `no-js` class plus the stylesheet's default means the page **renders without it**.

**The one thing to be careful about:** the script reads `matchMedia` for the system preference, which is a decision CSS could make on its own (`@media (prefers-color-scheme: dark)`). The script is needed only for the stored override, because a stored preference is not a CSS input. A lane that writes the script for the system preference alone has written something the stylesheet already does.

## 15. The CSP path, because it is the reason lanes externalise

A site with `script-src 'self'` forbids the inline block, and the usual response is to move it to a file - which breaks this rule. The correct answer is a hash or a nonce:

```html
<!-- build-time: hash of the block's exact bytes -->
<meta http-equiv="Content-Security-Policy" content="script-src 'self' 'sha256-<base64>';">
```

A hash covers a block that never changes; a nonce covers a block rendered per response. Both keep the script inline and both are stricter than `'self'`, because they allow exactly one block rather than any file on the origin. A lane that externalises to satisfy a CSP has chosen the weaker of the two available answers.

**Our own CSP, recorded elsewhere in this playbook, is the decorative one the index already notes** - it carries `'unsafe-inline'`, which is why an inline block works today and why tightening it is a separate piece of work with this rule as a dependency. The order matters: hash the block first, then tighten the policy, or the tightening breaks the theme.

## 16. Why loaders exist, and what replaced them

The loader pattern came from a real constraint: a browser that could not be asked a question in HTML, and a page that had to choose before paint. Before `@supports`, before `<picture>`, before `prefers-color-scheme`, a script was the only way to ask, and a loader was the only way to keep the asking out of the HTML.

Most of those constraints are gone. The queries in section 9 cover the common decisions, `<picture>` covers images, `unicode-range` covers fonts, and `@supports` covers features. What remains is a short list - a stored preference, a real capability test, a network condition - and that list is small enough to fit inline.

**So the rule's place in history is:** the loader was the right answer to a problem that no longer exists, and the inline block is the right answer to the part of it that does. A lane that reaches for a loader today is solving a 2012 problem with 2012 tools, on a page that has 2026 constraints.

**And the modern version of the loader's mistake** is the framework's hydration bootstrap: a script that fetches the data, then the component, then renders - three round trips to decide what to show. The deciding block's discipline is the antidote: decide in the HTML, fetch once, render.

## 17. The release-record block

```
5.9 - the deciding script, <page>, <date>

decision:            <one sentence>
inline:              <yes|no>
position:            head, before <the element it decides for>
gzip:                <bytes>   (limit 1.5 KB, source's measurement of his own library)
run time:            <ms> on <4x|6x CPU throttle, Slow 4G>
no-JS render:        <yes|no>  (page loads and works with the block removed)
CSP:                 <nonce|hash|unsafe-inline>
what it replaced:    <the loader it avoided, if any>
```

Two lines in that block are the ones that catch a regression: **gzip** - because the block grows a line at a time - and **run time** - because a block that grows past 5 ms is a block that costs more than some of the assets it chooses between. The rest are there so the next lane can tell what the block is for without reading it.

## 18. One more case: the script that chooses a font

A page with an Arabic and a Latin font, or with a display and a text font, may want to load only the one it needs. That decision is `unicode-range`, not a script: declare both faces with their ranges, and the browser fetches the one the text uses. A lane that writes a deciding script for this has written a script that duplicates a feature of `@font-face`, on the critical path, on every page.

**The same shape applies to images**: `<picture>` with `<source type="image/avif">` and `<source type="image/webp">` lets the browser pick by support, and `<source media>` lets it pick by viewport. Both happen before paint, with no script and no round trip.

**Where a script remains the only option for fonts:** when the choice depends on a stored preference - "use the large-text face" - because that is the same `localStorage` case as the theme, and it belongs in the same block, under the same size limit.
## 19. Provenance

- **Source:** EN-8 - Harry Roberts, "Obs.js", 27 Aug 2025, https://csswizardry.com/2025/08/obs-js-context-aware-web-performance/ - read 24 Dec 2026 by the batch lane. The bounds (1.5 KB gzipped, 5 ms on a low-end device) are his measurement of his own library and are cited as such, not as a universal budget.
- **Transcript status:** a written source, read rather than transcribed; no audio claim is made.
- **What is mine:** the four failure modes, the no-JS baseline, the "CSS first" preference, the measurement procedure, the check and the report line.
- **Where the claim was checked:** nowhere on our own pages, which is why the status is owed.
- **Owed:** whether the site has a deciding script at all; if it does, its gzipped size, its head position and its duration on a low-end profile; and a page load with JavaScript disabled to confirm the default renders.

## 9. When CSS is the better answer, with the queries

Most of what a deciding script is written for is a media query, and a lane that reaches for a script first will write one for something the browser already answers for free:

| The decision | The query that does it |
| --- | --- |
| viewport width | `@media (min-width: 60rem)` |
| orientation | `@media (orientation: landscape)` |
| dark mode preference | `@media (prefers-color-scheme: dark)` |
| reduced motion | `@media (prefers-reduced-motion: reduce)` |
| hover capability | `@media (hover: hover)` |
| pointer precision | `@media (pointer: coarse)` |
| pixel density | `@media (min-resolution: 2dppx)` |
| a feature | `@supports (display: grid)` |
| an image variant | `<picture>` with `<source media>` and `type` |
| a font variant | `unicode-range` inside `@font-face` |

**What CSS cannot do**, and what therefore legitimately needs a script: reading a stored preference, because `localStorage` is not a CSS input; measuring a real network condition; and setting an attribute the rest of the page reads before paint.

**The order to try:** CSS query first, `<picture>`/`<source>` second, an inline script third, a loader never. A lane that arrives at the third has a reason; a lane that starts at the fourth has not read this rule.

## 10. The no-JS baseline, which is the part that protects the visitor

Every deciding script must be an upgrade, never a requirement. Three rules make that true:

1. **The HTML carries the default.** `<html class="no-js">` and the stylesheet's rules for that class produce a working page. The script's first act is to remove the class, which is also the signal that the rest of the page's CSS can rely on.
2. **Nothing critical depends on the decision.** If the decision is "which image", the default image is a real image. If the decision is "which font", the default is a real font. A decision whose fallback is a blank space is a decision the page cannot afford.
3. **Test it with JavaScript off.** One load, one look. It takes ten seconds and it catches the failure that ships to a visitor with an extension, a corporate proxy or a CSP.

**Why this belongs to a speed rule:** the failure mode of a deciding script is not usually that it is slow - it is that it is load-bearing, and the fix for load-bearing JavaScript is more JavaScript. Making the default the working state is what keeps the script's job small enough to stay under 1.5 KB.

## 11. The objections a lane will raise

**"Inlining breaks caching."** An inline block is not cached with a file, and a 1 KB block re-sent on every page is 1 KB of HTML per page - which is the trade the rule accepts, because the alternative is a request before the request. If the block ever grows past the limit, the answer is to shrink the decision, not to externalise it.

**"The CSP forbids inline scripts."** Then use a nonce or a hash, both of which are the standard answer and both of which keep the script inline. A CSP that forbids inline scripts is a reason to hash them, not a reason to externalise the decision.

**"Our framework injects the script for us."** Then it is external and it is deferred, and the rule is broken by the framework rather than by the lane. The fix is a small inline block before the framework's bundle, and the framework's own theming runs after.

**"The 1.5 KB is arbitrary."** It is the source's measurement of his own library, and the file says so. What is not arbitrary is the shape: a script that decides must be small enough to be read in one screen and fast enough that its own cost is not the thing being optimised.

**"We need to decide between four image sizes."** Then it is not a deciding script, it is `<picture>` with `<source media>` and `<source type>`, and the browser does it before paint with no script at all.

**"Nobody has JavaScript off."** Some visitors do, and the ones who do are usually the ones with the least patience for a blank page. The baseline costs one load to test.

## 20. Where this rule sits, and why it is the exception it is

Every other rule in the speed section says "nothing blocks the paint". This one says "one thing may, if it is small, inline, and measured" - and the reason it is allowed is that the alternative is worse: a page that cannot choose before paint either ships the expensive asset to everyone or flashes the wrong one after.

Three boundaries keep the exception from swallowing the rule:

- **5.6 owns the scripts that are not decisions.** A deciding block that grows into a loader is a 5.6 failure wearing 5.9's clothes, and the test is the same one: name the feature it serves.
- **5.7 owns the fonts and the embeds**, which are the two assets a deciding script most often exists to choose between, and both of which have a declarative answer (`unicode-range`, `<picture>`, a facade).
- **5.11 owns the main thread.** The deciding block runs there, before paint, and its 5 ms is a long task's worth of budget spent on a decision; a block that takes 30 ms is a 5.11 problem even when it is 1.4 KB.

**The one-sentence version for a lane in a hurry:** if the decision can be a media query, make it a media query; if it cannot, make it an inline block under 1.5 KB that runs in under 5 ms on a slow phone, and make the page work without it.

## 21. The measurement nobody makes, and the one line that fixes it

Almost every site has an inline block in its head and almost no site has measured it. The measurement is one line in the block and one entry read from the console, and it converts a belief ("it is tiny, it cannot matter") into a number a later lane can compare against. That line is the difference between this rule being followed and this rule being quoted, which is the same distinction the playbook draws everywhere else: the artifact, or it did not happen.

**And the corollary:** a lane that measures it once and records the number has done more for the next release than a lane that writes another paragraph about why inline scripts are fast. The number is the deliverable; the reasoning is the justification for asking for it.

## 22. A last word on the 1.5 KB

The number is a proxy for a property: **a lane can read the whole decision in one screen and know what it does before the page paints.** A 1.4 KB block that nobody can follow is worse than a 1.8 KB block that says three plain things, and the file says so here so that a lane does not spend an afternoon minifying a script whose real problem is that it does too much. Shrink the decision, then the bytes follow.

Which is also why the source's numbers are cited as his measurement of his own library rather than as a budget: a budget is a number a lane can be failed against, and this one is a shape a lane should imitate with the smallest block that does its job.
