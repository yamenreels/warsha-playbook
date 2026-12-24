---
name: rule-6-3-track-before-you-rewrite
description: "Rule 6.3 of the Warsha playbook: track before you rewrite, and do not buy a tracker until the free check says you need one. Use before a redesign, a rewrite, a migration or any purchase of an analytics, SEO or monitoring tool, and whenever a lane proposes to improve something without a baseline. Carries the baseline, the free instruments we already have, the before-and-after pair, and the four things a rewrite without a baseline costs."
primary-agent-roles: [task_agent]
---

# Rule 6.3: track before you rewrite, and do not buy a tracker until the free check says you need one

**Scope:** [site]
**Door:** instruction - the index's own line, and 6.4's rule that a free check comes before a purchase, applied to the decision that precedes both: whether to change the page at all.
**Status:** **proven for the "free check first" half, on our own site, and owed for the "track" half.** The free baselines exist and are recorded: a Mozilla HTTP Observatory grade of **C+, 60/100** (24 Dec 2026), a `designlang slop` score of **9/100 with one flag** (the site lane, 24 Dec 2026), the DOM counts (1,565 on `/en/`, 5,865 on the about pages), and a warm-load LCP of 328 to 376 ms. What does not exist is any tracking of behaviour: no analytics, no page-level measurement of whether anyone uses what we ship, and therefore no baseline a rewrite could be judged against beyond speed, security and appearance. That gap is named in section 8, not hidden.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**No page is rewritten, and no tracker is bought, until the free instrument has produced a baseline for the question the change is meant to answer.** Concretely: before a rewrite, the lane names the question, measures it with the cheapest instrument that can answer it, writes the number with its date and its method, and only then decides whether to fix or to rewrite; and before any paid tool, the free check has been run and has said what it cannot see.

The rule as a list of what it forbids:

- It is **broken** by a redesign with no before number, because afterwards nobody can say whether it worked, and the argument becomes about taste.
- It is **broken** by buying a tracker, an SEO suite or a monitoring service before the free check has been run, because the purchase answers a question that was never established.
- It is **broken** by a baseline measured with a different instrument from the after number - a Lighthouse score before and a field p75 after are not a comparison.
- It is **broken** by a baseline with no date, because the page and the instrument both change.
- It is **broken** by tracking everything instead of the question: a dashboard with forty metrics answers none of them.
- It is **not broken** by fixing a page without a baseline when the defect is a fact rather than a trend - a 404 image, a missing `alt`, a menu label in the wrong language - because those need no measurement to be wrong.
- It is **not broken** by using a paid tool the owner already pays for, provided the free check was run first and the paid one answers something the free one could not.

The one-line form: **question <one sentence>, instrument <name>, before <value> (<date>, <method>), after <value> (<date>), verdict <worked|did not|inconclusive>**.

## 2. Why it exists

A rewrite is the most expensive thing a site can do and the least accountable. It touches every page, it takes weeks, and afterwards the only evidence anyone has is a feeling - usually the feeling of the person who did it. The baseline is what converts that feeling into a claim, and it costs an hour.

The second half is about money and attention. There is a large market of tools that promise to tell a site how it is doing, and most of them answer questions a free check already answers: the security headers are a free scan, the speed is free field data, the "genericness" of a design is a free command, the DOM budget is a console line. Buying first means paying for an answer before knowing the question, and the vendor's dashboard then becomes the thing the team optimises rather than the site.

- **The index's line:** "Track before you rewrite, and do not buy a tracker until the free check says you need one."
- **6.4's rule and its source:** audit with a free, open-source tool before you buy a tracker or rewrite a page - from reel `DhIjEuaE8ji` (19 Dec 2026), where a Mozilla HTTP Observatory scan, free and with no account, produced a letter grade and the two headers that close framing. That reel is 6.4's door; this rule is the half of it that applies before the audit, to the decision about whether to change anything.
- **Honest gap:** 6.3 has no reel of its own recorded in this repository. It arrived as an index line and it is grounded in 6.4's source plus the owner's standing preference for the free check first. A lane quoting it should quote it as the playbook's line, not as a creator's.
- **My reading:** the "question first" procedure, the instrument-matches-the-instrument rule, the list of free instruments in section 3, and the verdict vocabulary are mine.

## 3. The free instruments we already use

The point of this list is that a lane never has to buy something to answer the questions this playbook asks. Each instrument, what it answers, and what it costs:

| Instrument | Answers | Cost |
| --- | --- | --- |
| Mozilla HTTP Observatory | security headers, a letter grade, the two framing headers | free, no account |
| PageSpeed Insights field block (CrUX) | real users' LCP, INP, CLS at p75, split by device | free |
| Lighthouse (local or CI) | lab LCP, CLS, TBT, the byte weight, with a fixed profile | free |
| `designlang slop` | how generic a page looks, 0 to 100, with flags | free, MIT |
| `designlang` extraction | the tokens a reference site is made of | free, MIT |
| the DOM query (`querySelectorAll('*').length`) | elements, depth, largest parent | free, one line |
| the four checks in `intake/browser-checks-2026-12-24.md` | mirrored pages, fields, injections, image 404s | free, a script |
| `curl -sIL` | redirect chains, status codes, headers | free |
| the browser's own performance panel | long tasks, LCP element, event timing | free |

**What is not on the list, and why:** behaviour analytics. Nothing free tells us which app a visitor opens, where they give up, or whether the search box is used. That is the one question in this playbook that a free instrument cannot answer, and it is therefore the one place where buying something may be justified - after the free checks, and only for that question.

## 4. The steps

1. **Write the question in one sentence.** "Do visitors find the app they came for?" "Is the homepage slow on a phone?" "Does the site look generated?" A rewrite brief that cannot produce one sentence is a brief that has not decided what it is for.
2. **Choose the instrument that answers that question and nothing more.** From the table in section 3. If two instruments could answer it, choose the cheaper and note the other.
3. **Measure before, and record four things:** the value, the date, the method (instrument, profile, page, device class) and the sample size where there is one.
4. **Fix the cheap things first, and re-measure.** A 404 image, a missing header, a menu label in the wrong language: each is a defect, each is a fact, and each is cheaper than a rewrite. If the number moves to where it should be, the rewrite may not be needed.
5. **Decide fix or rewrite, in writing, against the number.** "The grade is C+ because of two headers; fixing them is an afternoon and the grade should move to A" is a decision. "The site feels dated" is not.
6. **Only buy a tool if the free check has named what it cannot see.** The purchase then has a question attached: "we cannot see which app visitors open; a page-view tracker answers that; it costs X per month."
7. **Measure after with the same instrument, the same method and a stated date.** A different instrument is a different question.
8. **Record the verdict in one of three words:** worked, did not, or inconclusive - and inconclusive is a real answer when the instrument could not resolve the change.

**No gate: this rule is a procedure, and a procedure is held by the record it produces.** 5.12 owns the gate that fails a build; this rule owns the baseline that makes the gate's number meaningful.

## 5. The check

- **What to measure:** whether a before value exists, whether the after value used the same instrument and method, and whether a purchase was preceded by a free check.
- **Where the number comes from:** the release record, the artifact files, and the tool's own output.
- **What passing looks like:** a question, an instrument, a dated before value with its method, a dated after value from the same instrument, and a verdict in one of the three words.
- **What failing looks like:** a redesign announced with no before number; a subscription bought with no question attached; a before Lighthouse score compared with an after field p75; a verdict of "much better" with nothing beside it.
- **Watch it fail first:** the rule's own evidence is on our site. The Observatory grade of C+ and the slop score of 9/100 are both before values, and both were produced by free instruments in minutes - which is the demonstration that the baseline is cheap. The demonstration that it matters is the reverse: nobody can say whether the current design is better than the one before it, because the one before it was never measured.

**The report line a lane pastes:**

```
6.3: question <one sentence>; instrument <name>; before <value> (<date>, <method>); after <value> (<date>);
verdict <worked|did not|inconclusive>; purchase <none | tool, question it answers, cost>
```

## 6. The failure it prevents

- **The failure:** a rewrite that costs weeks, cannot be shown to have worked, and is followed by another rewrite because the first one's result was an opinion.
- **The evidence:** our own record. The site has a C+ security grade, a 9/100 slop score with one flag, 1,565 elements on the homepage and 5,865 on the about pages, and an LCP of 328 to 376 ms on a warm desktop load - five numbers, all free, none of which existed until they were measured on 24 Dec 2026. Before that, every statement about the site was an impression.
- **What it cost:** the redesign brief that started this thread was written before the numbers, and the numbers then changed what the brief should say - the speed claim was withdrawn as a lab artifact, the image-optimisation pass turned out to have no images to optimise, and the accent turned out to be a link colour on 246 elements. Each of those is a correction that a baseline would have prevented.

## 7. Worked example, from our own site

**What exists, all free, all dated 24 Dec 2026:**

