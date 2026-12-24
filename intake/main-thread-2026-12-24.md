# The main thread, measured four times: `/en/` and `/ar/`, 24 Dec 2026

**What this is:** the trace of our own site for rule 5.11, run twice - once cold, once warm - and the reason the first reading was withdrawn. One browser, one network, four loads, one interaction.

**When:** 24 Dec 2026, 22:11 (cold) and 22:15 (warm), +03.
**Where:** `https://warsha-4ye.pages.dev`, cloud browser config-b, desktop viewport, no throttle available in this surface. Cloudflare POP for every run: **MXP (Milan)**, read from the `cf-ray` suffix.
**How:** `PerformanceObserver` for `longtask`, `largest-contentful-paint`, `event` (`durationThreshold: 16`) and `paint`, installed immediately after navigation started with `buffered: true`. The first run installed the observers after load, which is why its load-time numbers were inferred; the warm runs captured them.

## The warm runs, which are the result

| | `/en/` 1 | `/en/` 2 | `/en/` 3 | `/ar/` 1 |
| --- | --- | --- | --- | --- |
| TTFB | 292 ms | 272 ms | 285 ms | 288 ms |
| DOMContentLoaded | 330 ms | 305 ms | 321 ms | 324 ms |
| load | 339 ms | 312 ms | 330 ms | 336 ms |
| LCP | 376 ms | 332 ms | 328 ms | 340 ms |
| LCP element | `P.lede`, 27,744 px² | same | same | `H1`, 14,640 px², "تطبيقات تشتغل عندك" |
| long tasks > 50 ms | 0 | 0 | 0 | 0 |
| events > 16 ms | 0 | 0 | 0 | 0 |
| elements (`querySelectorAll('*').length`) | 1,565 | 1,565 | 1,565 | 1,565 |

**Against 5.3's budgets:** LCP 328 to 376 ms against 2.5 s, FCP under the 1.8 s budget, both by a wide margin. **Against 5.11:** zero long tasks and zero events over 16 ms in every run, including the load window.

## The cold run, and why it was withdrawn

The first lease of the evening, fresh browser, first navigation: **TTFB 1,947 ms, DOMContentLoaded 3,300 ms, FCP 3,344 ms**, and a buffered `pointerover` with a duration of 1,384 ms and a **delay of 1,346 ms**, followed by six `pointerenter` and a `mouseover` with the same numbers.

That was reported to the owner as "the site takes 3.3 seconds to paint" and as a load-time main-thread block. **It is neither of those things.** Three warm loads of the same page in the same browser returned TTFB 272 to 292 ms and LCP 328 to 376 ms with no long tasks at all. The cold numbers are the browser's cold start - a fresh profile fetching the document and every subresource for the first time, on whatever link the cloud browser had - and the 1,346 ms event delay is the same cold start seen from the event queue.

**The lesson, and it is the one worth keeping:** a single cold run in a fresh browser measures the lab, not the site. The first reading had `n=1`, no region, no repeat and no cache state, and it produced a number that would have been handed to the owner as a fact about his own site. What made the difference was a repeat in the same browser: the second run took 0.29 s where the first took 1.9 s, and that gap is the lab.

## The interaction

| What | Measurement |
| --- | --- |
| Flow | three real keystrokes into the search box on `/en/` |
| Events captured | 16, slowest **24 ms** (`pointerup`, `mouseup`, `click`), input events 16 ms each |
| Long tasks in a 4.3 s window covering a scroll burst and the typing | **0** |
| Did it work | 63 links in `main` before, **6 visible** after "pdf" |
| Method note | `document.execCommand("insertText")` set the value and fired `input` without filtering; three real keystrokes filtered it. A synthetic input is not an interaction. |

## What is owed, and what this surface cannot do

- **A throttled run.** The cloud browser exposes no CPU or network throttling, and the PageSpeed Insights API answered `CRAWL_HTTP_429` without a key. The 4x CPU and Slow 4G pass the rule asks for **cannot be produced from this lane**; the substitutes are a Lighthouse mobile run (simulated throttling by default) or CrUX field data.
- **Field p75.** No CrUX sample for the site exists yet. 5.3 owns it, and its artifact carries the date and the source URL.
- **A cold-load trace with attribution.** If the cold start matters, the run is a fresh browser with observers installed before the document request, and the long-task attribution read rather than inferred.
- **An interaction that re-renders the shell.** The search filters 63 links with no long task; the app menu and the 311-item list have not been traced.

## The DOM counts, which belong to 5.10 and are settled here

Counted live on 24 Dec 2026 with `document.querySelectorAll('*').length`, one URL each, after load:

| Page | Elements | Depth | Largest parent |
| --- | --- | --- | --- |
| `/en/` | **1,565** | 11 | 625 (`div#shell-sheet`) |
| `/ar/` | **1,565** | 11 | 625 |
| `/en/about/` | **5,865** | 13 | 625 |
| `/ar/about/` | **5,865** | 13 | 625 |

Against 5.10's 1,500-element budget: the homepage is **65 over**, the about pages **3,900 over** (3.9x), and the 625-child parent is the shell's on every one of them. Two findings from one budget, two different fixes.

## Raw

- Warm `/en/` run 1: `{ttfb: 292, dcl: 330, load: 339, els: 1565, lcp: {el: "P.lede", size: 27744, t: 376}, n_long: 0, n_evt: 0, ray: "…-MXP"}`
- Warm `/en/` run 2: `{ttfb: 272, dcl: 305, load: 312, lcp: {el: "P.lede", size: 27744, t: 332}, n_long: 0, n_evt: 0}`
- Warm `/en/` run 3: `{ttfb: 285, dcl: 321, load: 330, lcp: {el: "P.lede", size: 27744, t: 328}, n_long: 0, n_evt: 0}`
- Warm `/ar/`: `{ttfb: 288, dcl: 324, load: 336, lcp: {el: "H1", size: 14640, t: 340}, n_long: 0, n_evt: 0}`
- Cold `/en/`: `{ttfb: 1947, dcl: 3300, load: 3319, fcp: 3344, els: 1565, lcp: null, longest_event_delay: 1346}`
- About pages: `{els: 5865, maxKids: 625, maxEl: "DIV.shell-sheet#shell-sheet"}` on both.
