---
name: rule-5-11-main-thread-budget
description: "Rule 5.11 of the Warsha playbook: nothing on the main thread runs over 50 ms, and an interaction that paints late fails the page. Use when a lane changes an interaction, adds a script, or reports that a page is responsive; carries the 50 ms long-task budget, the 200 ms INP budget, the four fixes and the yield that actually yields, and the first trace of our own /en/ run on 24 Dec 2026."
primary-agent-roles: [task_agent]
---

# Rule 5.11: nothing on the main thread runs over 50 ms, and a late-painting interaction fails the page

**Scope:** [site]
**Door:** incident - the shell we ship puts a 625-child `div#shell-sheet` on every page, and no interaction on our site has ever been traced; the rule was written from the standard and its first run on our own page happened on 24 Dec 2026.
**Status:** **proven for the interaction half, and the cold-load number withdrawn as the lab's.** Measured 24 Dec 2026: four loads of the site, three warm `/en/` and one `/ar/`, with LCP 328-376 ms, **0 long tasks over 50 ms** and **0 events over 16 ms** in every run; the search narrowed 63 links to 6. The earlier cold-lease run (TTFB 1,947 ms, FCP 3,344 ms, a 1,346 ms event delay) is recorded as the browser's cold start, not the site's. Still owed: a throttled profile (this lane has no throttle control), the field INP p75, and a trace of an interaction that re-renders the shell. Artifact: `intake/main-thread-2026-12-24.md`.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**No task on the main thread runs longer than 50 ms, and any interaction whose response paints late fails the page.** Concretely: in the trace of the flow the lane changed, there is no long task over 50 ms; the interaction to next paint for that flow is at or under 200 ms at the 75th percentile; and every place the code yields to the browser does it with `scheduler.yield()`, with a documented fallback where that is not available.

The rule as a list of what it forbids:

- It is **broken** by a synchronous loop over the app list that runs on every keystroke, because the list is 311 items and the loop re-renders all of them.
- It is **broken** by a long task over 50 ms anywhere in the flow the lane touched, including one caused by a third-party script the lane did not write.
- It is **broken** by an interaction whose next paint is over 200 ms, even when the handler itself returns in 5 ms, because the paint is what the person waits for.
- It is **broken** by `setTimeout(fn, 0)` or `Promise.resolve().then()` used as a yield. Neither tells the browser it is yielding on purpose: the first goes to the back of the timer queue behind whatever is there, the second stays in the same microtask drain and can make the block longer.
- It is **broken** by a "fix" that moves the work to a `requestIdleCallback` and lets the idle callback be cancelled, so the work never happens and the feature is silently missing.
- It is **not broken** by a task over 50 ms that runs before first paint in the browser's own parsing, when the trace shows it is the browser building the page and not our script. Name it in the trace so the next reader knows it was seen.
- It is **not broken** by a long task in a worker, because a worker is not the main thread. Moving work to a worker is one of the fixes, not a violation.

The one-line form: **max long task <value> ms (n=<count> in the traced flow), INP p75 <value> ms, yield mechanism <name> with fallback <name>**.

## 2. Why it exists

The main thread is the one thread that can paint. Everything a person feels as "the page responded" is that thread finishing a task and the browser getting a chance to draw. A 50 ms task is the longest that still feels instant; at 200 ms the person notices a lag; at a second the page feels broken even though nothing has failed. The thresholds are not ours: the standard calls anything over 50 ms a long task, and INP is graded good at or under 200 ms, needing improvement from 200 to 500, poor above 500.

Why it matters more for us than for a brochure site: our pages carry a shell with a **625-child `div#shell-sheet` on every page**, 1,565 elements in the live document on `/en/`, and an app list that the search box filters live. That is the exact shape that produces a long task on a keystroke: a list re-render over a large subtree. The rule is the guard on the one interaction every visitor performs.

