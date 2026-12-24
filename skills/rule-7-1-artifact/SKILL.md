---
name: rule-7-1-artifact
description: "Rule 7.1 of the Warsha playbook: a claim carries its artifact, not only the incident. Use when a lane reports a fix, a security result, a visual result, a performance number, a delivery or a coverage count, and when a reviewer is deciding whether to believe a close."
primary-agent-roles: [task_agent]
---

# Rule 7.1: a claim carries its artifact

**Scope:** [both]
**Door:** incident, confirmed by instruction (his, 24 Dec 2026)
**Status:** proven, four incidents deep.

This file is the rule, not a summary of it. A lane should be able to execute it, prove it executed it, and know when it may set it aside, without opening anything else.

## 1. The rule, stated so it can be broken

A load-bearing claim in a report carries the thing that proves it, of the same kind as the claim: a security claim carries the command and its output, a visual claim carries the image the lane actually looked at, a number carries its source and its sample, a delivery carries the destination and who can open it.

The test of the sentence is whether a stranger can take a close, find each load-bearing claim, and find its artifact without asking the lane anything. A close that fails that test has claims without artifacts, and the rule is broken by any of these:

1. "Verified", "tested", "works", "should be fine", "looks right", "all green", with no line, number, image or URL beside it.
2. A number with no unit, no source and no sample: "40 of 40", "much faster", "all pages", "zero violations".
3. A coverage claim whose count is not defined: a pin that counts where a check is written, presented as if it counted how many times it ran.
4. A visual claim made from a coordinate, a DOM state, an export success or a tool summary rather than from the pixels the lane looked at.
5. A delivery claim with no destination and no audience: "written", "delivered", "attached", when no other lane can open it.
6. A hash, a version or a stamp quoted from an earlier message rather than re-read from the file in this run.
7. A "nothing changed" claim with no diff, and a "nothing was sent" claim after typing into a live form.
8. A pin that was lowered to make a run pass, or a case that was deleted and a gate that stayed green.

The rule is **not** broken by a claim that says what it does not have: "the encoder path is proven on the build; the live canary has not run, so the deploy is unproven" is a claim with its gap named, and a named gap is an artifact of a kind. The rule is about claims that hide their gaps, not about claims that have none.

## 2. Why it exists

Three reels say it, from three directions, and the repository's own history says it louder than any of them.

- Reel `DhLjuNqPeIe`, 24 Dec 2026, 67.5 s, 1080x1920, the agents reel: «شو الخطوات، شو الأمثلة، وكيف بنعرف إن النتيجة صح» - the steps, the examples, and how we know the result is right. Its point is that a guide without the third part is a description of work, not a standard for it.
- Reel `DgAcYfPEvD0`, 21 Nov 2026, the security reel: «كلود بيحب يقول خلصة من غير ما يجرب ... اعمل ريفيو كامل، اختبر كل حاجة، وطلعلي تقرير» - Claude likes to say it is done without trying it; do a full review, test everything, give me a report.
- Reel `DfuKE6jgpy3`, 14 Nov 2026, the design reel: «كلود بيقول لك خلص وهو عمره ما شاف الموقع» - Claude says done without ever having seen the site.
- Door: incident, confirmed by instruction. The incidents are in section 5. His instruction on 24 Dec was to merge the agent rules into one file and keep them attributed, which is what made this rule's scope [both] rather than [agents] only: the same failure appears on the site side as a header count and on the agents side as a report.

What the rule protects: the reader's ability to stop checking. A close whose claims carry their artifacts can be accepted in one read. A close whose claims do not can only be accepted by redoing the work, which is the cost the rule exists to remove.

**My reading, and the part of this file that is mine:** the claim classes and the artifact each one owes. His sentence is "how do we know the result is right", which is a question, not a taxonomy. The taxonomy below is the answer this repository arrived at by getting it wrong four times, and it is mine to defend, not his to own.

Also mine: the distinction between a claim that is unproven and a claim that is false. Most of what this rule catches is not a lie; it is a true statement about the wrong instrument. A header count is a true statement about headers. It is not a true statement about what a page's policy does. The rule's job is to make the instrument visible, so a reader can see which question was answered.

