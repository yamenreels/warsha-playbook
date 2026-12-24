# Playbook extraction - Japanese second pass, Italian, Polish, Vietnamese, Ukrainian (1/1)

Second Japanese pass plus four more communities. Items carried: 5 (2 Japanese, 1 Italian, 1 Polish, 1 Ukrainian). Vietnamese contributed nothing and the reason is below.

---

## JA-2 | scope: agents | NEW

**Rule:** Before an agent refactors a codebase, build a reference implementation of the target state; then have it port one file at a time, each followed by the command that verifies that file.

**Source:** mizchi (Kotaro Takeuma), "気合の脱 create-react-app からの、AIによるフロントエンド改修の自動化", Zenn, 16 May 2025, https://zenn.dev/mizchi/articles/irusiru-modernize-cra-to-vite

**What he did:** a paid modernization of a complex React app (create-react-app to Vite), with memory-leak investigation in DevTools, static chunk analysis, Cypress to Playwright and jest to vitest. His working pattern was a reference project of the target setup, then a prompt that gives the agent a migration document and a per-file command - "read docs/jest-to-vitest.md and migrate the existing jest code to vitest; after rewriting, check with `npx vitest --run <file>`; do them one at a time."

**Check:** a reference implementation exists before the port starts; every migrated file has its verification command in the record; no batch port without per-file checks.

---

## JA-3 | scope: agents | NEW

**Rule:** Put a coverage floor in place before an agent refactors; he asks for at least 60% on a frontend, because a number is what the work can be held to.

**Source:** same article, Zenn, 16 May 2025, https://zenn.dev/mizchi/articles/irusiru-modernize-cra-to-vite

**Line:** "ユニットテストが書きづらいフロントエンドでも 60% 以上ほしいところ" (even on a frontend where unit tests are hard to write, I want 60% or more).

**Check:** coverage report at or above 60% before the refactor begins, and no drop after it.

---

## IT-1 | scope: site | NEW

**Rule:** Break long tasks with `scheduler.yield()`, not `setTimeout(fn, 0)` or `Promise.resolve().then()`; only the former tells the browser it is yielding on purpose and keeps the work in the same priority lane.

**Source:** Federico Calò, "scheduler.yield() e Long Tasks: Sblocca il Main Thread", 12 May 2026, https://federicocalo.dev/it/blog/scheduler-yield-long-tasks-main-thread

**What it explains:** one main thread, run-to-completion; a 300 ms task means 300 ms where clicks are not answered and the UI is not painted; the older yielding tricks lose prioritisation and do not communicate intent.

**Check:** no task over 50 ms in the interaction trace; `scheduler.yield()` used with a documented fallback for browsers without it.

---

## PL-1 | scope: site | NEW

**Rule:** Self-host CSS and fonts, drop third-party font loaders, and clear the head of anything that blocks the first render.

**Source:** webdevinsider.pl, "Jak zoptymalizować krytyczną ścieżkę renderowania? [podsumowanie warsztatu LIVE]", 20 May 2025, https://www.webdevinsider.pl/blog/jak-zoptymalizowac-krytyczna-sciezke-renderowania-podsumowanie-warsztatu-live

**What the workshop covered, on a Webflow site:** removing unnecessary scripts from head and body, dropping external font loaders, hosting CSS and fonts locally, and the damage done by Google Fonts, reCAPTCHA, chat widgets and an over-large preload.

**Check:** no `fonts.googleapis.com` or third-party font CSS in the network log; fonts served from our own origin; the count of render-blocking resources in the head is written down and at or under the agreed number.

---

## UA-1 | scope: site | NEW (and it is the same rule an Italian writer states independently)

**Rule:** A performance budget is a number that fails the build, not a wish in the README.

**Source:** Nazar Boyko, "Бюджети продуктивності фронтенду, яких команда реально дотримується", 8 May 2025, https://www.nazarboyko.com/uk/articles/frontend-performance-budgets-that-teams-can-actually-follow

**What it sets out:** three families of budget - assets (gzipped or brotli size for the main JS bundle, route chunks, CSS, fonts, often per route), lab metrics (Lighthouse CI thresholds for LCP, INP, CLS, TBT, TTFB on representative URLs), and field metrics. His opening example: a project that started at 90 KB of initial JS and shipped 1.4 MB eight months later with Lighthouse at 58, without anyone making one bad decision.

**Check:** CI fails the build on a budget overrun; budgets exist per route, not only for the whole app; a representative URL list is part of the config.

**Agreement worth recording:** Marco Marzaduri's Italian performance series (https://marzaduri.me/prestazioni-web/) lists the same practice - budgets verified automatically with Lighthouse CI on every change. Two writers in two languages arriving at it independently is the strongest signal in this whole pass that the rule is standard practice rather than one person's habit.

---

## VN-0 | nothing carried

Vietnamese has a large developer community and almost no original written practice. Viblo, the main Vietnamese platform, publishes listicles that restate English advice (CDN, lazy loading, image pipelines) with a local vendor's CDN as the example; the two pieces I read added nothing to 5.5-5.8 and no number that was not already there. The teaching layer (Fullstack/F8 and similar) is course video. I would rather record that than carry a translated rule with a Vietnamese name on it.

---

## Japanese second pass, one line

It turned up two things better than the first pass: the reference-implementation-then-port pattern and the 60% coverage floor, both from mizchi's paid refactoring writeup. The first pass's finding stands - Japanese practice writing is real and lives on Zenn.

## Coverage note

Italian and Ukrainian both have practitioner layers that write their own measurements; Ukrainian is the stronger of the two on process (budgets, CI) and Italian on metric mechanics. Polish is a teaching-and-agency scene with a few workshop writeups like the one above. Vietnamese is the clearest teaching-and-translation scene of every language in this job.
