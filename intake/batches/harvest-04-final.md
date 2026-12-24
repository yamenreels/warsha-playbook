# Harvest batch 4 — @ihsanalapsi.dev, @abu.3mmar_, @3bdullah.alsayeed

Last batch. Twelve posts surveyed for ihsanalapsi.dev and twelve for abu.3mmar_, twelve newer posts for 3bdullah.alsayeed; two watched from each account, six in all. Same method: yt-dlp, 16 kHz mono audio transcribed, six frames read, and a line is the reel's only where the audio and the on-screen text or caption agree.

---

## 19. DhSyeL2hkHF — 23 Dec 2026 — the horse that was not doing arithmetic

**Says.** In 1904 a horse in Germany was believed to do sums. Asked 3 + 2 he tapped five times. A researcher showed him a card with the number 3: with his owner watching, he tapped three times; with the owner unable to see the card, he tapped nine. He was not calculating. He was watching his owner's head, which made a small movement when the count reached the right number. The reel's turn to us: you can hand an AI the answer the same way — state your opinion inside the question and it agrees with you, even when you are wrong. So ask first and keep your opinion for last.

**Scope.** `agents`.

**Outcome: new rule, section 7.** Nothing in the index owns it, and it has a check a lane can fail: **the question does not contain the answer you expect.**

**Check.** The prompt as sent is in the record and carries no verdict, no "right?" and no candidate answer. Where a lane has a view, the view is written after the answer, not inside the question. A question that names a conclusion is rewritten before it is sent. This is the cheapest rule in the whole harvest and the one most likely to be broken by every lane we run, including this one: my own briefs to the playbook owner have carried the shape of the answer.

---

## 20. DhRIBZkBYWf — 22 Dec 2026 — the night a confident system was wrong

**Says.** September 1983, after midnight, a duty officer at a secret facility near Moscow watched a system that tracked American missiles from space report one launch, then four more, marked as confirmed, with his orders being to report immediately and the response possibly being war. He asked himself who starts a war with five missiles when he has a thousand, called it a false alarm, and waited twenty-three minutes. Nothing came. Sunlight on high cloud had been read as launches. The system was confident and wrong. The reel's line to us: when an AI answers with confidence, ask it how it knew.

**Scope.** `both`.

**Outcome: credit to 7.1.** 7.1 says a claim carries its artifact. This is the reason the rule exists, in one incident, and it supplies the question the check should ask: not "are you sure" but "how did you know".

**Check.** Unchanged from 7.1, with one addition worth writing in: any answer confident enough to change an action states its basis, and a basis that turns out to be a plausible story rather than a source is a failed artifact.

---

## 21. DhPMvKhTijA — 22 Dec 2026 — the text that reads as machine-written

**Says.** The model writes for millions of people, so its style is recognisable. Two steps: send it to the encyclopaedia's own page on the signs of AI writing and have it work through the patterns that give text away; then have it turn that list, plus your own voice, into a skill, so every draft it writes goes back through those patterns and drops them automatically.

**Scope.** `agents`, with a `site` edge because the same text ends up in hero copy and app descriptions.

**Outcome: credit to 7.5, and a marker for the copy rule from batch 1 item 5.** 7.5 (a skill is the same guide, loaded on demand) is exactly the mechanism, and the design rule's copy check gains a method for arriving at a voice that is not the model's default.

**Check.** For 7.5, unchanged: the guide exists, is loaded on demand, and its acceptance check is written. What this adds is that the tells list has a source (the encyclopaedia page, with its date) rather than being the model's opinion of itself.

**Caveat.** The reel's own claim that this makes the writing undetectable is not something I would repeat. The check is that the tells are absent from our drafts, not that a detector passes them.

---

## 22. Dg9Wb-fozcz — 15 Dec 2026 — a free security auditor, and what it found

**Says.** A free skill turns the coding agent into a security auditor that scans a project. He built a deliberately vulnerable booking app, ran it, and got a report of eight issues in under five minutes — customer data exposure, sign-in problems — including ones he had not noticed.

**Scope.** `both`.

**Outcome: credit to 6.4 and 7.11.** 6.4 says audit with a free open-source tool before buying a tracker or rewriting a page, and this is a second free instrument on the security side, which is where our own grade is worst (C+ today). 7.11 governs installing it: read the repo, the licence and the stars at install, not from the reel.

