---
name: rule-7-25-current-documentation
description: "Rule 7.25 of the Warsha playbook: the agent reads the current documentation rather than its memory of it, and every external call in a diff cites the page it came from and the date it was read. Use when a lane writes code against an API, a CLI, a config format or a vendor's limit, when a call 'should work', when a model's answer and a vendor's page disagree, and before any dependency or platform change. Carries the source, the steps, the check, the failure it prevents, and a worked example from our own work."
primary-agent-roles: [task_agent]
---

# Rule 7.25: Read the current documentation, not your memory of it

**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026), confirmed by our own work the same day
**Status:** proven on our own work: the platform limits we relied on tonight came from the vendor's page and were cited with the date, and the one call we made from memory returned a 404

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Every external call, flag, config key, header or platform limit a lane writes is grounded in the current documentation, read at the source on a date the lane records, and the diff carries that citation: the page's URL and the date it was read. A call that exists only in the model's memory is a defect, even when it happens to work.

Stated as what it forbids:

- It is broken by a call to a function, flag or endpoint that the lane has not seen in the current documentation for the version in use.
- It is broken by a configuration key copied from a blog post, a Stack Overflow answer or a model's training data without the vendor's own page confirming it.
- It is broken by a limit - a header size, a rate, a timeout, a row count - asserted as a number without the page that states it.
- It is broken by a citation to a page that does not say what the lane says it says, which is worse than no citation because it looks checked.
- It is broken by a citation without a date, because a page changes and an undated citation cannot be re-checked.
- It is broken by a version constraint that is absent, so the code works on the version the lane happened to have and breaks on the next.
- It is not broken by a call the lane wrote from memory and then verified against the page, provided the citation is in the diff and the page agreed.
- It is not broken by a citation to a pinned version's documentation, which is better than the latest page because it matches the code.
- It is not broken by a standard the platform implements, such as an HTTP header's semantics, provided the vendor's page confirms it applies here.

The unit is the call and its citation. A diff of forty lines with one external call needs one citation; a diff with twelve needs twelve, and a diff with twelve calls and no citations is a diff written from memory.

## 2. Why it exists

The rule comes from a comparison of two builders given the same request and the same tool, where one app broke because it called an API that no longer exists.

- Reel: `Dg4WtamI3Xy`, 13 Dec 2026, @a_gaoba, watched in the third harvest batch with audio transcription and six frames read. Record: `intake/harvest-a_gaoba.md`, item 15.
- The failure in the reel: one builder's app stopped because its code called a deprecated API. The model wrote from its training data, which described the API as it was when the data was collected. The builder who read the current documentation through a tool that fetches it wrote from the source.
- Door: instruction, confirmed by our own work. The rule entered because the reel shows the failure with its cause, and it was confirmed the same evening when a lane's memory of a route shape produced two 404s and a vendor's page produced a limit that changed the plan.
- **My reading:** the citation format, the "date it was read" requirement, the distinction between a citation that is wrong and no citation at all, the version-constraint requirement, the reading order in section 3, and the worked example are mine. His is the comparison and the cause. The claim that a model's confidence is highest exactly where its data is oldest is mine, and section 5 gives the two cases that earn it.

What the rule is protecting: the difference between code that works and code that works for a reason. A model writes API calls from a distribution of code it has seen, which is weighted toward what was popular when the data was collected. That produces three failure modes: a call to something deprecated, a call to something that never existed but looks plausible, and a call to something that exists with different semantics. All three run, or fail in a way that looks like a data problem, and all three are caught by one look at the vendor's page.

There is a second thing it protects, and it is the one that matters for a site like ours. Our work depends on platform limits: a header line's maximum length, a deployment's rollback behaviour, a cache's rules. Those numbers are not in a model's memory at the right value; they are in a vendor's page, dated, and they change. A lane that asserts a limit from memory is asserting a number it cannot defend, and a plan built on it is a plan built on a guess that looks like a fact.

## 3. The steps