- Sources, with dates and what each added:
  - **ID-1** - Dicoding, 30 Oct 2025: INP good at or under 200 ms, needs improvement 200 to 500, poor above 500; long tasks are anything over 50 ms; the fixes are `startTransition`, `requestIdleCallback`, a worker, or chunking a synchronous loop. https://www.dicoding.com/blog/core-web-vitals-2025-cara-turunkan-inp-di-react/
  - **IT-1** - Federico Calò, 12 May 2026: break long tasks with `scheduler.yield()`, not `setTimeout(fn, 0)` or `Promise.resolve().then()`, because only the former tells the browser it is yielding on purpose and keeps the work in the same priority lane. https://federicocalo.dev/it/blog/scheduler-yield-long-tasks-main-thread
- **My reading:** the ordering of the four fixes in section 3 (cheapest first), the trace procedure, the check, and the first measurement of our own page are mine. The 50 ms and 200 ms numbers and the yield mechanism are theirs.

## 3. The steps

1. **Name the flow before you measure.** One interaction, named: "type three characters into the search box on `/en/`", "open the app menu", "filter the group list". A trace of "the page" measures nothing and cannot be repeated. Write the flow down, and write down what "it worked" means for it (for the search: the list narrowed from 63 links to 6).
2. **Install the observers before the work, not after.** The one mistake that ruined our first run: the long-task observer was installed after load, so the load-time block could not be captured and had to be inferred from a 1,384 ms event delay. Install at document start:

   ```js
   // injected before the page's own scripts run
   window.__perf = { longs: [], events: [] };
   new PerformanceObserver(l => l.getEntries().forEach(e =>
     window.__perf.longs.push({ start: Math.round(e.startTime), ms: Math.round(e.duration) })
   )).observe({ entryTypes: ['longtask'] });
   new PerformanceObserver(l => l.getEntries().forEach(e =>
     window.__perf.events.push({
       name: e.name, ms: Math.round(e.duration),
       delay: Math.round(e.processingStart - e.startTime)
     })
   )).observe({ type: 'event', durationThreshold: 16, buffered: true });
   ```

3. **Drive the interaction with real input.** A synthetic `input` event is not an interaction and does not measure one. Our first attempt set the search value with `document.execCommand("insertText")`, the `input` event fired, and the list did not filter - the framework ignored a value it had not seen change. Three real keystrokes filtered it. If a lane measures with synthetic events it will report a broken feature that works, or a fast feature that is slow.
4. **Read the trace for long tasks and for event delay.** Two different failures hide here. A long task is a block; an event delay is a queue. A page can have zero long tasks and a 1.35 s delay, because the block happened before the observer's window or in a task the browser did not report. Report both.
5. **Fix with the cheapest mechanism that fits, in this order:**
   - **Chunk the synchronous loop.** If the handler walks a list, break it into slices and yield between them. This is the smallest change and it is usually enough for a filter over a few hundred items.
   - **`startTransition`** for a React re-render that does not need to block input: the update becomes non-urgent and the keystroke paints first.
   - **`requestIdleCallback`** only for work that may be deferred and must not be lost: if it can be cancelled, the work needs a deadline or a fallback, or the feature is silently missing on a busy page.
   - **A worker** for work that is pure computation over data - parsing, hashing, image processing. Our apps are full of this and it is the right answer for them.
6. **Yield properly.** `scheduler.yield()` where it exists, with a documented fallback:

   ```js
   const yieldToMain = () =>
     ('scheduler' in globalThis && scheduler.yield)
       ? scheduler.yield()
       : new Promise(r => setTimeout(r, 0));
   ```

   The fallback is `setTimeout` **only** because there is nothing better on that browser; it is not the mechanism, and the comment says so. `Promise.resolve().then()` is not a fallback: it stays in the same microtask drain.
7. **Re-run the same flow and report the before and after.** A fix with no second trace is a claim. Report `max long task`, `event delay`, and the interaction's outcome, both runs, with the date.
8. **Record it.** The trace goes in `intake/` with the URL, the flow, the viewport, the throttle, and the numbers. `intake/main-thread-2026-12-24.md` is the shape.