**Check.** For 6.4: the report is kept with its date and the tool's name and version; the findings are quoted in the tool's own order; one is fixed and re-run. The reel's "eight issues in five minutes" is his test on a deliberately broken app and is not evidence of what it finds on a real site, so the rule must not carry that number as ours.

---

## 23. DgnAGkZh4tG — 6 Dec 2026 — a backup on the same server is not a backup

**Says.** If the server dies, the database goes with it, and most people's backup sits on that server. The 3-2-1 rule in six steps: dump without stopping the site for a second, with routines and triggers included; compress it; keep it on the host and not inside the container, because deleting the container leaves a healthy backup behind; keep the last ten only so the disk never fills; run it nightly; and the strongest step last — copy it off the machine entirely, to cloud storage, and if the upload fails the script fails loudly while the local copy stays. Before every deploy, another backup. And the line that matters: a backup you have never restored is not a backup, so test a restore every month.

**Scope.** `site` for the repository, `server` for the data.

**Outcome: credit to 5.1, with the restore test as its missing check.** 5.1 already says a backup on the same machine is not a backup and names 3-2-1. What it lacks is the step that makes it true: the restore is tested, and the failure of the offsite copy is loud.

**Check.** A restore has been performed and its date recorded; the offsite copy exists on a different provider from the machine; the job fails loudly rather than silently; the retention count is written down.

**Why this one matters today.** Our own playbook lived in one directory that did not survive a restart, and it was recovered from a transcript rather than from a backup. That is the same failure this reel describes, with a repository instead of a database, and it is the worked example the rule should carry: the copy that survives is the copy that was restored from.

---

## 24. DhVJ4CBkXj4 — 3 Nov 2026 — the site that wins a customer in France

**Says.** Every button is in Arabic and the new customer is French. The big mistake is writing the words into the code, so every new language means walking the whole codebase. The right shape: one file per language, with a stable key per string, and the code knows only the key. Which language? The account setting first, then the browser's language from the request, then English as the fallback. Names that come from the database do not go in the language file — they get a translations table with the record, the language and the name in that language. And do not forget Arabic reads right to left, and dates, numbers and currency are written differently per country.

**Scope.** `site`.

**Outcome: duplicate, and a good one.** This reel is 1.1, 1.2, 1.3, 1.4 and 1.5 in one pass, in the same order, with the same fallback to English. Nothing new. It should be added to the provenance of all five as a second source, because a reel that independently states five of our rules in the same sequence is evidence the rules are not one person's phrasing.

**Check.** Unchanged for all five. Worth noting that the reel's own check is the last line — change the language and the code changes zero lines — which is 1.1's check stated from the other side.

---

## The other thirty posts

- **ihsanalapsi.dev** (12 surveyed, 2 watched): the account has moved to AI video and motion work. Nine of the twelve are motion demos — camera moves, transitions, a video made from a single prompt — and carry no rule a lane building a site could act on. The one worth a note is a Gemini-and-Colab reel whose point is that a paid subscription sitting unused is money already spent; that is a cost observation, not a rule, and it belongs to the money side rather than here. This account is no longer a site source; the SEO reel he sent earlier is now the exception.
- **abu.3mmar_** (12 surveyed, 2 watched): half the account is affiliate content for AI tools, and several posts are outright ads. The two watched were the only two that carried a practice. Of the rest, one is a Claude-built sales app, one compares a free model against a paid one, one is a video-generation model, one a personal assistant, one a money-tracking app and one an n8n assistant. Tool reviews, no check of their own.
- **3bdullah.alsayeed** (12 newer posts surveyed, 2 watched): the twelve are engineering concepts, mostly server-side, and most are already held: circuit breaker, domain-driven design, biometrics, Apple Pay, the six systems behind a pay button, canary and blue-green deploys, force logout, Docker. The Stripe one is the same subject as H5 and needs no second entry. The two that apply to us today are the backup reel (item 23) and the multi-language reel (item 24), and both are watched. He posts in English and Arabic on the same account, dated 24 Nov to 24 Dec, so the grid is the newest of the five.