1. **Before writing the call, find the page.** Not a search result, not a blog post, not a model's answer: the vendor's own documentation for the version in use. If the vendor publishes versioned docs, open the version's page, not the "latest" one.
2. **Read the page for the specific thing, and quote it in the record.** The quote is what makes the citation checkable: the sentence that states the limit, the signature, the flag, the key. A citation to a page without the sentence is a citation to a place where the answer might be.
3. **Write the call, the config key or the number, with the citation beside it.** In the diff, as a comment: `// docs: <url> (read 24 Dec 2026)`. For a config file, in the file's own header or beside the key. For a report, in the paragraph that asserts the number.
4. **Pin the version.** A dependency gets a version constraint, and a platform feature gets a note of the plan or tier it requires. A call that works on the current version and breaks on the next is a call that was never pinned, and the pin is the cheapest part of the rule.
5. **When the page and the model disagree, the page wins, and the disagreement is recorded.** This is the case that matters: the model says a flag is `--foo`, the page says `--foo-bar`. Write the page's version and, in the record, the fact that the model's answer was wrong. That sentence is what stops the next lane from trusting its memory in the same place.
6. **When the page is silent, say so rather than inventing.** A behaviour the documentation does not describe is a behaviour to test, not to assume. The record says "not documented; tested on <version> at <time> with <command> and the result was X", which is a different and honest artifact.
7. **Re-check before a dependency or platform change.** A page read three months ago is a lead, not a fact. The re-check is one fetch, and it is the difference between a migration that goes as planned and one that discovers a renamed key at the worst moment.
8. **Cite in the report as well as the diff, when the report makes a claim about a limit.** A report that says "the header limit is 2,000 characters" carries the page and the date, because the number is the load-bearing part of the sentence.

**The one line a lane pastes into its report.** `Docs: <n> external calls, <n> cited with a page and a date, <n> uncited (reasons), <n> where the model's memory was wrong and the page corrected it; versions pinned: <yes/no>.`

### What a citation looks like in each kind of artefact

The citation has to live where the claim lives, or it is a note in a report that nobody reads beside the code.

