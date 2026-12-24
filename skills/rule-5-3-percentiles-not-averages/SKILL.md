---
name: rule-5-3-percentiles-not-averages
description: "Rule 5.3 of the Warsha playbook: report p95, never the average. Use when a lane reports a speed number, when a page's load time is claimed to be fine, when an agent reports how long its tool calls take, and when a release is judged against a performance budget. Carries the percentile rule, the budgets with their sources, the report line, and what is still owed for our own site."
primary-agent-roles: [task_agent]
---

# Rule 5.3: report p95, never the average

**Scope:** [both] - the site half is a page's field percentile against a budget; the agents half is the latency a lane reports for its own work, where the same sentence applies to tool calls and build steps.
**Door:** instruction - the owner's standing rule for how a number is reported, extended by the Arabic and English batches on 24 Dec 2026 with the budgets and the percentile pair.
**Status:** **owed.** The rule is written and its budgets are cited; no field percentile for our own site exists yet. The artifact that would close it is named in section 8: a p75 field report for both language sides from CrUX or PageSpeed's field data, with the sample size and the date, produced by whoever runs the speed lane next. Nothing in this file may be quoted as our measurement.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A performance number is a percentile with its sample size, its source and its date - never a mean.** The default report is **p95**; **p99** is named whenever the tail is what the reader is deciding about; **p75** is the percentile for a Core Web Vital, because that is the percentile the field standard is defined at. A number without its n, its source (field or lab) and its date is not a measurement, it is an impression with a decimal point.

The rule as a list of what it forbids:

- It is **broken** by "average load time 1.2 s", "avg TTFB 240 ms", "the page loads in about a second".
- It is **broken** by a p95 with no n. A percentile over eleven requests is not a percentile, it is the second-slowest request wearing a costume.
- It is **broken** by a lab number presented as the visitor's experience. A single Lighthouse run on a fast laptop is a lab measurement, and it must say so.
- It is **broken** by mixing the two: a p75 Core Web Vital next to a p95 request latency, in the same table, with no column saying which is which.
- It is **broken** by a number with no date. A 2024 figure quoted in 2026 is a claim about 2024.
- It is **broken** by an agent reporting "the build takes about two minutes" when the build's own log has every run in it.
- It is **not broken** by a mean reported *alongside* the percentiles, labelled as the mean and used to show the shape of the distribution. The mean is not banned; it is banned as the headline.

The one-line form, which is what a lane pastes: **p95 <value> (n=<count>, <field|lab>, <date>)**, with the metric named.

## 2. Why it exists

An average is the one number that no visitor experiences. If nine requests take 100 ms and one takes 4 s, the mean is 490 ms, and every one of those ten people had an experience that was either excellent or terrible - nobody had 490 ms. The person who waits is in the tail, and the tail is exactly what an average is designed to hide, because the mean divides the pain across everyone who did not feel it.

For a site like ours the tail has a cause that is easy to name: a slow phone, a cold cache, a 3G connection in a place with bad coverage, a first visit with no fonts cached. Those visitors are the ones who leave. A lane that reports the mean is reporting the experience of a machine that does not exist.

For agents the same argument is shorter: a lane's work is a sequence of tool calls, and the one that stalls for forty seconds is the one the user notices, while the twenty that take 200 ms pull the mean down to a number that says nothing.

- Sources, with dates and what each added:
  - **AR-4** - Ali Alrohia, أكاديمية حسوب (Hsoub Academy), "مدخل إلى مؤشر أضخم محتوى مرئي LCP", 21 May 2022, read 24 Dec 2026. His line: «إن القيمة المثالية لمؤشر أضخم محتوى مرئي أقل من 2.5 ثانية (أما بالنسبة لمؤشر FCP يجب أن تكون أقل من 1.8 ثانية)» - LCP under 2.5 s, FCP under 1.8 s. This is where the two budgets came from.
  - **EN-9** - Philip Walton, web.dev, read 24 Dec 2026: LCP 2.5 s, INP 200 ms, CLS 0.1, all at the 75th percentile of field data.
  - **RU-1** - Kirill Radygin, Habr, 28 Apr 2025: optimise for INP, not FID, because FID was replaced on 12 March 2024, and 93% of sites had been optimised for FID against 65% for INP. That is the argument for naming the current metric rather than the one a lane remembers.
  - **ID-2** - the percentile pair: report p95 **and** p99; 100 to 200 ms reads as instant, 3 s and above drives bounces.