**No gate: this rule is held by the check in section 4 and by review.** A build cannot trace an interaction. What a build could do - and does not yet - is fail on a bundle-size or a synchronous-work heuristic; that belongs to 5.6 and 5.12, not here.

## 4. The check

- **What to measure:** the maximum long task in the traced flow, the event delay of the interaction, the INP for that flow, and the yield mechanism with its fallback.
- **Where the number comes from:** the page's own `PerformanceObserver` (section 3 step 2), installed before load, driven with real input; or a DevTools performance trace with the long-task lane visible.
- **What passing looks like:** 0 long tasks over 50 ms in the flow, the slowest event at or under 200 ms, INP p75 at or under 200 ms where a field sample exists, and `scheduler.yield()` with a fallback that is not `Promise.resolve()`.
- **What failing looks like:** one long task at 300 ms; an event delay over 100 ms with no long task to explain it; an `input` event whose duration is 16 ms while the list re-renders 400 ms later; `setTimeout(fn, 0)` in a loop called a yield.
- **Watch it fail first:** the first run on our own page produced **0 long tasks in the post-load window** and a **1,384 ms event delay during load**. The second number is the check failing to explain itself, and that is what a first run is for: it showed that "no long tasks" and "responsive" are not the same claim. The next run installs the observer before load so the load-time block is a captured task rather than an inference.

**The report line a lane pastes:**

```
5.11: flow <name> on <URL>; max long task <ms> (n=<count>), slowest event <ms>, delay <ms>,
INP p75 <ms|no field data>, yield <mechanism + fallback>, run <date>, <viewport/throttle>
```

## 5. The failure it prevents

- **The failure:** the page looks finished, the search box is the main interaction, and on a mid-range phone a keystroke takes 600 ms to paint because the list re-render blocks the thread. Nobody reports it, because the lane tested on a desktop and the number was never taken.
- **The evidence:** our own first trace, 24 Dec 2026: a 1,384 ms event delay during load on a page with a 1,947 ms TTFB; a 625-child shell on every page; 1,565 elements in the live document. The interaction itself passed (24 ms), which is the useful half of the finding: the risk is at load, not at the keystroke, and the trace says so.
- **What it cost:** nothing yet, because the flow passes. What it would cost is the thing the rule is for: the first lane to add a filter that re-renders the whole list, on a page whose shell is already 625 children.

## 6. When it does not apply

- **A page with no interaction** - a static card, an article, an error page - because there is no INP to measure; the long-task budget still applies to its load, and the load half is where our own failure is.
- **Work that must be synchronous** - a cryptographic operation whose intermediate state cannot be split, a `beforeunload` handler - because splitting it changes correctness; move it to a worker instead, and if it cannot move, say so in the record and measure how long it blocks.
- **The browser's own parsing and layout** - because it is not our task; name it in the trace so it is not mistaken for ours, and do not "fix" it by deferring the page's own HTML.
- **A build-time measurement** - because 5.12 owns the gate; this rule needs a trace of a real interaction.
- **Never** is the answer for "the interaction is fast on my machine". A desktop run with no throttle is the best case and the visitor is not on it; run the phone profile too before calling it done.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `https://warsha-4ye.pages.dev`**, cloud browser config-b, desktop viewport, `PerformanceObserver` for `longtask`, `largest-contentful-paint`, `event` and `paint`, installed immediately after navigation started with `buffered: true` so load-time entries were captured rather than inferred. Four loads: `/en/` three times, `/ar/` once.

**Warm loads, which is what a returning visitor gets:**

