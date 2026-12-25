---
name: rule-7-13-plan-first-test-first
description: "Rule 7.13 of the Warsha playbook: plan first, test first. Use when a change is about to be made to code, a page or a system, and when a lane is about to fix something it has not yet seen fail. Carries the two orders - plan before the first edit, and the failing check before the fix - with the artifact each one leaves and the case where the failing check cannot be produced."
primary-agent-roles: [task_agent]
---

# Rule 7.13: plan first, test first

**Scope:** [both]
**Door:** incident. Reel `DfzUaJ1j38v`, 16 Nov 2026.
**Status:** **proven with its artifacts, in part, and owed for the rest.** The plan-before-the-first-edit half is proven tonight: this repository's batches each opened with a plan file before any skill was written, and the batch plans are the artifacts. The test-first half is **owed**: the repository has no test suite for the site, so "the check from 7.2 is watched failing before the fix" has not been run on a real defect. The artifact owed is one defect fixed with a check that was watched failing first, produced by the site lane.

Two orders, one rule. They are separable and both are load-bearing: a plan without a failing check is a plan for work that may not be needed, and a failing check without a plan is a fix whose shape was chosen by the error message.

## 1. The rule, stated so it can be broken

**A plan is written as a file before the first edit, and a check is watched failing before the fix is made.**

In the reel's words: «الإختبار الأول وبعدين الكود فبيمسك الغلط بدري» - the test first, then the code, so the mistake is caught early.

Broken by:

- An edit made before the plan exists, with the plan written afterwards to match what was done.
- A plan that is a description of the intended change rather than a sequence of steps with a check after each.
- A fix made without a check that failed first, so nobody knows whether the fix fixed the reported thing or something else.
- A check written after the fix and then "watched failing" by reverting the fix and re-running - which is legitimate only if the revert is real and the failure is recorded.
- A test that passes before the fix, which means it does not test the defect.

Not broken by:

- A one-line change with a plan that is one line. The plan's size follows the change's size; the existence of the file does not.
- A check that cannot be made to fail because the defect is environmental - provided the report says so and names what was tried.
- A revert-based failing check, when the revert is recorded and the failure is captured.

## 2. Why it exists

The reel's argument is about timing: a mistake caught before the code is written costs a sentence; caught after the code it costs the code; caught in production it costs the user. The plan is where the mistake is cheapest, and the failing check is what proves the mistake was real.

The two orders are also a defense against a specific failure of agent work: a lane that reads an error message and writes a plausible fix. The error message names a symptom; the fix that matches it may address a different cause. A check that fails before the fix, and passes after, is the only evidence that the cause and the fix are the same thing.

- **Source:** reel `DfzUaJ1j38v`, 16 Nov 2026, as recorded in the merged playbook's 7.13 entry: a writing-plans skill before a line of code, a test-first skill after it, and the line quoted above.
- **My reading:** the artifact list, the revert rule, the "plan size follows change size" clause, and the checks are mine. The two orders are the reel's.

## 3. The steps

1. **Write the plan file.** `plan/<what>-<date>.md`. The plan names: the outcome, the steps, the check after each step, and what would make the lane stop.
2. **Name the check before the first edit.** The check is a command, a measurement or a page read that returns a pass or a fail. If it cannot be named, the plan is not ready.
3. **Run the check and watch it fail.** Record the failure - the output, the number, the screenshot. A failure that is not recorded is a failure that will be argued about later.
4. **Make the smallest edit the plan allows.** One step, not the whole plan.
5. **Re-run the check.** It must pass, and the pass must be recorded next to the failure.
6. **Update the plan** with what happened. The plan is a live file during the work; it is not written once and abandoned.
7. **At close, the plan and the check's two states are the artifact.** A report that says "fixed" without the failing state has skipped the second order.

**Gate:** the plan file's timestamp is before the first edit's timestamp. That is checkable, and it is the gate.

## 4. The check

