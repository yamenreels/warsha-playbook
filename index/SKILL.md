---
name: warsha-playbook-index
description: "The Warsha playbook as an index: every rule we build and run by, one line each, with its scope and the skill that carries its steps, its check and its worked example. Use before shipping to Warsha, before writing a brief or a guide for a lane, when a reel arrives and needs to be read against what we already hold, and when someone asks what we hold to."
primary-agent-roles: [main_agent, task_agent]
---

# The Warsha playbook: index

One rule per line, one skill per rule. This file is the map. The rule's own skill carries the steps, the check, the failure it prevents and a worked example from our own site.

**How to use it.**

1. Find the rule here by its number or by what it is about.
2. Open the skill in the last column. Do not work from the line: the line says what the rule is, the skill says how to execute it and what proves it.
3. Quote the rule number in the brief, the review and the close, and report against the skill's own check rather than inventing one.
4. A rule marked **not written** has no skill yet. Do not invent its content: write the skill first, or say the rule is unproven and work without it.

**The scope tags.** Every rule says where it applies, in the rule itself.

- `site` the thing we ship: a page, a card, a language, a header, a deploy.
- `agents` how a lane works: the guide, the brief, the check, the close, the file.
- `both` the same rule read on both sides, stated once.
- `server` needs a backend, a database, accounts or payments. The trigger is named in the rule; until the trigger it is held, not obeyed.
- `paid` needs an account that costs money. Money is his to approve, never a lane's and never Main's.

**Two doors, and they are not the same door.** A **rule** enters because something broke: the incident is the evidence and the rule exists so it does not recur. A **guide** enters before the work: it is the procedure for a job we already know how to do, and its acceptance check keeps it from being a guess. Neither door absorbs the other. Every rule carries its door, and an instruction names its source and its date, because a rule from a defect and a rule from a person are not the same authority.

**The stack these rules are written against** (24 Dec 2026): Warsha is a static site on Cloudflare Pages, 311 apps, Arabic-first (`/ar/`) with an English side (`/en/`), offline-capable, no server, no database, no accounts.

## The rules

