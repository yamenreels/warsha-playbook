---
name: rule-5-8-measure-the-visitors-device
description: "Rule 5.8 of the Warsha playbook: measure the visitor's device, not yours. Use when a lane reports a speed number, when a page is declared fast or slow, when monitoring is being set up, and when a test on a laptop is offered as evidence about a phone. Carries the lab-versus-field split, the device and network profiles, the named page list with its thresholds, and the reason every number in this playbook's speed section is a lab number until it is a field one."
primary-agent-roles: [task_agent]
---

# Rule 5.8: measure the visitor's device, not yours

**Scope:** [both] - the site half is a page measured on a device the visitor might hold; the agents half is a lane that reports its own machine's timings as if they were the user's experience.
**Door:** instruction, from the Spanish and Russian batch items (ES-1, RU-2) and from reel `Dg-rRy4gYxH` (15 Dec 2026), read 24 Dec 2026.
**Status:** **owed.** No field measurement of our own site exists: no real-user sample, no device split, no named page list under monitoring. Every number in the playbook's speed section - LCP 328 to 376 ms and TTFB 272 to 292 ms on `/en/`, LCP 340 ms on `/ar/`, zero long tasks - is a **lab** number: three warm runs per language in one cloud browser, the Cloudflare POP named as MXP (Milan) on every run, and the browser's own egress region **explicitly unknown** because the geolocation lookup was blocked. That is a lab result with its POP stated and its region not overclaimed in either direction, and this file is the one that says so. The artifact that would close it is named in section 8.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A performance claim is about the visitor's device, and it is made from field data or it is labelled lab.** Concretely: a page is judged by the 75th percentile of real users' experience, split by device class, on a named list of pages, with a date and a source; a lab run is reported as a lab run, with its device profile and throttle; and a lane's own machine is never the evidence for anything but the lane's own work.

The rule as a list of what it forbids:

- It is **broken** by "it loads fast on my machine" as a claim about a page.
- It is **broken** by a single Lighthouse run on a laptop presented as the page's speed, with no device profile and no throttle named.
- It is **broken** by a field number with no date, no source and no device split, because a p75 that mixes a desktop in Berlin with a phone in Damascus describes neither.
- It is **broken** by monitoring one page and calling it the site, when the site has 644 pages and the slowest one is not the homepage.
- It is **broken** by a dashboard nobody opens: a metric with no threshold and no period comparison is a number that can only be read after somebody complains.
- It is **broken** by a comparison across devices without saying which device won: a desktop p75 of 1.2 s next to a mobile p75 of 3.4 s is two findings, and reporting the average of them is a third thing that is not a finding.
- It is **not broken** by a lab run, because a lab run is cheap, repeatable and the only way to compare a change before and after. It is broken by a lab run pretending to be field.
- It is **not broken** by a synthetic monitor, provided it is labelled synthetic and its device profile is named.

The one-line form: **<page>, <device class>, p75 <value> (<field|lab+profile>), n <count>, source <URL>, date <date>, threshold <value>**.

## 2. Why it exists

Every speed number in this playbook has the same weakness: it was taken on a machine that is not the visitor's. Our own warm trace is a cloud browser on a fast link in Milan, painting in 328 ms; the visitor the site is written for is on a mid-range Android on a mobile network in Damascus, and that visitor's experience is a different number with a different shape. The lab number is not wrong. It is a measurement of the wrong subject, and the rule exists to stop it being reported as the right one.

The field number has its own weakness, which is why the rule is written with four parts rather than one: field data is aggregated, so it can hide the page that is worst; it is lagged, so it can describe last week; it is sparse on a small site, so it can be absent; and it mixes devices unless it is split. Naming the page, the device, the date and the source is what makes a field number usable rather than decorative.

- **ES-1** - Lighthouse is lab data; the verdict is the field p75 from real users.
- **RU-2** - Lighthouse on one device is not monitoring: a named list of key pages under field monitoring, split by device, with an alert threshold and a period comparison.
- **`Dg-rRy4gYxH`** - 15 Dec 2026, @misarahamed.webdeveloper: the same prompt to three models, three one-page restaurant sites, measured on mobile PageSpeed - ChatGPT 81 with a hero image taking five seconds, Gemini 86 with the page jumping while it loads and no meta description, Claude 97 with nothing jumping. **With the caveat the harvest gave and this file keeps: one run, three pages, numbers read off a screen in a reel, not verified by us. They are a reason to measure, not a benchmark to cite as ours.** The reel's own conclusion is the line that earns the amendment: none of the three scored 100 everywhere, so a person still reviews.
- **My reading:** the device classes and profiles in section 3, the named-page list, the threshold and period rules, the report line and the "lab is a measurement of the wrong subject" framing are mine.

