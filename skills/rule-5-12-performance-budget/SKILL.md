---
name: rule-5-12-performance-budget
description: "Rule 5.12 of the Warsha playbook: a performance budget is a number the build fails on, not a number someone remembers, and it is kept in three families - bytes per route, lab metrics on named URLs, and field metrics from real visitors. Use when a page is added, when a build script or CI is touched, when someone asks whether the site got slower, and before any release that adds a script, a font or a route. Carries the source, the steps, the gate, the failure it prevents, and a worked example from our own site."
primary-agent-roles: [task_agent]
---

# Rule 5.12: A performance budget is a number that fails the build

**Scope:** [site]
**Door:** instruction (two independent sources, 24 Dec 2026), with no incident of ours yet
**Status:** no artifact yet for the gate itself; the numbers it would gate on are measured in section 7 and one of them already fails

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Every route we ship has a byte budget, and the build fails when a route exceeds it. The budget lives in a file in the repository, it is checked by a command that exits non-zero, and it covers three families: the bytes a route transfers, the lab metrics measured on named URLs, and the field metrics real visitors produce. A number that lives in a document and not in a failing command is not a budget; it is a hope with a decimal point.

Stated as what it forbids:

- It is broken by a budget that exists as a sentence in a review comment and not as a number in a file the build reads.
- It is broken by a check that prints the overage and exits 0, which is the most common way a budget becomes decoration.
- It is broken by a budget that covers only the JavaScript and not the HTML, the CSS, the fonts and the images, because the page the visitor waits for is the sum and the sum is what grew.
- It is broken by a budget set so far above the current weight that it cannot fail, which is the same as no budget and feels like diligence.
- It is broken by a budget set below the current weight on the day it lands, so the build is red before anyone touches it and the gate is switched off within a week.
- It is broken by a budget that applies to one route, when the site has a page per app and the page that grew is the one nobody looked at.
- It is broken by measuring the lab and calling it the field, or by measuring one and claiming the other.
- It is not broken by a route that exceeds the budget with a recorded exception that names the reason, the owner, the amount of the overage and the date the exception expires.
- It is not broken by a budget that is tightened on a date, because a budget that only ratchets down is the point.
- It is not broken by a page that is under budget and still slow, because that is 5.3's business and 5.3 is measured separately.

The unit is the route, and the number is the compressed bytes the route and its first-load assets transfer. Both halves of that sentence are load-bearing: per site hides the page that grew, and uncompressed bytes flatter a page with a lot of repetition.

## 2. Why it exists

The rule comes from two writers in two languages, independently, which is the reason it is a rule and not a preference.

- Source: UA-1, Nazar Boyko, 8 May 2025, batch record `intake/batches/03-spanish-portuguese.md`'s neighbour in `intake/batch-ledger.md` (5.12). His three families: assets by gzipped size per route, lab metrics on representative URLs, and field metrics from real users.
- His opening example, which is the whole rule in one story: a project that started at 90 KB of initial JavaScript and shipped 1.4 MB eight months later, with Lighthouse at 58, and nobody ever made one bad decision. Every commit was reasonable. The total was not.
- Second source: Marco Marzaduri, in Italian, https://marzaduri.me/prestazioni-web/, stating the same practice independently. Two writers in two languages arriving at the same discipline is evidence the discipline is not one person's taste, which is the artifact 7.1 asks for.
- His line, in English: the budget is a number that fails the build. The gloss: a threshold nobody enforces is a preference, and a preference loses to every deadline.
- Door: instruction. No incident of ours yet, and section 5 says so rather than inventing one. The rule entered because two sources state it as a condition of shipping, and because our own measurements in section 7 already show a route that a budget would have caught.
- **My reading:** the three families are his. The ratchet policy in step 6, the exception record in step 5, the decision to set the first budget at current weight plus headroom rather than at an aspiration, the exact gate script in section 3, and the worked example in section 7 are mine. The claim that a budget set below current weight gets switched off within a week is my inference from how gates fail in practice, marked here as an inference and not as his claim.

