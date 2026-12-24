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
| 3.1 | Deletion is blocked at the tool, not by asking nicely | `server` | not written |
| 3.2 | Every migration runs in a transaction | `server` | not written |
| 3.3 | The agent that writes queries gets a read-only user | `server` | not written |
| 3.4 | Anything that runs on production is measured with EXPLAIN ANALYZE first | `server` | not written |
| 4.1 | A deploy is only zero-downtime if the old thing still works while the new thing starts | `site` | not written |
| 4.2 | Backward-compatible before you cut over | `site` | not written |
| 5.1 | A backup on the same machine is not a backup. 3-2-1 | `sitefortherepo,serverfordata` | not written |
| 5.2 | Alerts that wake someone, not a dashboard nobody opens | `both` | not written |
| 5.3 | Report p95, never the average | `both` | not written |
| 5.4 | Break it before a user does | `siteforweight,serverforload` | not written |
| 5.5 | Images are the first cost: modern format, sized to where they render, and never lazy-load the one the visitor sees first | `site` | `skills/rule-5-5-images/SKILL.md` |
| 5.6 | Ship only the JavaScript the page uses, and never let it block the first paint | `site` | not written |
| 5.7 | Fonts swap, and a third-party embed loads when the visitor reaches it, not before | `site` | not written |
| 5.8 | Measure the visitor's device, not yours | `both` | not written |
| 6.1 | GEO is the same job as SEO with a different reader, and the reader is a model | `site` | not written |
| 6.2 | Write the page so an answer engine can quote it | `site` | not written |
| 6.3 | Track before you rewrite, and do not buy a tracker until the free check says you need one | `site` | not written |
| 6.4 | Audit with a free, open-source tool before you buy a tracker or rewrite a page | `site` | `skills/rule-6-4-audit-before-paying/SKILL.md` |
| 7.1 | A claim carries its artifact, not only the incident | `both` | `skills/rule-7-1-artifact/SKILL.md` |
| 7.2 | The acceptance check is written before the lane runs | `agents` | not written |
| 7.3 | Write the guide before you build the agent, and do not let the agent stand in for it | `agents` | not written |
| 7.4 | A guide has three parts: steps, examples, acceptance | `agents` | not written |
| 7.5 | A skill is the same guide, loaded on demand | `agents` | not written |
| 7.6 | The ladder is guide, then skill, then agent | `agents` | not written |
| 7.7 | The agent is the executor, and refusing is part of the job | `agents` | not written |
| 7.8 | A guide in one lane's box is a draft until it reaches the copy the other lanes pull | `agents` | not written |
| 7.9 | Closeout writes the steps back | `agents` | not written |
| 7.10 | Hold the direction in a file, not in a prompt | `both` | not written |
| 7.11 | Read a plugin's repo before you install it | `both` | not written |
| 7.12 | Five steps from one line to a video | `site` | not written |
| 7.13 | Plan first, test first | `both` | not written |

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

## What is in this file that is not a rule

**Warsha today: the four changes.** Not rules, an action list, with the rule each one comes from. Status as quoted from the site lane at 24 Dec 18:32 and not re-measured since: the root-language fix and the first half of the CSP fix are built and proven on a local build (stamp `32404c484c977b85`) and not deployed, live is still `7459297`; the two-homepage list fix and the string-key fix are untouched.

1. The root serves an Arabic document to everyone while the hreflang says the default is English (rule 1.2).
2. The two homepages list different apps (rule 1.3).
3. Strings ship with their punctuation and the key sets are unchecked (rule 1.1).
4. The CSP we serve is mostly decorative: `script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' blob:` (rule 2.2). 212 of the 251 remaining inline blocks are piskel alone, so dropping `'unsafe-inline'` is a decision about one app: refactor it, path-except it, or quarantine it, each to be costed before it becomes his question.

**Reels that did not become rules, and why.** `DfrlPEUDy0Z` (13 Nov 2026) is growth, not site quality. `DgNE5uvDJR0` (26 Nov 2026) is animation tooling, and its security note is already 2.1. `DgSm1E7BxvK` (28 Nov 2026) is tooling, same note. `DexhW0bid8A` (24 Dec 2026) is an advertisement for a 129-page paid book with no method in it; its premise is 6.1's premise and its one practice, a file that checks the code step by step and changes nothing without permission, is 7.7's, credited there. An offer with numbers attached can still carry nothing a lane can act on, and the test is whether a rule can be written from it that carries a check of its own.