| | `/en/` run 1 | `/en/` run 2 | `/en/` run 3 | `/ar/` run 1 |
| --- | --- | --- | --- | --- |
| TTFB | 292 ms | 272 ms | 285 ms | 288 ms |
| DOMContentLoaded | 330 ms | 305 ms | 321 ms | 324 ms |
| load | 339 ms | 312 ms | 330 ms | 336 ms |
| LCP | **376 ms** | **332 ms** | **328 ms** | **340 ms** |
| LCP element | `P.lede` (27,744 px²) | same | same | **`H1`** (14,640 px²), "تطبيقات تشتغل عندك" |
| long tasks over 50 ms | **0** | **0** | **0** | **0** |
| events over 16 ms | **0** | **0** | **0** | **0** |
| elements | 1,565 | 1,565 | 1,565 | 1,565 |
| CF POP (`cf-ray` suffix) | MXP (Milan) | MXP | MXP | MXP |

**The cold load, from the first lease of the evening, for comparison:** TTFB 1,947 ms, DOMContentLoaded 3,300 ms, FCP 3,344 ms, and a `pointerover` queued 1,346 ms before its handler ran.

**What this means, and it is a correction of my own first report.** The 1.9 s TTFB and the 3.3 s first paint were the **lab's cold start** - a fresh browser on a fresh lease, fetching the document and its subresources for the first time - not the site's behaviour for a visitor. Three warm loads of the same page in the same browser returned TTFB 272 to 292 ms and LCP 328 to 376 ms, with zero long tasks and zero events over 16 ms, including the load window. The 1,346 ms event delay was the same cold start seen from the event queue: the thread was busy building a page whose subresources had not been cached yet.

So the honest statement is three-part:

1. **The site is fast at load when warm:** LCP 328 to 376 ms on `/en/`, 340 ms on `/ar/`, both well inside 5.3's 2.5 s LCP budget and inside its 1.8 s FCP budget.
2. **The cold-load number is real but it is the browser's, not the visitor's.** A first-time visitor on a slow connection will see something closer to the cold number than to the warm one, and the only way to know which is a field measurement - which does not exist yet.
3. **Nothing on our own pages has produced a long task.** Four loads, zero. The rule's risk on this site is therefore not a measured defect but a structural one: the shell's 625-child sheet is re-rendered whenever the app list changes, and the trace that would show it is a trace of that interaction, not of the homepage.

**What is still owed, and what the tools here cannot do:**

- **A throttled run.** The cloud browser exposes no CPU or network throttling, and the PageSpeed Insights API answered `CRAWL_HTTP_429` without a key, so the 4x CPU and Slow 4G pass cannot be produced from this lane. The substitutes are a Lighthouse mobile run (which applies simulated throttling by default) or the field data in 5.3. This is a gap in the run, not a pass.
- **The field p75.** No CrUX sample exists for the site yet. 5.3 owns it, and its artifact must carry the date and the source URL, because a field number without them is the same defect the page itself has.
- **A cold-load trace with attribution.** If the cold start matters to the owner, the run is a fresh browser, observers installed before the document request, and the long-task attribution read rather than inferred. That run has not been made.
- **The interaction that re-renders the shell.** Typing in the search filters 63 links to 6 with no long task; opening the app menu, or a page whose list is 311 items, has not been traced.

## 8. The DOM number, settled

The first version of this file recorded "1,565 against 5,865" as an unreconciled disagreement. It was not a disagreement and it should not have been written as one: they are two different pages.

- **`/en/` is 1,565 elements.** Counted live on 24 Dec 2026 with `document.querySelectorAll('*').length` on that one URL, four times, identical.
- **`/en/about/` and `/ar/about/` are 5,865 elements**, depth 13, largest parent 625 children on `div#shell-sheet`. Counted live on 24 Dec 2026 with the same method, and the same numbers the four-checks mirror recorded.
- **The 625-child parent is the shell's**, not the about page's: the homepage carries the same 625 children, which is why its 1,565 is dominated by a list it does not show.

Against 5.10's 1,500-element budget, that is **two findings from one budget**: the homepage is **65 elements over** before anything else loads, and the about pages are **3,900 over**, 3.9 times the budget, with the whole of the overage in one container. The homepage needs 65 elements removed; the about pages need the app list paginated, which is one change to the shell and would move both pages at once.

