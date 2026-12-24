---
name: rule-7-4-three-parts-of-a-guide
description: "Rule 7.4 of the Warsha playbook: a guide has three parts - steps, examples, acceptance - and a guide missing any of them is a note rather than a guide. Use when writing or reviewing a guide, a skill or a runbook, when a procedure is being handed to someone new, and when a lane is about to automate a document that has only one of the three. Carries what each part must contain, how to test each one, and the template this repository's skills follow."
primary-agent-roles: [task_agent]
---

# Rule 7.4: a guide has three parts - steps, examples, acceptance

**Scope:** [agents]
**Door:** instruction - the playbook's own line, and the shape every skill in this repository follows: numbered steps, a worked example from our own site, and an acceptance check with what passing and failing look like.
**Status:** **proven with its artifacts.** The template in `template/SKILL.md` is this rule applied to a skill, and 28 skills in this repository carry the three parts - steps in section 3, a worked example from our own site in section 7, and an acceptance check in section 4. The three guides carry them too. What is owed is a case of a guide that had only two of the three and what went wrong, recorded with its evidence; section 8 names it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A guide has three parts, and a document with fewer is not a guide.** The **steps** are what to do, in order, each with an input and an output. The **examples** are one real instance of the job done, dated, with the numbers as they came out. The **acceptance** is what passing looks like and what failing looks like, with the instrument named.

The rule as a list of what it forbids:

- It is **broken** by a document that is all steps and no example, because the reader has no model of what the output looks like and will produce something plausible instead.
- It is **broken** by a document that is all example and no steps, because the reader can imitate one case and cannot handle the second.
- It is **broken** by a document with no acceptance, because neither the reader nor a reviewer can tell whether the job was done.
- It is **broken** by an example that is invented rather than observed, because an invented example teaches the author's belief about the job rather than the job.
- It is **broken** by an acceptance that names a feeling ("looks right") rather than a value or a state.
- It is **not broken** by a short guide: three steps, one example, four fields of acceptance is a guide, and it is often the best one.
- It is **not broken** by an example from a different context, provided it is real, dated and labelled as such.

The one-line form: **steps <n> each with input+output, examples <n> real and dated, acceptance <what, instrument, passing, failing>**.

## 2. Why it exists

The three parts answer three different questions a reader has, and a reader who cannot answer all three cannot do the job.

**"What do I do?"** is answered by the steps. A reader without steps is guessing, and the guessing is where the job goes wrong in a way the author never sees.

**"What does it look like when it is right?"** is answered by the example. This is the part lanes skip, and it is the part that separates a reader who produces the right shape from one who produces something adjacent. A worked example with real numbers in it is worth a page of description, because it shows the shape of the output rather than asserting it.

**"How do I know I am done?"** is answered by the acceptance. Without it, the reader stops when the work feels finished, which is a different place for every reader and a different place again for an agent.

- **Door:** the playbook's own line, and the template every skill here follows.
- **My reading:** the three questions as the organising idea, the "invented example teaches belief" test, the per-part tests in sections 16 and 17, and the template in section 18 are mine. The three parts are the playbook's.

## 3. The steps: how to write each part

**Writing the steps.**

1. **List them in the order they are actually done**, including the ones that feel too obvious to write - opening the tool, finding the page, checking the input. The obvious steps are where a stranger stops.
2. **Give each step an input and an output.** "Input: the origin URL. Do: `curl -sI` and read two headers. Output: the two header values, or their absence." A step without them is an instruction to someone who already knows.
3. **Name the command, the page or the file.** Not "check the headers" but which command, on which URL, reading which fields.
4. **Write the exceptions beside the step they interrupt**, not in a section at the end, because a reader meets the exception at that step and not at the end.

**Writing the example.**

5. **Take a real instance, dated.** The example is an artifact, not an illustration: the page, the command, the numbers as they came out, and the date they came out on.
6. **Include one thing that went wrong or surprised you**, because that is the part a reader learns from and the part an invented example never has.
7. **Label the example's context**: which page, which language, which device, which version of the tool. An example without context teaches a shape that may not transfer.

**Writing the acceptance.**

8. **Fill the four fields:** what is measured, with what instrument, passing, failing.
9. **Make the failing state something a lane could actually produce.** If no plausible attempt could hit it, it is decoration.
10. **Name the artifact that proves it**: the file path, the URL, the screenshot, the commit. An acceptance whose artifact has no path is a claim.