**Where two sources conflicted, and how it was settled.**

- *The door.* A file that admits a rule only after a run breaks, against a reel that says write the guide before the agent. Settled by keeping both doors and splitting by kind: a guide enters before the work, a rule enters after an incident. That is why the agents rules say "Door: instruction" and 7.8, which came from a failure, says "Door: incident".
- *The artifact.* Every rule must carry a failing line or a number, and the GEO reel has none for any of its rules. Settled by keeping the requirement and marking the GEO rules "no artifact yet", rather than dropping them; the one item that failed its own check (Perplexity) is recorded as a correction.
- *The trigger.* The site rules hold anything needing an account as `server`, to obey only when the stack changes; the GEO reel's method is "connect these tools now", two of them paid. Settled on money rather than architecture: GEO needs no backend, so its free half is available today and its paid half is a price he approves. A lane may run the free check and bring him a price; it may not start a subscription.

## How a new reel lands

Every reel he sends gets downloaded, watched and turned into rules in this repository. Nobody re-decides the shape per reel.

1. **Get the media.** `yt-dlp` first. If Instagram answers 429, use the logged-in browser session: open the post, take the media id from the shortcode, read `/api/v1/media/<id>/info/` with the app id header, and download `video_versions[0].url` with the post as referer. Keep the mp4 and a 16 kHz mono wav.
2. **Watch it, do not only read it.** Transcribe the audio in Arabic. Sample frames about one every three seconds and read them for on-screen text, because the burned-in caption is often the only clean version of the line. The transcript is a draft: quote a line only when the audio and the caption or frame agree, and say in the rule when they do not.
3. **Read it against this repository before writing anything.** Search for the claim, not the topic: a check, a p95, a language fallback, a read-only first pass. Then take one of three outcomes.
   - **New rule**: a new number, a line in the table above, and a skill directory written from `template/SKILL.md`.
   - **Duplicate**: add the new reel's code to the existing rule's provenance and change nothing else. Two reels saying one thing is one rule with two sources, never two rules.
   - **Correction**: a claim that fails a check is recorded inside the rule it touches, the way the Perplexity line sits in 6.3.
4. **If it teaches nothing, say so and stop.** An advertisement, a pitch, or a reel whose only content is a product gets one line in the list above and the repository does not grow. The test is whether a rule can be written from it that carries a check of its own.
5. **Where it goes.** Into the rule that already owns the subject. A new rule number is a last resort, and a second repository is never the answer.
6. **Close the loop.** Add a line to the change log below: date, reel code, and what happened.

## Change log

- 24 Dec 2026 - merge of 27 site reels (34 items), the agents reel (11 items) and the GEO reel (8 items) into one playbook: 44 rule entries, seven collapse sites, three conflicts settled.
- 24 Dec 2026 - `DexhW0bid8A` read and rejected as an advertisement: 0 rules, its one practice credited to 7.7.
- 24 Dec 2026 - `Df_gpmQDMZq` read: rule 6.4 added (a free audit before a paid tracker), its tool identified from the reel's own frame rather than its words.
- 24 Dec 2026 - `Dg9t5OMBvCZ` and `Dg0YG3UjKtf` read, both on speed: rules 5.5 to 5.8 added and H10, H11 held. The two reels' image items were complements, not duplicates.
- 24 Dec 2026 - the playbook split: this index, one skill per rule, `template/SKILL.md` as the shape. Three rules written in full (5.5, 7.1, 6.4); the rest indexed and not written. The merged file is kept as `archive/playbook-merged-2026-12-24.md`, as the archive and not the source.

## Provenance

The 27 site reels were downloaded with `yt-dlp`, transcribed in Arabic with faster-whisper `small`, and their first frames OCR'd with tesseract for the on-screen titles. The agents reel's transcript came from its audio with the captions cross-checked against frames; one ASR gap is recorded in the archive (its first line loses the opening word and the on-screen caption supplies it). The GEO and speed reels were pulled through the logged-in browser session when `yt-dlp` was rate-limited, transcribed at 16 kHz mono, and read at four to nine frames each. Vendor claims were checked against the vendors' own pages on the day they were used, and every rule skill records where its own claims were checked.
