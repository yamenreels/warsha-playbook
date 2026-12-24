# Intake ledger: the creators research, 36 items, 17 languages

**Received** 24 Dec 2026, in seven batch files, all kept verbatim in `intake/batches/`. The corrected research index is `intake/batches/00-research-index.md` (36 items, 34 new, 2 credits, every item carrying a check). The earlier 31-item index was superseded and is not kept.

**How this ledger works.** One row per item, with the decision and where the rule now lives. A rule that got a number lives in its own intake file when it needed one (7.14 to 7.21), and otherwise in the batch file it arrived in, at the item heading. When a rule's skill is written, the skill absorbs the entry and the intake file is deleted; the change log says so.

**What came in, and what it became.**

| Count | |
| --- | --- |
| Items received | 36 |
| New numbered rules | 19 |
| New held rules | 2 |
| Credits to existing rules | 7 rules amended |
| Duplicates collapsed | 11 |
| Items carried by the research as new but landed as a credit | 6 |
| Nothing carried, by language | 2 (Turkish, Vietnamese) |

Entry count after this intake: 72 (51 before, plus 19 numbered and 2 held).

## The 19 new rules

**2.5 - Treat every string a user can influence as a payload, and test it on a local copy, never production.** [site] From FR-1, Grafikart's own XSS incident writeup (3 Sep 2026). His post records a critical vulnerability on his own site found by running a model over the source in a local environment and qualifying each finding by hand, and states plainly that pentesting the live site is not allowed: it degrades performance, creates junk accounts and makes cleanup harder. Check: a payload string (quote, angle bracket, `javascript:`, encoded variant) submitted to every user-writable field **on a local copy**, returning inert; and no test traffic to the production host. What "local copy" means for us, since a lane will otherwise read the rule as permission to poke the live site: a build of the tree served from the lane's own machine or the preview host, never `warsha-4ye.pages.dev`. Source: https://grafikart.fr/blog/faille-xss-grafikart

**5.9 - A script that decides what to load must be inline in the head and tiny, or it doubles the work it saves.** [site] From EN-8, Harry Roberts on Obs.js (27 Aug 2025): inline in the head before anything that depends on it, under 1.5 KB gzipped, under 5 ms on a low-end device. Those numbers are his measurement of his own library, not a universal budget, and the rule says so. Check: inline in the head, not async and not a module; measured at or under 1.5 KB gzip; under 5 ms on a throttled device. Source: https://csswizardry.com/2025/08/obs-js-context-aware-web-performance/

**5.10 - The DOM has a budget: about 1,500 nodes, depth 32, no parent over 60 children.** [site] From PT-1, Willian Justen (29 May 2018), who measured his own home page at 2,824 nodes and, after paginating to 21 posts a page, recorded FCP -310 ms (about 22%), Speed Index -1,060 ms (about 49%) and Estimated Input Latency -33 ms (about 39%). **Measured on our own pages on 24 Dec 2026, in the browser, counting every element:** `/en/about/` 5,865 nodes, depth 13, largest parent 625 children (`div.shell-sheet`); `/ar/about/` identical at 5,865; `/en/` 1,565 nodes, largest parent 625. So the app list is 3.9 times the node budget and its biggest parent is 10.4 times the children limit, and the homepage is over the node budget before anything else loads. The rule has teeth because the count is ours. Check: node count under 1,500 on the heaviest template, no parent over 60 children, and the numbers written into the release record with the date. Source: https://willianjusten.com.br/performance-web-evite-escrever-html-demais

**5.11 - Nothing on the main thread runs longer than 50 ms, and an interaction that paints late fails the page.** [site] From ID-1 (Dicoding, 30 Oct 2025: INP good at or under 200 ms, needs improvement 200 to 500, poor above 500; long tasks are anything over 50 ms; fixes are `startTransition`, `requestIdleCallback`, a worker, or chunking a synchronous loop) and IT-1 (Federico Calò, 12 May 2026: break long tasks with `scheduler.yield()`, not `setTimeout(fn, 0)` or `Promise.resolve().then()`, because only the former tells the browser it is yielding on purpose and keeps the work in the same priority lane). Two items, one rule: the budget is 50 ms, and the mechanism is named with its fallback. Check: no long task over 50 ms in the interaction trace of the changed flow; INP p75 at or under 200 ms on the page; `scheduler.yield()` carries a documented fallback. Sources: https://www.dicoding.com/blog/core-web-vitals-2025-cara-turunkan-inp-di-react/ and https://federicocalo.dev/it/blog/scheduler-yield-long-tasks-main-thread