- **My reading:** the mapping of percentiles to purposes (p75 for Core Web Vitals, p95 for the report, p99 when the tail decides) is mine. The sources give the budgets and the argument against the mean; they do not assign percentiles to audiences.

## 3. The steps

1. **Name the metric before you measure.** "Load time" is not a metric: it is LCP, FCP, INP, CLS, TTFB, or a named request's duration. Write the metric down first, because a percentile of the wrong thing is precise and useless. The four that matter for a page are the Core Web Vitals (LCP, INP, CLS) plus FCP; the one that matters for a server is TTFB; the one that matters for a lane is the duration of the slowest tool call.

2. **Name the source and the mode.** Field data is what real visitors experienced, collected by a browser or an RUM service; lab data is one run in one browser on one machine. They answer different questions and they are not interchangeable. Write "field" or "lab" in the report line, and for lab data name the device profile and the throttle, because a lab number without a profile is not reproducible.

3. **Get the sample size.** Field: the number of page loads the percentile is computed over. Lab: how many runs. If n is under about 100, say the number and do not present the percentile as stable - at n=20, p95 is the second-slowest sample and it moves by a factor of two between runs. The honest line at small n is "p95 of 20 runs, unstable".

4. **Compute the percentile from the raw values, not from a summary.** The computation is three lines, and every lane should run it rather than trusting a dashboard's rounding:

   ```python
   def pct(values, p):
       v = sorted(values)
       if not v: return None
       k = (len(v) - 1) * p / 100
       lo, hi = int(k), min(int(k) + 1, len(v) - 1)
       return v[lo] + (v[hi] - v[lo]) * (k - lo)

   print(len(v), pct(v, 50), pct(v, 75), pct(v, 95), pct(v, 99), sum(v)/len(v))
   ```

   Print the mean in the same line as the percentiles. The gap between the mean and p95 is itself a finding: a mean of 300 ms with a p95 of 3,000 ms says one visitor in twenty waits ten times the average, and that is a different page from one whose p95 is 400 ms.

5. **Report it in the fixed shape.** One line per metric, in this order: metric, percentile, value, n, mode, date, and the side or surface measured.

   ```
   LCP p75 2.9 s (n=1,204 field, /en/, 24 Dec 2026)
   INP p75 180 ms (n=1,204 field, /en/, 24 Dec 2026)
   search request p95 640 ms (n=312 lab, 4x CPU throttle, 24 Dec 2026)
   ```

   A table is fine as long as every row carries its own n, mode and date. A table with one n in the caption and mixed modes in the rows is broken.

6. **Name what the number is judged against.** A percentile with no budget is a fact with no verdict. Use the budgets in section 4, or the page's own budget from 5.12 if it has one, and say which.

7. **For agents, report the tail of the work, not the whole.** A lane that ran twenty tool calls reports the slowest and the p95 of the calls, with n=20. A build that ran six times reports the six durations, not "about two minutes". If the lane only has one run, it says one run and reports the number without a percentile.

8. **Keep the raw values.** The percentile is a summary of a file; the file is the artifact. A report that carries the percentile and not the values cannot be re-checked when the number is disputed, and 7.1 asks for the artifact.

## 4. The budgets

These are the numbers a percentile is judged against. They are cited, not measured by us, and each carries its source and the date it was read.

| Metric | Budget | Percentile | Source |
| --- | --- | --- | --- |
| LCP (largest contentful paint) | at or under **2.5 s** | field p75 | AR-4 (Hsoub Academy, 21 May 2022), EN-9 (web.dev) |
| FCP (first contentful paint) | at or under **1.8 s** | field p75 | AR-4 |
| INP (interaction to next paint) | at or under **200 ms** | field p75 | EN-9, ID-1 |
| CLS (cumulative layout shift) | at or under **0.1** | field p75 | EN-9 |
| A request's duration | report **p95 and p99** | both | ID-2 |
| Perceived speed | 100 to 200 ms reads as instant; 3 s and above drives bounces | - | ID-2 |