## 3. The steps

1. **Name the device class before you measure anything.** Two classes are enough for us: **mobile** (a mid-range Android, 4x CPU throttle, Slow 4G, 390x844) and **desktop** (no throttle, 1440x900). A third - "low-end" (6x CPU, Slow 3G) - is worth having for the app pages that do heavy work in the browser, because those are the pages whose cost is real.
2. **Take the lab run first, in both classes, and label it.** A lab run is the only way to compare a change against the same change reverted, so it is not optional; it is just not the verdict. Record: device class, throttle, browser and version, viewport, and whether the cache was cold.
3. **Get the field number, or say it does not exist.** For a live site, PageSpeed Insights' field block is CrUX data; for our site it may be empty because the sample is small. An empty field block is a result: "no field data yet" is the honest line, and it means the verdict is pending rather than passed.
4. **Split by device.** Field data comes split into phone, desktop and tablet. Report the phone number as the headline for a site like ours, because that is where the visitors are and where the budget is hardest to meet.
5. **Name the pages.** A monitoring list of the pages that matter: the homepage in both languages, the two about pages, the group pages, and the three or four app pages with the heaviest client-side work. A site-wide p75 hides the worst page, and the worst page is the finding.
6. **Set a threshold and a period comparison.** A threshold is the number that makes an alert fire (for example: mobile LCP p75 above 2.5 s for a week). A period comparison is the number the alert compares against (last week, last month, the release before). Without both, the dashboard is a graph nobody reads.
7. **Write the four-part line for every claim.** Page, device class, p75 with its source, n, date, threshold.
8. **Re-measure after a release and compare against the release before**, not against a memory of how it used to feel.

**No gate: this rule is about how a number is obtained and reported, and a gate cannot check whose device was measured.** 5.12 owns the gate that fails a build on a budget; this rule owns whether the budget's number means anything.

## 4. The check

- **What to measure:** every performance claim in a lane's report, checked for page, device class, field-or-lab, source, n, date and threshold.
- **Where the number comes from:** the field dashboard or PageSpeed's field block for field; the named lab profile for lab.
- **What passing looks like:** "`/en/`, mobile, LCP p75 2.4 s (field, CrUX via PageSpeed, n=…, 24 Dec 2026), threshold 2.5 s" - or the same line with "no field data yet" and the lab run beside it, labelled.
- **What failing looks like:** "the site loads in 0.3 s"; a Lighthouse score with no profile; a field p75 with no date; a site-wide number offered as the answer to "is the homepage fast".
- **Watch it fail first:** our own warm trace is the demonstration. It measured LCP 328 to 376 ms, which is a good number, and it is a desktop cloud browser on a fast link in Milan - a device and a network that no visitor holds. The rule's check, applied to that report, is what turns "the site is fast" into "the site is fast on a machine that is not the visitor's", which is the true sentence.

**The report line a lane pastes:**

```
5.8: <page>, <mobile|desktop|low-end>, p75 <value> (<field: source, n | lab: profile, throttle>),
date <date>, threshold <value>, comparison <vs last week|last release>, verdict <pass|fail|no field data>
```

## 5. The failure it prevents

- **The failure:** the site is declared fast on a machine nobody uses, the phone experience is three times worse, and nobody finds out until the complaint - which, for a tool site, is a visitor who leaves rather than a message.
- **The evidence:** the reel's three generated pages scored 81, 86 and 97 on mobile PageSpeed and none of them scored 100 anywhere; the harvest's caveat is that the numbers were read off a screen rather than measured by us. Our own numbers are one cloud browser in Milan. Both are reasons to measure rather than benchmarks to quote.
- **What it cost:** nothing measured, because no field data exists. The cost is prospective and specific: our heaviest pages are browser tools that do real work on the visitor's device, and a desktop lab run cannot see the cost of compressing a 12-megapixel photo on a mid-range phone.

## 6. When it does not apply

- **A lane reporting its own work** - because a tool call's duration is a fact about the lane, not about the visitor; the rule's agents half says to report it as the lane's, with its own device and network named if they matter.
- **A single request's latency from a server** - because the subject is the server, and the number is a server metric (5.3's rule applies to how it is reported, not this one).
- **A build-time budget** - because the build cannot see a visitor; 5.12 owns it and this rule owns what the budget is calibrated against.
- **A brand-new page with no visitors** - because there is no field data and cannot be; the lab run with both profiles is the whole of the evidence, and it is labelled lab.
- **Never** is the answer for "we will check on a phone later". The phone is the device, and a lab profile at 4x CPU is available in every browser today.