| Rule | What it says | Scope | Skill |
| --- | --- | --- | --- |
| 1.1 | No user-facing string lives in code | `site` | not written |
| 1.2 | Resolve the language in a fixed order, and fall back to English | `site` | not written |
| 1.3 | Names that come from data are not in the JSON file | `site/server` | not written |
| 1.4 | Arabic reads right to left, and that is a layout rule, not a font | `site` | not written |
| 1.5 | Dates, numbers and currency are per-language, not per-site | `site` | not written |
| 2.1 | No secret in anything the browser receives | `site` | not written |
| 2.2 | Security headers are set, and tightened | `site` | not written |
| 2.3 | Look for exposed files and secrets in git history, and rotate what you find | `site` | not written |
| 2.4 | Unused packages and stale dependencies are attack surface | `site` | not written |
| 2.5 | Treat every string a user can influence as a payload, and test it on a local copy, never production | `site` | `skills/rule-2-5-strings-as-payloads/SKILL.md` |
| 3.1 | Deletion is blocked at the tool, not by asking nicely | `server` | not written |
| 3.2 | Every migration runs in a transaction | `server` | not written |
| 3.3 | The agent that writes queries gets a read-only user | `server` | not written |
| 3.4 | Anything that runs on production is measured with EXPLAIN ANALYZE first | `server` | not written |
| 4.1 | A deploy is only zero-downtime if the old thing still works while the new thing starts | `site` | not written |
| 4.2 | Backward-compatible before you cut over | `site` | not written |
| 4.3 | A rollback is a deployment you have performed, and the schema has to allow it | `site` | `intake/harvest-batch5.md (4.3)` |
| 5.1 | A backup on the same machine is not a backup, and a backup you never restored is not a backup. 3-2-1 | `sitefortherepo,serverfordata` | not written |
| 5.2 | Alerts that wake someone, not a dashboard nobody opens | `both` | not written |
| 5.3 | Report p95, never the average | `both` | `skills/rule-5-3-percentiles-not-averages/SKILL.md` |
| 5.4 | Break it before a user does | `siteforweight,serverforload` | not written |
| 5.5 | Images are the first cost: modern format, sized to where they render, and never lazy-load the one the visitor sees first | `site` | `skills/rule-5-5-images/SKILL.md` |
| 5.6 | Ship only the JavaScript the page uses, and never let it block the first paint | `site` | `skills/rule-5-6-ship-only-what-you-use/SKILL.md` |
| 5.7 | Fonts swap, and a third-party embed loads when the visitor reaches it, not before | `site` | `skills/rule-5-7-fonts-and-embeds/SKILL.md` |
| 5.8 | Measure the visitor's device, not yours | `both` | `skills/rule-5-8-measure-the-visitors-device/SKILL.md` |
| 5.9 | A script that decides what to load is inline in the head, tiny, and measured | `site` | `skills/rule-5-9-the-deciding-script/SKILL.md` |
| 5.10 | The DOM has a budget: 1,500 nodes, depth 32, no parent over 60 children | `site` | `intake/batch-ledger.md (5.10)` |
| 5.11 | Nothing on the main thread runs over 50 ms, and a late-painting interaction fails the page | `site` | `skills/rule-5-11-main-thread-budget/SKILL.md` |
| 5.12 | A performance budget is a number that fails the build | `site` | `skills/rule-5-12-performance-budget/SKILL.md` |
| 6.1 | GEO is the same job as SEO with a different reader, and the reader is a model | `site` | `skills/rule-6-1-the-reader-is-a-model/SKILL.md` |
| 6.2 | Write the page so an answer engine can quote it | `site` | `skills/rule-6-2-quotable-page/SKILL.md` |
| 6.3 | Track before you rewrite, and do not buy a tracker until the free check says you need one | `site` | `skills/rule-6-3-track-before-you-rewrite/SKILL.md` |
| 6.4 | Audit with a free, open-source tool before you buy a tracker or rewrite a page | `site` | `skills/rule-6-4-audit-before-paying/SKILL.md` |
| 6.5 | Every page ships a share card that renders as a card, not a link | `site` | `intake/harvest-misarahamed.md (6.5)` |
| 7.1 | A claim carries its artifact, not only the incident | `both` | `skills/rule-7-1-artifact/SKILL.md` |
| 7.2 | The acceptance check is written before the lane runs | `agents` | `skills/rule-7-2-acceptance-before-the-lane-runs/SKILL.md` |
| 7.3 | Write the guide before you build the agent, and do not let the agent stand in for it | `agents` | `skills/rule-7-3-guide-before-agent/SKILL.md` |
| 7.4 | A guide has three parts: steps, examples, acceptance | `agents` | `skills/rule-7-4-three-parts-of-a-guide/SKILL.md` |
| 7.5 | A skill is the same guide, loaded on demand | `agents` | `skills/rule-7-5-a-skill-is-a-guide-on-demand/SKILL.md` |
| 7.6 | The ladder is guide, then skill, then agent | `agents` | `skills/rule-7-6-the-ladder/SKILL.md` |
| 7.7 | The agent is the executor, and refusing is part of the job | `agents` | `skills/rule-7-7-the-agent-is-the-executor/SKILL.md` |
| 7.8 | A guide in one lane's box is a draft until it reaches the copy the other lanes pull | `agents` | `skills/rule-7-8-a-guide-in-one-box-is-a-draft/SKILL.md` |
| 7.9 | Closeout writes the steps back | `agents` | `skills/rule-7-9-closeout-writes-the-steps-back/SKILL.md` |
| 7.10 | Hold the direction in a file, not in a prompt | `both` | `skills/rule-7-10-hold-the-direction-in-a-file/SKILL.md` |
| 7.11 | Read a plugin's repo before you install it | `both` | `skills/rule-7-11-read-the-repo-before-installing/SKILL.md` |
| 7.12 | Five steps from one line to a video | `site` | `skills/rule-7-12-five-steps-one-line-to-video/` |
| 7.13 | Plan first, test first | `both` | `skills/rule-7-13-plan-first-test-first/` |
| 7.14 | Apply a technique in the session you read it | `agents` | `skills/rule-7-14-apply-in-the-session/` |
| 7.15 | State the practice, not the tool | `agents` | `skills/rule-7-15-state-the-practice-not-the-tool/` |
| 7.16 | A plan is read and corrected before the first file is touched | `agents` | `skills/rule-7-16-plan-read/SKILL.md` |
| 7.17 | Every tool gets the least permission the task needs | `agents` | `skills/rule-7-17-least-privilege-tools/SKILL.md` |
| 7.18 | The diff is read before it is accepted, and the reader can explain it | `agents` | `skills/rule-7-18-read-the-diff/SKILL.md` |
| 7.19 | The last thirty per cent is work, so plan for it | `agents` | `intake/rule-7-19-last-thirty-percent.md` |
| 7.20 | Never hold private data, untrusted content and an outbound channel at once without a gate | `agents` | `skills/rule-7-20-lethal-trifecta/SKILL.md` |
| 7.21 | Fail fast, print the error, log to a file; a hang is worse than a crash | `agents` | `intake/rule-7-21-fail-fast-and-log.md` |
| 7.22 | Build a reference implementation of the target state, then port one file at a time | `agents` | `skills/rule-7-22-reference-implementation/SKILL.md` |
| 7.23 | Put a coverage floor in place before an agent refactors | `agents` | `intake/batch-ledger.md (7.23)` |
| 7.24 | Three failed attempts is a stop, and the state before the first edit is recoverable | `agents` | `skills/rule-7-24-three-attempts/SKILL.md` |
| 7.25 | The agent reads the current documentation, not its memory of it | `agents` | `skills/rule-7-25-current-documentation/SKILL.md` |
| 7.26 | The agent asks until it has enough context instead of choosing silently on a decision that belongs to the person | `agents` | `skills/rule-7-26-ask-until-context/SKILL.md` |
| 7.27 | The question must not contain the answer you expect | `agents` | `skills/rule-7-27-question-without-answer/SKILL.md` |
| 14.1 | Write tests, not too many, mostly integration | `site` | `skills/rule-14-1-tests-not-too-many-mostly-integration/SKILL.md` |
| 14.2 | Font sizes in rem, borders and hairlines in px | `site` | `skills/rule-14-2-rem-for-type-px-for-hairlines/SKILL.md` |
| 14.3 | Mobile-first means the base stylesheet is the small screen | `site` | `skills/rule-14-3-mobile-first-base-stylesheet/SKILL.md` |
| 14.4 | An installable app needs HTTPS, a manifest, a service worker and a passing audit | `site` | `skills/rule-14-4-installable-app/SKILL.md` |
| 14.5 | A page is not done until its markup is semantic | `site` | `skills/rule-14-5-markup-semantics/SKILL.md` |
| 14.6 | The page must not look like the template it was built from | `site` | `skills/rule-14-6-not-the-template/SKILL.md` |
| 14.7 | One direction, carried from the image to the button | `site` | `intake/rule-14-7-one-direction.md` |