- **What to measure:** the plan file's existence and time; the failing check's recorded output; the passing check's recorded output.
- **Where the number comes from:** `git log --diff-filter=A -- plan/` for the plan's first appearance, the check's output in the artifact, and the commit that carried the fix.
- **What passing looks like:** "plan written 21:04, first skill committed 21:31, check `npx playwright test shelf` failed 3/5 at 21:12, passed 5/5 at 22:02".
- **What failing looks like:** a fix commit with no failing state recorded; a plan file whose mtime is after the code commit; a test added in the same commit as the fix.
- **Watch it fail first:** the site lane's own work tonight is the near miss. 8.1 was built and proven on a local build before any check was written for the live site, so the proof exists but the failing state does not - the check was never seen red. That is the pattern this rule forbids, and it happened in this repository's own lane. The green has to be on the input restored rather than on a different one: a red from one tree and a green from another are two experiments, and 7.28 owns that pair while this rule owns the order.

## 5. The failure it prevents

- **The failure:** a fix that matches the error message and not the cause, shipped with a check that was written to pass.
- **The evidence:** the reel's line; and tonight's near miss, where the local build's proof could not distinguish "the fix works" from "the local build differs from live".
- **What it costs:** a second defect, and a lane that cannot say what its check would have caught.

## 6. When it does not apply

- **A change with no observable behaviour** - a comment, a rename, a formatting pass: the check is that nothing changed, and the plan is one line.
- **A defect that cannot be reproduced** - the failing check is "reproduce it", and the plan's first step is to make it reproducible.
- **A change to a document or a skill** - the "check" is the review, and the failing state is the review's own objection. The repository's batches run this way: the plan, then the skill, then the parent's read.
- **Never** is the answer for a fix to a reported defect in code that has a test suite. That is the case the rule exists for.

## 7. The plan file, and what belongs in it

A plan that is a list of intentions is not a plan. The four fields that make it one:

1. **The outcome**, in one sentence, in the form a check can read: "the fourth shelf fits at 390 with the h1 at 24px", not "improve the mobile layout".
2. **The steps**, numbered, each one small enough that its check can be run before the next step starts. A step whose check can only run at the end is a step that will hide its failure.
3. **The check after each step**, named as a command or a measurement. "Run `npx playwright test shelf` and expect five passes"; "measure the cell height at 390 and expect 80px in Arabic".
4. **The stop conditions**, written before the work: what would make the lane stop and ask rather than continue. A plan without stop conditions is a plan that will absorb every surprise.

**What the plan must not contain:** a solution that has not been chosen. A plan with "either A or B" in a step is a plan that has not been decided, and a lane that executes it will choose under time pressure - which is the moment the choice is worst.

**Where it lives:** `plan/<what>-<date>.md`, in the repository, committed before the first edit. The path and the date make the plan findable later, and the commit makes the order checkable.

## 8. Why the order is checkable and the intent is not

The one thing a reviewer can verify without reading the work is the order: the plan file was added in a commit, and the code changed in a later commit. `git log --diff-filter=A -- plan/` gives the plan's first appearance; `git log --oneline -- <the code path>` gives the first change; the comparison is mechanical.

That is why the rule is about *order* and not about *quality*. A reviewer cannot tell from a diff whether the plan was good; a reviewer can tell whether it came first, and the order is the part that carries the discipline. A plan written after the fact is a rationalisation, and rationalisations are always plausible - which is exactly why the timestamp matters more than the content.

**The corollary:** a lane that writes its plan and then discovers the plan was wrong should update the plan, not delete it. The wrong plan, corrected in the open, is evidence that the plan did its job; a plan deleted and rewritten at the end is evidence of nothing.

## 9. Test first, in a repository with no test suite

The second order assumes a test suite. This repository has none for the site, so the rule has to be executed in a weaker form until one exists. The weaker forms, in order of strength:

1. **A check that can be run by hand and returns pass or fail.** A page read, a measurement, a screenshot comparison. "The fourth shelf is below the fold at 390" is a check that fails now and can pass later.
2. **A recorded failure.** The check's output, before the fix, in the artifact. This is what makes the check a check rather than an assertion.
3. **A revert test.** After the fix, revert it, run the check, watch it fail again, restore the fix. This proves the check is tied to the fix and not to something else that changed. It is the strongest form available without a suite, and it costs one extra run.
4. **A screenshot pair.** Before and after, at the same width, with the same instrument. For a layout defect this is the check, and the pair is the artifact.

**What the weaker form does not give:** regression protection. A hand-run check protects the fix once; a suite protects it forever. The rule's status line in this file says the second order is owed precisely because the repository has the weaker form and not the stronger one, and the honest thing is to say which form was used in each case.

## 10. Worked example: the h1 at 390

The open item in the direction file is a good case, because it is a real decision with a real check.

**The outcome:** the h1 is readable at 390 and the fourth shelf is still inside the first viewport.

**The check:** at 390, the fourth shelf's top edge is above the viewport's bottom edge, and the h1's rendered size is the decided value. Both are measurable from a screenshot and a computed style read.

**The failing state, as it stands:** with the h1 at 24px the h1 wraps and the fourth shelf's position is what the pins recorded. The check has not been run as a pass/fail pair, which is why the item is open rather than decided.

**What this rule asks for:** the check run before the change, its result recorded, then the change, then the check again. The direction file says the answer is pending; this rule says the check is what the answer will be judged by, and the check does not depend on which way the owner decides.

**The stop condition:** if the fourth shelf cannot stay in the viewport at any h1 size above 24px, the decision is not "bigger or keep it" - it is "the fourth shelf's cell height has to change", which is a different decision and belongs to the owner. That is a stop condition written before the work, and it is what keeps the lane from quietly changing the shelf to make the h1 fit.

## 11. The two orders are one rule because they share a failure

A plan without a failing check and a check without a plan fail the same way: the lane does work whose success it cannot state. In the first case the plan describes a change nobody can test; in the second the test passes and nobody knows what it was for. Both end with a lane reporting "done" and a reader unable to check.

That is why they are one rule with two orders rather than two rules. The plan says what would count as done; the check says whether it is. A lane that has one without the other has half a sentence.

**The practical test at close:** can the report name (a) the plan file and (b) the check's failing state? A close with both is a close a reader can trust. A close with one is a close that will be re-litigated.

## 12. What the reel's two skills actually are

The reel describes two skills - a writing-plans skill and a test-first skill - as the two halves of a workflow. Read as a repository instruction rather than as a tool recommendation, the pair says: **the discipline is split into two moments, and each moment has its own artifact.**

- **The first moment** is deciding what to do, and its artifact is the plan.
- **The second moment** is proving the thing to be done is real, and its artifact is a failing check.

A lane that merges the moments - planning while checking, checking while fixing - produces neither artifact cleanly, because the plan absorbs the check's findings and the check absorbs the plan's guesses.

**Where this repository has merged them, and paid:** the site lane's local-build proof. The build was made, then proven, and the proof was written to pass. Had the plan and the check been separate moments, the plan would have said "the live site serves the wrong stamp" and the check would have been a live request that failed - and the local build's success would never have been mistaken for the live site's.

## 13. A template for the plan file

```
# Plan: <the outcome, one sentence>
Date: <yyyy-mm-dd>
Scope: <site|agents|both>

## The outcome, as a check can read it
<one sentence; a number, a state, or a page read>

## Steps
1. <step>
   - check: <command or measurement> -> expect <result>
2. ...

## Stop conditions
- <what would make the lane stop and ask>

## What happened
- <filled in during the work: which checks failed, what changed, what the plan got wrong>
```

**Why `What happened` is in the template:** a plan that is only forward-looking is a plan that cannot teach. The section is filled in during the work and is the part the next lane reads.

**Why `Scope` is in the template:** this repository's rules are tagged `site`, `agents` or `both`, and a plan that does not say which it is cannot be checked against the right rules. A site plan answers to the site rules; an agents plan answers to this file.