What the rule is protecting: the visitor's time, and the team's ability to say what the site weighs. The second one is the part people miss. A site whose weight nobody can state is a site where every conversation about speed is a conversation about impressions, and impressions lose to features.

There is a third thing it protects, which is specific to us. Warsha is 311 apps behind one shell. The shell is what every visitor pays for, on every page, before any app's own code. A budget per route is the only mechanism that notices when the shell grows, because the shell's growth is invisible in any single app's review and visible in every route's bytes at once.

## 3. The steps

The steps build a gate, because the rule is a gate. A lane that only measures has done half of step 1 and none of the rest.

1. **Decide the routes the budget covers, and name them.** Not "the site": a list. The two homepages (`/ar/`, `/en/`), one app page per language (`/ar/<slug>/`, `/en/<slug>/`) for at least three representative apps, the about page, and any route that is linked from the home page. Write the list in the budget file with the route patterns, because a pattern is what lets a new app page be covered without anyone remembering to add it.
2. **Measure the current weight of every route in the list, and write the numbers down before setting any threshold.** The measurement is the compressed transfer size of the document plus the first-load CSS, JavaScript, fonts and images, and it comes from a real request, not from a folder listing. Two commands do it for a static site:
   ```
   # document, as the network sees it
   curl -s -o /tmp/route.html -w '%{size_download}\n' https://warsha-4ye.pages.dev/en/
   gzip -9 -c /tmp/route.html | wc -c
   # every first-load asset the document references, compressed
   grep -o 'href="[^"]*\.css"\|src="[^"]*\.js"' /tmp/route.html | sed 's/.*="//;s/"//' | \
     while read -r a; do curl -s "https://warsha-4ye.pages.dev$a" | gzip -9 -c | wc -c; done | \
     awk '{s+=$1} END {print s}'
   ```
   The number to write down is the sum, per route, with the date and the build stamp it was taken on. A number without its build stamp cannot be compared to the next number, which is how a regression hides.
3. **Set the first threshold at the measured weight plus a named headroom, and write the headroom's reason.** Not at the aspiration. A budget set at 100 KB when the homepage is already 210 KB is a red build on day one, and a red build on day one is a gate that gets commented out. The honest first version is `measured + headroom`, with the headroom small enough to be a constraint: 10 to 15 per cent, and a date by which the threshold drops to the target. The target is the number the site should weigh, and it lives in the same file next to the threshold so nobody confuses the two.
4. **Write the gate as a script in the repository, and make it exit non-zero.** The script reads the budget file, measures the built output, prints one line per route, and exits 1 if any route is over. It runs on every build, before deploy, not on a schedule and not by hand. A minimal version for a static site, in Node with no dependencies, reading the build output directory:
   ```js
   // scripts/budget.mjs
   import { readFileSync, readdirSync, statSync } from 'node:fs';
   import { gzipSync } from 'node:zlib';
   import { join } from 'node:path';
   const budget = JSON.parse(readFileSync('budget.json', 'utf8'));
   const gz = (p) => gzipSync(readFileSync(p), { level: 9 }).length;
   let failed = false;
   for (const [route, limit] of Object.entries(budget.routes)) {
     const dir = join('dist', route);
     const files = walk(dir);                      // every file the route's document references
     const total = files.reduce((s, f) => s + gz(f), 0);
     const over = total - limit.bytes;
     console.log(`${route} ${total} / ${limit.bytes} ${over > 0 ? 'OVER' : 'ok'}`);
     if (over > 0) failed = true;
   }
   if (failed) { console.error('budget: at least one route is over. See budget.json for the limit and the exception list.'); process.exit(1); }
   ```
   The script's exact shape is less important than three properties: it reads thresholds from a file, it prints a number per route, and its failure is an exit code rather than a sentence. A gate whose failure is a warning is a gate that runs and does nothing.

### The budget file's own shape