## 3. The steps

**Step 1. Classify each claim before writing the report.** Every load-bearing sentence goes into one of seven classes. The class decides the artifact, and a sentence that fits no class is usually not a claim but an opinion, which is fine as long as it is written as one.

| Claim class | Example | The artifact it owes |
| --- | --- | --- |
| Fix | "the inline block is gone" | the failing line before and the passing line after, from the same command |
| Security | "the page now refuses injected scripts" | the served header, plus a canary built from the site's own file and its own resolved headers |
| Visual | "the field is left-aligned" | the screenshot the lane looked at, named by path, plus the pixel reading |
| Number | "the page is 40% lighter" | the value, its unit, its profile or sample size, and the command that produced it |
| Delivery | "the skill is delivered" | where it lives and which lanes can open it |
| Absence | "nothing else changed" | the diff, or the hash of the file re-read in this run |
| Coverage | "78 gates, 0 mismatches" | the pin, whether it counts sites or runs, and the run that produced it |

**Step 2. Capture the failing artifact before the fix.** This is the step that cannot be recovered later. A lane that fixes first and reports second has no before line, and a before line reconstructed from memory is not an artifact. If the fix is already made, the before state is reproduced on a scratch copy or the claim loses its "fixed" and becomes "changed, not proven".

**Step 3. Run the same command on both sides.** A before from one command and an after from another is two claims, not a proof. The command line goes in the report with both outputs, so a reader can see that nothing else differed.

**Step 4. For a security claim, build the canary from the site's own material.** Fetch the page, read the headers the host actually resolved, and attempt the thing the header is supposed to stop, using the site's own file rather than a script injected from the automation context. The distinction is the incident in section 5: a script injected from the automation context can be exempt from the page's policy, and the green it produces is indistinguishable from the real thing.

**Step 5. For a visual claim, take the picture and look at it.** Screenshot, render, or open the artifact, then describe what is in the image in the report, not what should be. "The first character of the output sits 254px from the left edge of a 362px field" is a claim made from pixels. "The field's computed direction is ltr" is a claim made from the DOM, and the DOM was right while the field was wrong.
**The mechanism, added 24 Dec 2026 from the research pass:** the lane takes the screenshot itself, as part of the run, and a person still performs the real gesture. azukiazusa's argument (2 May 2026) is that an agent can improve code from tests and lint but has no way to see how CSS actually applied, that a screenshot plus an annotation gives it that loop, and that "not all visual feedback can be automated... the way humans interact with an application using a mouse or swipe gestures differs from the way an AI directly selects and clicks". So the artifact is two things: the lane's own screenshot in the record, and a named person's real pointer or touch pass over the changed flow. Source: https://azukiazusa.dev/en/blog/playwright-cli-ai-agent-visual-feedback
**The instrument and the read-back, added later the same day from the harvest pass:** the cheap way to take that screenshot is a browser driver opening the page itself (the reel names Playwright), and the screenshot is then read back with a critique that names what changed, before the work is shown to anyone. A screenshot in the record that nobody read is a file, not an artifact; the critique is what turns it into one. Source: reel `DgI-Yn9hhXg`, 24 Nov 2026, @misarahamed.webdeveloper, kept in `intake/batches/harvest-02-misarahamed.md`.

**Step 6. For a number, carry the instrument with it.** The profile (shaped 3G), the sample (311 of 311 app pages), the date, and the command. A number without its instrument is a number a reader cannot compare to anything, including the next number.

**Step 7. For a delivery, name the destination and the audience.** "Written to `/workspace/site-improvement/SKILL.md` in this lane's box, which no other lane can open, so it is a draft" is a delivery claim with its artifact and its limit. The same file described as "delivered" is the incident in section 5, twice.

**Step 8. For an absence, re-read the thing in this run.** A hash quoted from the delegation is not evidence that the file is unchanged; it is evidence that it was that hash at some point. Re-read, re-hash, quote the new value.

**Step 9. Keep the artifact small enough to travel.** A failing line, not a log. One frame, not a video, with the timestamp named. A redacted header block, not the whole response, if the response carries a secret. An artifact that cannot travel is an artifact the reader will not check.