| Question | Instrument | Before value | Method |
| --- | --- | --- | --- |
| Is the site framed by anyone? | Observatory | **C+, 60/100**, two failures: unsafe CSP, no `X-Frame-Options` | scan of the live origin, 18:59 +03 |
| Does it look generated? | `designlang slop` | **9/100**, one flag: one radius on everything, 68 of 69 rounded elements at 6px | the site lane's run, both languages |
| Is the DOM within budget? | `querySelectorAll('*').length` | **1,565** on `/en/`, **5,865** on `/en/about/`, 625-child shell sheet | live document, after load, one URL each |
| Is it slow? | performance observer, warm load | **LCP 328 to 376 ms**, 0 long tasks | cloud browser, desktop, Milan POP |
| Do the crawlers get the page? | `robots.txt` + raw HTML fetch | allowed, 644 URLs in the sitemap, hero line in the bytes | plain HTTP, no JavaScript |

**What that gives a rewrite:** five before values, each with its instrument, its method and its date. A redesign that finishes with the same five numbers measured again has a claim. A redesign that finishes with a feeling has a story.

**What it does not give:** whether anyone uses the site. There is no behaviour baseline - no page views, no search-box usage, no app opens - and that is the one question the free instruments cannot answer. So a rewrite justified by "people cannot find what they need" is currently unjustifiable with evidence, in either direction. That is the honest gap, and it is the only place where a purchase might be the right answer.

## 13. The four questions a site actually has, and the instrument for each

Most rewrite briefs are one question wearing four costumes. Sorting them out is the first step of this rule, and it is worth doing in writing because each has a different instrument and a different fix.

**"Can people find it?"** Instrument: the crawler checks in 6.1 (robots, sitemap, the words in the bytes) plus a search for the site's own name. Fix: markup and copy, not a redesign.

**"Does it say the right thing when they arrive?"** Instrument: 6.2's delete-the-page test on the first paragraph, and one question asked of an assistant. Fix: three sentences, not a redesign.

**"Does it feel like a decision was made?"** Instrument: 14.6's five tells counted, 14.7's five questions answered, and `designlang slop`. Fix: the accent, the card row, the hero order - usually a day's work, not a rebuild.

**"Is it fast enough?"** Instrument: field p75 (5.8), the DOM count (5.10), the long-task trace (5.11). Fix: pagination, a subset font, a defer - each measured before and after.

**What none of them answers:** "do people use it?" That is the fifth question, it needs behaviour data, and it is the only one that can justify a purchase. A brief that conflates the fifth with the first four buys a tracker to answer a question the free instruments already answered.

## 14. The baseline record, as a block a lane keeps

```
6.3 - baseline, <site or page>, <date>

question:      <one sentence>
instrument:    <name + profile/version>
method:        <page, device class, cache state, n>
before:        <value>
artefact:      <path in intake/ or URL>
what it rules out: <the fix this baseline makes unnecessary, if any>
what it cannot see: <the part of the question the instrument misses>

after (filled in when the change lands):
after:         <value>  (<date>, same instrument, same method)
verdict:       worked | did not | inconclusive
```

Two fields in that block are the ones that keep a lane honest. **What it rules out** forces the lane to consider that the cheap fix may be enough - which is the whole point of measuring first. **What it cannot see** stops the baseline being quoted later as a complete account of the question.

## 15. When the instrument has to change

Sometimes the before value comes from one instrument and the after value can only come from another - a free tool is retired, a vendor's metric changes, the site moves host. Three rules for that case:

1. **Say it in the record, in the same line as the numbers.** "Before: Lighthouse 62 (mobile preset, 24 Dec 2026). After: CrUX p75 2.4 s (28-day window, 20 Jan 2027). Instruments differ; comparison is directional."
2. **Measure both, once, on the same day, if it is at all possible.** A single day where both instruments run on the same page gives a conversion factor, and that factor is what makes the comparison honest.
3. **Prefer the instrument that will still exist.** Field data outlives a lab tool's scoring model; a console query outlives a vendor.

**The failure this prevents:** the classic "the score went from 62 to 98" where the two numbers came from different Lighthouse versions with different scoring weights, and the improvement was the version.

## 16. The purchase memo, which is one page

When the free check has named a gap, the purchase goes to the owner as one page, and the page has five lines:

1. **The question.** One sentence, in his words if possible: "we cannot tell which app people open".
2. **What the free instruments said.** The four or five values from section 7, with dates, so he can see the free work was done.
3. **What the tool answers that they cannot.** The gap, named precisely.
4. **The cost, per month, and the decision it informs.** If the decision is worth less than the cost, the memo says so.
5. **What we would do without it.** The fallback: server logs, a search-query counter, a direct question to the people who write in. A memo with no fallback is a memo asking for permission rather than making a case.