- **In code**, as a comment on the line or above the block: `// docs: https://developers.cloudflare.com/pages/configuration/headers/ (read 24 Dec 2026) - 2,000 char line limit`. The comment names the specific fact, not just the page, because the page will grow and the fact is what matters.
- **In a config file**, in the file's own header: a comment block with the page, the date and the key's meaning. A config with twelve keys and no header is a config that was written from a template.
- **In a report**, in the sentence that asserts the number: "the header line limit is 2,000 characters (Cloudflare Pages docs, read 24 Dec 2026)". A number without its source in the same sentence will be quoted onward without it.
- **In a plan**, in the section that depends on the fact: the plan that assumes a limit names the page, so the owner reading the plan can check the assumption rather than trust it.
- **In a skill** (this repository's own case), in the provenance section, with the page and the date, and in the body where the fact is used.

The pattern in all five: the citation travels with the claim. A citation collected in a separate "sources" section at the end is a bibliography, and a bibliography does not tell a reader which sentence it supports.

### Where the model's memory is most likely wrong

A lane cannot check everything, so it helps to know where the risk concentrates. Five places, in descending order of how often they bite.

1. **Vendor platform limits and quotas.** Header sizes, request rates, timeout ceilings, page sizes, retention windows. These change without a version bump and they are exactly the kind of number a model states confidently from a blog post it read in training.
2. **CLI flags and config keys.** A flag that was renamed, a key that moved a level, an option that became the default. The tool still runs, which is why the failure is quiet.
3. **SDK method signatures.** A parameter that became an options object, a callback that became a promise, a method that moved to a sub-client. This is the reel's own case, and it fails loudly.
4. **Deprecation dates.** A model will tell you a function is current; the page will tell you when it stops working. Only the page has the date.
5. **Behaviour under an edge case.** What happens when the list is empty, when the request is retried, when the value is null. The documentation often says; the model's memory usually generalises from the happy path.

A lane with limited time checks the first two every time and the other three when the call is load-bearing, which is most of the time in a release.

### The reading order, and where lanes actually look

The order matters because the first place a lane looks is usually the wrong one.

1. **The vendor's page for the version in use.** Not the search engine's summary of it, not a blog post about it. If the vendor's docs have a version selector, the selector is set to the version in the lockfile.
2. **The vendor's changelog**, when the page describes the current behaviour and the lane needs to know what changed and when. The changelog is where a deprecation date lives.
3. **The vendor's own example**, when one exists, because an example that the vendor runs is a stronger artifact than a sentence.
4. **The library's source**, when the documentation is silent or wrong. Reading the implementation is the last resort and it is a legitimate one: a lane that reads the code has a better artifact than a lane that guesses.
5. **A search result or a forum answer**, only as a pointer to one of the four above. A lane that stops at step five has cited someone's memory of the documentation, which is the same failure one level removed.

Where lanes actually look is the reverse order: the search result first, because it is fastest, and the vendor's page last, if at all. The rule exists to invert that, and the inversion costs about thirty seconds per call once the vendor's docs are open.

### The cheap version, for a lane with ten minutes

A lane that cannot afford the full pass on every call can still do the three things that catch most of it:

1. **Fetch the vendor's page for the one fact the change depends on**, and quote the sentence. One fetch, one quote.
2. **Check the version.** `npm ls <pkg>`, the lockfile, or the platform's own version indicator. A citation to the wrong version's page is a citation to a different product.
3. **Run the call once, locally, and read the result.** A call that errors is a call the page would have warned about; a call that works is a call with one piece of evidence behind it.

Ten minutes, three steps, and the difference between a plan built on a number and a plan built on a memory.

### When the documentation is behind the product

A vendor's docs sometimes describe a version that no longer ships, or omit a feature that exists. Three responses, in order:

- **The changelog first**, because a feature that shipped without documentation usually shipped with a changelog line.
- **The vendor's own tests or examples repository**, which is often ahead of the prose.
- **A recorded test on the platform**, with the version, the date and the output. That is the weakest artifact and it is a real one, and the record says it is a test rather than a citation so the next lane knows which it has.

What is not a response is to write the call from memory and let the deploy find out. That is the failure the rule is written against, and it is the one that arrives at the worst moment.

## 4. The check

- **What to measure:** the external calls, flags, keys and limits in the diff, and the number of them that carry a citation with a URL and a date. The two must be equal.
- **Where the numbers come from:** the diff, and the citations in it. The citations are spot-checked against the pages: one fetch per claim is enough to know whether the pattern is real, and the spot-check is chosen from the claim the work most depends on.
- **What passing looks like:** every external call cited; the citation names a page that says what the lane says; the date is within the life of the work; the version is pinned; any disagreement between memory and the page is recorded.
- **What failing looks like:** a call with no citation; a citation to a search result; a citation to a page that does not contain the sentence; a limit quoted without a page; a dependency with no version constraint; a citation dated three months ago on a claim about a limit that changes.
- **Watch it fail first:** take a call from a model's memory on a platform whose API changed recently, write it, run it, and record the failure. Then read the page and fix it. A rule about documentation that has never seen a call fail from memory is a rule nobody has tested, and the failure is cheap on a local copy.
- **The second half:** pick the citation the work most depends on and fetch the page yourself. If the sentence is not there, the citation was decoration, and the pattern is worth checking everywhere in the diff.

## 5. The failure it prevents

- **The failure:** code, config or a plan built on an API, a key or a limit that the model remembered rather than read, which works until it does not.
- **The evidence:** the reel's own case, an app that stopped because it called a deprecated API, with the cause named. Ours, from 24 Dec 2026: a lane guessed an app route shape and got two 404s, and a vendor's page gave a header limit that changed the plan from "hash the whole site" to "hash everything except one app".
- **What it cost:** in the reel's case, an app that broke. In ours, two 404s and a few minutes, which is the cheap version of the same failure and the reason the rule is worth writing down: the guess was cheap because the thing guessed was small, and the next guess may be about a limit that decides a release.
- **The cost that is invisible:** a call that works today because the API still exists, and stops working on a date nobody recorded. That is the failure with the longest fuse and the least evidence, and the version pin plus the date on the citation is what shortens it.

Three shapes worth recognising:

1. **The plausible function.** A method that never existed, written with the right name shape and the wrong name. It fails loudly, which is the good case.
2. **The deprecated call.** A function that exists, works, and is scheduled to stop. It fails on the vendor's schedule, which is the bad case because nothing in our tree changes.
3. **The remembered limit.** A number that was right when the data was collected: a header size, a rate limit, a timeout, a page size. It fails silently, because the code still runs and the behaviour is now different.

## 6. When it does not apply

- **A language's own standard library**, where the semantics are stable and documented in the same place as the language: the citation is the language's own docs, and one link per session is enough.
- **A behaviour the platform documents in a place the lane cannot reach** - a paid tier's docs behind a login, a vendor page that blocks fetching: record the attempt and the substitute, which is a test on the platform with the result written down.
- **A one-line fix to a string or a style** - because there is no external call; the rule is about the boundary between our code and someone else's.
- **Never** is the answer for "I am confident about this API". Confidence is exactly the signal the rule exists to override, because a model's confidence is highest where its training data is densest, which is where the API is most likely to have changed since.
- **When the rule seems impossible** because the documentation is wrong or absent, the substitute is a test with its result recorded: the command, the version, the date and the output. That is a weaker artifact than a page and it is a real one.

### Three cases from our own work, in detail

- **The limit that decided a plan.** The site lane needed to know whether a hash-based CSP was deployable. The vendor's page gave the constraint: 100 header rules, 2,000 characters per line, the whole line counting including the name. Measured against it, a policy listing all 251 inline blocks came to 6,855 characters - 3.4 times the limit - and a policy listing everything except one app came to 1,347, which fits with 653 to spare. Without the page, the lane would have written a policy that could not be deployed and discovered it at the deploy. With it, the plan changed shape before any code was written, which is the cheapest possible moment.
- **The route that was guessed.** This lane reported that our app pages could not be checked because `/en/app/piskel/` returned 404. The route shape was `/<lang>/<slug>/`, and once it was known, both app pages returned 200 with their own titles. The guess was plausible, the failure was cheap, and the lesson is the same one: one fetch of the router, or one question to the lane that owns it, and the claim would have been right the first time.
- **The name that only existed on screen.** A product's name came out of an audio transcription as "Asterix" and was "astryx" on screen. That is not an API, and it is the same failure: a plausible string produced from a model's memory of how the word is spelled, corrected by reading the source rather than by reasoning about it.

The three cases have one thing in common: the correct answer was one fetch away, and the fetch was cheaper than the correction.

### A citation a reviewer can check in one fetch

The test of a citation is whether a reviewer, holding only the citation, can confirm the claim in one fetch. That means four things travel together: the URL, the version the page was for, the sentence quoted, and the date read. A citation with three of the four is a citation that will be re-derived rather than checked.

Two examples, one that passes and one that does not:

- `// docs: https://developers.cloudflare.com/pages/configuration/headers/ (read 24 Dec 2026) - "Each line in the _headers file has a 2,000 character limit"` passes: one fetch, the sentence is there or it is not.
- `// docs: cloudflare docs` fails: no URL, no date, no sentence, and a reviewer has to guess which page and which claim.

The difference costs ten seconds to write and saves the reviewer ten minutes, which is the whole economics of this rule.

### The citation that goes stale

A citation with a date is a fact about a moment, and the moment passes. Three rules keep a stale citation from becoming a false one.

- **A citation older than the work it supports is a lead.** If the page was read three months before the code was written, re-read it before relying on it. The re-read is one fetch.
- **A citation on a claim that changes often gets a shorter life than one on a claim that does not.** A language's syntax is stable for years; a vendor's quota is stable for months. The rule does not fix a number, but the record should say when it was last checked.
- **A stale citation that is now wrong is a finding, not an embarrassment.** The lane that re-checks and finds the number changed records both numbers and the dates. That record is what makes the next plan's assumption visible rather than inherited.

The practical form: the citation's date is read alongside the claim every time the claim is used in a new piece of work, and a date older than the current work's start triggers the re-fetch. That is a habit rather than a mechanism, and it is the one habit this rule asks for beyond the first fetch.

### The two questions a lane asks before writing any call

1. **Which version am I writing for?** The answer is in the lockfile or the platform's indicator, not in the lane's head. If the lane cannot say the version, it cannot say which page applies, and the citation is already unusable.
2. **What would I do if this page did not exist?** If the answer is "write it from memory", the lane is about to break the rule. If the answer is "test it on the platform and record the result", the lane has an artifact that the rule accepts - a recorded test is weaker than a page and it is real.

The two questions take ten seconds and they decide whether the next ten minutes produce a citation or a guess.

### What this rule does not do

It does not make a lane's code correct. A call written from the current documentation can still be the wrong call for the job, and a page can document a behaviour that is a bad idea. The rule makes the call grounded, which is a different and smaller thing than making it right - and it is the part a lane can actually prove, which is why it is the part written down.

It also does not replace testing. A citation says the call exists and takes these arguments; a test says it does what the page claims in our context. The two artifacts are different, and a lane that has one and claims the other has made 7.1's mistake with a citation attached.

## 7. Worked example, from our own site

**Measured 24 Dec 2026, in our own work, and the two halves are the rule.**

- **Where the rule paid.** The site lane needed Cloudflare Pages' header limit to decide whether a hash-based CSP was possible. It fetched the vendor's own page and quoted it: "You may define up to 100 header rules. Each line in the `_headers` file has a 2,000 character limit. The entire line, including spacing, header name, and value, counts towards this limit." That number decided the plan. Measured against it, hashing all 251 inline blocks produced a 6,855-character policy, 3.4 times the limit; hashing everything except piskel produced 1,347 characters, which fits. Without the page, the lane would have written a policy that could not be deployed, and the discovery would have come at the deploy rather than at the plan.
- **Where the rule was broken.** This lane checked our share card by guessing the app route: `/en/app/piskel/` and `/en/apps/` both returned 404 with `<title>404 — Warsha / ورشة</title>`. The route shape was in the site's own router and not in this lane's memory, and the guess produced a wrong statement about the site that had to be corrected in the file. The fix is the rule: ask for the route list, or read it, rather than guessing a path that looks right.
- **The same failure in a name.** A reel's product name came out of the audio as "Asterix" and was only legible in a frame as "astryx" - a transcription error rather than an API one, and the same shape: a plausible string that is wrong, corrected by reading the source rather than by remembering it.
- **What a lane should have done differently.** Both halves had the same fix available: one fetch. The Cloudflare page was fetched and the plan improved; the route list was not, and the report carried a wrong claim until it was corrected.

**What to do the next time a lane writes against a platform.** Open the vendor's page for the version in use, quote the sentence, put the URL and the date in the diff, pin the version, and if the model's memory disagrees, record that it was wrong. That is one minute per call, and it is the difference between a plan that can be executed and one that has to be discovered at the deploy.

### The one line that makes a diff reviewable

`docs: <url> (read <date>) - "<the sentence>"` above the call, and the version in the manifest. A reviewer reading that line knows what was checked, when, and against which page, without opening a browser. A diff full of those lines is a diff that can be reviewed by someone who was not there, which is the point of every rule in this repository about records.

### Why the date and not the version alone

A version pin says which API the code targets; the date says when the lane last checked that the page still describes it. Both are needed because a vendor can change a limit inside a version, and because a pin that is three years old is a pin that has quietly become a statement about the past. The two together are the smallest citation that stays useful.

### The habit in one sentence

Before writing anything that touches someone else's system, fetch the page, quote the sentence, date it, and pin the version - and when the model's memory and the page disagree, write the page's version and record that the memory was wrong. Everything else in this file is that sentence applied to the artefacts a lane produces.

## 8. Provenance

- **Reel:** `Dg4WtamI3Xy`, 13 Dec 2026, @a_gaoba, watched in the third harvest batch: audio transcribed at 16 kHz mono, six frames read, the two-builders comparison checked against the captions. Record: `intake/harvest-a_gaoba.md`, item 15.
- **Transcript status:** machine Arabic from the audio, cross-checked against the on-screen captions. The two builders, the deprecated API and the documentation-reading tool are the reel's; the wording here is a summary.
- **What is mine:** the citation format with its date, the distinction between a wrong citation and no citation, the version-pin requirement, the reading order, the three failure shapes in section 5, and the worked example, which is our own work.
- **What is his:** the comparison and the cause - the model writes from its training data, and the builder who read the current documentation wrote from the source.
- **Where the claim was checked:** the reel was watched on 24 Dec 2026. The Cloudflare limit and its wording are the site lane's quote from the vendor's page, dated the same day; the two 404s are this lane's own fetches, recorded with their status and their title tag.
- **What this file does not have:** a per-call citation audit of our own tree. No diff in this repository carries citations yet, and the rule's own check would fail on most of tonight's work, which is why section 7 records the two halves rather than claiming a pass.