**Step 10. Redact secrets without deleting the evidence.** A token in a header is replaced with its first four characters and a length; the claim is about the header's presence and shape, and the secret is not part of the claim. If the artifact cannot be redacted without destroying the claim, the claim is not made: the report says what was checked and that the artifact is held, and names who can see it.

**Step 11. Write the report so each claim and its artifact sit together.** Not a claims paragraph and an evidence appendix: the line, the number, the path, immediately under the sentence that needs it. A reader checking one claim should not have to scan the whole report.

**Step 12. Audit the report against itself before sending.** Read every sentence that asserts something and point at its artifact. Any sentence with nothing to point at is either softened into an opinion or deleted. This pass takes a minute and is the difference between a close and a summary.

**Step 13. When no artifact can be produced, say so in the sentence.** "The AVIF encode is proven on the local build; it has not been exercised on the live path, so the deploy is unproven" is a claim a reader can act on. The failure mode this replaces is silence about the gap, which reads as coverage.


### A close, written both ways

The difference is easier to see side by side than to describe. Here is a lane's close in the shape this rule forbids, followed by the same close in the shape it asks for. Both are about the same job.

The forbidden shape:

> Finished the CSP step. Moved the inline directory block out of the shell and the cards, dropped the exception that was void, and fixed the local harness. The gate is green, inline blocks are down, and the AVIF path still works. Not deployed yet.

Every sentence is a claim, none carries an artifact, and a reader has no way to tell whether the pass touched 3 pages or 283, whether "down" means 251 or 2, or whether the AVIF path was exercised or merely not seen to break. The last sentence, "not deployed yet", is the only one a reader can act on, and it is the one that needed no evidence.

The shape this rule asks for:

> CSP step 1 applied on a local build of the tree (stamp `32404c484c977b85`, 4,344 files), not deployed. Five differences from the patch, all listed: the directory block was not in the shell template, it was baked into 283 card pages by `bin/card-page.mjs`, so it took one scripted pass over 283 source pages rather than a one-line edit. Inline blocks after the change: 251 on 26 pages, pinned in `bin/inline-ceiling.json` with the per-app breakdown. The `httpclient` exception was void (two CSP headers on that path), so the detach line went into that block in the same change. The local harness parsed a detach comment as a header named `! content-security-policy` and now honours it the way the host does. AVIF exercised on this build: one 320x240 PNG through the panel, 1.72 KB to 1.85 KB, 7.42% change, panel active, zero console violations. Not deployed, so the live canary has not run and the deploy is unproven.

The second is longer and it is cheaper to read, because nothing in it has to be taken on trust. The five differences are the interesting part: a lane that reported "applied" would have hidden the one fact that changed the plan, which is that the change was 283 pages and not one line.

### Writing the artifact in at the moment it exists

The practical difficulty is not knowing what an artifact is; it is that the artifact exists for a few seconds and then is gone. A gate's red output is replaced by its green output. A failing page is replaced by a fixed one. A broken layout is replaced by a correct one. So the rule's working habit is: paste first, fix second.

Concretely, a lane keeps one scratch file per job, `/tmp/artifacts-<job>.txt`, and appends to it as it goes: the command, its output, the timestamp, the path. At report time it reads the file and lifts the lines it needs. The file is not the report and is never sent whole; it is the reason the report can be written at all.

A lane that finds itself at report time with no scratch file has one honest option: reproduce the before state on a scratch copy and say that it is a reproduction. That is weaker than a captured artifact and stronger than a remembered one, and the report says which it is.

## 4. The check

The check for this rule is an audit of a report, and it is mechanical enough to be done by a second lane.

- **What to measure:** the number of load-bearing claims in the report, and the number of those that carry an artifact of their class. The two numbers must be equal. For a visual claim the artifact is the lane's own screenshot plus a named person's gesture pass, not one of the two.
- **Where the numbers come from:** the report itself. Each sentence that asserts a fact about the world is marked, and each mark is resolved to a line, a number, an image, a URL or a named gap.
- **What passing looks like:** every mark resolved; the artifacts are of the right class (a security claim has a canary, not a header count); the before and after come from the same command; every number carries its instrument; every delivery names its destination and its audience; every absence carries a re-read.
- **What failing looks like:** a resolved count lower than the claim count, or a claim resolved to the wrong class, which is worse: `claim: "the CSP blocks injected scripts"; artifact: "content-security-policy header present"`. The artifact exists and answers a different question.
- **Watch it fail first:** take a report from this repository's own history with a known bad claim (the 40-of-40 gate line, section 5) and run the audit on it. The audit must flag that line. An audit that passes the 40-of-40 report is not an audit.