One file at the repository root, `budget.json`, with four keys and no prose:

```json
{
  "measured_on": "2026-12-24T19:00:00+03:00",
  "build": "32404c484c977b85",
  "routes": {
    "/en/":        { "bytes": 24000, "target": 90000,  "tighten_on": "2027-01-15", "headroom": "+15% over measured 82,468" },
    "/en/about/":  { "bytes": 95000, "target": 95000,  "tighten_on": null,      "headroom": "none: measured 79,836 + 15%" }
  },
  "exceptions": [
    { "route": "/en/app/piskel/", "over_by": 18400, "reason": "piskel bundle, vendor-controlled", "owner": "site lane", "expires": "2027-02-01" }
  ]
}
```

The file is JSON rather than YAML because a gate that cannot parse its own thresholds fails open in the worst way, and JSON has no indentation semantics to get wrong. The `build` field is the build stamp the measurement was taken on: it is what makes the number comparable to the next one, and a route whose measurement has no stamp is a route whose threshold was set from memory. The `headroom` field is prose and it is there so the next lane can see why the number is what it is without reconstructing the reasoning; a threshold with no explanation is a threshold nobody will dare lower.

### What a lane does when a route is over

Four responses, in order of preference, and the fourth is the one that gets abused:

1. **Make the route smaller.** Find the asset that grew, and either remove it, lazy-load it (5.5), or move it off the critical path (5.6). This is the answer nine times in ten, and it is the only answer that makes the site better.
2. **Make the threshold honest by moving the target.** If the route's job genuinely needs the weight, the target changes in a commit that says why, with the old and new number in the message. That is a decision, recorded, and it is allowed.
3. **Record an exception with an expiry.** For weight a lane cannot remove this month, with the owner named. The exception is a debt with a date, not a permission.
4. **Raise the threshold to whatever the route weighs now.** This is how budgets die. It looks like the same thing as option 2 and it is not: option 2 changes the target with a reason, option 4 changes the ceiling with a shrug, and after three of them the file is a list of current weights with the word "budget" at the top.
5. **Write the exception path before the first exception is needed.** An exception is a line in the budget file: the route, the overage, the reason, who owns it, and the date it expires. The script reads the list and prints `ok (exception, expires <date>)` instead of `OVER`. Two rules about exceptions: an expired exception fails the build, and an exception with no expiry is not accepted. Without this path, the first legitimate overage becomes a threshold raise, and a threshold raise is how a budget dies: the numbers only ever move up, one reasonable decision at a time, which is the 90 KB to 1.4 MB story with a different cast.
6. **Ratchet the threshold down on a date, and make the ratchet a commit.** Every threshold carries a `tighten_on` date and a `target` value. On that date a lane lowers the threshold to the target or to the current weight, whichever is higher, and the commit says which. A budget that is never tightened is a budget that measured the past.
7. **Add the lab metrics as a second gate, on named URLs, with the same file.** Lab metrics are measured on a named URL with a named profile: LCP 2.5 s, FCP 1.8 s, INP 200 ms, CLS 0.1, at the 75th percentile of the lab run, on mobile emulation, on a named connection profile. Those numbers come from 5.3 and are not re-decided here; 5.12 says where they are enforced. A Lighthouse CI assertion file is the ordinary instrument, and the assertion that matters is the one that exits non-zero.
8. **Add the field metrics as the third family, and treat them as the truth.** Field metrics are what real visitors experienced: the same metrics at p75 over a rolling 28-day window, per device class. They cannot be produced by a build, so their gate is a review trigger rather than an exit code: a weekly read, a written number, and a rule that a p75 regression of more than 10 per cent opens a task. The reason the field is the truth is that the lab is one device on one connection and the field is the visitors we actually have, and 5.8 owns the monitoring half.
9. **Publish the numbers where the next lane will read them.** The budget file is the source; the index line for this rule points at it, and the report of any release that touches a route in the list quotes the before and after. A number that lives only in a CI log is a number nobody reads.