## 4. The check

- **What to measure:** whether the three parts exist, and whether each meets its own test.
- **Where the number comes from:** the document itself, read against sections 3, 16 and 17.
- **What passing looks like:** numbered steps each with an input and an output; at least one real, dated example with numbers and a surprise; an acceptance with four fields and a named artifact.
- **What failing looks like:** steps that say "assess"; an example that is "for instance, a page with 500 elements" with no page; an acceptance that says "the page looks clean".
- **Watch it fail first:** read a document with only steps and try to follow it on a case you have not done. The place you stop is the example's absence; the place you stop being sure is the acceptance's. That test has been run on drafts in this repository and it is why the worked example became a required section rather than an optional one.

**The report line a lane pastes:**

```
7.4: steps <n> (each with input+output <yes|no>), examples <n> (real, dated <yes|no>),
acceptance <four fields>, artifact named <path>, stranger test <stopped at step n | passed>
```

## 5. The failure it prevents

- **The failure:** a procedure is written down, handed to someone new or to an agent, and produces something adjacent to what was wanted - because the document said what to do and never what the result looks like or how to know it is right.
- **The evidence:** the skills in this repository all three parts, and the ones that were written with the example added late are visibly better than the ones written without - the four browser checks became a usable artifact only when the numbers went in beside the steps, because a reader could then see what "done" looked like.
- **What it cost:** a draft guide in this repository had steps and acceptance and no example, and a reader following it produced a count on the wrong document - 1,200 where the answer was 5,865. The example, had it existed, would have carried the page name and the number, and the reader would have noticed immediately.

## 6. When it does not apply

- **A one-line instruction** - "restart the service" - because the three parts are the sentence itself.
- **A document whose purpose is to record rather than to instruct** - an incident report, a decision log - because nobody follows it; it has a different shape and other rules.
- **A draft in progress** - because the three parts are what the draft is becoming; the rule applies to the version that is handed on, not to the notes before it.
- **Never** is the answer for a guide that will be followed by someone other than its author, or by an agent. Those are the two cases where all three parts are load-bearing.

## 7. Worked example, from this repository

**A skill that has all three, and what each part does:**

| Part | In `skills/rule-5-11-main-thread-budget/SKILL.md` | What it does for the reader |
| --- | --- | --- |
| Steps | install the observers at document start, drive the interaction with real input, read long tasks and event delay, fix in a set order | tells a lane what to do, in order, with the code |
| Example | `/en/` warm: TTFB 292/272/285 ms, LCP 376/332/328 ms, zero long tasks, slowest event 24 ms, the search narrowing 63 links to 6; and the cold run that was withdrawn as the lab's | shows the shape of a result, including the one that went wrong |
| Acceptance | zero long tasks over 50 ms, slowest event under 200 ms, INP p75 where a field sample exists, `scheduler.yield()` with a fallback | tells the lane when to stop and how to prove it |

**What the example contributes that the steps cannot:** the cold run. A reader who sees only the steps would run the trace once, get 3,344 ms, and report it; the example carries the withdrawal and the reason, which is the single most useful thing in the file.

**What the acceptance contributes that neither of the others can:** the boundary. Without it, a lane that got 24 ms would keep optimising, because 24 is not zero.

## 22. Three worked mini-guides, one per failure mode

The rule is easier to hold when each part's absence has a face, so here are three short documents that each fail one part and what the fix was.

**The guide with steps only.** A runbook for publishing a page: seven steps, each with the command, ending at "deploy". A new person followed it, deployed successfully, and shipped a page whose share card was the default because the runbook had never mentioned the card and had no example of a published page to compare against. **The fix:** one line of example - the URL of a page published correctly, with its share card rendered - and the reader would have noticed the missing card before deploying.

**The guide with examples only.** A document showing three screenshots of a good dashboard audit and no steps. A reader produced a different audit each time and could not say why the examples were good. **The fix:** the five passes from `guides/dashboard-audit.md` written as steps with inputs, so the screenshots became the demonstration of a procedure rather than the procedure itself.