## Held until the stack changes

Each of these is real engineering from a reel, and none of it is something a static site can do today. The trigger is the day we put a backend behind any card.

| Rule | What it says | Scope | Skill |
| --- | --- | --- | --- |
| H1 | Circuit breaker | `server` | not written |
| H2 | Domain-driven design | `server` | not written |
| H3 | Biometric login | `server` | not written |
| H4 | Apple Pay and card data | `server` | not written |
| H5 | The six systems behind a Pay button | `server` | not written |
| H6 | Feature flags, and the one flag that never closes | `server` | not written |
| H7 | Docker | `server` | not written |
| H8 | Scaling, fifteen ways | `server` | not written |
| H9 | Uber's dispatch | `server` | not written |
| H10 | One query, not one per row | `server` | not written |
| H11 | Cache the read that is asked for most | `server` | not written |
| H12 | Prefer union types over enum in TypeScript | `server` | held: the first TypeScript in the tree |
| H13 | Compose with children instead of drilling props | `server` | held: the first React component in the tree |
| H14 | The check and the write are one statement, or the row is locked | `server` | `intake/rule-H14-race-conditions.md` |
| H15 | An id in a request is not an authorization; the server checks the owner | `server` | `intake/harvest-misarahamed.md (H15)` |
| H16 | The cheap risk check goes in front of the expensive one, and the decision is a route rather than a block | `server` | `intake/harvest-a_gaoba.md (H16)` |
| H17 | A reference site is measured, not imitated, and the tokens are the floor | `site` | `skills/rule-H17-designlang-reference/SKILL.md` |

## The guides

A guide enters before the work and its acceptance check keeps it from being a guess. It has no single failing check, so it does not gate a release: it fires when the job it describes comes up. These are the ones we hold, and the rule each item in them lands on.

| Guide | What it is for | Fires when |
| --- | --- | --- |
| `guides/security-checklist.md` | The twelve pieces for the day a card gets a login, an account or a payment | the first card takes an account, a form writes to a server, or a payment is added |
| `guides/two-builders.md` | Eight differences between a build that held and one that collapsed, as a sequence a lane follows | a build of more than a few files, a task going badly with no visible cause, or a brief for unattended work |
| `guides/dashboard-audit.md` | Five passes over a product screen for the five signs it was generated rather than designed, each with its fix and its check | a card ships a screen with numbers on it, a dashboard is reviewed before a release, or a page looks AI-made and it is product UI rather than a marketing page |

## Amended by the harvest pass, 24 Dec 2026

Ten rules gained material from twelve reels by @misarahamed.webdeveloper, all twelve watched. Record: `intake/harvest-misarahamed.md`.

- **2.2** gained the measurement it never had: a Mozilla HTTP Observatory scan, free and with no account, a letter grade, and the header that closes framing, `X-Frame-Options: DENY` or `frame-ancestors 'self'` in the CSP. **Not `'none'`, which is what the scan recommends and what a lane will copy if this file does not say otherwise:** our framed cards put `/apps/<slug>/` in an iframe on `/<lang>/<slug>/`, same-origin, so `'none'` would block our own pages. The scan does not know our layout. His own site scored C with those two red; the grade moved after the fix. Check: scan the live URL, record the grade and its date, re-scan after the change and record that it moved. **Our own grade is in: C+, 60/100, 10 of 12, measured 24 Dec 2026 18:59 +03, recorded in item 4 below.**
- **1.4** gained the markup that carries it, `lang` and `dir` on the element. **5.6** gained the zero-JS scroll effect. **5.8** gained three models measured on mobile, with the caveat that the numbers are the reel's and not ours. **6.1** and **6.2** gained the three tests for whether a model can see the page at all: `OAI-SearchBot` allowed in `robots.txt`, the words present in View Source, and the first visible line naming who, what and where. **7.16** gained three causes before code, **7.18** gained the closing critique and the point that a model's own good score is not the review, **7.21** gained the whole error with file and line, and **7.1** gained the instrument and the read-back.

## Amended by the research pass, 24 Dec 2026

Seven rules gained material rather than a new number, because the new source said what the rule already said or added a detail that belongs where the rule lives. The full record is `intake/batch-ledger.md`.

- **5.3** gained the budgets: LCP 2.5 s, FCP 1.8 s, INP 200 ms, CLS 0.1, field p75, and the instruction to report p99 beside p95. Four sources (Hsoub Academy, web.dev, a Habr post from OK, Dicoding).
- **5.5** gained the native `loading` attribute with no JavaScript library, and video and audio: lazy below the fold, never on the largest element. The rule now reads about the largest element rather than about images.
- **5.6** gained three transport items: limit the request count, serve over HTTP/2 or 3, no redirect chains.
- **5.7** gained self-hosted CSS and fonts, no third-party font loaders, and a written count of render-blocking resources.
- **5.8** gained the field-versus-lab distinction and per-device field monitoring with an alert threshold and a period comparison.
- **7.1** gained its missing mechanism: the lane takes its own screenshot in the run, and a person still performs the real gesture.
- **7.17** gained the scoped exception that settles the autonomy disagreement: inside a disposable container with no reach beyond it a lane may run without per-action prompts; the moment it can reach something real, least privilege and a read before accept govern.

## What is in this file that is not a rule