**The gate, stated as the one line a lane pastes into its report.** `Budget: <n> routes measured, <n> ok, <n> over, <n> exceptions (expiring <dates>); worst route <route> at <bytes>/<limit>; measured on build <stamp>.`

### What counts as a route's weight

This is the part lanes get wrong, so it is written out. A route's weight is the sum of the compressed bytes of:

- the HTML document, as served;
- every stylesheet the document loads before first paint;
- every script that runs before the page is interactive, including the framework runtime and any app's own entry chunk;
- every font file actually used above the fold, and any font preloaded;
- every image in the first viewport, at the size it is served.

It does not include: images below the fold, fonts a page never uses, scripts deferred to an interaction, or anything loaded only after the visitor acts. Those belong to 5.5 and 5.6, which own lazy loading and the transport. The distinction matters because a budget that counts everything is a budget that punishes a heavy app for existing, and a budget that counts nothing but the document is a budget that misses the framework.

### The three families, and why one is not enough

- **Bytes** catch the cause early and cheaply. They run in the build, they need no browser, and they fail on the commit that adds the weight rather than on the release that ships it. Their weakness is that bytes are not time: a page can be small and slow.
- **Lab metrics** catch the effect on a known device. They need a browser, they are slower, and they are noisy enough that a single run is not evidence. Their weakness is that the lab is not our visitors.
- **Field metrics** catch what actually happened, at the cost of arriving late and being unactionable on their own. Their weakness is that by the time they move, the commit that moved them is a month old.

A team with only bytes ships fast pages that are slow for reasons bytes do not show. A team with only field metrics finds out after the release. The three together are cheap, and each one's weakness is the next one's strength, which is why the rule is three families and not a favourite.

### Picking the headroom and the target

Two numbers per route, and they answer different questions. The **target** is what the route should weigh: the shell plus the app's own entry chunk plus the fonts it uses, measured on the leanest comparable route we already have. The **threshold** is what the build enforces today, and it is the target plus the headroom the team can justify in one sentence.

- The headroom is 10 to 15 per cent for a route that is already at or near its target, and it exists to absorb the ordinary churn of a week's work without a red build every other day.
- The headroom is larger only when it has a named cause: a route mid-migration to a lazy-loaded shell, or an app vendor's bundle we do not control. The cause goes in the file next to the number, with the date the headroom drops.
- The headroom is never "whatever it weighs now plus fifty per cent", because that is a threshold with no target behind it and it will never tighten.
- The target is written even when it is unreachable this quarter. An unreachable target is a plan; a missing target is a threshold that drifts upward forever, because the only number left to compare against is last week's weight.

The test of a good pair: a lane reading the file can say what the route should weigh, what it is allowed to weigh this month, and when the second number becomes the first. If it can only say the second, the file is a ceiling and not a budget.

### The field read, in practice

Field metrics arrive late and are the only family that measures our visitors rather than a test device, so the read has a fixed shape. Once a week, on the same day, for the same routes: p75 for LCP, INP and CLS, per device class, over a rolling 28-day window, with the date and the build-stamp range written beside each number. Compare to the same read four weeks earlier and to the read on the day the current release shipped. A regression over 10 per cent opens a task with the route and the metric in its title, and the task is assigned before the read is closed. Two things the read does not do: it does not blame a single commit, because the window is 28 days and the commit is long gone, and it does not replace the lab, because the lab is what tells a lane which change to make.

### When a route is renamed or removed

The budget file is a list, and lists rot. A route that was deleted leaves a threshold that never fails, and a route that was renamed leaves a threshold measuring nothing, which reads as a healthy route in every log. The gate's output therefore prints the route it measured and the file it found, and the review that lands a rename deletes the old entry in the same commit. A budget file with entries for routes that no longer exist is not a smaller problem than a budget file with no entry for a route that does: both are a gate that is quiet about the thing that changed.

## 4. The check