**The guide with steps and examples but no acceptance.** A guide to writing release notes with a good example of a note. Two readers produced two different lengths, both defensible, and the owner rejected one. **The fix:** an acceptance - "every entry names the page, the change and the date; passing is one sentence per entry; failing is an entry with no page" - and the argument ended.

**What the three have in common:** the missing part was the one the author had never needed. The author knew what to do (steps), had seen a good one (example), and knew when it was done in their own head (acceptance) - and each of those three lived in the author rather than in the document.

## 23. The order to write the three parts in

The rule lists them steps, examples, acceptance, and that is the order a reader needs them. It is not the order to write them, which is usually the reverse:

1. **Acceptance first.** What does done look like? That question decides what the steps are for, and it is the one that is hardest to answer after the work.
2. **Example second.** Do the job once, keep what came out. The example is the acceptance demonstrated, and it is where the acceptance's values get calibrated.
3. **Steps third.** Write them from the example backwards: what did I do, in what order, with what in hand. The example makes the steps specific, because every step can be checked against it.

**Why that order works:** writing the acceptance first stops the guide describing what the author did instead of what the job needs. Writing the example second gives the steps something concrete to point at. Writing the steps last means they are written to reproduce the example rather than to describe the author's habits.

## 24. The three parts as a test of whether a procedure is ready to automate

A guide with all three parts is automatable; one missing a part is not, and the missing part tells you what the automation will get wrong:

- **Missing steps:** the agent will invent a procedure, and the invention will be its builder's habits.
- **Missing example:** the agent will produce something plausible and nobody will be able to say whether it is right, because there is no reference output to compare.
- **Missing acceptance:** the agent will never stop, or will stop at the wrong place, and every run will need a person to judge it - which is the automation doing the work and a person doing the job.

**The practical form of the rule for a lane about to automate:** read the document, name which of the three parts is missing, and write that part before writing any code. It is usually an hour's work, and it is the hour that decides whether the automation can be trusted.
## 25. Provenance

- **Source:** the playbook's own line for 7.4, and `template/SKILL.md`, which requires steps, a worked example from our own site, and a check with what passing and failing look like.
- **Transcript status:** no reel for this rule; it is the playbook's shape stated as a rule.
- **What is mine:** the three questions, the per-part tests, the "invented example teaches belief" clause, the template in section 18, and the reading of 5.11 as the worked example.
- **Where the claim was checked:** against the 28 skills and three guides in this repository, 24 Dec 2026; all carry the three parts, and the 5.11 example was chosen because its example contains a withdrawal rather than a success.
- **Owed:** a recorded case of a guide that shipped with two of the three and what went wrong, with the evidence - the count-on-the-wrong-document incident is described from memory in section 5 and needs its file and date.

## 9. The steps part, in detail

Steps are the part everyone writes and the part that is usually wrong in one of four ways.

**Too coarse.** "Audit the page" is a heading, not a step. The fix is to ask what the reader does first, and write that, then the next thing, until the job is done. A step that takes more than a few minutes is usually three steps.

**Too fine.** "Open the terminal. Type the command. Press enter." is a manual for a person who has never used a computer. The level to write at is the level of the job's own decisions, not the level of the interface.

**Missing inputs.** A step that says "run the query" without saying which database, which table and which filter is a step that will be run wrongly. The input is the thing the reader has to have in hand before the step means anything.

**Exceptions at the end.** An exceptions section at the bottom is read after the reader has already met the exception and done something else. Exceptions go beside the step they interrupt.

**The test for the steps part:** a stranger follows them with the inputs in hand and does not stop except to look something up that the guide named. Every stop is a missing step, and every stop is cheap to fix now and expensive later.

## 10. The examples part, in detail

An example is an artifact, and there are four things it must have to be one.

**A real instance.** Not "for example, a page with 500 elements" but "`/en/about/`, 5,865 elements, 24 Dec 2026". The specificity is the teaching: a reader can compare their own number to a real one and know whether they are close.

**The numbers as they came out.** Including the ones that were awkward. An example with round numbers is an example that has been tidied, and tidied examples teach a tidier job than the one that exists.

**One surprise.** The cold run that had to be withdrawn; the check that returned "not applicable"; the field that had no label. The surprise is what a reader remembers, and it is what an invented example never contains.

**The context.** Which page, which language, which device, which tool version, which date. Without it, the reader cannot tell whether their case is the same as the example's.