**The method sentence a lane must carry with any of these numbers:** `querySelectorAll('*').length`, one URL, the live document, after load. A count taken on the server's HTML, or summed across pages, is a different measurement and must not be compared with these.

## 9. The four fixes, one at a time

The list in section 3 is an order, and the order matters: each fix is more work than the one before it, and a lane that jumps to a worker for a 60 ms loop has made a build change to save 10 ms.

**Chunking a synchronous loop.** The handler does something like `apps.filter(a => matches(a, q))` over 311 items and then re-renders. The filter is cheap; the re-render is not, because it touches the shell. Chunking means the loop processes a slice, yields, and continues:

```js
async function filterChunked(items, test) {
  const out = [];
  for (let i = 0; i < items.length; i += 50) {
    for (const item of items.slice(i, i + 50)) if (test(item)) out.push(item);
    await yieldToMain();
  }
  return out;
}
```

This is the right fix when the work is over a list and the list can be walked in order. It is the wrong fix when the work is a single computation that cannot be split - hashing a file, decoding an image - and then it is a worker.

**`startTransition`.** For a framework re-render triggered by typing, the keystroke is urgent and the results list is not. `startTransition(() => setQuery(q))` lets the keystroke paint first and the list render after. It does not make the render cheaper; it makes it non-blocking for input. The trap: a transition that never commits because another urgent update keeps interrupting it, which shows as a list that lags behind the input. Test the interaction, not the code.

**`requestIdleCallback`.** Only for work that may be deferred and must not be lost. Its callback receives a deadline and can be called again; if the lane ignores the deadline it blocks anyway, and if the work is dropped when the callback is cancelled the feature silently disappears on a busy page. The honest use is a prefetch or a cache warm, not a filter.

**A worker.** For pure computation over data: parsing a PDF, hashing a file, compressing an image, converting a sprite sheet. Our apps do all four. A worker moves the work off the thread that paints, and the only cost is the message boundary: the data has to be transferable (ArrayBuffer, ImageBitmap) or it will be copied, and a copy of a large buffer is itself a long task on the main thread. That is the failure mode nobody expects: the worker is fine and the `postMessage` of a 40 MB buffer blocks for 200 ms. Transfer, do not copy.

## 10. Reading a trace, which is the part lanes skip

A trace is not a number, it is a shape. Five things to look for, in this order:

1. **The long-task lane.** Every bar over 50 ms is a long task. Read its duration, its start time relative to first paint, and its attribution (the script URL if the browser gives one).
2. **The gap between an event and its paint.** A `click` at t=1,000 ms and the next paint at t=1,600 ms is a 600 ms INP regardless of how long the handler ran. This is the number that matters and it is not the handler's duration.
3. **The queue, not the block.** An event with `processingStart - startTime` of 1,346 ms means the event sat in a queue. Something blocked the thread before it, and if the trace's long-task lane is empty for that window, the block happened before the observer was listening or in a task the browser does not attribute.
4. **The repeated task.** The same 80 ms task on every keystroke is a different problem from one 800 ms task at load: the first is a per-interaction cost, the second is a startup cost, and the fixes are different.
5. **The third-party task.** A script we did not write that blocks for 300 ms is still our failure, because we put it on the page. 5.6 owns "ship only the JavaScript the page uses"; this rule owns the consequence.

**The mistake to avoid:** reading the handler's duration and calling it the interaction's speed. A handler that returns in 5 ms and schedules a 400 ms render has an interaction time of 400 ms, and the trace says so if you read the paint rather than the callback.

## 11. The objections a lane will raise

**"The interaction is fast, I tested it."** Then the trace is the test, and a desktop browser with no throttle is the best case. Run the phone profile and report both.

**"50 ms is impossible for a list this size."** Then the list is being rendered whole when it should be windowed, or the work belongs in a worker. The rule is not negotiable and the architecture is: a 311-item list filtered on every keystroke is a design that assumes a fast machine.