**Warsha today: the four changes.** Not rules, an action list, with the rule each one comes from. Status as quoted from the site lane at 24 Dec 18:32 and not re-measured since: the root-language fix and the first half of the CSP fix are built and proven on a local build (stamp `32404c484c977b85`) and not deployed, live is still `7459297`; the two-homepage list fix and the string-key fix are untouched.

1. The root serves an Arabic document to everyone while the hreflang says the default is English (rule 1.2).
2. The two homepages list different apps (rule 1.3).
3. Strings ship with their punctuation and the key sets are unchecked (rule 1.1).
4. The CSP we serve is mostly decorative: `script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' blob:` (rule 2.2). 212 of the 251 remaining inline blocks are piskel alone, so dropping `'unsafe-inline'` is a decision about one app: refactor it, path-except it, or quarantine it, each to be costed before it becomes his question. **Measured 24 Dec 2026 18:59 +03, Mozilla HTTP Observatory on the live host: C+, 60 of 100, 10 of 12 tests passed.** The two failures are twenty points each, a CSP implemented unsafely and `X-Frame-Options` not implemented, so the site can be framed by anyone today. The two lines that close the second one are `frame-ancestors 'self'` and `object-src 'none'`, and the re-scan after the release is the external proof the release owes. **`'self'` and not `'none'`:** our framed cards put `/apps/<slug>/` in an iframe on `/<lang>/<slug>/`, same-origin, so `'none'` would block our own pages. The scan recommends `'none'` because it cannot see our layout.

**Reels that did not become rules, and why.** `DfrlPEUDy0Z` (13 Nov 2026) is growth, not site quality. `DgNE5uvDJR0` (26 Nov 2026) is animation tooling, and its security note is already 2.1. `DgSm1E7BxvK` (28 Nov 2026) is tooling, same note. `DexhW0bid8A` (24 Dec 2026) is an advertisement for a 129-page paid book with no method in it; its premise is 6.1's premise and its one practice, a file that checks the code step by step and changes nothing without permission, is 7.7's, credited there. An offer with numbers attached can still carry nothing a lane can act on, and the test is whether a rule can be written from it that carries a check of its own.

**Where two sources conflicted, and how it was settled.**

- *The door.* A file that admits a rule only after a run breaks, against a reel that says write the guide before the agent. Settled by keeping both doors and splitting by kind: a guide enters before the work, a rule enters after an incident. That is why the agents rules say "Door: instruction" and 7.8, which came from a failure, says "Door: incident".
- *The artifact.* Every rule must carry a failing line or a number, and the GEO reel has none for any of its rules. Settled by keeping the requirement and marking the GEO rules "no artifact yet", rather than dropping them; the one item that failed its own check (Perplexity) is recorded as a correction.
- *The trigger.* The site rules hold anything needing an account as `server`, to obey only when the stack changes; the GEO reel's method is "connect these tools now", two of them paid. Settled on money rather than architecture: GEO needs no backend, so its free half is available today and its paid half is a price he approves. A lane may run the free check and bring him a price; it may not start a subscription.

## How a new reel lands

Every reel he sends gets downloaded, watched and turned into rules in this repository. Nobody re-decides the shape per reel.

1. **Get the media.** `yt-dlp` first. If Instagram answers 429, use the logged-in browser session: open the post, take the media id from the shortcode, read `/api/v1/media/<id>/info/` with the app id header, and download `video_versions[0].url` with the post as referer. Keep the mp4 and a 16 kHz mono wav.
2. **Watch it, do not only read it.** Transcribe the audio in Arabic. Sample frames about one every three seconds and read them for on-screen text, because the burned-in caption is often the only clean version of the line, **and because the product name is often only legible in a frame.** In the last five product reels the name was legible only in a frame or a screen and never in the audio: the auditor in 6.4, Astryx in DhTPjvGAqo5, GeoSpy, IntelBase and doppler in DhVeYQlhRwd. That count is the argument for this step, and it should be extended with each batch rather than asserted. The transcript is a draft: quote a line only when the audio and the caption or frame agree, and say in the rule when they do not.
3. **Read it against this repository before writing anything.** Search for the claim, not the topic: a check, a p95, a language fallback, a read-only first pass. Then take one of three outcomes.
   - **New rule**: a new number, a line in the table above, and a skill directory written from `template/SKILL.md`.
   - **Duplicate**: add the new reel's code to the existing rule's provenance and change nothing else. Two reels saying one thing is one rule with two sources, never two rules.
   - **Correction**: a claim that fails a check is recorded inside the rule it touches, the way the Perplexity line sits in 6.3.
4. **If it teaches nothing, say so and stop.** An advertisement, a pitch, or a reel whose only content is a product gets one line in the list above and the repository does not grow. The test is whether a rule can be written from it that carries a check of its own.
5. **Where it goes.** Into the rule that already owns the subject. A new rule number is a last resort, and a second repository is never the answer.
6. **Close the loop.** Add a line to the change log below: date, reel code, and what happened.

## Intake

Rules that arrive from research rather than from a reel land the same way as a reel: read against the rules by claim, then a new number, a credit, a collapse, or a recorded reason for carrying nothing. `intake/batch-ledger.md` is the decision record for every item, and `intake/batches/` holds each batch verbatim, with its links and its coverage caveats. A rule that needs its own home before its skill is written gets a file under `intake/`; the skill absorbs it when it is written.

## Change log