## 7. Worked example, from our own site

**What exists, measured 24 Dec 2026:** one cloud browser, config-b, desktop viewport, no throttle, Cloudflare POP MXP (Milan). Four loads.

| Page | LCP | TTFB | Long tasks | Class |
| --- | --- | --- | --- | --- |
| `/en/` (three runs) | 376 / 332 / 328 ms | 292 / 272 / 285 ms | 0 | **lab, desktop, unthrottled** |
| `/ar/` | 340 ms | 288 ms | 0 | **lab, desktop, unthrottled** |
| `/en/` cold, fresh browser | not captured | 1,947 ms | not captured | **lab, desktop, cold** |

**What this is:** the best case, on the fastest class, on a network that may be a continent away from the visitor, with no field sample behind it. **What it is not:** the site's speed. The honest sentence a lane can write from it is: "on an unthrottled desktop in Milan the site paints its largest element in 328 to 376 ms; the mobile and field numbers do not exist yet."

**The three things that would change the picture, and none of them is available here:**

- **A mobile profile.** The cloud browser exposes no CPU or network throttling (5.11 records this), and the PageSpeed Insights API answered `CRAWL_HTTP_429` without a key. A Lighthouse mobile run from any machine with Chrome would produce it, and that is the first thing to do.
- **A field sample.** No CrUX data exists for the site. PageSpeed's field block, when it has a sample, is the verdict, and it comes split by device.
- **A heavy app page.** Every measurement so far is a text page. The photo compressor, the PDF tools and the SVG editor do real work in the browser, and their cost on a phone is the number this rule actually cares about.

## 11. The named page list, for our site

A monitoring list is a decision about which pages represent the site, and for 644 pages the list is short. The shape:

| Page | Why it is on the list | Class to watch |
| --- | --- | --- |
| `/en/` | the front door, and the page every share lands on | mobile first |
| `/ar/` | the other front door, with different text length and font | mobile first |
| `/en/about/` | 5,865 elements, the heaviest DOM on the site | mobile |
| `/en/group/<slug>/` (one per group, or the largest) | the list pages, where the app list is rendered in full | mobile |
| `/en/photo-compress/`, `/en/pdf/`, `/en/invoice/` | the three heaviest client-side tools | low-end |
| `/en/sign/`, `/en/svg/` | canvas and interaction-heavy pages | low-end |

Six rows, not sixty. The point of a named list is that it can be looked at, and a list of sixty pages is a dashboard nobody reads - which is the failure RU-2 names.

**How to choose the rows:** the pages that are linked most (the homepage and the group pages), the pages that are heaviest (the about pages, by element count), and the pages that do the most work in the browser (the tools). Those three questions produce a list of five to eight rows, and the list is reviewed when the site's structure changes rather than every month.

## 12. Thresholds, alerts and the period comparison

A threshold is a number that makes something happen, and the "something" should be a person looking at the page rather than a graph turning red. Three rules for setting them:

1. **Set the threshold at the budget, not at the current value.** If LCP's budget is 2.5 s, the threshold is 2.5 s, even if the page currently measures 1.1 s - a threshold set at the current value fires on noise and is ignored within a month.
2. **Fire on a period, not a sample.** "Mobile LCP p75 above 2.5 s for seven consecutive days" is an alert; "a single slow load" is a distraction. The period is what makes a threshold survive a bad night on a mobile network somewhere.
3. **Compare against the previous period and the previous release.** A number that is 200 ms worse than last week and 40 ms better than the release before is a different story from one that is 200 ms worse than both, and the comparison is what tells the two apart.

**What the alert should contain:** the page, the device class, the value, the threshold, the period, and the link to the field dashboard filtered to that page. An alert without a link is a notification that produces a search.

## 13. The agents half: a lane reporting its own device

The rule's second scope is a lane's report about itself, and it fails in a specific way: a lane measures its own work on a fast machine with a warm cache and reports it as the user's experience.

- **A tool call's duration** is a fact about the lane, and it should be reported as one: "the search took 640 ms on this machine" rather than "the search is fast".
- **A page load in a cloud browser** is a lab measurement on a machine whose region may be a continent from the visitor's. Our own trace is exactly this: Milan, unthrottled, 328 ms. The lane must say so, and it does, because 5.11's file carries the caveat.
- **A build's duration** is the lane's machine, not the deploy target's; it is useful for the lane's own planning and meaningless as a claim about the site.

**The sentence to avoid:** "it works on my machine" is a joke about reproducibility, and this rule is the performance version of the same failure. The fix is one line in the report: whose device, which network, which cache state.

## 14. The monitoring table a lane keeps