## 14. How this rule meets the repository's other rules

- **7.2 (acceptance before the lane runs):** the check in 7.2 is the second order's instrument. 7.13 says when to run it; 7.2 says what it must be.
- **7.16 (plan read before the first edit):** 7.16 adds the reader and the correction. 7.13 is about order; 7.16 is about review, and neither replaces the other.
- **7.14 (apply in the session):** the plan's `What happened` section is the application - a plan that is not updated during the work has not been applied.
- **7.1 (a claim carries its artifact):** the plan file and the two check states are this rule's artifacts, and 7.1 is why they must be named in the report.
- **7.24 (three attempts):** the stop condition in the plan is what the third attempt is measured against. A plan with no stop condition turns three attempts into an unbounded search.

## 15. The failing check, written properly

A failing check is not "the page is broken". It is a statement that returns a value and a comparison that decides pass or fail. Four examples at the repository's level of precision:

- **A live request:** `curl -sI https://example.com/en/ | head -1` -> expect `200`; the failing state is `503`, and the pass state is `200`. One line, and both states are recordable.
- **A rendered measurement:** at 390, read the fourth shelf's top offset and compare to the viewport height. The failing state is `top > viewport`, and the pass is `top < viewport`.
- **A count:** `rg -c 'rel="manifest"' dist/index.html` -> expect `1`; the failing state is `0`, which is the direction file's install finding stated as a check.
- **A presence:** the file `dist/manifest.json` exists. The failing state is its absence, which is how the install claim was settled: the mechanism that delivers the capability is missing, and the check says so without an opinion.

**What all four share:** the check can fail today, the failure can be written down, and the fix's effect is visible in the same check. That is the whole requirement, and it is met without a test framework.

**What to do when the check cannot fail:** if the check passes before the fix, it is not the check for this defect. Write a different one, or say the defect is not reproducible and make reproducibility the plan's first step.

## 16. The cost of skipping the failing state

A fix without a failing state has three failure modes, and all three have happened in this repository's medium:

1. **The fix fixes something else.** The error message named a symptom; the change addressed a different cause; the symptom disappeared for a while. Without the failing state, nobody can tell whether the symptom went away because of the fix or because the conditions changed.
2. **The check was written to pass.** A check written after the fix tests what the fix does, which is circular. The local-build proof is exactly this: it proved the build, and the build was not the thing that was broken.
3. **The defect returns and nothing notices.** A hand-run check that passed once protects nothing afterwards. This is the difference between the weaker form in section 9 and a suite, and the reason the status line in this file separates the two.

**The cost of the failing state:** one run, and the discipline to record its output. That is the whole expense, and it is why the rule has no exceptions for "obvious" fixes - the obvious fixes are the ones that get skipped.

## 17. Two orders, one report

```
7.13:
  plan: plan/<file> written <time>, first edit <time>, order ok
  check: <the check>
    failing: <the recorded output>
    passing: <the recorded output>
  form: suite | hand-run | revert | screenshot pair
  stop conditions: <n> written, <n> hit
```

A report with the two orders filled in is a report a reader can check without re-reading the work. A report that says "fixed" and nothing else is the failure this rule exists for.

## 18. Provenance

- **Source:** reel `DfzUaJ1j38v`, 16 Nov 2026, as recorded in the merged playbook's 7.13 entry, with the line «الإختبار الأول وبعدين الكود فبيمسك الغلط بدري» quoted there.
- **Transcript status:** the reel was transcribed and read by the researching lane; this file quotes the merged playbook's summary. The audio's exact wording is not in this lane's hands, and the rule's status line says the second order has no artifact.
- **What is the reel's:** the two skills and their order, and the line about catching the mistake early.
- **What is mine:** the plan template, the four fields, the weaker forms for a repository with no suite, the revert test, the worked example, and the checks.
- **Where the claim was checked:** the plan half, in this repository's own batches - nine plans before nine batches of skills. The test half, nowhere: no failing check has been watched in this repository, and the local-build near miss is the evidence that it matters.
- **Owed:** one defect fixed with a check watched failing first, produced by the site lane; and the site's own suite, if the owner wants regression protection rather than one-time proof.