Two notes that keep this table honest:

- **The budgets are the field standard and they were not re-derived here.** The LCP and FCP numbers come from a 2022 article; the INP number and the p75 convention come from the web vitals documentation. When a number decides a release, read the current threshold from the vendor's own page - that is 7.15 applied to a number: the practice is the budget, the number is an example that gets verified.
- **INP replaced FID on 12 March 2024.** A lane that reports FID is reporting a metric that no longer exists in the standard, and RU-1's numbers are the reason it matters: 93% of sites had been optimised for FID against 65% for INP, which means the older metric was passing pages the newer one fails.

**5.5 judges its image work against the LCP budget in this rule**, which is why its check names 2.5 s instead of a bare compression ratio. **5.12 owns the gate**: this rule says what to report, 5.12 says what fails the build. **5.8 owns the profile**: this rule says a lab number needs a device profile, 5.8 says which device and which network.

## 5. The check

- **What to measure:** every performance claim in the lane's report, checked for its four parts - metric, percentile, n, mode and date.
- **Where the number comes from:** the raw values file the lane kept, or the field dashboard's own export. If neither exists, the claim is not a measurement.
- **What passing looks like:** each claim reads as `metric pNN value (n=..., field|lab, date, surface)`, the percentile is the right one for the question (p75 for a Core Web Vital, p95 for a report), and the budget it is judged against is named.
- **What failing looks like:** "the page is fast", "average 1.2 s", "p95 300 ms" with no n, a p75 CWV and a p95 request latency in adjacent rows with no column saying which, a number with no date, or a lab run presented as the visitor's experience.
- **Watch it fail first:** the shape is easy to see failing in any dashboard export: the mean and the p95 in the same column, ten times apart. Section 7 carries a synthetic demonstration of exactly that divergence, labelled synthetic, because no field data for our site exists yet - and the label is part of the check: a lane that cannot tell a synthetic illustration from a measurement has not understood the rule.

**The report line, again, because it is the whole deliverable:**

```
<metric> p<NN> <value> (n=<count>, <field|lab[+profile]>, <surface>, <date>) vs <budget>
```

## 6. The failure it prevents

- **The failure:** a lane reports a mean, the mean is fine, the page is slow for the people who matter, and nobody finds out until the complaint.
- **The evidence:** the arithmetic, which needs no incident to be true - nine requests at 100 ms and one at 4 s give a mean of 490 ms that no visitor experienced. ID-2's bands (100 to 200 ms instant, 3 s and above bounces) are the reason the tail is the thing to report: the tail is where the leaving happens.
- **What it cost us:** nothing measured yet, and that is the honest answer. No field percentile for warsha-4ye.pages.dev exists in this repository, so the rule's cost is prospective: the first lane that reports a mean will be believed, and the number will be wrong in the direction that flatters us.

## 7. Worked example, from our own site

**There is no field measurement of our site in this repository.** That is the result, and it is written here rather than papered over with a Lighthouse screenshot. What exists, and what each piece is worth:

- **The four-checks artifact** (`intake/browser-checks-2026-12-24.md`) measured the DOM, not the speed: 5,865 elements, 12,321 nodes, a 625-child `div#shell-sheet` on every page. Those are 5.10's numbers. They predict a slow INP on any page that touches the shell, and a prediction is not a measurement.
- **5.5's image work** is judged against the 2.5 s LCP budget in this rule, and the same artifact found three PNGs that 404 live and eight tags pointing at them. A 404 image does not delay LCP the way a large image does; it removes a candidate. The LCP element on our pages has never been named, and naming it is the first step of 5.5 and of this rule.
- **The hero has no image at all** (0 `<img>` on `/en/`), so the LCP element is text - the `h1` at 40px, `rgb(24,36,51)` - which makes LCP a font and paint question rather than an image question. That is a useful thing to know before anyone optimises an image that does not exist, and it is the reason step 1 says name the metric and the element first.

**The lab numbers that now exist for our site, with their caveats, 24 Dec 2026.** Four loads of `https://warsha-4ye.pages.dev` in one cloud browser, desktop, no throttle available, Cloudflare POP MXP (Milan) on every run, observers installed with `buffered: true`:

| Load | TTFB | DCL | LCP | LCP element |
| --- | --- | --- | --- | --- |
| `/en/` warm, run 1 | 292 ms | 330 ms | 376 ms | `P.lede` |
| `/en/` warm, run 2 | 272 ms | 305 ms | 332 ms | `P.lede` |
| `/en/` warm, run 3 | 285 ms | 321 ms | 328 ms | `P.lede` |
| `/ar/` warm | 288 ms | 324 ms | 340 ms | `H1` |
| `/en/` cold, fresh browser | 1,947 ms | 3,300 ms | not captured | - |

**These are lab numbers, n=1 per row, one browser, one network, no throttle, and the cache state was not readable from the response headers.** They are recorded here with those limits rather than as the site's speed, because the cold row and the warm rows differ by a factor of six on TTFB and only a field measurement can say which one a visitor gets. What they do establish: the LCP element is **text, not an image**, on both language sides (`P.lede` on English, the `H1` on Arabic), which is the first step 5.5 needs and the reason an image-optimisation pass on this site would optimise nothing.

**A synthetic demonstration of why the mean is the wrong headline**, run 24 Dec 2026 on values generated for the purpose and labelled synthetic:

```
n=200, mean 412 ms, p50 180 ms, p75 240 ms, p95 1,840 ms, p99 3,900 ms
```

The mean sits between p75 and p95, which is what a long tail does to it: it is a number that describes nobody, and it is closer to the experience of the slowest five percent than to the experience of the median visitor. On a page, the same shape appears when one in twenty visitors is on a cold cache. A lane reading "mean 412 ms" against a 200 ms budget concludes the page is roughly twice over; a lane reading "p95 1,840 ms" concludes one visitor in twenty waits nine times the budget, which is the true statement and a different decision.

**What a lane should do next time:** before reporting any speed number for our site, name the LCP element and get one field sample. PageSpeed's field data for a live URL is the cheapest source and it is free; a single Lighthouse run is lab and must be labelled lab.

## 8. When it does not apply

- **A single request** - because n=1 has no percentile; report the duration and n=1, and say it is one sample.
- **A build-time gate** - because 5.12's gate compares one number to one budget on every build; that number is a single measurement by design, and the gate's value is that it is the same measurement every time. The percentile rule applies to what the gate reports over time, not to a single run.
- **A binary state** - "the image is 40 KB" or "the font is preloaded" is a fact, not a distribution; do not dress it as a percentile.
- **A vendor's published benchmark** - because it is their sample, not ours; quote it with its n and its date, and do not present it as our measurement.
- **Never** is the answer for "the page feels fast" as a substitute for a number on a page we ship. If a lane cannot get field data, it reports the lab run with its profile and says the field number is owed.

## 9. Which percentile, for which question

The rule says p95 by default, and "by default" is where most of the argument happens. The three percentiles are not interchangeable and each answers a different question. A lane that picks one because it is the one the rule names, without knowing what it is answering, will report a correct number that supports the wrong decision.

**p75 answers "how is the site doing, by the standard".** The Core Web Vitals are defined at the 75th percentile of field data: three quarters of page loads must meet the budget for the page to pass. This is the number that belongs in a dashboard, in a launch report, and in any sentence of the form "our site passes the vitals". It is deliberately not a tail measure - it is a policy choice about how many visitors may have a bad time - and it is the only percentile a Core Web Vital should be quoted at.

**p95 answers "what does the bad case look like".** The default for a lane's report because it is the cheapest tail measure that is stable at a moderate sample: at n=200, p95 is the tenth-slowest sample, which is a real observation rather than a rounding artefact. It is the right number for a request's duration, a build step, a tool call, and any latency where a person waits on one operation and the worst case is what they remember.

**p99 answers "what will page us at night".** At n=200, p99 is the third-slowest sample and it moves a lot between runs; it is worth reporting only when n is large enough to make it stable (a few thousand), or when the decision is specifically about the worst 1%. ID-2 says report both p95 and p99, and the reason to report both is the shape: a p95 of 400 ms and a p99 of 8 s is a page with a timeout or a cold path that fires occasionally, and a p95 alone would hide it.

