---
name: rule-7-2-acceptance-before-the-lane-runs
description: "Rule 7.2 of the Warsha playbook: the acceptance check is written before the lane runs. Use when a task is delegated, when a lane is about to start work, when a brief is being written, and when a result arrives that nobody agreed how to judge. Carries the shape of an acceptance check, the four things it must name, and the worked example of the four browser checks that this repository was judged by."
primary-agent-roles: [task_agent]
---

# Rule 7.2: the acceptance check is written before the lane runs

**Scope:** [agents]
**Door:** instruction - the playbook's own line, and the practice every rule skill in this repository is built on: a rule carries a check, and the check is written before the work, not after it.
**Status:** **proven with its artifacts.** Every rule skill in this repository carries an acceptance check with what passing and failing look like, written before the work it governs; and the four browser checks (`intake/browser-checks-2026-12-24.md`) are the worked example of a check written first and then run, which changed four status lines on the strength of the numbers rather than on the strength of a summary.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**No lane starts work until the check that will judge the work is written down, in the words that will be used to judge it.** Concretely: before the first action, the brief carries the acceptance check - what will be measured, with what instrument, what value counts as done, and what counts as not done - and the lane's report is judged against that text rather than against an impression formed afterwards.

The rule as a list of what it forbids:

- It is **broken** by a brief that says "improve the page" or "make it faster" with no number attached, because the lane cannot know when to stop and the parent cannot know whether to accept.
- It is **broken** by an acceptance check written after the work, because a check written by the person who did the work, looking at what they did, will describe what they did.
- It is **broken** by a check that names a feeling ("looks clean", "feels fast") rather than a value or a state.
- It is **broken** by a check whose instrument is unnamed, because a number from an unnamed instrument cannot be reproduced and a lane will choose the instrument that passes.
- It is **broken** by a check with no failure state: if nothing could fail it, it is a description rather than an acceptance.
- It is **not broken** by a check that is revised mid-run when the task changes, provided the revision is written into the record with the reason and the old check stays visible.
- It is **not broken** by a check that is cheap and partial, as long as it is honest about what it does not cover.

The one-line form: **measure <what>, with <instrument>, passing is <value or state>, failing is <value or state>, written <before the work>, revised <never | date and why>**.

## 2. Why it exists

A check written before the work does three things that a check written after cannot. It tells the lane when to stop, which is the difference between a task and an afternoon. It tells the parent what to look at, which is the difference between reviewing a report and re-doing the work. And it makes the lane's own judgement auditable, because a lane that reports against a text it did not write at the end is a lane that can be caught being optimistic.

The failure mode is subtle and it is not laziness. A lane that has done careful work forms a view of what "good" means from the work it did, and that view is always slightly more generous than the one it would have formed before starting. Writing the check first removes the opportunity, and it costs ten minutes.

- **Door:** the playbook's own line, applied to every rule in it. Each rule skill's section 4 is an acceptance check; each was written before the check was run, which is why four of them changed status on the strength of a number rather than a summary.
- **My reading:** the four things a check must name (section 3), the revision rule, and the "watch it fail first" requirement are mine. The line itself is the playbook's.

## 3. The steps

1. **Write the check in the brief, before the first action.** Four things, in this order: **what** is measured, **with what** instrument, **what passing looks like**, **what failing looks like**. A brief missing any of the four is not ready to delegate.
2. **Name the instrument precisely enough to reproduce it.** "Lighthouse mobile preset, 4x CPU, cold cache" is an instrument; "a speed test" is a wish. If the instrument does not exist yet, writing the check includes saying who will build it.
3. **State the value, or the state, that counts as done.** A number with its unit, or a state a person can look at ("every page's `robots.txt` allows the crawler by name"). A check with two passing states is two checks.
4. **State what failing looks like, specifically.** The exact line or value that means no. A check that cannot be failed is a description, and this is the step lanes skip.
5. **Check the check against a known case before the work.** Run the instrument on something that should pass and something that should fail. A check never seen failing is a check that might measure nothing - the same clause every rule skill carries in its section 4.
6. **Keep the check visible while working.** A lane that rewrites its own acceptance mid-task is a lane that has found the task is different from the brief, and that is information for the parent, not a private adjustment.
7. **Report against the check, line by line.** The report's structure is the check's structure: what was measured, the value, pass or fail, and the artifact.
8. **If the task changes, revise the check in the record and say why.** The old check stays visible; the revision is dated; the parent sees both.