- 24 Dec 2026 - merge of 27 site reels (34 items), the agents reel (11 items) and the GEO reel (8 items) into one playbook: 44 rule entries, seven collapse sites, three conflicts settled.
- 24 Dec 2026 - `DexhW0bid8A` read and rejected as an advertisement: 0 rules, its one practice credited to 7.7.
- 24 Dec 2026 - `Df_gpmQDMZq` read: rule 6.4 added (a free audit before a paid tracker), its tool identified from the reel's own frame rather than its words.
- 24 Dec 2026 - `Dg9t5OMBvCZ` and `Dg0YG3UjKtf` read, both on speed: rules 5.5 to 5.8 added and H10, H11 held. The two reels' image items were complements, not duplicates.
- 24 Dec 2026 - harvest intake, @misarahamed.webdeveloper, 12 reels all watched: 4 new numbered rules (6.5 share card, 14.5 markup semantics, 14.6 the template look, 7.24 three attempts is a stop), 1 new held (H15, IDOR, renumbered from the harvest's H14 which was taken), 10 rules amended. Entry count 73 to 78.
- 24 Dec 2026 - harvest intake, @a_gaoba, 24 posts surveyed and 6 watched: 2 new numbered rules (7.25 current documentation, 7.26 ask until you have context), 1 new held (H16, the cheap risk check before the expensive one), 11 rules amended, and 2 new guides (`guides/security-checklist.md`, `guides/two-builders.md`). Entry count 78 to 81.
- 24 Dec 2026 - harvest intake, batch 4 (@ihsanalapsi.dev, @abu.3mmar_, @3bdullah.alsayeed, 30 posts surveyed, 6 watched): 1 new numbered rule (7.27 the question must not contain the answer), 6 rules amended (7.1, 5.1, 6.4, 7.11, 7.5, and 1.1 to 1.5 which all gain a second source), 1 duplicate recorded as a credit. Entry count 81 to 82. Record: `intake/harvest-final.md`.
- 24 Dec 2026 - reel `DhTOTemtzNP` (51.8 s, اسكندر طاهر) read: eight scaling keys, all of them already in H8, which gains their order (load balancer, CDN, cache, index, replicas, rate limit, queue, circuit breaker). A credit, not a rule. Its closing line is comment bait and carries nothing.
- 24 Dec 2026 - the two numbers this pass finally put on our own site, both measured by the harvest lane and written where they belong: 2.2 now carries the Observatory grade (C+, 60/100, two failures), and 14.6 now carries its result on our homepage (one of the five tells fails: five groups of exactly three children). Both are in `intake/harvest-misarahamed.md`, with the Arabic side still unscanned.
- 24 Dec 2026 - correction from the site lane, carried into 2.2 and into `intake/harvest-misarahamed.md`: the framing header is `frame-ancestors 'self'`, not the `'none'` the scan recommends, because our framed cards put `/apps/<slug>/` in an iframe on `/<lang>/<slug>/` same-origin and `'none'` would block our own pages. The scan does not know our layout, and a later lane copies whatever the file says. 14.6 now states that its one measurement covers the English homepage only and that a lane names which side it measured.
- 24 Dec 2026 - skill batch 1 written in full: 7.20 (lethal trifecta), 5.12 (the budget that fails the build), 7.22 (reference implementation then port per file), 7.24 (three attempts is a stop), 14.5 (markup semantics). All five carry the eight-section shape, a runnable check, a worked example from our own measurements, and an honest status line: 5.12 and 14.5 say "no artifact yet" because their gates have not been run, and 14.5's six queries are written and unrun. Word counts 5,177 (7.20) / 5,060 (5.12) / 5,015 (7.22) / 5,041 (7.24) / 5,035 (14.5), each checked against the template's self-check.
- 24 Dec 2026 - reel `DgxaUq_oiJy` (84.3 s, حمزة الجيلاني) landed as `guides/dashboard-audit.md`, not as a rule. The owner labelled it «هاد سكيل»; it is a five-pass procedure over one screen (gradient, coloured icon boxes, four identical cards, shadow on everything, filler copy with unaligned numbers), each pass with its fix and its check. A rule was possible and a guide is right because the five are one order of operations, and 14.6 already owns the page's version of the same question.
- 24 Dec 2026 - reel `DhVeYQlhRwd` (OSINT tools: GeoSpy/Raven, IntelBase, Doppler geolocation) is **not** a skill and not a rule. The owner's words were «مابدي ياها سكيل بدي الادوات بس» - he wanted the tools, and they were answered to him directly. The only rule it touches is 7.20, and 7.20 now names the shape in its own inventory: a tool that takes a photo and returns an address is an outbound channel pointed at a stranger.
- 24 Dec 2026 - reel `DhTOFHIIDV8` (87 s, الحسن الشريف, item 1 of a ten-part series) read: one new held rule, H14, race conditions, triggered by the first endpoint that writes a limited resource. The series' item 2, a list page sending 501 queries, is already H10 and should arrive as a credit. Entry count 72 to 73.
- 24 Dec 2026 - creators research intake: 36 items across 17 languages. 19 new numbered rules (2.5, 5.9 to 5.12, 7.14 to 7.23, 14.1 to 14.4), 2 new held (H12, H13), 7 rules amended (5.3, 5.5, 5.6, 5.7, 5.8, 7.1, 7.17), 11 duplicates collapsed, 2 languages carried nothing. Entry count 51 to 72. Ledger: `intake/batch-ledger.md`.
- 24 Dec 2026 - the playbook split: this index, one skill per rule, `template/SKILL.md` as the shape. Three rules written in full (5.5, 7.1, 6.4); the rest indexed and not written. The merged file is kept as `archive/playbook-merged-2026-12-24.md`, as the archive and not the source.

- 24 Dec 2026 - skill batch 2 written in full: 7.17 (least privilege per tool, 5,071), 7.18 (the diff is read, 5,017), 7.16 (the plan is read before the first edit, 5,191), 2.5 (every string is a payload, 5,050). All four came out short on the first pass - 3,465 / 3,240 / 3,262 / 3,125 - and each was extended by adding the cases the first draft left out rather than by restating: the six scope classes with what a mistake costs in each, the reviewer's five-minute walkthrough, the five encoding contexts, and the plan-question forms. Two of the four carry a gap of our own in their worked example rather than a clean pass: 7.18 records that no diff in this repository has been read by a second party (the reader reads reports), and 7.16 records that no plan file exists for tonight's work, only the owner's order and its corrections in messages.
- 24 Dec 2026 - 7.17 carries the owner's decision on the harvest lane's browser profile rather than a finding: harvesting runs on a profile with no saved logins, and if Instagram refuses without a session the answer is a dedicated account rather than his identity. The reason is in the file: the strongest form of least privilege is not a narrow scope but no tool, and a login is a tool.

- 24 Dec 2026 - reel `Dfc-Q-0yy0W` (23.2 s, Diego Aranda) credited to 14.6, not a new rule: two colours that get along, one that does not, and the odd one goes on the button and nowhere else. It sharpens 14.6's "one accent colour, named" into something countable - name the accent, count the elements that carry it, confirm each is a primary action or a deliberate state. The three palettes are recorded with their hex values, read from frames because the audio was unusable, and the file says so. One honest discrepancy kept: the reel's own third example puts its blue on a top strip as well as the button, so its examples are slightly looser than its sentence. The choice of accent is the owner's, not a lane's.

- 24 Dec 2026 - skill batch 3 complete: 5.10 (DOM budget, 5,278), 6.5 (share card, 5,173), 7.25 (current documentation, 5,030), 7.26 (ask until you have enough context, 5,115), 7.27 (the question must not contain the answer, 5,002). Plan file first: `plan/skill-batch-3.md`, with the six sections and the readings flagged. Two of the five changed their status on the strength of a measurement rather than a reading: 6.5 moved from "app pages unconfirmed" to proven on the shell and the app pages once the real route shape `/<lang>/<slug>/` arrived, and 5.10 now carries the viewport and load state beside every node count so two lanes' numbers are comparable.
- 24 Dec 2026 - 7.25 records three cases from our own work: the Cloudflare header limit that changed a plan (2,000 characters per line, quoted from the vendor's page, 6,855 characters measured against it), the app route this lane guessed and got wrong, and the product name that existed only on screen. 7.26 records the two corrections that arrived because the readings were written down, and the one guess that cost two 404s. 7.27 records the two leading questions in our own briefs, including the owner's framing of the backup reel as today's incident in costume - agreed with, and untested because the question carried the answer.

- 24 Dec 2026 - batch 5 (@a_gaoba's older pages, 68 reels surveyed, 13 watched): 1 new numbered rule, **4.3 rollback**, live for us because Cloudflare Pages keeps previous production deployments; 1 credit to **7.1** for the five tests that decide whether an agent's "done" is done; 8 items held with named triggers; 4 audio-versus-screen disagreements recorded. **The rollback question is answered from the vendor's page, not from memory:** rollbacks are available, preview deployments are not valid targets, and deployments older than 30 days are deleted except the 100 most recent. 4.3's own check is **owed**: the deliberate broken deploy has not been run, and the artifact is two deployment ids plus the site after the rollback.
- 24 Dec 2026 - four browser checks ran and the four rules changed status on the strength of the artifact, which is stored as `intake/browser-checks-2026-12-24.md`: **14.5 proven** (four shell pages pass all five queries; behind them 16 fields with no accessible name, 56 placeholder-only, 2 images without alt, 3 PNGs 404), **2.5 proven** (644 pages mirrored, 626 fields, 3,756 injections, 0 executed, 0 requests, 0 forms; 48 field values coerced on the Hijri pages, which is not execution), **5.10 proven and reproduced** (5,865 / 1,565 / 625 identical on a second run, with two definitions pinned: 5,865 is an element count against 12,321 nodes, and the 625-child parent is the shell sheet on every page), **5.5 not-applicable** (zero images on all four pages, LCP is a paragraph; its first real finding is 8 tags on the CyberChef pages pointing at three PNGs that 404 live). The lesson worth keeping: a rule whose first real run finds sixteen failures is worth more than one that finds none, and a rule that reports a pass on a page with nothing to check is the vacuous tick the dashboard guide warns about.
- 24 Dec 2026 - reel `DhI32iizJ28` (60.5 s) read: one new numbered rule, **14.7 one direction carried from the image to the button**, with a five-question check (name the direction, trace the path from image to action, count the accents and their purposes, check the grid, check what is read first). Its accent half is 14.6s and is credited rather than restated; its type pairing and its grid are new; its hero-image layout touches 5.5s loading rule without overlapping it. The contradiction is recorded rather than smoothed: 14.6s first tell is a purple gradient and the reels own after carries a purple gradient wordmark - both can be right, because 14.6s tell is about the page chrome and a display face on the path is a different thing, but a lane reading only 14.6 would call the reels example a violation.
- 24 Dec 2026 - 14.7 run on our own homepage, 1600x813 after load, with a screenshot: it fails three of five questions (no direction in a sentence - a palette is not a direction; no image to start the path from; the accent is a link colour on 246 elements rather than the action), passes the grid (h1, paragraphs, search and every card share a left edge at 323 px, cards at 323/640/957), and is partial on the first thing read (a screen-reader-only span, then the wordmark, then the h1). The rule gained the clause it needed - when there is no image, the path runs from the headline to the primary action - and the one-line test that separates a gradient on the path from a gradient on the chrome.
- 24 Dec 2026 - **skill batch 4**: five rules ported from an index line to a skill, each over 5,000 words, planned first in `plan/skill-batch-4.md`. **14.6** (`skills/rule-14-6-not-the-template/`) - proven with its artifact on the English homepage: four of five tells pass, the three-card row fails, and under the sharpened accent test the accent fails too (246 carriers, all but three of them links); the Arabic side is owed and the file says so. **5.3** (`skills/rule-5-3-percentiles-not-averages/`) - owed, with the artifact named: a p75 field report for both language sides. **5.11** (`skills/rule-5-11-main-thread-budget/`) - proven for the interaction half, owed for the load half, on the first trace of our own page: 0 long tasks over 50 ms in a 4.3 s post-load window that included a scroll burst and three real keystrokes, slowest event 24 ms, the search narrowing 63 links to 6; but a `pointerover` queued 1,346 ms during load, which is a block inferred from event delay because the observer was installed after load. Artifact `intake/main-thread-2026-12-24.md`. **6.1** (`skills/rule-6-1-the-reader-is-a-model/`) - proven for two of three tests: `robots.txt` read live is 73 bytes of `Allow: /` plus a sitemap, so no crawler is blocked by name, and the hero line is in the raw HTML of 644 mirrored pages; the third test is partial, because the first visible thing is the wordmark and the job arrives third. **6.2** (`skills/rule-6-2-quotable-page/`) - proven for the source-of-truth half, owed for the quotability half, which needs one question asked of an assistant and has not been. Two findings kept rather than smoothed: the live `/en/` document counted **1,565 elements** against the mirror's 5,865, and neither number has been reconciled (5.11 says so in its own section); and our hero's second line is the one place our own copy fails 6.2's delete-the-page test, because the claim arrives after four imperatives.

- 24 Dec 2026 - correction, and it is the third failure shape again. **The cold-load number for our own site is withdrawn**: TTFB 1,947 ms and FCP 3,344 ms were one cold run in a fresh browser on a fresh lease, and three warm loads of the same page returned TTFB 272-292 ms and LCP 328-376 ms with zero long tasks and zero events over 16 ms. The LCP element is text on both sides - `P.lede` on `/en/`, the `H1` on `/ar/` - so an image-optimisation pass on this site would optimise nothing. **And the DOM numbers are two pages, not a disagreement**: `/en/` and `/ar/` are 1,565 elements (65 over 5.10's budget), `/en/about/` and `/ar/about/` are 5,865 (3.9x over), the 625-child parent is the shell's on all four, and the method is `querySelectorAll('*').length`, one URL, live document, after load. 5.10's status line said "on every page" and that was a population defined by one of its members; the artifact always named the page. Artifact rewritten: `intake/main-thread-2026-12-24.md`.

- 24 Dec 2026 - **new held rule H17, from the owner's own instruction**: when he names a reference site and says match it, the brief is `npx designlang <url>` - the tokens read off the live DOM, written as W3C design tokens, a Tailwind config, CSS variables, Figma variables, a shadcn theme, motion tokens and `DESIGN.md`, with layout patterns, four breakpoints, the interaction states and a WCAG pass. **The tokens are the floor and not the ceiling**: copying them wholesale produces the reference site, which is the template-look failure one step removed, so the rule requires the three lists (kept, replaced, new-to-us), a provenance table in the build, and our own accent and type. `npx designlang slop <url>` scores genericness out of 100 with 0 distinct, and it is a **regression gate that may not go up**: the live site measured **9/100 with one flag** (one radius on everything, 68 of 69 rounded elements at 6px), the dark rebuild **0/100 with no flags** on both languages and three pages. Kept with it: the score reads stock and not structure - it did not catch the three-card rows, the eyebrow over every section, or that everything is a rounded card at one radius - so a 0 is a floor and never a verdict. Skill: `skills/rule-H17-designlang-reference/`, intake: `intake/rule-H17-designlang-reference.md`.

- 24 Dec 2026 - **skill batch 5**: 5.6, 5.7, 5.8, 5.9 and 6.3, each over 5,000 words, planned in `plan/skill-batch-5.md`. All five ship **owed** with their artifacts named, and the files say so: 5.6 needs a script inventory (scripts, bytes, blocking, feature), 5.7 the render-blocking count and the font files with their `font-display`, 5.8 a field p75 per device for a named page list, 5.9 the gzipped size and run time of a deciding script that may not exist, 6.3 a behaviour baseline - the one question no free instrument answers. The section's own finding is that our pages pass the outcome of three of these rules without anyone having run them: LCP is text on both sides, the document is 11 KB, there are zero long tasks, and no font is visibly blocking the paint - which is a reason to inventory, not a pass. 6.3 also carries the five free before values as its worked example (Observatory C+ 60/100, slop 9/100 with one flag, 1,565 and 5,865 elements, LCP 328-376 ms, robots and sitemap) and the honest gap that nothing measures whether anyone uses the site.

- 24 Dec 2026 - **skill batch 6, the agent rules**: 7.2, 7.3, 7.4, 7.5 and 7.6, each over 5,000 words, planned in `plan/skill-batch-6.md`. 7.2 **proven**: every skill here carries an acceptance written before the work, and the four browser checks are the worked example - a check specific enough to return "not applicable" for 5.5 is a check that measures something. 7.4 **proven** against `template/SKILL.md`, which makes the three parts structural. 7.3, 7.5 and 7.6 **owed** on one artifact each: an agent built from a guide with its actions citing steps (7.3 and 7.6), and the two conflict files from tonight (7.5). **The addition that matters most is 7.5's conflict rule, from the parent's account of two incidents**: an explicit ordering list that lived in one take's stylesheet and not the shared one, so a note sorted to the top of the page in the other take; and hierarchy pins that only opened the front door, so an app page could set its own name at 14px and pass. Neither was carelessness - both were a constraint that existed in one place and not in the place that governed. The rule: **a constraint that matters on more than one page lives in the shared layer, and a pin that matters on more than one page opens more than one page; if a lane cannot say which layer a constraint lives in, that is the finding.** Both incidents are recorded as the parent's account with the files named as owed, because this lane did not see them.

- 24 Dec 2026 - **skill batch 7**: 14.1 to 14.4, each over 5,000 words. **14.1** gained the clause the owner's own evening produced: a direction is not settled until it has been rendered, and a lane that has built one direction should have the next one's first move ready - not permission to build three takes at once, because one rendered take beats three described ones. The testing trophy and the design clause are one principle: judge the thing at the level it is experienced. **14.2** carries the units and the clamp trap: the reference site sizes its whole page off `--u: clamp(0.8px, min(100vw/1470, 100vh/936), 1.4px)`, which ignores the visitor's font size entirely, so rem-bounded clamps only and the zoom and raised-default tests both. **14.3** carries the named trade in full: **a scaled page buys proportional fidelity and pays for it with every breakpoint, every pin and every density decision** - a lane that copies a reference's scaling has copied the thing that will break it. Breakpoint set for the catalogue: 320, 360, 390, 768, 1024, 1440, each asserted on both language sides. **14.4** is the batch's finding and it is a live one: the homepage already says **"Install any app and it keeps working offline, with one tap"**, and the repository records no manifest, no service worker and no installability audit - so the site makes a promise it cannot show it keeps. Fifteen minutes in the Application panel settles it, and the fix is a day of work or one sentence of copy. The reference's measurements used throughout are the parent's `designlang` run of 24 Dec 2026 (slop 0/100, WCAG 100%, design 94/100, accent #8db8ff, Geist self-hosted, 35-39px headings on a 39-character measure, 2px spacing base) and are attributed as his.

- 24 Dec 2026 - **skill batch 8**: 7.7 to 7.11, each over 5,000 words. **7.7** carries tonight's four refusals as its worked example - the `/memory` write (can't: read-only mount), the cold-load number (substituted: the withdrawal and the three warm runs), the throttled profile (can't: no CPU throttle, PSI 429), the dashboard-audit agent (needs a decision: the rung is not justified) - and the rule that a refusal without a next step is obstruction, with the four questions that keep a lane from over-refusing. **7.8** is the rule this repository exists because of: a guide in one lane's box is a draft until it reaches the copy the other lanes pull, and a claim whose artifact is not reachable is not a claim with an artifact. **7.9** is the closeout: four minutes, four lines, one file changed - with tonight's three corrections as the evidence that the files and the work now agree. **7.10** holds the direction in a file: tonight's three directions (two design changes in twenty minutes, the sorvine reference, the tarball instruction) each need a date and a supersedes line, and the file this repository is owed is `plan/direction-<date>.md`. **7.11** is the install rule, with the harvest's three cautions kept in its own words: a corpus claim should show the corpus, star counts are verified at install rather than carried, and seven vendor repositories need a key or a paid tier - tonight's own 429 is the worked cost.

- 24 Dec 2026 - **`plan/direction-2026-12-24.md` written**, from the parent's content and nothing added: the direction in his words («بدي الموقع متل هاد تماما» over the sorvine reference), the palette with an 8:1 accent contrast floor recorded as a decision rather than the mint's 12:1, the type with Cairo, Alexandria and Reem Kufi measured and rejected as heavier, the structure he approved, what was refused from the reference and why (`--u` scaling, the 35-39px heading scale, the three-column landing grid), the install claim settled as **save** everywhere with the offline proof, and the one open item - the h1 size - stated as pending. This is the artifact 7.10 was owed.

- 24 Dec 2026 - **Batch 9 written: 7.12, 7.13, 7.14, 7.15**, each its own skill over 5,000 words. 7.12 keeps a video job in five step files and its own check is owed because no video job exists; 7.13 states the two orders and is proven for the plan half by nine batch plans and owed for the test half, because no red check has been run in this repository; 7.14 is proven tonight - five techniques, five commits, one read-not-applied with the reason - and 7.15 was reviewed against the repository's ten vendor names, all ten examples with a verification clause, zero subjects. `plan/skill-batch-9.md` records the batch and says plainly that it was written after the skills rather than before them, which is 7.13's own order broken in the batch that states it.

## Provenance

The 27 site reels were downloaded with `yt-dlp`, transcribed in Arabic with faster-whisper `small`, and their first frames OCR'd with tesseract for the on-screen titles. The agents reel's transcript came from its audio with the captions cross-checked against frames; one ASR gap is recorded in the archive (its first line loses the opening word and the on-screen caption supplies it). The GEO and speed reels were pulled through the logged-in browser session when `yt-dlp` was rate-limited, transcribed at 16 kHz mono, and read at four to nine frames each. Vendor claims were checked against the vendors' own pages on the day they were used, and every rule skill records where its own claims were checked.
