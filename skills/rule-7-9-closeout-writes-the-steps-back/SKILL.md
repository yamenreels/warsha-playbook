---
name: rule-7-9-closeout-writes-the-steps-back
description: "Rule 7.9 of the Warsha playbook: closeout writes the steps back. Use when a job is finished, when a lane is about to report done, and when the steps actually taken differed from the steps written down. Carries the closeout, the three things it writes back, and the reason a lane's own deviation is the most valuable line in its report."
primary-agent-roles: [task_agent]
---

# Rule 7.9: closeout writes the steps back

**Scope:** [agents]
**Door:** instruction - the playbook's own line, from the observation that a job which is finished but not written back leaves the guide one version behind the work.
**Status:** **proven with its artifacts, in this repository, tonight.** The rule has been applied continuously: every batch of skills was followed by a change-log line, every measurement was followed by a status line changed against it, and three rules were amended mid-batch when the work showed the rule was wrong (14.4's status, 5.8's region sentence, 5.10's "on every page" line). Each of those is a closeout that wrote the steps back.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**When a job closes, the steps that were actually taken go back into the guide, the skill or the record - including the ones that deviated.** Concretely: the closeout names what was done, what differed from the plan and why, what the work taught that the file did not already say, and it writes those differences into the file before the report is sent.

The rule as a list of what it forbids:

- It is **broken** by a lane that finishes the work and reports, leaving the guide describing the version of the job it was written from.
- It is **broken** by a deviation that is not recorded, because the next lane will hit the same wall and solve it the same way, in private, again.
- It is **broken** by a closeout that says only "done", because done is the one thing the report does not need to establish - the artifact establishes it.
- It is **broken** by a guide amended silently, because the change log is how a reader knows which version they read.
- It is **not broken** by a closeout that finds nothing to write back. That is a result, and it should be reported as one: "no deviation; the guide was followed and the check passed".
- It is **not broken** by writing back a step that turned out to be unnecessary, provided the removal is recorded with its reason.

The one-line form: **deviations <n>, written back <n>, file changed <path, commit>, what the work taught <one sentence>**.

## 2. Why it exists

A guide is written by someone imagining the job, and every job teaches something the imagining missed: a step that took longer than expected, a tool that behaved differently, an exception that was not listed, a check that could not be run. Those lessons are the most valuable output of the work, and they are the ones that evaporate, because the lane that learned them is finished and the next lane starts from the guide as it was.

The cost is not just repetition. It is divergence: the next lane hits the same wall, solves it a slightly different way, and now there are two versions of the procedure - the written one and the one people actually do. That gap is where the playbook's other rules start to fail, because a rule nobody follows cannot be checked.

- **Door:** the playbook's own line, and this evening's practice as the evidence.
- **My reading:** the three things a closeout writes back, the "deviation is the most valuable line" claim, and the check are mine.

## 3. The steps

1. **Before reporting, read the plan and the guide you worked from.** The comparison is the work: what did the plan say, and what did you do?
2. **List the deviations**, each in one line: what the file said, what happened, and why. A deviation with no "why" is a change nobody can evaluate.
3. **Ask what the work taught that the file does not say.** Usually one thing: a step that was missing, an exception that was not listed, a check that could not run, a number that turned out to be the lab's.
4. **Write it into the file.** The guide's steps, the skill's exceptions, the rule's status line, the intake record - whichever is the thing a later lane will read.
5. **Write the change-log line**, dated, naming what changed and why. The change log is what makes the file's history readable.
6. **Commit, with a message that says what the closeout taught.** The message is the record's own summary.
7. **Report the closeout**, naming the file changed and the commit. A closeout that is not in the report is a closeout the parent cannot see.
8. **If nothing was learned, say that too.** A job that followed the guide exactly is evidence that the guide works, and that is worth one line.

**No gate: this rule is held by the change log.** A closeout that changed nothing leaves no line, and the absence is visible to anyone reading the log.

## 4. The check

- **What to measure:** whether the closeout names the deviations, whether the file changed, and whether the change log carries a dated line.
- **Where the number comes from:** the report, the file's diff, and the change log.
- **What passing looks like:** "one deviation: the throttled profile could not be run (no CPU throttle in the surface, PSI 429); written into 5.8, 5.11 and the trace artifact; change-log line added; commit abc1234".
- **What failing looks like:** "done" with no file change; a file changed with no change-log line; a deviation recorded in the report but not in the file.
- **Watch it fail first:** this evening's three corrections are the demonstration. Each was a closeout that wrote the steps back: the cold-load number withdrawn into its file with the warm runs beside it, 5.8's region sentence corrected, and 5.10's "on every page" line replaced with the two pages it actually described. In each case the file is now right and the report that preceded it is now history - which is the correct order, and the only one that leaves the repository true.

**The report line a lane pastes:**

```
7.9: deviations <n> (<what>), written back <paths>, change-log line <yes|no>, commit <hash>,
what the work taught <one sentence>, nothing to write back <yes|no>
```

## 5. The failure it prevents

- **The failure:** the guide drifts one version behind the work, the next lane re-learns the same lesson, and the repository becomes a description of how the job used to be done.
- **The evidence:** the three corrections in this repository on 24 Dec 2026, each of which came from a closeout comparing what was written with what happened. Without them, 5.8 would still say the numbers were "a desktop cloud browser in Milan", which is narrower than the truth, and 5.10 would still generalise one page's count to the site.
- **What it cost:** nothing, because the closeouts happened. The cost of the failure is visible in any repository where the docs and the code disagree - and it is paid by the reader, who cannot tell which is right.

## 6. When it does not apply

- **A job with no written procedure** - because there is nothing to write back to; the closeout's output is then the first draft of the procedure, which is 7.3's guide.
- **A one-off action** - a single command, a single lookup - because the steps are the action.
- **A job that failed before any step ran** - because the lesson is about the setup rather than the procedure; it goes in the incident record instead.
- **Never** is the answer for a job that followed a written procedure. Even a job that went perfectly teaches that the procedure works, and that is a line worth having.

## 7. Worked example, from this repository

**The pattern, applied 37 times:** each skill was written, checked against the template, given an index row, and committed with a message that says what it carries. That is the closeout for a batch.

**The three corrections, which are the rule's real evidence:**

| What the work taught | Where it was written back | What the file says now |
| --- | --- | --- |
| A cold run in a fresh browser is the lab, not the site | `intake/main-thread-2026-12-24.md`, 5.11's status and worked example | the withdrawal, with the three warm runs and their POP |
| The warm runs are three per language with the POP named and the browser's region unknown | 5.8's status | "a lab result with its POP stated and its region not overclaimed in either direction" |
| "5,865 on every page" took one page for the population | 5.10's budget line and the artifact's table header | two findings against one budget: the homepage 65 over, the about pages 3.9x over |

**What the three have in common:** each was a sentence the file said that the work proved wrong, and each was corrected in the file rather than only in the report. The reports are the history of the evening; the files are what a later lane reads.

## 9. The closeout template

```
7.9 - closeout, <the job>, <date>

plan said:        <the steps as written>
actually did:     <the steps as taken>
deviations:       <n>
  1. <what the file said> -> <what happened> -> <why>
  2. ...
what the work taught: <one sentence the file did not already say>
written back to:  <path(s)>, change-log line <yes|no>, commit <hash>
nothing to write back: <yes|no>
```

**The field that does the work is "what the work taught".** It is one sentence, and it is the only line in the template that a lane has to think about rather than transcribe. Everything above it is a comparison; that line is the lesson.

**The field that is most often left blank is "why".** A deviation without a reason is a change nobody can evaluate - the next lane cannot tell whether the file should be updated or the deviation avoided. "The throttled run was not possible because the surface exposes no CPU throttle and the API returned 429" is evaluable; "skipped the throttled run" is not.

**And the field that makes it a closeout rather than a report is "written back to".** A closeout with an empty path is a report of a job that left the file untouched, which is the failure this rule exists for.

## 10. Three kinds of deviation, and what each means

Not every deviation means the same thing, and confusing them produces the wrong fix.

**The file was wrong.** The guide said to do X, X turned out not to work, and the right step is Y. This is the common case, and the fix is to change the file: replace X with Y, note why, and keep the old step visible if a reader might still need to know it was once the advice.

**The lane was wrong.** The file said X, the lane did Y by mistake, and X would have worked. The fix is not to change the file; it is to record the deviation as a lane error so the next lane does not read it as advice. This is the deviation that must not be written back into the guide, and it is the one a careless closeout turns into a rule.

**The situation was different.** The file said X, the situation was one the file's exceptions did not cover, and the lane improvised Z. The fix is to add the exception - "if the page has no images, record not applicable" - rather than to change the step.

**Why the distinction matters:** a closeout that treats all three the same produces a guide that has absorbed one lane's mistakes and lost its exceptions. The template's "why" field is where the distinction is made, and it is why the field is not optional.

## 11. Writing back a correction to a claim

The hardest closeout is the one that corrects a claim the lane itself made earlier, because the correction has to do three things at once: keep the original visible, say why it was wrong, and put the right version where the reader will find it.

**The shape, from tonight:**

- **The original stays.** The cold-load number is still in `intake/main-thread-2026-12-24.md`, with the date it was measured, in a row labelled as the cold run.
- **The reason is beside it.** The three warm runs, with the POP named, and the sentence that says the difference is the browser's cold start rather than the site.
- **The verdict is in the file's own status line.** "The cold-load number withdrawn as the lab's" is the first thing a reader meets, so the file cannot be read as if the number still stood.

**Why the original stays:** because deleting it loses the lesson. A later lane reading only the correction learns that a number was wrong; a later lane reading both learns why a cold run measures the lab, which is the transferable part.

**What a closeout must never do:** quietly replace the wrong number with the right one. The repository would be correct and the reason would be gone, and the same mistake would be made again by a lane that had no way to know it was a mistake.

## 12. Closeout for a batch, which is a different job

A single task's closeout compares a plan with a run. A batch's closeout compares a plan with five runs, and it has its own shape:

- **The plan file is the baseline.** `plan/skill-batch-<n>.md` says what the batch would produce and what status each rule would ship with. The closeout checks the five against it.
- **The index rows are the deliverable**, in the same commit, because a batch whose skills are not in the index is a batch nobody can find.
- **The change-log line is the summary**, one dated line naming what was produced and what was learned.
- **The report to the parent names what changed since the plan**, because the plan was written before the work and the work always teaches something the plan did not anticipate.

**Tonight's batch 7 is the example:** the plan said 14.1 to 14.4 would ship with 14.4 owed on its own artifact; the work found that the offline half of the promise is real and the install half absent, which is sharper than "no service worker" and changed 14.4's status line and its worked example. That difference is what a batch closeout is for.

## 13. The change log, and why it is the closeout's record

A closeout that changes a file and leaves no line in the change log has changed the file invisibly. The log is the only place a reader can see that a rule changed, when, and why - and it is the reason a status line can be trusted rather than taken on faith.

**What a good change-log line contains:** the date, what changed, the reason in a clause, and the artifact. "24 Dec 2026 - 14.4: the offline half verified (sw.js 200, 7,173 bytes) and the install half absent (no manifest at three paths); status and worked example updated" is a line a reader can act on.

**What a bad one contains:** "updated 14.4". It records that something happened without saying what, and the reader has to open the diff to find out - which means the log is not doing its job.

**And the log is cumulative in a way the files are not.** A file shows its current state; the log shows the sequence, which is how a reader learns that a rule was once different and why it changed. That sequence is the closest thing this repository has to institutional memory, and it is one line per change.

## 14. The objections a lane will raise

**"The work is done, the file is fine."** Then the closeout says so in one line, and the one line is the evidence that the lane checked rather than assumed.

**"I deviated because the file was wrong, but someone else owns the file."** Then the closeout reports the deviation and asks; a lane does not silently edit another lane's rule. The report is the route.

**"The deviation was my mistake, so there is nothing to write back."** There is: the record that the deviation happened, so the next lane reading the diff does not take it as advice.

**"The change log is overhead."** It is one line, and it is what makes the file's history readable - which is the difference between a repository and a folder of documents.

**"We will clean it up at the end of the project."** Then the end of the project is a week of reconstructing what happened, and the reconstruction will be wrong in the places that mattered.

**"Nothing was learned."** Then that is the line, and it is a finding about the guide rather than about the lane.

## 15. What the closeout protects

Three things, and each is worth the four minutes:

- **The next lane's time.** It reads the current version of the guide, with the exceptions the last run found, instead of re-deriving them.
- **The repository's truth.** A file that is one version behind the work is a file that will be quoted wrongly, and the quote will be attributed to the playbook.
- **The owner's trust.** A repository whose change log shows what changed and why is one he can read without checking each line; one that changes silently is one he has to audit.

**And the thing it protects that is easiest to miss:** the lane's own credibility. A lane that reports "done" every time and never writes back is a lane whose reports are indistinguishable from a lane that did nothing - until someone reads the files.
## 17. Closeout as a habit, not an event

A lane that closes out only at the end of a long job will have forgotten half the deviations by then. The habit that works is smaller: **write back at every commit.** Four minutes each time, and the effect is that the file is never more than one step behind the work.

**What it looks like in practice, on a batch of five skills:**

- **After the first skill**, the index row and the change-log line exist, so a reader can find one skill even if the batch is abandoned.
- **After the third**, a deviation has been found (a rule that cannot be measured as written) and written into that skill's status line, so the file is honest about what is owed.
- **After the fifth**, the batch closeout is a summary of five commits that already exist, rather than a reconstruction.

**What it prevents:** the end-of-batch closeout that has to remember what changed in each of five files, which is the closeout that gets the reasons wrong and drops the smallest deviations - and the smallest deviations are the ones a next lane needs, because they are the ones nobody else would think of.

**The cost of the habit:** four minutes per commit against an hour of reconstruction per batch, and the hour is the optimistic version.

## 18. Closeout is not a summary

Two documents look similar and do different jobs.

**A summary** says what was produced: five skills, an index update, a tarball. It is written for a reader who wants to know the shape of the output.

**A closeout** says what differed and what was learned: the plan said X, the work did Y, the file now says Z. It is written for a reader who will do the job next.

**A report to the parent needs both**, in that order, and the closeout is the half that gets dropped when the lane is tired - which is exactly when it matters, because the deviations are freshest at the end and gone by tomorrow.

**The test:** if the report would be the same whether the file changed or not, it is a summary. A closeout always names a file.

## 19. The final closeout, when a lane's work ends

A task lane's last report is the closeout of everything it did, and it has five parts in the order the parent will read them:

1. **What was delivered**, with the artifact and the path.
2. **What changed since the plan**, because the plan is what the parent approved.
3. **What is owed**, with the artifact that would close each item and who produces it.
4. **What the work taught** that the files now carry.
5. **What is not on the remote**, if the repository is behind, with the number.

**Why the order:** a parent reads the first line to know whether to keep reading, the second to know whether the plan still holds, the third to know what to chase, the fourth to know what they learned, and the fifth to know what to sync. Any other order makes the parent reconstruct the shape from the details.

**What a final closeout must not do:** end with an offer to do more. The work is closed; the offer is a question for the parent to ask, not a lane to append.

## 20. The worked sequence, one evening

Tonight's closeouts, in order, are the rule's own demonstration - and each took a commit rather than an hour.

- **A verdict run** on the homepage produced three failures and two passes, and the closeout wrote the five answers into the rule's intake file, changed its status to proven with the date, and added the change-log line.
- **A cold-load number** was withdrawn after a repeat, and the closeout wrote the withdrawal into the trace artifact with the three warm runs beside it, changed 5.11's status, and added the line.
- **A DOM count** turned out to be two pages, and the closeout corrected 5.10's budget line and the artifact's table header, and added the line.
- **An installability check** found the offline half real and the install half absent, and the closeout wrote both facts into 14.4 with the two options and no decision, because the decision is the owner's.

**What the four have in common:** each is a sentence the repository said that the work proved wrong or incomplete, and each was corrected where a reader would meet it. That is the whole rule, applied four times in one evening, and the repository is truer for it than it was at the start.

## 21. The one-line version

**A job is not closed until the file it was done from has been changed by what the job taught.** Everything in this file is the mechanics of that sentence: the comparison, the deviation with its reason, the write-back, the change-log line, and the report that names the commit.
## 22. Provenance

- **Source:** the playbook's own line for 7.9, and this repository's practice on 24 Dec 2026.
- **Transcript status:** no reel; the rule is the playbook's practice stated as a rule.
- **What is mine:** the three things a closeout writes back, the "deviation with no why is a change nobody can evaluate" clause, and the check.
- **Where the claim was checked:** three corrections in one evening, each with its commit and its change-log line.
- **Owed:** a closeout that found nothing to write back, recorded as a pass with its evidence - the rule would be stronger with a clean instance in it.

## 23. What to write back when the deviation was a missing instrument

The most common deviation in this repository is not a wrong step; it is a step that could not be run because the instrument does not exist. There is no CPU throttle in the browser surface, no PageSpeed key, no field sample for a small site, no second device. Each of those is a deviation, and each has a specific write-back.

**The shape:** the rule's status line changes to owed, and it names three things - the artifact that would close it, the instrument that produces it, and who owns the instrument. That is the same three-part sentence 7.7's refusal uses, and for the same reason: a gap with no route is a wall.

**The example from 5.8:** "owed, artifact named: a field p75 per device for a named page list, produced by whoever runs the speed lane; the substitutes are a Lighthouse mobile run or the CrUX field block." Three clauses: what is owed, who produces it, what stands in for it. A later lane reading that knows exactly what to do next and does not have to rediscover that the instrument is missing.

**What not to write back:** "could not be measured". It records the gap without the route, and the next lane spends the same ten minutes finding out why.

**And the corollary for the change log:** a status that moves from proven to owed is a change worth a line, because it is a claim being withdrawn. A change log that records only improvements is a log that hides the corrections, and the corrections are the part a reader learns from.

## 24. Closing out a job that did not work

A job that failed is the one with the most to write back, and it is the one lanes close out most thinly, because the report has to say something unwelcome.

**Four lines, and the first one is the hardest:**

1. **What was attempted**, in the plan's own terms - not a narrative of the effort, the sequence that was tried.
2. **Where it stopped**, precisely: the command, the error, the page, the response. A failure with no line number is a failure nobody can reproduce.
3. **What the file should now say**, which is usually one of three things: the step is wrong and here is the right one; the step needs an exception the file does not list; the step is right and the environment is missing something, in which case the rule becomes owed with the instrument named.
4. **What is still worth doing**, because a failed job almost always leaves something usable - a measurement, a partial artifact, a rule that the failure proves.

**What a failed closeout must not be:** an apology. The work is the record; the apology is about the lane, and the next lane needs the four lines rather than the apology.

**Why this belongs in the rule:** a closeout that only happens on success is a closeout that leaves the repository describing the jobs that worked. The failures are where the guide is wrong, and a guide that has absorbed its failures is worth more than one that has only absorbed its successes.

## 25. The closeout in one paragraph, for the index

When a job closes, the steps actually taken go back into the file the job was done from - the deviations with their reasons, the exceptions the run found, the instrument that was missing, and the claim the work corrected. A closeout that leaves the file unchanged is a summary; a closeout that changes the file and leaves no change-log line is an edit nobody can see; and a closeout that only happens on success leaves the repository describing the jobs that worked.

## 26. The four minutes, itemised

A lane that thinks the closeout is expensive has not timed it. The four minutes, on a batch of five skills:

- **Forty seconds:** read the plan and name the deviations. There are usually one or two, and they are fresh.
- **Sixty seconds:** write the deviation into the file - a sentence in a status line, an exception in a list, a number in a worked example.
- **Forty seconds:** write the change-log line, dated, with the reason in a clause.
- **Sixty seconds:** commit, with a message that says what the closeout taught.
- **Forty seconds:** add the closeout line to the report, naming the path and the commit.

**What that buys:** a file that is true at the moment the report is sent, a history a reader can follow, and a next lane that starts from the current version rather than the version before the work. Four minutes against an hour of reconstruction, and the hour is the optimistic version because the reasons are the first thing forgotten.

Which is why the closeout is the last step of every job in this playbook, and the first thing a later lane reads.

A repository that closes out every job is a repository where the files and the work agree, and that agreement is the only thing that makes a rule quotable.

## 27. The last thing a closeout does

It makes the next report cheaper. A lane that closes out its batch can point at five files and one change-log line instead of narrating what it did, and the parent can read the files rather than the narrative. That is the compounding return: every closeout reduces the next lane's reading and the parent's checking, and the four minutes is the smallest cost in the whole playbook.

That is the whole of it: four minutes, four lines, one file changed, and a repository that tells the truth about the work.

And a repository that tells the truth about the work is the only kind a lane can build on.

The next lane inherits the truth, and the four minutes is the price of it.

Four minutes, and the next lane starts from the current version.