```
5.8 - field monitoring

site:        <origin>
window:      rolling 28 days (CrUX) | <vendor window>
date read:   <YYYY-MM-DD>
source:      <URL of the field report>

page                     class    LCP p75   INP p75   CLS p75   n       threshold   vs last period
/en/                     mobile   -         -         -         -       2.5 s       -
/ar/                     mobile   -         -         -         -       2.5 s       -
/en/about/               mobile   -         -         -         -       2.5 s       -
/en/photo-compress/      low-end  -         -         -         -       2.5 s       -

lab beside it (same pages, same classes):
/en/  mobile lab LCP <ms> (profile, throttle, date)
```

**The empty cells are the point.** A table with dashes in the field columns and a date at the top says, unambiguously, "the verdict is pending and here is what is missing". A table with a lab number typed into the field column says the opposite, and it is the mistake this rule exists to prevent.

## 15. The objections a lane will raise

**"We have no traffic, so there is no field data."** Then the lab run with both profiles is the evidence, and the field verdict is pending. That is a complete answer, and it is a better one than a lab number dressed as field.

**"PageSpeed says 98, so the page is fine."** PageSpeed's score is a lab score against a simulated profile. Its field block, when present, is the verdict; the score is a comparison tool.

**"Mobile and desktop numbers are close, so the split does not matter."** Then the split will confirm that in one line, and the day it stops being true is the day the split earns its place. Our own numbers are desktop-only, so we do not know.

**"Monitoring is expensive."** CrUX is free for public origins, PageSpeed's field block is free, and a synthetic monitor is a scheduled request. The expensive part is a vendor's RUM product, and 6.4's rule applies: audit with the free check before buying.

**"Our visitors are developers on fast laptops."** Then the phone user arriving from a shared link is the visitor this rule protects, and the device split is how the site finds out how many of them there are.

**"A single page's number is noise."** At small n it is; that is why the table carries n, and why a threshold fires on a period rather than on a sample.

## 16. Starting from nothing, in one afternoon

The rule is owed, and the path from owed to proven is short enough that a lane should not leave it owed for a second week:

1. Open PageSpeed Insights for `/en/`, `/ar/` and one heavy app page. Screenshot the field block if it exists, note if it does not, and copy the lab numbers with their profile.
2. Run Lighthouse mobile (the preset is 4x CPU, Slow 4G) on the same three pages from a machine with Chrome, and save the reports as JSON into `intake/`.
3. Write the six-row table with whatever is filled and dashes where nothing is.
4. Put the date and the source URLs at the top.
5. Send it to the parent as the artifact, and change this rule's status from owed to proven for the pages measured.

**What that produces:** a lab verdict for three pages on a phone profile, a field verdict pending, and a list with a threshold - which is the whole of what this rule asks for. It does not need a vendor, a budget or an account, and it is the difference between a number about our machine and a number about the visitor's.
## 17. Provenance

- **Sources:** ES-1 (Lighthouse is lab, the verdict is field p75) and RU-2 (a named list of pages under field monitoring, split by device, with a threshold and a period comparison), from the Spanish and Russian batch items; reel `Dg-rRy4gYxH` (15 Dec 2026) for the three-page comparison, with the harvest's caveat that the numbers were read off a screen.
- **Transcript status:** the reel was watched with audio and frames by the harvest lane; the PageSpeed numbers were read from the screen in the reel and are not verified by us, which the file states wherever it uses them.
- **What is mine:** the device classes and profiles, the named page list, the threshold and period rules, the report line, and the lab/field framing applied to our own numbers.
- **Where the claim was checked:** our own pages, 24 Dec 2026, lab, desktop, unthrottled - and nowhere else.
- **Owed:** a mobile-profile lab run for both language sides and for three app pages; the field block from PageSpeed, with its date and source URL; a monitoring list with thresholds; and a period comparison after the next release.

## 9. The device classes, in detail

Two classes are the minimum and three is better, and the difference between them is not the screen size - it is the CPU and the network.

**Mobile.** A mid-range Android from the last three years, 390x844, 4x CPU throttle, Slow 4G (roughly 1.6 Mbps down, 750 Kbps up, 150 ms RTT). This is the class that decides whether the site works, because it is where most visitors are and where every cost multiplies. Lighthouse's mobile preset is close to this and is the cheapest way to get it.

**Desktop.** No throttle, 1440x900. Useful for comparing a change and for catching layout problems, useless as a claim about the visitor. Every number in this playbook's speed section so far is this class.

**Low-end.** 6x CPU, Slow 3G, 360x640. Worth having for the pages that do work in the browser - an image compressor, a PDF parser, a canvas editor - because those are the pages where a 6x CPU throttle turns a 300 ms operation into two seconds and where the visitor on the oldest phone decides whether the tool is usable.