**The mean answers "what is the total work".** It is the right number for capacity planning - if the mean request takes 300 ms and there are 1,000 requests a second, you need 300 seconds of CPU per second. It is the wrong number for an experience, and the two uses must not be confused: a lane that reports a mean to describe a visitor's wait has used a capacity number as a speed number.

A table that makes the choice checkable:

| Question | Percentile | n needed for it to be stable |
| --- | --- | --- |
| Does the page pass the vitals? | p75 field | hundreds of page loads |
| What does the bad case feel like? | p95 | about 100 or more |
| Is there a rare pathological path? | p99 | thousands, or name it as unstable |
| How much capacity does this need? | mean | any, but it is a capacity number |

**The mixing failure this prevents:** a page whose LCP p75 is 2.2 s (passing) and whose INP p95 is 600 ms (failing for one in twenty) is a page that passes its audit and feels broken to the person who taps a filter. Both numbers are correct and the table above is why they must both be reported rather than one being chosen.

## 10. The agents half: a lane reporting its own work

The rule's second scope is a lane reporting on itself, and it fails more often than the site half because nobody asks a lane for its numbers. Four places it bites:

- **A tool sequence.** Twenty calls, one of which stalled for forty seconds on a retry. The honest line is "20 calls, p95 4.2 s, slowest 41 s (one retry on a rate limit)". The dishonest line is "the work took about three minutes", which is true and hides the stall that the next lane will hit too.
- **A build or a deploy.** Six runs, one of which took eleven minutes because a cache missed. Report the six durations. If a lane reports the mean, the cache miss disappears, and the cache miss is the thing worth fixing.
- **A batch of pages.** A lane that checks 644 pages and reports "average 40 ms per page" has reported nothing about the eleven pages that took two seconds. Report the count over a threshold and the slowest handful, with their URLs.
- **A wait the user feels.** If the user is waiting on the lane, the number that matters is the time to the first useful thing, not the total. Report both, and say which is which.

**Why this half is in the same rule:** the argument is identical and the arithmetic does not change with the subject. A mean divides the pain of the slowest case across the cases that were fast, and it does that whether the cases are page loads or tool calls. One rule, two surfaces, and the report line is the same shape.

**A caution for a lane reporting its own timing:** the clock it reads may not be the clock the user experiences. Time spent waiting for a model to think is real to the user and often absent from a lane's own logs, because the lane's log starts when its command starts. A lane that reports "the task took 90 seconds" when the user waited four minutes has measured its commands and not its life. When in doubt, report both the span from the user's message to the lane's report and the sum of its command durations, and name the difference.

## 11. The objections a lane will raise

**"p95 is noisy at small n, so I reported the mean."** Then report the mean and say n, and say the percentile is unstable at this n. The rule does not require a percentile that the data cannot support; it requires that the reader knows what they are reading. "n=11, mean 240 ms, p95 unstable at this n" is an honest line.

**"The dashboard already gives me a number."** Then quote the dashboard's number with its percentile, its n and its date, and check which percentile the dashboard is showing - many show the mean by default and label it "average", and a lane that copies it into a report has reported a mean under a name that looks like a measurement.

**"Lighthouse says 98, so the page is fast."** Lighthouse is a lab run on a simulated device; 98 is a lab score against a simulated profile. It is a useful signal and it is not the visitor's experience. Label it lab, name the profile, and get one field sample before calling the page fast.

**"Our budget is p95, so p75 is irrelevant."** Then the budget is not a Core Web Vital and the rule asks which question is being answered. A site budget at p95 is a legitimate choice for an internal SLA; the vitals are still p75 and the two numbers are not comparable.

**"I do not have raw values, only the summary."** Then the report says so, and the artifact is the dashboard export. 7.1 asks for the artifact; a screenshot of a summary is an artifact, and it is a weaker one than the values.

**"The number moved between runs and I picked the better one."** Then the lane has reported a sample, not a measurement. Report both runs, or the range, and say how many runs the number came from.

## 12. Getting the first field sample for our site

The rule is owed one artifact, and this is the procedure that produces it. It is written down so the next lane does not invent its own.