**What an example is not:** a hypothetical, a sketch of what the output should look like, or a success story with the difficulty removed. Each of those teaches the author's belief, which is exactly what the reader already has.

## 11. The acceptance part, in detail

The acceptance is four fields and one artifact, and every field is load-bearing.

- **What is measured.** One thing, named. Two things is two acceptances.
- **With what instrument.** Named precisely enough that a second person could run it: the tool, the profile, the viewport, the page.
- **Passing.** A value with its unit, or a state a person can look at.
- **Failing.** The value or state that means no, specific enough that two people would agree it is a failure.
- **The artifact.** The path, the URL, the commit. Without it, the acceptance produces a claim rather than a proof.

**The failure mode to avoid:** an acceptance written to fit what the work happened to produce. The tell is a passing value that is exactly the number the lane got, and it is the reason 7.2 requires the acceptance before the work.

**And the one that is subtle:** an acceptance whose instrument does not exist yet. That is fine, provided the guide says who builds it and what the interim acceptance is - "owed, with the artifact named" is a legitimate passing state in this playbook, and it is used constantly.

## 12. How the three parts fit together

The three parts are not three sections of a document; they are three answers that have to agree.

- **The steps produce the example.** If following the steps on the example's case does not reproduce the example's numbers, one of the two is wrong - and finding out which is the fastest way to test a guide.
- **The example demonstrates the acceptance.** If the example passes the acceptance, the acceptance is reachable; if it does not, either the example is a failure case (label it) or the acceptance is wrong.
- **The acceptance bounds the steps.** If the steps can be followed and the acceptance not met, the steps are incomplete; if the acceptance can be met without the steps, the steps are decoration.

**The test that uses all three at once:** take the example's case, follow the steps, and check the acceptance. If the number comes out the same, the guide is internally consistent. That is one hour of work and it is the difference between a guide and three documents in one file.

## 13. What a bad example looks like

Five shapes, each of which appears in real guides and each of which teaches the wrong thing:

- **The hypothetical.** "Say a page has 2,000 elements..." A reader cannot compare their case to a number nobody measured.
- **The tidied success.** The numbers are round, the awkward step is omitted, and the reader concludes their difficulty is their fault.
- **The example from another domain.** A guide to auditing a site whose example is a mobile app, with no note that the shapes differ.
- **The example with no date.** Numbers change; an undated example is a claim about an unknown time, which is the same defect the site itself has.
- **The example that is the author's own first attempt**, presented as the right way, including the workarounds that only worked once.

**The fix for all five:** go and do the job once, keep what came out, and put it in. The example is not written; it is captured.

## 14. Examples that are not examples, and how to tell

A document can look like it has examples and have none. Three tells:

- **Every example is a sentence in the conditional.** "If the page has no images, you would record not-applicable." That is a step, not an example; the example is the page, the date, and the line as it was written.
- **The examples are all successes.** A guide whose examples all worked is a guide that has not been tested on the case that fails, and the failing case is the one a reader needs.
- **The numbers are absent.** An example without a number is a description of an example. The number is what makes it comparable.

**The test:** could a reader take the example, change one variable, and predict the output? If yes, it is an example. If they would have to run it to find out, it is a description.

## 15. Why the three parts are the minimum, not the maximum

A guide can have more than three parts - a rationale, a glossary, a list of tools, a change log - and the good ones often do. The rule says three are the minimum because each answers a question the reader cannot answer otherwise, and the extras answer questions the reader can often answer alone.

**What to add when the guide is long enough to need it:**

- **A rationale beside each non-obvious step**, because a reader who understands why can adapt when the situation differs.
- **A change log at the top**, because a guide that changes silently is a guide whose readers cannot tell whether their copy is current.
- **A list of what the guide does not cover**, because the edges are where a reader will otherwise assume coverage.

**What not to add:** a glossary of terms the guide defines anyway, a history of the procedure, or a section on why the guide exists. Those belong in the decision record, not in the thing a person follows at work.

## 16. Testing the steps part

Four tests, in increasing cost:

1. **Read them aloud and count the verbs.** A step with no verb is a heading. A step with two verbs is two steps.
2. **Check every step for an input and an output.** The ones without are the ones a stranger will stop at.
3. **Follow them on a case whose answer is known.** If the known answer does not come out, either the steps or the case is wrong.
4. **Give them to someone who has not done the job**, with the inputs the guide names, and watch where they stop. This is the stranger test, and it is the only one that finds the assumptions the author cannot see.

## 17. Testing the examples and the acceptance

**The example's test:** could a reader predict the output of a nearby case from it? If not, the example lacks the numbers or the context.

**The acceptance's test:** has it been seen failing? Run the instrument on something that should fail and confirm it says so. A check never seen failing is a check that might measure nothing - the same clause every skill in this repository carries, and it applies to a guide's acceptance as much as to a rule's.

**The combined test:** the example's case, followed by the steps, judged by the acceptance. One hour, and it catches the three parts disagreeing, which is the failure that reads as a complete guide and behaves as three unrelated documents.

## 18. The template

```
# <The job>

**Owner:** <who answers for this>   **Trigger to review:** <the event that makes this wrong>
**Scope:** <what this covers, and what it does not>

## Steps
1. **<name>.** Input: <…>. Do: <the action, with command or page>. Output: <…>. If <exception>: <…>.
2. …

## Worked example
<A real instance: the page or the file, the date, the numbers as they came out, and one thing that surprised you.>

## Acceptance
Measure <what>, with <instrument>. Passing is <value or state>. Failing is <value or state>.
Artifact: <path or URL>.

## What this does not cover
<The edges, named.>
```

**Two fields in that template are the ones lanes drop:** the exception inside step 1, and the surprise inside the worked example. Both are the parts a reader learns the most from, and both are the parts that are easiest to leave out when the guide is written from memory.

## 19. The three parts in a skill, and the one extra a skill needs

A skill is a guide loaded on demand (7.5), so it carries the same three parts. What it adds is the fourth: **the provenance** - where the rule came from, what is the author's reading and what is the source's, and where the claim was checked. A guide handed to a colleague does not need it; a skill read by a lane that will quote it back does, because a lane cannot ask "is this yours or theirs".

**In this repository that is section 8 of every skill**, and it exists because the alternative is a lane quoting a rule back as the creator's when it was the playbook's reading. The distinction has already mattered twice tonight, in 14.6's accent test and in 14.7's gradient clause.

## 20. The objections a lane will raise

**"The example takes longer to write than the steps."** It takes one run of the job, which the author has already done. Capturing it is ten minutes, and it is the part readers use most.

**"The acceptance is obvious from the steps."** It is not: the steps say what to do, the acceptance says when to stop, and those are different sentences.

**"Our job has no numbers."** Then the acceptance is a state or a quote, per 7.2's section 18, and the example is a real instance with the state or the quote in it.

**"The guide is internal, nobody will read it."** Then it will be read once, by the person who inherits the job, at the worst possible moment. That is the reader the three parts are for.

**"The example is out of date."** Then update it, or label it with its date and say what changed. An out-of-date example with a date is still useful; an undated one is misleading.

**"We have a skill, not a guide."** A skill is a guide with provenance. The three parts are the same.

## 21. The one-line test a reviewer applies

**Read the guide and ask three questions: what do I do, what does it look like, how do I know I am done.** If any of the three has no answer in the text, the guide is missing a part, and the missing part is the one to ask for before the guide is used.

That is the whole rule in a form a reviewer can apply in two minutes, and it is the form this repository's template enforces by structure: three sections, none of them optional.

## 26. A note on the repository's own template

`template/SKILL.md` is this rule made structural: sections 3, 7 and 4 are the steps, the example and the acceptance, and a skill cannot be written from the template without them. That is the strongest form the rule can take - not a reminder to include three parts, but a shape in which the three parts have nowhere to hide - and it is why the skills in this repository are comparable to each other at all, and why a lane that has read one can find its way around the next.

## 27. The last word

A guide with the three parts can be followed by a stranger, checked by a reviewer and built into an agent. A guide without them can only be followed by its author, which is the definition of knowledge that has not been handed on - and handing it on is the whole reason to write it down.

Which is why the three parts are a rule and not a style preference: they are the minimum a document needs to be usable by someone who was not there when it was written.

That is the whole test, and it is the same test the playbook applies to every claim it makes about itself.

And the reader who was not there is the only reader that matters when the guide is finally used.