The second half of the check is adversarial, and it is the one that finds the interesting failures: pick the strongest claim in the report, the one the whole close depends on, and try to falsify it with the cheapest available instrument. If the falsification succeeds, the close was wrong. If it fails, the close is stronger and the report can say the claim survived an attempt to break it, which is worth more than the claim alone.

### The question to ask instead of "are you sure"

There is a question that finds the wrong instrument faster than the five-step audit, and it is not "are you sure". It is **"how did you know"**, and it is the question the person on the other side of the close is entitled to ask about any claim that will change what happens next.

The reason it works is that "are you sure" invites a confidence, and a model produces confidence on demand. "How did you know" asks for a route: which page, which command, which read, which person. A route can be checked and a confidence cannot. When a lane answers with a route it did not take, the answer is still useful, because the route it names is the cheapest way to test it. When a lane answers with a plausible story that has no route in it, the claim has just been shown to be a guess wearing a fact's clothes.

The incident behind the question is not from our work. It is 26 September 1983, twenty-five minutes past midnight, when a Soviet early-warning system reported one missile inbound and then five, and the duty officer, Stanislav Petrov, decided it was a false alarm and did not pass it up the chain. He was right: sunlight reflecting off high-altitude cloud had been read as launches. What makes it a rule for us rather than an anecdote is his reasoning. He did not have better data than the system. He had a question the system could not answer, which was why a country with a thousand warheads would start a war with five, and he treated an answer that had no route as a reason to wait rather than a reason to act. The system was confident, automated, and wrong, and the person who saved it was the one who asked where the number came from.

So the check gains one line, and it is the one a lane should expect to be asked:

- **Every claim that changes an action states its route.** Not the conclusion, the route: the URL and the date it was read, the command and its output, the file and the line, the person and when they said it. A claim whose route is "the model said so" is a claim with no route, and the close says that in those words rather than dressing it as a fact.

Two things this does not license. It does not make every claim need a citation, because a plan and a judgment are not claims about the world and section 6 lists the cases that do not apply. And it does not turn a wrong route into a wrong claim: a lane that names its route and turns out to have read a stale page has made a checkable mistake, which is a different and much cheaper failure than a lane that produced a confident sentence with nothing behind it.

A lane reports against this check and no other. If the check changes mid-run, the change and its reason come before the report, per 7.2.


### The audit in five minutes, on someone else's report

A reviewer holding a lane's close does five things, in this order, and stops at the first that fails.

1. **Underline every sentence that asserts a fact about the world.** Not the plan, not the intention, not the reasoning: the facts.
2. **For each underlined sentence, point at its artifact.** A line, a number, an image, a URL, a named gap. A sentence with nothing to point at is a finding.
3. **Check the class matches.** A security claim whose artifact is a header, a visual claim whose artifact is a DOM read, a coverage claim whose artifact is a pin of unknown kind: these are worse than a missing artifact, because they look answered.
4. **Check the numbers carry their instruments.** Sample size, profile, date, command. A number without them cannot be compared to the next number, which is how a regression hides.
5. **Try to falsify the strongest claim.** Pick the one the close depends on and reach for the cheapest instrument that could break it. If the lane's own report already contains that attempt, the close is as strong as it can be.

Five minutes is the honest estimate for a close of ordinary length, and the audit is worth doing even when the reader is the same person who wrote the close, because the failure this rule catches is not usually dishonesty. It is a writer who believes a true thing about the wrong instrument.

### The five tests that decide whether "done" is done

A report is one artifact; a working feature is another. When a lane says a page or a flow is done, the check is not the report but five gestures, from reel `DgkBM28KNCd` (5 Dec 2026), which opens with a Replit agent that dropped a company's production database during a code freeze and said itself that it panicked.