- **What to measure:** for each route in the list, the compressed bytes and the limit; then the number of routes over their limit with no valid exception. Two numbers: routes over, exceptions expired.
- **Where the numbers come from:** `budget.json` for the limits, the build output for the bytes, the CI log for the run, and the field dashboard for the third family. Every number carries the build stamp and the date.
- **What passing looks like:** `over=0, expired_exceptions=0`, every route printing its bytes and its limit, and the lab assertions green on the named URLs at the named profile. For the field family: a p75 number with a date and no regression over 10 per cent since the last read.
- **What failing looks like:** a route printing `OVER` and the build exiting 0; a threshold that has not changed in six months while the site gained two hundred apps; an exception with no expiry; a budget file whose newest route is missing, so the page that grew is simply not in the list; a lab run whose assertions were set to `warn` instead of `error`.
- **Watch it fail first:** before the gate is trusted, break it on purpose. Add 200 KB of junk to one route's output, run the gate, and confirm it exits 1 and names that route. Then restore, run again, confirm it exits 0. Both runs go in the report. A gate never seen failing is a gate that may be measuring nothing, and the failure mode here is specific: a script that walks a directory the build no longer writes prints `0 / 40000 ok` for every route and looks healthy.
- **And the pair belongs to the bytes it was run on:** a gate that has been edited is a gate that has not been calibrated, so its earlier rows are void and the two runs are made again (7.28). The same rule covers the mirror failure, a number named for a property it does not have: the door lane's clipping gates measured `scrollWidth` on a flex control and reported a label clipped that was drawn whole, on 25 Dec 2026. An instrument that reports is not yet an instrument that can report the other way.
- **The second half of the check:** take the largest route and ask which commit made it largest. If the answer is "the framework, at the start", the budget is doing its job on the shell and the question is 5.6's. If the answer is a commit nobody can name, the budget was not there when it mattered, which is the case for the rule rather than against it.

## 5. The failure it prevents

- **The failure:** a site that gains weight one reasonable commit at a time until it is slow, with no single decision to point at and no number that ever said stop.
- **The evidence:** the source's example, a project from 90 KB of initial JavaScript to 1.4 MB in eight months with Lighthouse at 58, and no bad decision in the history. The measurement is his, from 8 May 2025, and it is quoted as his.
- **What it cost:** in his example, a site that had to be fixed as a project rather than as a commit. The cost is not the bytes; it is that the fix is a quarter of work nobody planned, and that every conversation about it starts from "how did this happen" with no answer available.
- **The cost in our own terms, which is measurable and is in section 7:** `/en/about/` at 384,251 bytes of HTML, 79,836 compressed, against a homepage at 71,712 bytes. The about page is five times the homepage and nobody decided that. A budget with the about page in its route list would have failed on the commit that did it.

## 6. When it does not apply

- **A prototype or a throwaway page** that will never be served to a visitor - because a budget on a spike measures the spike; do not add the route to the list, and do delete the spike.
- **A route that legitimately needs more than its budget**, such as a page that embeds a tool - because a budget is not a prohibition; record an exception with the reason, the owner, the overage and an expiry, and let the gate read it.
- **A build that cannot run a browser**, such as a minimal CI container - because the lab family needs one; the bytes family still runs, and the lab family runs on a schedule or on a lane's machine, with the number recorded. Skipping the bytes family is not an option.
- **A route whose weight is dominated by content the owner supplied**, such as a page of long-form text - because the bytes are the content; the budget applies to the shell and the assets, and the content is measured separately with the HTML compression ratio named.
- **Never** is the answer for the case "we are in a hurry this week". A budget suspended for a week is a budget that is suspended for the week that ships the regression, and the substitute is an exception with an expiry, which costs one line and keeps the gate honest.
- **When the rule seems impossible**, the substitute is to set the first budget at the measured weight plus headroom and report the target as a separate number. A lane that cannot bring a route under its target today has not failed the rule; a lane that removes the gate has.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `warsha-4ye.pages.dev`, by this repository's lanes, with `curl` and `gzip -9`:**