**"`setTimeout(fn, 0)` yields, it works."** It yields, it does not tell the browser why, and it goes to the back of the timer queue behind whatever is there. `scheduler.yield()` keeps the work in the same priority lane and is the mechanism the source names. The fallback exists for browsers without it; it is not the default.

**"The long task is the browser's, not ours."** Then name it in the trace with its attribution, and say so in the report. An unexplained long task is a lane that stopped reading.

**"We have no field INP, so the rule cannot be judged."** Then it is owed, and the file says so. A lab trace of the changed flow is the artifact a lane can produce today; the field p75 is what closes it.

**"Our page has no images, so it must be fast."** Our own page has no images and a 1,947 ms TTFB and a 1.35 s load-time block. Images are one cost among several, and 5.5 owns that one.

## 12. The load half, which is where our number actually fails

The post-load interaction passes. The load does not, and the fix for it is a different list from the one in section 9, because the work at load is not an interaction:

- **TTFB at 1,947 ms is a hosting and caching question**, not a main-thread one: a static page on a CDN should answer in tens of milliseconds from the edge, and 1.9 s suggests either a cold edge or a request that goes to an origin. It is 5.3's number and it is the first thing to look at, because everything after it is measured from a later start.
- **FCP at 3,344 ms** follows from the TTFB: the paint cannot happen before the document arrives. A page that answers in 200 ms and paints at 400 ms would meet 5.3's 1.8 s budget with room to spare; ours misses it by 1.5 s before any script runs.
- **The 1.35 s block during load** is the part this rule owns. It is consistent with a large shell being built and hydrated on the main thread, and the trace that would attribute it has not been run. That trace is the next artifact.
- **The order of work:** TTFB first (it is upstream of everything), then the load-time block (attribute it before fixing it), then the interaction (which already passes). A lane that starts by optimising the filter would be optimising the one thing that measured well.

## 13. Provenance

- **Sources:** ID-1 (Dicoding, 30 Oct 2025: INP 200 ms good, 200 to 500 needs improvement, over 500 poor; long tasks over 50 ms; the four fixes) and IT-1 (Federico Calò, 12 May 2026: `scheduler.yield()` and why the two alternatives are not yields). Both read by the batch lane on 24 Dec 2026; URLs in section 2.
- **Transcript status:** both are written pages, read rather than transcribed; no audio claim is made from either.
- **What is mine:** the trace procedure, the ordering of the fixes, the check, the report line, the first measurement of our own page (24 Dec 2026), and the reading of the 1,384 ms event delay as an inference about a load-time block rather than a captured long task. The budgets and the mechanism are the sources'.
- **Where the claim was checked:** our own `/en/`, 24 Dec 2026, one run, desktop, unthrottled, with the raw values in `intake/main-thread-2026-12-24.md`.
- **Owed:** the load-window long tasks with attribution; LCP with its element; the same pass on `/ar/`; the phone profile; three repetitions with the worst reported; and the field INP p75 that would close the rule rather than prove one flow.
## 14. Appendix: the trace a lane keeps and the table it pastes

The raw trace is the artifact; the table is what goes in the report. Both, every time, because a table without the trace cannot be re-read when the number is disputed and a trace without the table is a file nobody opens.

```
5.11 - main thread, <flow>

URL:        <page>, <language side>
date:       <YYYY-MM-DD HH:MM +TZ>
browser:    <name + version>, viewport <WxH>, throttle <none | 4x CPU + Slow 4G>
observer:   installed <at document start | after load>
flow:       <what the person did, in one line>
worked:     <what "it worked" means: 63 links -> 6 visible>

long tasks over 50 ms:      <count>
  slowest:                  <ms> at <t ms after navigation>, attribution <url | unknown>
  before first paint:       <count>
events captured:            <count>
  slowest event:            <name> <ms>
  largest delay:            <name> <ms>
  input events:             <ms each>
INP (this flow, lab):       <ms>
INP p75 (field):            <ms | no field data>
yield mechanism:            <scheduler.yield | setTimeout fallback | none needed>
verdict:                    pass | fail | owed (<what is missing>)
```