**What the classes are not:** they are not a substitute for field data. A profile is a guess about the visitor dressed as a device; the field number is the visitor. The profile's job is to make a change comparable, the field number's job is to say whether the change mattered.

## 10. Field data, and what it cannot tell you

Real-user monitoring and CrUX both aggregate, and aggregation has four costs a lane must know:

- **It is lagged.** CrUX reports a rolling 28-day window; a fix deployed today is not visible for a week and not fully visible for a month. A lane that expects the number to move on deploy day will conclude the fix failed.
- **It is per origin by default.** A site-wide p75 mixes the homepage with the heaviest app page. The URL-level breakdown is what makes it a finding.
- **It is sparse on small sites.** A site with a few hundred visits a week may have no CrUX sample at all, and then the field answer is "no data", which is a result rather than a pass.
- **It is biased by who visits.** If our visitors are mostly on desktop because the site is shared in developer communities, the field number will look better than the experience of the phone user who arrives from a message - and the split by device is the only thing that shows it.

**What to do about all four:** report the field number with its window, its page, its device split and its n; keep a lab run beside it for the same page and class; and treat a disagreement between them as information rather than as an error - a lab LCP of 300 ms and a field p75 of 2.8 s means the visitors' devices and networks are not the lab's, which is the whole point of the rule.

## 18. When lab and field disagree, that is the finding

The most useful thing this rule produces is not a number; it is the gap between two numbers about the same page.

**Lab good, field bad.** The page paints in 300 ms on a desktop and takes three seconds for the median phone. The gap is the visitor's device and network, and the response is not to re-run the lab - it is to look at what the page does that costs on a phone: a font that is not subset, a script that parses a large JSON, a layout that reflows, an image that is not sized. The lab will never show it, because the lab has a fast CPU.

**Lab bad, field good.** The lab profile is harsher than the actual audience - a developer-heavy site, or a page whose visitors are all on desktop. Then the lab's job is comparison between releases and the field's job is the verdict, and the rule's four-part line keeps them apart instead of averaging them.

**Both bad, different pages.** The homepage is fine and the app page is not. That is the case a site-wide p75 hides, and the named page list is what finds it.

**Both good, and one page nobody watches.** The most common failure of monitoring is coverage rather than accuracy: the pages on the list are fine and the page that got slow last month is not on the list. The list is reviewed when the site's structure changes, which is the only time it can go stale.

**How to write it down:** one line per page, lab and field side by side with their dates and their sources, and a sentence naming the gap and what it suggests. That sentence is the analysis; the numbers are the evidence for it.

## 19. What the three generated pages teach, and what they do not

The reel's comparison - three models, three one-page restaurant sites, mobile PageSpeed 81, 86 and 97 - is useful for one reason and misleading for another.

**Useful:** none of the three scored 100 anywhere, and the failures were different in each case. One had a hero image taking five seconds; one jumped while it loaded and had no meta description; one had neither problem and still was not perfect. That is the argument for a person reviewing rather than a score being trusted, and it is the argument this rule makes about the lab score.

**Misleading if quoted as a benchmark:** the numbers were read off a screen in a reel, on one run each, on pages we cannot inspect, with no device profile stated. They are a reason to measure our own pages, not a comparison our pages can be placed in. A lane that writes "we are better than the 81" has compared our measurement to somebody else's screenshot, which is the same category error as a population defined by one of its members.

**What to take from it:** the three failure shapes - an oversized hero image, a layout that shifts, a missing description - are the three most common ones on a generated page, and each has an owner in this playbook (5.5, 14.7's grid, 6.2's sentences). The reel is a checklist of what to look for; our own measurement is the verdict.

## 20. The sentence this rule exists to prevent

"The site loads in 0.3 seconds." It is a sentence about a laptop in Milan, written as a sentence about a phone in Damascus, and it is wrong in the direction that flatters us. The rule's whole apparatus - the device classes, the named pages, the field source, the date, the threshold, the period comparison - exists to make that sentence impossible to write honestly, because every version of it now has to carry the device it was measured on.

And when the field number finally exists, that sentence gets a second half: the phone's number, on the page that matters, with the date beside it. Until then, the first half is a lab result and the file says so in every line that carries it.

**One practical closing note:** the four-part line - page, class, field-or-lab, source, n, date - takes longer to write than "the site is fast" and shorter than the argument that follows when the two disagree about whose machine was measured. That trade is the rule.

Which is also why the table in section 14 leaves the field columns empty rather than filling them with a lab number that would look complete.