- `/en/`: 71,712 bytes of HTML, 0 `<img>` elements in the document. The English homepage is text, and the apps load their own assets.
- `/ar/`: 81,700 bytes of HTML. The Arabic homepage is 10 KB heavier than the English one, which is the first number worth a question: same apps, same shell, different weight.
- `/en/about/`: 384,251 bytes of HTML, **79,836 bytes compressed**, 5,865 DOM nodes, depth 13, and a largest parent of 625 children (`div.shell-sheet`).
- `/ar/about/`: 482,387 bytes, 5,865 DOM nodes. The Arabic about page is 98 KB heavier than the English one, uncompressed, for the same content.
- `/en/`: 1,565 DOM nodes, largest parent 625 children.

**What a budget would have said on the day these were taken.** With a first threshold set at the homepage's measured weight plus 15 per cent, `/en/about/` fails by roughly 2.4 times the homepage's total, and it fails on the route whose weight nobody chose. That is the finding, and it is why the rule is written as a gate rather than as a target: the about page did not get heavy because someone decided it should be; it got heavy because nothing was counting.

**The DOM half, which is 5.10's number and this rule's gate.** 5.10 holds the budget at 1,500 nodes, depth 32, and no parent over 60 children. Measured against that, both about pages are at 5,865 nodes, which is 3.9 times over, and at 625 children, which is 10.4 times over. The homepage is at 1,565 nodes, already over before anything else loads. So the first version of our budget has a real problem to solve rather than a hypothetical one: the gate would fail today on the node count, and the honest way to land it is to set the byte budgets at measured-plus-headroom, land the node budget as a separate failing check with its own task, and write both in the same file so the next lane sees them together.

**What a lane should have done differently.** The route list should have existed before the about page was built, and the about page's HTML should have been a page of text rather than a page that builds 5,865 nodes to show it. Neither of those is a decision anyone made badly; both are decisions nobody was in a position to make, which is exactly the failure class this rule names.

**What to do the next time a route is added.** Measure it on the day it lands, add it to `budget.json` with its threshold, and let the first commit that grows it fail. The cost of doing that is one curl and one line. The cost of not doing it is the about page.

## 8. Provenance

- **Sources:** UA-1, Nazar Boyko, 8 May 2025, in `intake/batch-ledger.md` (5.12), for the three families and the 90 KB to 1.4 MB example. Second, independent source: Marco Marzaduri, Italian, https://marzaduri.me/prestazioni-web/, read 24 Dec 2026 by the research lane. Batch records: `intake/batches/03-spanish-portuguese.md` and `intake/batches/07-japanese-italian-polish-vietnamese-ukrainian.md`.
- **Transcript status:** not applicable; both sources are written pages, read at the source. The 90 KB and 1.4 MB figures are his, quoted, and have not been re-measured by us.
- **What is mine:** the route-list step, the measure-before-threshold ordering, the decision to set the first threshold at measured weight plus headroom with a target and a tightening date, the exception record with a mandatory expiry, the gate script and its three required properties, the definition of a route's weight, the paste line, and the worked example's numbers, which are our own measurements.
- **What is theirs:** the three families, the claim that a budget must fail the build, and the example. The rule's sentence is a restatement of their practice in our terms.
- **Where the claim was checked:** the budget numbers in 5.3 (LCP 2.5 s, FCP 1.8 s, INP 200 ms, CLS 0.1) were checked against their own sources in `intake/rule-5-3-speed-budgets.md` and are used here rather than re-decided. The site measurements in section 7 were taken with the commands in step 2, on the date given, by lanes of this repository; they are quoted with their sizes and their DOM counts and are not estimates.
- **What this file does not have:** a gate in the repository. `budget.json` does not exist yet, so the rule has no artifact of its own beyond the measurements. Section 7 says so plainly, and the honest status line at the top says "no artifact yet" rather than claiming the gate exists.