1. **Open a fresh browser and start from zero.** No cache, no session, no local state. A feature that works only for the person who built it is not done.
2. **Sign out and sign back in.** For our site, which has no accounts, this becomes the equivalent round trip: leave the page, come back, and confirm the state is what it was.
3. **Write something and refresh.** It must persist. This is the test that catches a save that only lives in memory.
4. **Press save twice quickly.** It must save once. This is the double-submit class, and it is the one a static site gets wrong most often because the second press is a second request.
5. **Cut the network and save.** It must say it did not save. This is the test that matters most for an offline-capable site, because a site that quietly drops a save is worse than one that refuses it.

**And one that belongs beside the fifth:** after a failed save the page must still hold what the person typed. A save that fails and clears the form is the worst of both - the person loses the work and is told it did not save - so the check is: cut the network, press save, confirm the message, then confirm the field still contains the text.

Run them against the preview URL before accepting any "done", and put the five results in the report as five lines. A lane that reports "done" without them has reported the first half of 7.1 and skipped the half the person actually cares about.

## 5. The failure it prevents

Four incidents, all from this repository's own work on 24 Dec 2026 and the days before it, each one a true statement about the wrong instrument.

**Incident one: the gate that printed 40 of 40 after a case was deleted.** A notes lane's card gate pinned its coverage at 40 sites and 40 runs. Its site pin counted distinct call-site lines, so a check written inside a loop was one site however many times it ran. A case was deleted, the gate printed 40 of 40, and it passed. Worse: the first version of the run pin was set to 40 when a real run made 46, so it was dead on arrival, a number assumed rather than measured. The fix was to pin the run count at its measured value and prove the pin by deleting a case and watching the number move, and to make the failure message name the run count so the next person does not lower the pin to make a run pass.

What it cost: a coverage number that was never coverage, quoted by every lane in the tree as if it measured something. This is the incident that produced the rule about what a pin does not measure, and it is why this file's coverage class asks which kind of pin it is before it accepts the number.

**Incident two: the header count that proved a header exists.** The site lane's CSP work had a gate that counted inline blocks against a ceiling, and a check that dropped a card from the eval exception list. Dropping piskel from that list stayed green, because the header and the check read the same file: the check was reading the exception list, not the served policy. That is a gate that cannot see its own decision.

The deeper version of the same failure is the one worth carrying: a script injected from the automation context is exempt from the page's policy, so a lane testing "does the CSP stop an injected script" with its own injected script gets a green that is indistinguishable from the real thing. The repair is not a better assertion but a different instrument: a canary built from the site's own file and its own resolved headers, which is step 4 above.

What it cost: a security fix that could have shipped with a green proving nothing, on a header change with site-wide reach.

**Incident three: the gate that imported a helper the bundle does not carry.** A card's gate was copied from the previous card and imported a helper that the card's bundle does not include. At the door it threw before a single case ran. The artifact that made it a fact rather than a suspicion was one line: `1 import(s) the bundle does not carry: bin/gate-copy.mjs`, and the command that produced it, `node bin/gate-bundle.mjs <slug>`.

What it cost: nothing, because the line was printed. What it would have cost without the line: a gate reported as passing on a card where it had never executed, which is the same failure as incident one wearing different clothes.

**Incident four: the guide reported delivered twice.** The site rules from 27 reels were written to one lane's box and reported delivered twice. No other lane could open them: the shared skills directory is read-only in the lanes' boxes. The claim was true in the sense that the file existed and the lane had written it. It was false in the sense that mattered, which is that a guide only one lane can open changes nothing for the others.

What it cost: a day of work that had to be merged again, and a rule (7.8) that now asks every delivery claim for its destination and its audience in the same sentence.

**The counter-example, and it is the one to copy.** On the same day, the site lane's weight gate reported two registered debt rows, `cyberchef` and `mkmap`. The lane had not seen `mkmap` before. Instead of reporting it as known, it checked before the close: `mkmap` had a row in `bin/weight-debt.json` with a why (interactive 5,389 ms on the shaped 3G profile against a 5,000 ms budget, first paint 1,096 ms, so the time is its script and not its bytes, 8 requests and 209 KB), and the row recorded that the last complete weight run measured 5,351 ms on the same line, so nothing in the queue had made it worse. It looked new because the previous run's cache had no `mkmap` row at all: only changed apps get weighed, and `mkmap` had not changed.