**The rule's own line about purchases applies to this memo:** the free check comes first, and if it did not name the gap, the memo should not exist.

## 17. What a redesign report contains when the rule has been followed

Six lines, and a reader can tell in a minute whether the redesign did anything:

```
Redesign report - <pages>, <start date> to <end date>

1. The question:            <one sentence>
2. Before:                  <the five values, with instruments and dates>
3. What was changed:        <the fixes, each tied to a value>
4. What was deliberately not changed: <and why>
5. After:                   <the same five values, same instruments, new date>
6. Verdict:                 worked | did not | inconclusive, with the value that moved
```

**Line 4 is the one most reports omit and the one the owner needs.** A redesign that changed everything cannot be diagnosed when it fails, and the changes that were considered and refused are the record of the thinking. Line 6 is the one that stops a report being a press release: one of three words, and the value that supports it.

## 18. Starting a baseline in an hour

For a site with nothing, this is the hour, in order, and each step produces a number that goes straight into section 14's block:

1. **Ten minutes:** the Observatory scan of the live origin. Record the grade, the two failures, the date.
2. **Ten minutes:** `querySelectorAll('*').length` on the homepage and the heaviest page, plus depth and largest parent. Record three numbers.
3. **Ten minutes:** the warm-load trace - LCP, TTFB, long tasks - on both language sides. Record three numbers.
4. **Ten minutes:** `designlang slop` on the homepage and on the page being considered for a rewrite. Record two scores and their flags.
5. **Ten minutes:** `robots.txt`, the sitemap count, and the hero sentence in the raw HTML. Record three answers.
6. **Ten minutes:** write the block from section 14, with the question at the top, and put the artifacts in `intake/`.

**What that produces:** a baseline across security, structure, speed, genericness and discoverability, taken in an hour, with no purchase and no account. It is the same set of numbers this playbook has been collecting by hand all evening, and it is what makes the next rewrite a claim rather than an opinion.

**What it still does not produce:** whether anyone uses the site. That question is the one in section 10, and it is the one the owner has to decide about.
## 19. Provenance

- **Sources:** the index line for 6.3; 6.4's rule and its source (reel `DhIjEuaE8ji`, 19 Dec 2026, the free Observatory scan before buying anything). **6.3 has no reel of its own in this repository**, and this file says so rather than implying one.
- **Transcript status:** no audio source for this rule; the reel cited belongs to 6.4.
- **What is mine:** the question-first procedure, the instrument table, the "same instrument" rule, the three-word verdict, the check and the report line.
- **Where the claim was checked:** the free instruments were run on our own site on 24 Dec 2026 (Observatory, slop, DOM query, performance observer, robots and raw HTML), and each value in section 7 carries its method.
- **Owed:** a behaviour baseline - the one question no free instrument answers - and a decision from the owner about whether it is worth a purchase; the after values for each of the five numbers once the redesign lands; and a recorded verdict for the redesign in one of the three words.

## 9. What "track" means when there is nothing to track yet

A site with no analytics is not a site with no data; it is a site whose data comes from outside rather than from its own visitors. Five sources exist without a tracker:

- **Search results.** What a search engine returns for the site's own name and for the questions its tools answer. Free, and it is the closest thing to demand data.
- **Server and CDN logs.** Request counts per path, status codes, referrers where present. Free if the host keeps them, and they answer "which pages are requested" without a cookie.
- **The site's own search.** If the homepage has a filter box, its queries can be counted server-side without identifying anyone - and the queries are the most valuable data the site could have, because they are visitors saying what they wanted in their own words.
- **Field performance data.** CrUX, free, per origin and per URL.
- **Direct conversation.** The owner's own messages, the reels he sends, the things he asks for - which is how every rule in this playbook arrived.

**What that means for the rule:** "track before you rewrite" does not require a tracker. It requires a number about the question, and four of the five sources above produce one for free. A lane that says "we cannot measure this without buying a tool" has usually not looked at the logs.

## 10. When the free check says you do need one

The rule is not anti-purchase; it is anti-purchase-before-question. The free check can name a gap in three shapes:

1. **A question no free instrument answers.** For us: which app a visitor opens, and where they give up. Neither logs nor CrUX says it, because both tools run in the browser and neither reports an event.
2. **A question the free instrument answers too coarsely.** Field data is per URL and per device; a page with four interactions needs finer resolution than a p75.
3. **A question the free instrument cannot answer at all because it needs history.** "Is this worse than it was in March" needs a stored series, and CrUX's rolling window is not one.