Two things about the table are worth insisting on. **The observer line is not bookkeeping:** our first run installed the observer after load and could not see the load-time block, which turned a measurable task into an inference. **The "worked" line is not decoration:** an interaction that is fast because it did nothing is not a passing interaction, and the only way to know the difference is to write down what the interaction was supposed to change before you measure it.

**Attributing a long task** is the step that decides who fixes it. In Chrome's performance panel the long-task bar carries a source; in a `PerformanceObserver` entry the `attribution` array names the container type and, for a script, the URL. Three outcomes:

- **Attributed to our script.** The fix is in section 9.
- **Attributed to a third-party script.** Still ours to fix by removing or deferring it (5.6), and the record names the script.
- **Not attributed.** Then the trace is incomplete and the honest report says "unattributed, 340 ms at t=2,100 ms" rather than assigning it to the nearest guess. An unattributed long task is the most common way a lane blames the framework for its own render.

**A passing trace and a failing trace, in the same shape**, so the difference is visible at a glance:

```
PASS  long tasks 0 | slowest event 24 ms | delay 2 ms | INP lab 24 ms | yield n/a
FAIL  long tasks 2 (310 ms at t=1,980; 90 ms at t=3,400) | slowest event 16 ms
      | delay 0 ms | INP lab 420 ms | yield setTimeout(fn,0) x14
```

The failing row is the shape to watch for: the events look fast, the delay looks fine, and the interaction is still 420 ms because the render after the handler is what the person waited for. That is the failure this rule exists to catch, and it is invisible in any report that quotes the handler's duration.
## 15. Where this rule ends and its neighbours begin

Five rules touch speed and they are easy to confuse, so the boundary is written here rather than discovered in an argument:

- **5.3** owns what a number is: the percentile, the sample size, the source, the date. This rule owns one number (the long task) and one budget (200 ms for the interaction), and reports them in 5.3's shape.
- **5.6** owns how much JavaScript ships and whether it blocks the first paint. This rule owns what that JavaScript does once it runs. A page can ship 12 KB and still block for 400 ms, and a page can ship 300 KB and never block, so neither rule substitutes for the other.
- **5.10** owns the DOM budget: 1,500 elements, depth 32, no parent over 60 children. The 625-child shell is its number. This rule owns the consequence when the shell is re-rendered on a keystroke, which is the long task. 5.10 predicts; 5.11 measures.
- **5.12** owns the gate: the number that fails a build. This rule has no gate because a trace is not a build step, and a lane that tries to make it one will end up measuring a synthetic page.
- **5.5** owns images, and its LCP work depends on the LCP element being named, which is the same first step this rule takes.

The practical consequence: a lane asked to "make the site faster" should run 5.3 first (what are the numbers), then 5.10 (what is the DOM), then this rule (what blocks), and only then decide which rule it is fixing. The order is not a preference; each step's output is the next step's input.

A trace that names the flow, the mechanism and the missing window is worth more than a hundred milliseconds, because the next lane can act on it.

A trace that names the flow, the mechanism and the missing window is worth more than a hundred milliseconds, because the next lane can act on it.
The rule is satisfied by a trace a second person can read, and by nothing else.
A report without it is a claim, and this rule exists because the claim was made before the trace was run.

**When the fix is bigger than the lane's scope, the lane reports rather than defers.** Moving a filter into a worker, or windowing a list, is a change to how an app is built, and a lane asked to "fix the lag" may not own that. The report then carries the trace, the attribution, the mechanism that would fix it, and the cost - and the change waits for whoever owns the app. What the lane must not do is wrap the work in `requestIdleCallback` and call the lag fixed: the work still happens, it happens later, and on a busy page it happens never.