**5.12 - A performance budget is a number that fails the build.** [site] From UA-1, Nazar Boyko (8 May 2025): three families of budget (assets by gzipped size per route, lab metrics on representative URLs, field metrics), and his opening example, a project that started at 90 KB of initial JS and shipped 1.4 MB eight months later with Lighthouse at 58, without anyone making one bad decision. The reason to trust it is in the provenance: Marco Marzaduri states the same practice independently in Italian (https://marzaduri.me/prestazioni-web/), and two writers in two languages arriving at it separately is the strongest signal in the whole pass. Check: CI fails the build on an overrun; budgets are per route and not only for the whole app; the representative URL list is part of the config. Source: https://www.nazarboyko.com/uk/articles/frontend-performance-budgets-that-teams-can-actually-follow

**7.14 - Apply a technique in the session you read it.** [agents] From AR-1, Osama Elzero. Its own file: `intake/rule-7-14-apply-in-session.md`.

**7.15 - State the practice, not the tool.** [agents] From AR-2, Elzero, narrowed on intake because the literal form would forbid 6.4 and 5.5 from naming what they name. Its own file: `intake/rule-7-15-concept-not-tool.md`.

**7.16 - A plan is read before the first file is touched.** [agents] From AR-5, Faisal Al Anqoudi. Its own file: `intake/rule-7-16-plan-read-before-first-edit.md`.

**7.17 - Every tool gets the least permission the task needs.** [agents] From AR-6, Anqoudi, and it carries the autonomy disagreement (below). Its own file: `intake/rule-7-17-least-privilege-tools.md`.

**7.18 - The diff is read before it is accepted, and the reader can explain it.** [agents] From AR-7 (Anqoudi) and EN-1 (Addy Osmani, "Treat AI-generated code as a draft", 25 Nov 2025), collapsed into one rule because they are the same practice from two ends. Its own file: `intake/rule-7-18-read-the-diff.md`.

**7.19 - The last thirty per cent is work, so plan for it.** [agents] From EN-2, Osmani's 70% problem (28 Mar 2025). Its own file: `intake/rule-7-19-last-thirty-percent.md`.

**7.20 - Never hold private data, untrusted content and an outbound channel at once without a gate.** [agents] From EN-3, Simon Willison's lethal trifecta (16 Jun 2025). Its own file: `intake/rule-7-20-lethal-trifecta.md`. This is the one rule in the set that names a capability we hold on a normal day and had no rule for.

**7.21 - Fail fast, print the error, log to a file; a hang is worse than a crash.** [agents] From EN-5, Armin Ronacher (12 Jun 2025). Its own file: `intake/rule-7-21-fail-fast-and-log.md`.

**7.22 - Build a reference implementation of the target state, then port one file at a time, each with its own verify command.** [agents] From JA-2, mizchi's paid create-react-app to Vite modernization (16 May 2025): a reference project of the target setup, then a migration document plus a per-file command, and the agent ports one file at a time. Check: the reference implementation exists before the port starts; every migrated file has its verification command in the record; no batch port without per-file checks. Source: https://zenn.dev/mizchi/articles/irusiru-modernize-cra-to-vite

**7.23 - Put a coverage floor in place before an agent refactors.** [agents] From JA-3, same article: «ユニットテストが書きづらいフロントエンドでも 60% 以上ほしいところ» - even on a frontend where unit tests are hard to write, I want 60% or more. Check: coverage at or above 60% before the refactor begins and no drop after it. Same source.

**14.1 - Write tests, not too many, mostly integration.** [site] From EN-6, Kent C. Dodds' testing trophy (3 Jun 2021). Check: every user flow has an integration test; unit tests do not outnumber integration tests without a written reason. Source: https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications

**14.2 - Font sizes in rem, borders and hairlines in px.** [site] From EN-7, Josh Comeau (17 May 2022, updated 15 May 2025). Check: no `font-size` declared in px; at 200% browser zoom and with a raised default font size the layout holds without clipping. Source: https://www.joshwcomeau.com/css/surprising-truth-about-pixels-and-accessibility/

**14.3 - Mobile-first means the base stylesheet is the small screen.** [site] From ES-3, Carlos Azaustre: a `max-width` media query means the design was written desktop-first and adapted down. Check: no `max-width` media queries; base rules style the smallest viewport and `min-width` queries add from there. Source: https://carlosazaustre.es/blog/es-tu-web-realmente-mobile-first

**14.4 - An installable web app needs HTTPS, a manifest with the right icons, a service worker, and a passing installability audit.** [site] From KO-1, ZeroCho (8 Jul 2019), who records his own blog being installable only sometimes, because the audit also requires a fast load on 3G. Check: HTTPS only; `manifest.json` with 192 and 512 px icons; a registered service worker; the audit passes on a throttled connection. Source: https://www.zerocho.com/category/HTML&DOM/post/5a9a638033c01a001bfa6912

## The 2 new held rules

**H12 - Prefer union types over `enum` in TypeScript.** [server, trigger: the first TypeScript in the tree] From DE-1, Stefan Baumgartner (19 Nov 2020): an enum creates a type and a value, so it emits runtime code. Check: no `enum` declaration in the source; no enum IIFE in the bundle; the type still narrows at the call sites. Held because Warsha ships no TypeScript today, and a rule for a language we do not write is a rule nobody can execute. Source: https://oida.dev/tidy-typescript-avoid-enums/

**H13 - Compose with `children` instead of drilling props; a prop crossing more than two components is a composition problem.** [server, trigger: the first React component in the tree] From DE-2, Robin Wieruch (30 Jan 2019). The two-boundary number is the researcher's operationalization and is marked as such, not put in Wieruch's mouth. Held for the same reason: no React in the tree. Source: https://www.robinwieruch.de/react-component-composition/

## The 7 credits, and what each added

- **5.3** (report p95, never the average) gained the budgets from AR-4 (LCP 2.5 s, FCP 1.8 s, Hsoub Academy, 21 May 2022), EN-9 (LCP 2.5 s, INP 200 ms, CLS 0.1, Philip Walton, web.dev), RU-1 (optimise for INP not FID, since FID was replaced on 12 March 2024 and 93% of sites had been optimised for FID against 65% for INP, Kirill Radygin, Habr, 28 Apr 2025) and ID-2 (report p95 **and** p99; 100 to 200 ms reads as instant, 3 s and above drives bounces). Four sources, one home, and speed keeps one place for its numbers. Detail: `intake/rule-5-3-speed-budgets.md`.
- **5.5** (images) gained ES-2 (use the native `loading` attribute, do not ship a JS lazy-load library) and ZH-1 (lazy works on `<video>` and `<audio>` now, it overrides `preload` and `autoplay` until the element nears the viewport, and it must never be on the LCP element). ZH-1 turns 5.5 from a rule about images into a rule about the largest element, which is the shape it should have had.
- **5.6** (JavaScript) gained HI-1's three missing items: limit the number of HTTP requests, serve over HTTP/2 or 3, and no redirect chains. The rest of HI-1's checklist was already 5.5 to 5.8 and is credited rather than duplicated.
- **5.7** (fonts and third-party embeds) gained PL-1: self-host CSS and fonts, drop third-party font loaders, and write down the count of render-blocking resources in the head.
- **5.8** (measure the visitor's device) gained ES-1 (Lighthouse is lab data; the verdict is field p75 from real users) and RU-2 (Lighthouse on one device is not monitoring: a named list of key pages under field monitoring, split by device, with an alert threshold and a period comparison).
- **7.1** (a claim carries its artifact) gained JA-1, the mechanism it was missing: the agent takes its own screenshot as part of the run, and a human still performs the real gesture, because a programmatic click is not a thumb. Written into 7.1's check.
- **7.17** gained EN-4 as its scoped exception, and that is the autonomy disagreement below.

## The autonomy disagreement, settled in one line

Armin Ronacher turns permission checks off and puts the control in a container ("I disable all permission checks... you can manage those risks with moving your dev env into docker", 12 Jun 2025). Anqoudi grants each tool the least permission it needs, and Osmani requires a read before merge. Both are from practitioners with real mileage, and leaving a lane to pick is how two lanes behave differently on the same day.

**The line, which 7.17 now carries:** inside a disposable container with no production credentials and no route to the host, a lane may run without per-action permission prompts, because the boundary is the control. The moment the lane can reach something real, a live site, an account, a mailbox, money, the container argument does not apply and least privilege plus a read before accept governs. A lane that is unsure which it is in is in the second case.

## The other disagreement: token cost against visual proof

Ronacher avoids screenshots and browser interaction for token efficiency; our own 7.1 requires a visual result to be looked at. This is not a tie and it is not a contradiction once scoped: a screenshot of a non-visual result is waste, a screenshot of a visual result is the evidence. 7.1 stands for visual work, and the efficiency argument is recorded as the exception it is.

## Collapsed rather than added (11)

ID-2 into 5.3 (it is 5.3 restated). EN-4 into 7.17 (as its scoped exception). AR-7 and EN-1 into 7.18 (one practice, two sources). AR-4 and EN-9 into 5.3 (the same budgets, two sources; EN-9 adds INP and CLS). IT-1 into 5.11 (the mechanism for the long-task budget). ES-2 and ZH-1 into 5.5. HI-1 into 5.6 with the image, JS and font items credited to 5.5 to 5.8. PL-1 into 5.7. ES-1 and RU-2 into 5.8. JA-1 into 7.1. AR-3 into the scope-tag convention: one subject per skill, and a `both` tag is allowed when the rule says which part applies where, because the owner's own instruction was that a rule touching sites and agents says so inside the rule rather than splitting the file.

## Nothing carried, and why

- **Turkish:** a large, healthy scene that is a teaching scene. Adem Ilter's output is video series, Prototürk is a Q&A community and course platform, Fatih Kadir Akın publishes code rather than practice writeups. No Turkish-language piece stating a practice with a number that the English items do not carry better. A name carried for the count would be the padding we agreed to avoid.
- **Vietnamese:** a large community and almost no original written practice. Viblo publishes listicles restating English advice with a local vendor's CDN as the example. Putting a Vietnamese name on a translated rule would be a lie in the provenance field.

## Coverage caveats, kept so nobody reads a section as a survey

- **Arabic** is a deep beginner-curriculum layer (Elzero, Codezilla, Hsoub) with a thin practitioner layer; working Arabic practitioners publish short video, and much Arabic technical writing is translated English practice, so most Arabic items are credits rather than independent practice.
- **English** is the source layer the other languages translate; where a later batch repeats an English item, the English source stays and the translation is credited to it.
- **Spanish and Portuguese** are the strongest non-English scenes, with practitioners writing their own measurements; both also have a very large course layer (Herrera, Fazt, Origamid, Rocketseat) that is easy to mistake for a practitioner layer.
- **French** depth rests on one person, Grafikart, and his most useful recent piece is an incident writeup rather than a guide.
- **German** is the opposite case: the scene is strong, but its best-known writers (Wieruch, Baumgartner, Schwarzmüller) publish in English, so the German-language layer is thinner than the German scene. Counting German-language sources overstates what is there.
- **Russian** practice lives in company engineering blogs on Habr, so the names are teams more than individuals, which matters before we credit "a creator".
- **Hindi and Urdu:** large teaching scenes; both items come from an educator with industry background and a platform blog, not a solo creator. Urdu content is largely Hindi-channel reposts.
- **Indonesian:** the written practice is on Dicoding's platform blog, not on solo blogs.
- **Chinese** has a real practitioner layer and tests browser behaviour itself (Zhang Xinxu), the strongest of the non-English group after Spanish and Portuguese.
- **Japanese:** practice writing is real and lives on Zenn. The second pass found the two best items in the set (7.22, 7.23), so Japanese depth is closed.
- **Korean** is the weakest of the three East Asian scenes for written practice: dominated by teaching channels, with ZeroCho's blog the one long-running technical record.
- **Italian and Ukrainian** both write their own measurements, Ukrainian stronger on process, Italian on metric mechanics. **Polish** is a teaching-and-agency scene with a few workshop writeups.

## Where the research itself was checked

Every link in the seven batches was fetched and read at the source by the researching lane, not taken from search snippets, and each batch says so. This lane did not re-fetch them: the rules above quote what the batches recorded, and a skill written from any of them re-checks its own source at the point of use, which is 7.15 applied to a citation.