**When one of those applies, the purchase is justified and the rule asks for three things in the record:** the question, the tool, and the cost per month against the decision it informs. A tracker that costs more per month than the decision is worth is a tracker that has become the product.

## 11. The rewrite trap, in the owner's own terms

The trap is easy to describe and hard to avoid: a page looks dated, so it is rewritten; the rewrite looks better to the person who did it; nothing measurable changed; and six months later it looks dated again, because the reason it looked dated was never diagnosed.

The playbook's own version of the trap is in 14.6 and 14.7: "it looks AI-made" is a real observation and it is not a diagnosis. The diagnosis came from counting - 246 accent carriers, five groups of exactly three cards, a hero whose claim arrives after four imperatives. Those are fixable in a day, and a rewrite that does not fix them produces a different-looking page with the same problem.

**So the rule's practical form for a design change:** measure the tells before, fix the tells, measure them after. A redesign that begins with the tells and ends with the numbers has done the work; a redesign that begins with a new palette has started in the middle.

## 12. The objections a lane will raise

**"We have no baseline, so we cannot start."** Then take one now, with the free instruments, in an hour - and note in the record that it is a baseline taken mid-life, not at launch. A baseline taken today is still a baseline.

**"The free tools are not accurate enough."** They are accurate enough to answer the question the change is meant to answer, which is usually "is this better or worse". Accuracy becomes a problem when the question is "by how much", and that is a different question with a different instrument.

**"The owner already agreed to the rewrite."** Then the baseline is for him, not for the lane: it is what lets him see whether the money bought anything. A rewrite reported without a before number is a report he has to take on trust.

**"Analytics are invasive."** Some are. A page-view count on our own server, a count of search queries, and CrUX are not, and between them they answer most of what a tracker would.

**"We will measure after."** Then there is no comparison, only a number. The rule's whole content is that the before value has to exist before the change, because afterwards the old page is gone.

**"The free check said the site is fine."** Then the change is not justified by that check, and the lane should say which question it is justified by - or not make it.

## 20. The sentence this rule exists to prevent

"We redesigned it and it feels much better." It may even be true. But it is a sentence about the person who did the work, and the owner cannot tell from it whether the money bought anything, whether the problem was fixed, or whether the same problem will be back in six months. The baseline is what turns that sentence into six lines with numbers in them, and the cost of the baseline is one hour of free tools.

## 21. And the sentence that replaces it

"Before: LCP 376 ms, slop 9/100 with one flag, C+ on the Observatory, 1,565 elements, hero claim after four imperatives. After: LCP 340 ms, slop 0/100, A on the Observatory, 1,502 elements, claim first. Verdict: worked on four of five, inconclusive on the fifth because no field data exists yet." That is what a lane owes the owner when the work is done, and every number in it was free to obtain.

## 22. What this playbook owes its own rule

The rule applies to the playbook as much as to the site, and the honest answer is that the playbook has a count and not a baseline. What exists: 24 rule skills, 62 files, an index of 78 entries, and a growing intake of measured artifacts - the four browser checks, the main-thread trace, the harvest records. What does not exist: any measure of whether a lane that reads a skill does the work better than a lane that does not.

That is the same gap the rule names for the site, one level up. The instrument for it would be cheap: take a task a lane has already done with a skill, give the same task to a lane without it, and compare the two outputs against the skill's own check. Nobody has done that, and until somebody does, the playbook's quality claim rests on the artifacts it has produced rather than on a comparison.

**What a lane can do about it without a study:** apply the skill's own check to the work it just did, and record the result in the report. A skill whose check was run on the work it guided has been tested once; a skill that was only read has been quoted. That is the same distinction the rule draws between a baseline and an impression, applied to the playbook itself.

**The one-line version a lane carries:** a change with no before number is a change nobody can defend, and the before number is an hour of free tools away.

Which is why the rule is written as a procedure with a record rather than as a principle: the record is the thing that survives the person who made the change, and the principle is the thing that gets quoted and forgotten.

**And the cheapest way to start, for a lane that has just been handed a rewrite brief and no numbers:** take the five values in section 18 before touching a file, put them at the top of the brief, and write the sentence "this change will be judged against these". It takes an hour, it costs nothing, and it is the difference between a brief that can fail and one that cannot - which is, in the end, the only property that makes a brief worth agreeing to.

A brief that can fail is a brief the owner can trust, and the baseline is what gives it that property.

That is the whole rule, and the hour it costs is the cheapest thing in this playbook.

And the record of it costs nothing to keep.

A lane that keeps the before number, the after number and the verdict has done this rule; a lane that keeps a feeling has done something else and called it this.