## 19. The one thing to remember

Write the plan, then make the check fail, then fix. A fix that arrives without a red check is a guess with good manners.

## 20. When the plan runs into a decision the owner has to make

Some plans stop at a fork the lane cannot resolve: two directions, two prices, two words. The rule's stop conditions exist for exactly that, and the wrong move is to plan past it.

**The correct shape:** the plan names the fork, the options, and what each option makes checkable; then the lane stops and asks, with the plan attached. The plan is not abandoned and the fork is not resolved by preference. That is what happened with the direction file tonight: the lane wrote the plan-shaped document, declined to decide the direction because the decision was the owner's, and reported. The parent's correction was not "decide it" but "a direction file that stays owed is the failure" - so the content came from the owner and the file was written.

**The distinction the rule draws:** a lane decides the *shape* of the work and never decides the *direction* of the product. A plan that contains "we will use the 24px h1" is a plan that has made the owner's decision; a plan that says "the h1 is 24px or larger; the check is the fourth shelf's position at 390; the owner decides" is a plan doing its job.

**The check on this:** read the plan and mark every sentence that a person other than the lane would have to agree to. Those are the stop conditions, and if there are more than two, the plan is not ready to execute.

## 21. Test-first on a rendered page

For a layout defect, the check is a screenshot pair and the procedure has four steps:

1. **Capture the failing state** at the target width, with the instrument named - browser, config, viewport, and whether the page was warm or cold. The state is the artifact; a description of it is not.
2. **Mark the defect on the image** - the element, its measured position, the expected position. A mark makes the pair readable later, when nobody remembers what was wrong.
3. **Fix, then capture again** at the same width with the same instrument. Same viewport, same state, or the pair is not comparable.
4. **Put the pair side by side in the artifact** and say what changed in numbers, not adjectives.

**What this does not prove:** that the fix works at other widths. A pair at 390 says nothing about 320 or 1440, and the honest close says which widths were checked. This is the same gap the pins carry: a pin that opens one page is a claim about one page.

**Why the pair and not a description:** "the shelf now fits" is a claim; two images with a marked element are evidence. The repository's own convention - the screenshot with the pin numbers on it - is the strongest form available, and it is what 14.1's loop produces.

## 22. What the repository's nine batches show about plan-first

Nine batches, nine plan files, and the pattern is worth recording because it is the only real evidence this rule has.

- **The plan's value was in the list, not the prose.** Every batch that went well had a plan whose items were one line each: rule number, title, scope, the source, the check. The batches that needed a correction had a plan item that was a paragraph, and the paragraph hid a decision that had not been made.
- **The plan's size followed the batch, not the ambition.** Batch 4's plan was five items and about forty lines; batch 8's was five items and longer, because 7.7 needed four worked refusals. Neither was padded.
- **The plan was updated twice.** In both cases the update recorded a rule that turned out to belong elsewhere - H17 arriving from the owner's instruction, and 14.4's outcome being held pending the front-door lane's pick. A plan that had not been updated would have carried a decision nobody made.
- **The plan's stop conditions were used once.** The direction file was the stop, and it was the right one: the lane stopped, the owner supplied the content, and the file was written in the next session rather than guessed.

**What the batches did not show:** a single failing check. Nine plans, no red state, which is why this rule's second order is owed and the file says so at the top.

## 23. Three ways a lane fakes the failing state

1. **The staged failure.** The lane breaks something on purpose to produce a red state, then fixes it. This is legitimate only when the break is the defect - a revert, not an invention. A lane that invents a failure to satisfy a rule is writing fiction with a screenshot.
2. **The passing check relabelled.** The check passed before the fix, and the report says it failed. Detectable: the artifact has no failing output, only a claim about one.
3. **The wrong check.** The check is real, fails, and tests something adjacent to the defect. The fix passes it and the defect remains. Detectable by the pair: the check's failure must be the defect's failure, and the marked element on the screenshot is how a reader tells.