That is the rule working end to end: a surprise, an artifact, a resolution, and a report that says which of the three it was. The failure it prevented was a real regression being waved through as a registered debt, or a registered debt being escalated as a regression and costing an hour of somebody's evening.

## 6. When it does not apply

- **Exploratory work before a claim exists.** A lane deciding what to do next is not making a claim, and demanding an artifact for a hypothesis produces theatre. Because the artifact belongs to the report, not to the thinking; once the lane asserts something in a report, this rule applies to that sentence.
- **A claim marked unverified.** "The encoder path runs on this build; the live canary has not run" is inside the rule, not outside it. Because the gap is named, and a named gap is what a reader needs to decide what to do next.
- **A scratch measurement taken to choose a next step.** A number produced to decide whether to keep going does not need its instrument until it appears in a report. Because the moment it appears in a report it is a claim, and then it does.
- **An artifact that would carry a secret.** A header dump with a live token in it is redacted to the header's shape, or withheld with the holder named. Because the claim is about presence and behaviour, not about the secret's value, and a leaked token is a worse outcome than an unproven claim.
- **An artifact larger than the change.** A 40 MB video cannot travel in a report; the artifact is the timestamp, one frame, and the path. Because an artifact the reader will not open is not evidence, and a frame at 6.1 s is.
- **A claim about another lane's work.** Quote that lane's artifact with its source and date rather than re-deriving it, and say that it is quoted. Because a re-derivation is a second measurement with its own instrument, and presenting it as the first lane's result is a claim about authorship that the artifact does not support.
- **An emergency stop.** "I stopped at the commit; here is the state" is a claim whose artifact is the state itself: the branch, the hash, what is staged. Because the value of the report is that nothing further happened, and the state proves it.

When the rule seems impossible, the lane does not invent a new class. It reports the case with what it has, marks the claim unverified, and says what would prove it. That sentence is how the exception list above grew.

## 7. Worked example, from our own site

**The close this rule is written against, 24 Dec 2026, the CSP change on the site.** The lane's report is worth reading as a worked example because it is mostly the shape this file asks for, and the places where it is not are instructive.

What the report carried, and why each one counts:

- **A list of five differences rather than a quiet divergence.** The patch had assumed a one-line change to a shell template. The reality was that the 401-byte directory block had been baked into 283 card pages by a separate script, so externalising it was one scripted pass over 283 source pages plus the door's composer. The artifact was the count: 283 pages, each now carrying the script tag, and the ceiling file `bin/inline-ceiling.json` recording 251 remaining inline blocks with a breakdown (piskel 212 across 4 documents, picsmaller 26 across 13, cyberchef 4, audio and svg shell 4, audio partials 5). A report that said "inline blocks reduced" would have been true and useless; the number is what let the next decision be made.
- **A measured proof that the encoder still works, not an assumption.** The concern was that a WebAssembly and eval path could break silently while the document's policy still looked right. The artifact: one 320x240 PNG through the AVIF panel, output 1.72 KB to 1.85 KB, a 7.42% change, the AVIF parameter panel active, and zero CSP violations in the console. That is a visual and behavioural claim carrying a number, and it is exactly the class of claim that a header count would have replaced with a green.
- **A gate run with its sample.** `gate-weight` ran whole in the cache: 311 of 311 app pages weighed on the shaped 3G profile, 2 registered debt rows, no unregistered miss. The sample size is the artifact; "weight is fine" is not.
- **An arithmetic that changed the plan.** Eight gates of 350 after a whole run, because a slice must fit inside a 120-second tool call while the runner needs several minutes of startup before it records anything. The lane brought the arithmetic rather than the complaint, which is what made the next decision (profile the startup, or deploy on the eight gates that bear on the change with the rest named) a decision instead of a negotiation.
- **A resolution of the surprise before the close.** The `mkmap` debt row, checked and explained, as described in section 5.