1. **Ask the field first.** PageSpeed Insights returns both field and lab data for a URL; the field section is CrUX, and it carries the p75 of LCP, INP and CLS with the number of page loads behind it. Open `https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fwarsha-4ye.pages.dev%2Fen%2F` and read the field block, not the score circle. The score is lab.
2. **Do both language sides separately.** `/en/` and `/ar/` are different pages with different text lengths and different fonts, and CrUX aggregates per origin by default: if the field block says "origin", the number covers every page on the site, which is a different claim from "the homepage". Record which one it is.
3. **If the field block is empty, say so.** A site with little traffic has no CrUX sample. That is not a pass and it is not a failure: it is "no field data yet", and the lane falls back to a lab run with its profile named, and says the field number is owed.
4. **Name the LCP element while you are there.** In the lab section, the LCP element is listed by selector. On our pages it is text - the `h1` at 40px - because the page has no images. Write the selector down; 5.5 needs it and cannot start without it.
5. **Keep the export.** The JSON or the screenshot goes into `intake/`, with the URL, the date, the language side and whether the number is origin or page. A number in a message is not an artifact.
6. **Re-run after a release.** The re-run is the proof the release did not make it worse, and it is the same procedure with a new date. Two dated runs are a trend; one is a claim.

**What this procedure cannot give you:** an INP for an interaction nobody has performed yet, and a p99 at small n. Both stay owed after the first field sample, and the file says so rather than letting a single LCP number stand for the whole rule.

## 13. Provenance

- **Sources:** AR-4 (Hsoub Academy, 21 May 2022, read 24 Dec 2026), EN-9 (Philip Walton, web.dev, read 24 Dec 2026), RU-1 (Kirill Radygin, Habr, 28 Apr 2025), ID-2 (p95 and p99, the perceived-speed bands). All four were read by the batch lane, not by me; the URLs for AR-4 are in `intake/rule-5-3-speed-budgets.md`, and the other three are in `intake/batch-ledger.md`.
- **Transcript status:** the Arabic line is quoted from the article, not from a reel; the English and Russian items are the batch's reading of pages, not of audio.
- **What is mine:** the percentile-to-purpose mapping, the report line, the steps, the check, and the synthetic demonstration. The budgets and the argument against the mean are theirs.
- **Where the claim was checked:** not checked on our site, because there is no field data. The synthetic run in section 7 is the only number in this file produced here, and it is labelled synthetic in the same line.
- **Owed:** the p75 field report for `/en/` and `/ar/` with its n and date; the named LCP element for both sides; the INP p75 for one interaction (which is 5.11's artifact as well); and the re-read of the current thresholds from the vendor's page before any release is judged against them.
## 14. Appendix: the report template a lane pastes

```
5.3 - performance numbers

surface: <URL or command>, <language side>, <origin|page>
date:    <YYYY-MM-DD>
source:  field (CrUX / PageSpeed field block) | lab (device, throttle)
n:       <count>            stability: stable | unstable at this n

metric            p50     p75     p95     p99     mean    budget    verdict
LCP (s)           -       -       -       -       -       2.5 p75   pass|fail|no data
FCP (s)           -       -       -       -       -       1.8 p75   pass|fail|no data
INP (ms)          -       -       -       -       -       200 p75   pass|fail|no data
CLS               -       -       -       -       -       0.1 p75   pass|fail|no data
<request name>    -       -       -       -       -       page budget pass|fail|no data

LCP element: <selector or "text: h1">
slowest values kept at: <path in intake/>
owed: <the numbers this run could not produce, and what would produce them>
```

A lane that fills this table has satisfied the rule. A lane that writes "the page is fast, around a second" has not, and the table is short enough that there is no excuse for the sentence.
## 15. One last line, for the lane that is in a hurry

If a lane remembers one sentence from this file, it is the report line: **metric, percentile, value, n, mode, date, budget**. Seven fields, thirty seconds to fill, and every one of them is there because its absence has produced a number that was believed and wrong. The table in section 14 is the same seven fields in a shape nobody has to remember.

A number reported this way can be argued with, which is the point: the lane that keeps the values can answer the argument, and the lane that kept only a mean cannot.