**How a reviewer spots all three:** the artifact must contain the failing output itself, dated before the fix, and the check must name the thing that was wrong. A report with the output and the name is hard to fake; a report with neither is easy to write.

## 24. The smaller the change, the more the rule matters

There is an intuition that a one-line change does not need a plan or a failing check. The opposite is true, for a mechanical reason: a one-line change is the hardest to review, because there is no context to read and no structure to inspect. The plan and the check are the only context such a change will ever have.

**The one-line plan:** "Outcome: the manifest link is present in `dist/index.html`. Check: `rg -c 'rel="manifest"' dist/index.html` -> expect 1, currently 0. Step: add the link, rebuild. Stop if the link is present and the browser still offers no install."

Four lines, and it turns an invisible change into a checkable one. That is the minimum form, and it is available for every change in this repository.

## 25. Two objections

**"A plan file for every change is bureaucracy."** It is for changes that cannot be described in four lines, which are the changes that need it. The four-line form is the plan for the small ones, and it takes a minute.

**"Test-first assumes the tests exist."** It assumes a check exists that can fail. Section 9 gives four forms of that check for a repository with no suite, and section 21 gives the form for a rendered page. The rule is executable tonight; what it is not is *sufficient* tonight, which is a different claim and the one the status line makes.

## 26. Closing

The plan is the sentence about what would count as done, written before the work; the check is the same sentence made mechanical, run red before it is run green. Two artifacts, one rule, and a report that carries both.

## 27. What the site lane can run tonight

Two checks that exist without a suite and can be run in five minutes: the manifest presence check (`rg -c 'rel="manifest"'` on the built HTML, expect 1 after the fix, 0 now) and the fourth-shelf position at 390 (measure the shelf's top offset against the viewport, with a screenshot pair). Both are red today, both are one command, and both are the shape this rule asks for. A lane that runs them before touching the file has satisfied 7.13's second order for the first time in this repository.

## 28. The two checks this repository can run tonight, in full

```
# 1. the install mechanism, from the direction file's own finding
rg -c 'rel="manifest"' dist/index.html          # expect 1; today 0

# 2. the fourth shelf inside the first viewport at 390
#    read the shelf's top offset and compare to the viewport height
#    expect top < 390x844 viewport bottom; today the position is what the pins recorded
```

Both are one command or one read, both are red today, and both have a green state that is not a matter of opinion. A lane that runs them before touching the file has run this rule's second order for the first time here, and the artifact is the two outputs side by side with their timestamps.

A red check nobody recorded is a rumour, and a green one without its red pair is a claim with no history.

## 29. A plan written after the work

This batch broke this rule's order: `plan/skill-batch-9.md` was written after the four skills it covers, and the plan says so instead of backdating itself. That failure is worth more than a clean record, and the sentence that makes it useful is this one:

**A plan written after the work is still worth writing, and it is worth more when it says which parts it could not have decided in advance.**

Three consequences:

1. **The late plan is not a rationalisation if it carries the parts that were open.** The batch-9 plan records the four rules, their statuses, the artifacts each one owes, and the gap in its own order. A reader can use it. A late plan that describes only what was done is a rationalisation and should be thrown away.
2. **The late plan still earns the artifact, at a weaker status.** The plan file exists; the order does not. This rule's status line separates those two, which is why a lane can be honest about a late plan without claiming it kept the rule.
3. **The next batch is where the order is proven.** Batch 10's plan was written before its first skill, at 22:36, and the file says so in its second line. One batch kept in order after one broken is the evidence the rule can be kept at all.

**What this does not excuse:** writing plans after the work as a habit. The late plan is the recovery, not the method; the method is the plan first, and the reason is that a plan written first can still change the work.