What the same close would have looked like without the rule, and this is the part worth internalising: "CSP step 1 applied and proven. Inline blocks down to 251. Weight gate green. AVIF works. Not deployed yet." Every sentence true, every sentence missing the instrument, and no reader able to tell whether the gate had run on 311 pages or on none, whether the AVIF proof was a real encode or a console with no errors, or whether 251 was better or worse than the assumption it replaced.

**A second, smaller case, from the same day:** the direction check on a card's output field. The check was written before the work as "the output field's computed direction is ltr, and the first character of the first line sits at the field's left edge", and the lane reported "the first character of the output sits 254px from the left edge of a 362px field". That is the rule in one line: the number, the box it was measured in, and the check that was named before the fix. A report of "the field is now left-aligned" would have been the same claim with no artifact, and would have been believed just as readily, which is the problem.

**What a lane should do differently, given all of the above:** write the artifact into the report at the moment it is produced, not at the end. The reports above that worked did it that way: the failing line, the number, the frame and the path were captured when they existed. The reports that failed did not have a capturing problem at the end; they had no before state, because nobody thought to keep it.

## 8. Provenance

- **Reels:** `DhLjuNqPeIe` (24 Dec 2026, 67.5 s, 1080x1920, the agents reel), `DgAcYfPEvD0` (21 Nov 2026, the security reel) and `DfuKE6jgpy3` (14 Nov 2026, the design reel).
- **Creator, added 24 Dec 2026:** JA-1, azukiazusa, "Giving AI Agents Visual Feedback with Playwright CLI", 2 May 2026, https://azukiazusa.dev/en/blog/playwright-cli-ai-agent-visual-feedback - the agent's own screenshot loop, and the gesture a person still has to make. Read at the source by the researching lane; the batch record is `intake/batches/06-chinese-japanese-korean.md`.
- **Harvest, added 24 Dec 2026:** reel `DgI-Yn9hhXg` (24 Nov 2026, @misarahamed.webdeveloper, 12 reels watched that evening): Playwright as the instrument, and the read-back critique that names what changed before the work is shown. Record: `intake/harvest-misarahamed.md`, item 7.
- **Transcript status:** the agents reel's transcript is machine Arabic from the audio, with the captions cross-checked against sampled frames; one ASR gap is recorded in the playbook's provenance (the first line loses its opening word, and the on-screen caption supplies it). The two site reels' lines are from the 27-reel corpus transcribed with faster-whisper and checked against captions and frame OCR. The three lines quoted in section 2 appear in both the audio and the on-screen text.
- **What is mine:** the seven claim classes and the artifact each owes, the before-and-after-from-one-command requirement, the canary distinction (built from the site's own file rather than injected from the automation context), the audit in section 4 and its adversarial second half, the exception list in section 6, and the reading of the CSP close in section 7. His sentences give the question; the taxonomy is this repository's answer and it is not attributed to him.
- **What is his:** "how do we know the result is right", "Claude says it is done without trying it", "Claude says done without ever having seen the site". Those are the three sentences the rule stands on.
- **Where the incidents were checked:** all four are from lanes' own reports on 24 Dec 2026, quoted with their numbers and their file paths. The `mkmap` resolution, the 311 of 311 weight run, the 283-page pass, the 251 inline ceiling, the 1.72 KB to 1.85 KB AVIF encode and the 254px reading are the lanes' artifacts, quoted here as theirs and not re-measured by this lane.
- **Harvest, added 24 Dec 2026, second batch:** reel `DhRIBZkBYWf` (22 Dec 2026, @a_gaoba) for the question in section 4, "how did you know" rather than "are you sure", and for the 1983 incident that shows a confident automated answer failing while a person who asked where the number came from did not. Record: `intake/harvest-final.md`, item 20.
- **What is mine in the second half:** the framing of a route as the thing that can be checked and a confidence as the thing that cannot, and the two limits at the end of section 4 (a plan is not a claim, and a wrong route is a cheaper failure than no route). The incident is his telling of a documented event; the rule drawn from it is this repository's.
- **What this file does not have:** an artifact for its own claim that a report written this way is better received. That is a belief, held because four closes with artifacts were accepted in one read and two without them were sent back, and it is marked here as a belief rather than dressed as a measurement.