**No gate: this rule governs how work is delegated, and its artifact is the brief.** The nearest thing to a gate is a brief template with the four fields and no way to submit it empty.

## 4. The check

- **What to measure:** whether an acceptance check existed before the work, whether it names all four things, and whether the report is structured against it.
- **Where the number comes from:** the brief as sent, the timestamps of the brief and the first action, and the report.
- **What passing looks like:** a brief with the four fields filled; a first action after the brief; a report whose sections match the check's lines; a revision, if any, dated with its reason.
- **What failing looks like:** a brief that says "make it better"; a check that appears for the first time in the final report; a check whose failing state is "not good enough"; a lane that reports a number the check did not ask for as if it were the acceptance.
- **Watch it fail first:** the repository's own example. The four browser checks were written before they ran, and when they ran, four rules changed status - 14.5, 2.5, 5.10 and 5.5 - and one of them changed to "not applicable" rather than "proven", because the check found zero images to check. A check written after the work would have reported four passes.
- **And watch it pass on a good input, which is the other half:** a check that has only ever been seen failing may be firing on correct output, and that is the failure that gets a real assertion deleted by whoever is tired of it. The pair is one red and one green, on the same bytes, in the same session. This rule owns the check's shape and its timing; 7.28 owns whether the instrument can produce both answers, and a check with one direction is half a check.

**The report line a lane pastes:**

```
7.2: check written <date, before first action>; what <measure>, instrument <name>, passing <value>, failing <value>;
report sections match the check <yes|no>; revised <never | date + why>
```

## 5. The failure it prevents

- **The failure:** a lane does careful work, the parent cannot tell whether it is what was asked, and the review becomes a second attempt at the task.
- **The evidence:** in this repository, the rule skills that carry a check have had their status changed on the strength of a number four times in one evening - the Observatory grade, the slop score, the DOM counts, the main-thread trace - and each change was possible because the check existed before the run. The counter-example is the cold-load speed number: it was reported before a check for the lab's own region and cache state had been written, and it had to be withdrawn.
- **What it cost:** one withdrawn claim in one evening, and the review time that went with it. The check that would have prevented it is one line: "measure the load with the POP named and the browser's region stated, three times, and report the warm runs".

## 6. When it does not apply

- **A one-line factual lookup** - "what time does the shop close" - because the check is that the answer is right, and writing an acceptance for it costs more than the answer.
- **An emergency** - a site down, a security incident - because acting first is the correct order and the check is written immediately after, in the incident record.
- **A task whose shape is genuinely unknown** - research into something nobody has looked at - because the check is then "a list of what you found, with sources", which is a check, just a loose one.
- **Never** is the answer for a delegated build, a redesign, a migration or a security fix. Those are the tasks where the acceptance is the only thing standing between a report and a rewrite of the report.

## 7. Worked example, from this repository

**The four browser checks, written before they ran, `intake/browser-checks-2026-12-24.md`:**

| Check | Instrument | Passing | What it returned |
| --- | --- | --- | --- |
| 14.5 markup semantics | five DOM queries on four shell pages | one `h1`, every `img` with `alt`, every `input` labelled, actions as `button`/`a`, `lang`+`dir` | shell pages pass; behind them 16 fields with no accessible name, 56 placeholder-only, 2 images without alt |
| 2.5 strings as payloads | 3,756 injections across 626 fields on a local mirror | zero executed | zero executed, zero requests, zero injected elements; 48 values coerced, which is not execution |
| 5.10 DOM budget | `querySelectorAll('*').length`, depth, largest parent | under 1,500 / 32 / 60 | 1,565 on `/en/`, 5,865 on the about pages, 625-child shell sheet |
| 5.5 images | count of `img` and background images, LCP element | every image served modern, sized, not lazy | zero images on four pages: **not applicable** rather than proven |

**What that demonstrates:** the checks were specific enough to produce a "not applicable", which is the hardest result to fake. A check written after the work would have produced four passes and a paragraph, and the repository would have been wrong about two of the four rules.

**What the lane did next, and it is the rule's second half:** the statuses were changed against the numbers, in a commit whose message names each one, and the artifact was put in the repository so a later lane reads the numbers rather than a description of them.

## 9. The brief, with the acceptance inside it

A brief that carries its acceptance check looks like this, and the shape is the same whether the task is a build, a redesign, a research pass or a security fix:

```
TASK:        <one sentence, in the requester's words where possible>
WHY:         <the decision this informs>
ACCEPTANCE:  measure <what>, with <instrument>, passing is <value or state>, failing is <value or state>
ARTIFACT:    <the file, the URL, the screenshot, the commit that proves it>
BOUNDS:      <what is out of scope, and what must not be touched>
STOP:        <the condition under which the lane reports instead of continuing>
```

**Six fields, and each one earns its place:**

- **TASK** in one sentence. A task that needs a paragraph is two tasks, and the second one is where the acceptance gets vague.
- **WHY** because it decides the instrument. "Make it faster" has no instrument; "so that a phone user sees the largest element within 2.5 seconds" has one.
- **ACCEPTANCE** with all four parts, per section 3.
- **ARTIFACT** because a report without one is a claim (7.1).
- **BOUNDS** because a lane that is not told what not to touch will improve something adjacent and report it as the task.
- **STOP** because a lane that hits a wall will otherwise keep going, and three failed attempts is a stop (7.24).

**The field that is most often missing is STOP**, and it is the one that turns a lane from a machine into a colleague. "If the check cannot be run because the instrument does not exist, stop and report" is a sentence that saves an afternoon and a wrong number.

## 10. Acceptance checks for five kinds of task

The four fields stay the same; what changes is what counts as a value. Five shapes, each with an example a lane can copy:

**A build.** Measure: the page loads with no console errors and the specified element is present. Instrument: a headless browser at the specified viewport. Passing: zero errors, element found, screenshot attached. Failing: any error, or the element missing, or a screenshot that does not show it.

**A redesign.** Measure: the five tells of 14.6 and the five questions of 14.7, plus the slop score. Instrument: the console counts and `npx designlang slop`. Passing: every carrier of the accent is the action or a state; no repeated group of exactly three; score not higher than before. Failing: 246 carriers, or five groups of three, or a score that rose.

**A research pass.** Measure: a list of claims, each with a source and a date. Instrument: the sources themselves. Passing: every claim traceable to a URL or a file, and the honest gaps named. Failing: a claim with no source, or a source that does not say what the claim says.

**A security fix.** Measure: the header, the query, the check - the thing itself. Instrument: the request and its response. Passing: the response carries the header, or the query refuses the foreign id. Failing: the header absent, or the query returning another user's row. And the re-scan, dated.

**A message or a document.** Measure: the recipient, the facts, the words. Instrument: the source of each fact. Passing: every number in it traceable, the recipient confirmed, the tone matching the thread. Failing: a number with no source, an unconfirmed recipient, or a word the user would not use.

**The common shape:** every acceptance names the thing, the instrument and both outcomes, and none of them can be satisfied by a summary.

## 11. Writing a failing state that a lane can actually hit

The failing state is the part that makes a check a check, and it is the part lanes write last and worst. Three rules for writing one:

1. **Make it the observed failure, not the absence of success.** "The page has a 300 ms long task" is a failure a lane can look for; "the page is not fast" is the absence of a success and it fits everything.
2. **Make it specific enough that a second person would agree.** "The accent appears on more than one element that is not the primary action or a state" is specific; "too many colours" is not.
3. **Make it reachable.** A failing state that no plausible implementation could hit is decoration. If the lane cannot imagine the code or the page that fails it, the check is measuring nothing.

**The test:** before delegating, read the failing state aloud and ask "could the work I am about to ask for produce exactly this?" If the answer is no, the check is not about this task.

## 12. The revision log, and why the old check stays

Tasks change. A brief that says "audit the images" becomes "there are no images" the moment the first page is opened, and the honest response is to revise the acceptance rather than to invent a new one quietly.

**The shape of a revision, in the record:**

```
7.2 revision, <date>: the original check measured <what> with <instrument>.
It cannot be run because <reason>. The revised check measures <what> with <instrument>.
Passing is <value>; failing is <value>. The original stays visible for the record.
```

**Why the original stays:** because the reason it could not be run is itself a finding. In this repository, the image check could not be run because the site has zero images, and that fact - a site with no images at all - is more useful to a later lane than the check that was abandoned. Deleting the old check deletes the finding.

**What a lane must not do:** revise the acceptance to match what it happened to achieve. That is the failure the rule exists to prevent, wearing the rule's own clothes, and the tell is a revised check whose passing value is exactly the number the lane got.

## 13. The difference between acceptance and definition of done

Two things are often confused and they do different jobs:

- **Definition of done** is the general standard: the artifact exists, the check was run, the report names the gap, the commit is made. It applies to every task.
- **Acceptance** is the specific number for this task: this page, this value, this instrument.

A lane needs both. The definition of done stops it shipping a half-report; the acceptance stops it shipping the wrong work with a complete report. A brief that carries only the definition of done produces tidy reports of the wrong thing, and a brief that carries only the acceptance produces a number with no artifact beside it.

**In this playbook, the definition of done is the skill template:** the rule, the steps, the check, the failure, the worked example, the provenance. The acceptance is section 4 of whichever rule is being applied.

## 14. The objections a lane will raise

**"Writing the check takes as long as the task."** It takes ten minutes, and it is the ten minutes that decide whether the other hours are judged.

**"The task is exploratory, I do not know what I will find."** Then the check is "a list of what you found, each with a source and a date, and the gaps named". Exploration has an acceptance; it is just a loose one.

**"The user did not specify a check."** Then the lane writes one and says so in the first line of its report: "I set the acceptance as X; if you meant Y, say so before I finish." That is what the parent is for.

**"The check changed because the work changed."** Then the revision is in the record with its reason and the old check stays visible. That is the rule being followed, not broken.

**"The numbers were not available."** Then the acceptance becomes "the number is owed, here is the artifact that would produce it, and here is who produces it" - which is a passing state this playbook uses constantly, and it is honest.

**"I hit the target but the artifact is missing."** Then the task is not done. Acceptance without artifact is a claim, and 7.1 owns that rule.

## 15. A short worked sequence, from tonight

The repository's own evening is the example, and it is worth setting out in order because the rule is easier to see as a sequence than as a list:

1. **A brief arrived with no check** ("run the five questions on our own homepage"). The lane wrote the check before running it: name the direction, trace the path from the image to the action, count the accents and their purposes, check the grid, check what is read first.
2. **The check was specific enough to produce failures.** Three of five failed, and one passed with a measured grid (left edge 323px, cards at 323/640/957).
3. **A second brief arrived with a check attached** ("re-run the trace with the POP named, observers at document start, three repeats"). The first run's number was withdrawn because it could not satisfy the check.
4. **A third brief arrived with a check that named its own instrument** ("run `designlang slop`"). It produced 9/100 with one flag, and the flag was a finding.

**What the sequence shows:** the check came first in each case, and in each case the check is what produced the finding rather than the work. A lane that runs five questions with no written answers produces an impression; a lane that writes the five questions first produces three failures and two passes with numbers beside them.

## 16. The one thing a parent should do with this rule

When a task comes back, read the check first and the report second. If the report's sections do not match the check's lines, the lane did not accept against the check - and that is a conversation to have before reading the numbers, because the numbers are about something else.

**And when a lane asks a question mid-task**, the answer should be the check, not an opinion: "you asked whether it looks better; the acceptance is the accent count and the card row, and here is what passing looks like." That answer is faster, it is auditable, and it does not require the parent to have taste.
## 18. When the outcome genuinely is not a number

Some tasks have no metric, and a lane that invents one produces a check that measures something else. Three honest shapes for those:

**A state.** "Every page in the sitemap has a `robots.txt` that allows the crawler by name, and a sitemap that lists it." A state can be checked by a script and by a person, and it fails visibly when one page is missing.

**An enumeration.** "Every API that takes an id is listed, and for each one the answer says who checks the owner." The check is that the list is complete, and completeness is checkable against the code rather than against a feeling.

**A quote.** "The first paragraph contains a sentence that names the customer and the job." The check is the sentence, quoted in the report, and a person reads it. It is subjective in the last step and objective in the first two - the sentence exists, it is in the HTML, and it is quoted.

**What all three have in common:** the report contains the thing itself, not a description of it. A state, a list, a quote. That is the difference between an acceptance for a qualitative task and a paragraph about a qualitative task.

**And the honest fallback:** if the task has no state, no enumeration and no quotable artifact, it is probably two tasks, one of which has a check. Splitting it is the right answer rather than accepting "make it better" as a brief.

## 19. The pre-flight: check the check before the lane runs

Three minutes, four questions, and each one has caught a bad check in this repository:

1. **Can the instrument be run today?** If not, the check is a plan for a check, and the brief says who builds the instrument. Tonight's example: the throttled profile had no instrument (no CPU throttling in the surface, the PageSpeed API rate-limited), so the acceptance for that half became "owed, with the substitute named".
2. **Has the instrument been seen failing, and seen passing?** Run it on something that should fail and on something that should pass. A DOM query written against the wrong document printed 1,200 where the answer was 5,865, and the only way to know was to run it on a page whose answer was known. Both directions, because a check can be wrong either way: the door lane's clipping line passed 15 gates on 25 Dec 2026 and fired on a label that was drawn whole (7.28).
3. **Is the passing value one number?** If two numbers could both be "passing", the check will be argued about. Split it.
4. **Does the artifact the check names exist as a path?** "A screenshot" is not a path; `/downloads/<name>.png` is. A check whose artifact has no path produces a report that says the artifact exists.

**What the pre-flight buys:** it converts the common failure - a check that cannot be run, run anyway, and reported as passed - into a revision written before the work rather than an excuse written after it.

## 20. A table of instruments, units and passing states, for the playbook's own rules

| Rule | Instrument | Unit | Passing |
| --- | --- | --- | --- |
| 14.6 | console counts | carriers, emoji, groups of three | every carrier is an action or a state; zero emoji in headings; no repeated group of three |
| 14.7 | console counts + reading | five answers | each question answered with a number or a quote |
| 5.3 | field or lab report | p75 with n | at or under the budget, with the source and date |
| 5.5 | image query | count, format, LCP element | every image sized, modern, not lazy above the fold |
| 5.10 | `querySelectorAll('*').length` | elements, depth, children | under 1,500 / 32 / 60 |
| 5.11 | performance observer | long tasks, event delay | zero over 50 ms; slowest event under 200 ms |
| 6.1 | raw HTML fetch + robots | yes/no per test | three tests pass |
| H17 | `designlang slop` | score out of 100 | not higher than the recorded before |
| 2.5 | injection harness | executed count | zero executed |

**How to use the table:** it is the list a parent can hand a lane instead of a paragraph, and it is the reason the rules were written as skills rather than as principles. A lane asked to "improve the page" has nine checks to choose from; a lane asked to "make it better" has none.

## 21. The line this rule puts in every brief

**"Do not report against a check you wrote after the work."** It is one sentence, it goes at the end of the brief, and it is the whole rule in the form a lane reads first. Everything else in this file is what that sentence means when the lane asks how to follow it.
## 22. Provenance

- **Source:** the playbook's own line for 7.2, and the template in `template/SKILL.md`, which requires every rule skill to carry a check with what passing and failing look like.
- **Transcript status:** no reel for this rule; it is the playbook's practice stated as a rule.
- **What is mine:** the four required fields, the "watch it fail first" clause, the revision rule, the report line, and the reading of the four browser checks as the worked example.
- **Where the claim was checked:** in this repository, 24 Dec 2026 - four status lines changed against an artifact that was written before the run.
- **Owed:** a brief template with the four fields as a file a lane must fill, and one recorded case of a check revised mid-run with its old version kept visible.

## 23. Two questions a parent asks before accepting anything

**First: what was the check, and when was it written?** If the answer is a date after the work started, the report is a description and the parent should read it as one. If the answer is a check, the parent reads the numbers against it and the review takes two minutes.

**Second: what did the check not cover?** Every check has an edge, and the lane knows where it is better than anyone. A report that names its own blind spot - "this measures the shell pages, not the app pages behind them" - is a report the parent can rely on for what it claims and not for what it does not. A report with no blind spot named is either a very good check or a lane that has not looked.

Those two questions are what the rule produces when it is followed, and they are what is missing when it is not. Everything else in this file - the four fields, the failing state, the pre-flight, the revision log - exists to make the answers short.

A short answer to both questions is the mark of a brief that was written properly, and a long answer is the mark of one that was written afterwards. Which is why this rule is the first one in section 7: everything after it assumes the check exists, and nothing after it works if the check does not.

**And the practice that makes it stick:** every brief this lane sends to a sub-lane from now on carries the acceptance block from section 9, filled, with the STOP line last. A parent that writes four fields and a stop condition has done more for the work than a parent that writes four paragraphs of intent, because the four fields are what the lane will be judged by and the paragraphs are what it will be interpreted through.

That is the whole of it: a check, written first, judged afterwards, and the artifact beside it.

**And a last practical note:** the check belongs in the brief, not in a separate document nobody opens. A check in a separate file is a check that gets read once, by the lane that wrote it, and then quoted from memory. In the brief, it is read at the moment of starting and again at the moment of reporting, which are the only two moments it can do any work.
