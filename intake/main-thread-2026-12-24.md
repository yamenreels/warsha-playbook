# The main thread, measured once: `/en/`, 24 Dec 2026

**What this is:** the first trace of our own site for rule 5.11, and the first lab number for 5.3. One run, one page, one browser, one interaction. It is an artifact, not a benchmark: it proves the check can be run and it produced a result, and it does not stand for the site.

**When:** 24 Dec 2026, 22:11 to 22:12 +03.
**Where:** `https://warsha-4ye.pages.dev/en/`, cloud browser config-b, desktop viewport, no throttle, cold navigation (fresh lease, no cache from this session).
**How:** `PerformanceObserver` for `longtask` and for `event` (`durationThreshold: 16`), installed from the page itself; one scroll burst of 12 jumps through the document; one real click on the search box; three real keystrokes typed into it.

## Load, as the browser reported it

| Metric | Value | Note |
| --- | --- | --- |
| TTFB (`responseStart`) | **1,947 ms** | lab, n=1, this browser and network |
| DOMContentLoaded | 3,300 ms | |
| load | 3,319 ms | |
| first paint | 3,344 ms | |
| first contentful paint | **3,344 ms** | lab, n=1; against 5.3's 1.8 s budget, over by 1.5 s |
| largest contentful paint | **not captured** | the LCP observer was installed after load, so there is no entry; this is a gap in this run, not a zero |
| transferred (document) | 11 KB | HTML only; subresources not counted here |
| elements on the page | **1,565** | `document.querySelectorAll('*').length` |

**The DOM number disagrees with the four-checks artifact and the disagreement is kept:** `intake/browser-checks-2026-12-24.md` records 5,865 elements on every page, and this run counted 1,565 on `/en/`. The mirror counted with its own parser (and possibly counted every page's shell separately); this counted the live document. One of the two numbers is measuring something different from what the other is measuring, and until that is settled 5.10's budget should be read against the live count with the method named.

## The interaction

| What | Measurement |
| --- | --- |
| Events captured after a fresh observer | 16 |
| Slowest event | **24 ms** (`pointerup`, `mouseup`, `click`) |
| Input events (one per keystroke) | 16 ms each, delay 0 to 1 ms |
| Long tasks over 50 ms, post-load window | **0** |
| Window covered | 4.3 s including the scroll burst and the typing |
| Did the interaction do its job | yes: 63 links in `main` before, **6 visible** after typing "pdf" |

So the post-load interaction passes 5.11: no long task over 50 ms, and the slowest event is 24 ms against the 200 ms INP budget. This is the good news and it is real.

## The one number that fails, and what it means

During the load, the buffered `event` observer returned a **`pointerover` with duration 1,384 ms and delay 1,346 ms**, followed by six `pointerenter` and a `mouseover` with the same numbers. A delay of 1,346 ms means the event was queued for 1.35 seconds before its handler began: the main thread was busy for that long with something else.

**What this is:** evidence that the main thread was blocked for about 1.35 s during load, on a page whose TTFB is already 1.9 s. **What this is not:** a captured long task. The `longtask` observer was installed after load, so it could not see the load-time block, and the 1,384 ms figure is an inference from event queueing rather than a long-task entry. The honest sentence is: **the main thread was blocked for about 1.35 s during load, measured by event delay; the long-task entries for that window were not captured and the trace that would capture them is owed.**

## What the next run must do differently

1. Install both observers **before** the first paint, by injecting the script at document start, so the load-time long tasks are captured rather than inferred.
2. Capture LCP from the same run, with the observer installed before load, and name the LCP element.
3. Throttle to a phone profile (4x CPU, Slow 4G) as well as running unthrottled, because an unthrottled desktop run is the best case and the visitor is not on it.
4. Run the same pass on `/ar/`, because the Arabic side has a different text length and a different font and the numbers do not transfer.
5. Repeat the interaction three times and report the worst, not the first.

## Raw

The two `execute-js` results, verbatim in shape:

- Load: `{dcl: 3300, els: 1565, lcp: [], loadEnd: 3319, paints: [{n: "first-paint", t: 3344}, {n: "first-contentful-paint", t: 3344}], ttfb: 1947, transferKB: 11}`
- Interaction: `{cardsAfter: 63, cardsAfter2: 63, evts: [16 entries, max d 24 ms], n_long: 0, sinceInstall: 4354, value: "pdfx"}`
- After real keystrokes: `{linksInMain: 63, visibleLinks: 6, value: "pdf", longs: 0}`

**Method note worth keeping:** typing into the search box with `document.execCommand("insertText")` set the value to "pdf" and fired `input`, and the list did not filter; typing three characters with the browser's own keystrokes did filter it. A synthetic input is not an interaction, and a measurement taken with one would have reported a broken search that works.
