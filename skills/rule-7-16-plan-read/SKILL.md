---
name: rule-7-16-plan-read-before-first-edit
description: "Rule 7.16 of the Warsha playbook: a lane writes its plan before the first edit, and whoever owns the task reads and corrects it before that edit, with the correction marked rather than silently applied. Use at the start of any task bigger than a one-line fix, when a lane is about to write its first file, when a brief is vague enough that the lane must decide scope, and when a plan arrives already perfect. Carries the source, the steps, the plan's shape, the check, the failure it prevents, and a worked example from our own work."
primary-agent-roles: [task_agent]
---

# Rule 7.16: A plan is read before the first file is touched

**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026)
**Status:** proven by instruction; the artifact in this repository is partial, and section 7 names which part is missing

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

A lane writes its plan before the first edit, and the plan is read and corrected by whoever owns the task before that edit happens. The correction is marked as a correction rather than edited in silently, and the close names it. A plan nobody read is a plan that was not approved, and the correction is the evidence that it was read.

Stated as what it forbids:

- It is broken by a first edit made before any plan exists.
- It is broken by a plan written after the work, which is recognisable because it describes exactly what was done and contains no correction.
- It is broken by a plan whose only reader is its author.
- It is broken by a plan that arrives already perfect: no correction means either nobody read it or the reader had nothing to say, and the first is far more likely.
- It is broken by a correction applied silently, so the plan now reads as if it had always said the corrected thing. The record of the correction is the evidence the rule asks for, and editing it away destroys the evidence.
- It is broken by a plan that restates the brief and decides nothing, because there is nothing in it to correct.
- It is broken by a plan that decides the load-bearing things - the scope, the destination, the recipient, the amount - without saying that it decided them.
- It is not broken by a plan of ten lines, if those ten lines contain the decisions.
- It is not broken by a plan read by the delegating agent rather than a person, because the reader's species is not the point; the owner of the task is.
- It is not broken by a plan that changes during the work, provided the change is a dated amendment in the same file rather than a silent rewrite.

The unit is the plan file and its corrections. A lane that writes a plan in a chat message has written a note; a plan is a file whose timestamp can be compared to the first commit's, and that comparison is the check.

## 2. Why it exists

The rule comes from an Arabic guide on working with a coding agent, in the section about how to start a task.

- Source: Faisal Al Anqoudi (فيصل العنقودي), "دليل Cursor AI العملي", updated 4 Oct 2026, read 24 Dec 2026, https://anqoudi.com/ar/guides/cursor-ai-guide. Batch record: `intake/batches/01-arabic.md`, item AR-5.
- His line: «اطلب من الذكاء الاصطناعي كتابة خطة أولاً، ثم اقرأها وصحّحها قبل أي تعديل» - ask the AI to write a plan first, then read it and correct it before any change.
- Door: instruction. The rule entered because he states it as a sequence with a reason, not because one of ours broke. Its relationship to 7.13 is worth stating: 7.13 already requires a plan file before the first edit and an acceptance check watched failing; this rule adds the reader and the correction, which is the part 7.13 leaves out. 7.13 is about order, 7.16 is about review, and neither replaces the other.
- **My reading:** the plan's required contents in section 3, the rule that a correction is marked rather than edited in, the comparison of the plan's timestamp against the first commit, the "already perfect" test, the amendment rule, and the worked example are mine. His are the sequence and the instruction to correct. The claim that a plan arriving perfect is evidence it was written after the work is mine, and it is the observation that makes the check usable.

What the rule is protecting: the decisions that are cheap to change before the work and expensive after. A plan is where scope, destination, audience, format and approach are decided; each of those is a sentence in a plan and a rewrite in a finished artifact. The correction is the point: a plan that nobody corrects has not been reviewed, and a plan reviewed after the work is a report.

There is a second thing it protects, specific to lanes. An agent asked for something ambiguous will fill the gaps, and it fills them silently, because filling gaps is what makes it useful. The plan is the only place those fills are visible before they become files. A lane that writes "I will do X, and I read the ambiguous part as Y" gives the owner a chance to say "no, Z" at the cost of one sentence. A lane that does not write a plan gives them a finished artifact to argue with.

## 3. The steps

1. **Write the plan file first, at a path the record names.** `plan/<task>.md`, or the task's own directory. The file's timestamp is the evidence, so it is written before the first edit and not appended to afterwards except as a dated amendment.
2. **The plan contains six things, and the sixth is the one that matters.**
   - **The task, in one sentence**, in the requester's terms rather than the lane's.
   - **What the lane will produce**, as a list of artifacts with their paths or destinations.
   - **The decisions the lane is making**, each with its reason. This is where scope lives.
   - **The decisions the lane is not making**, and who owns them. A lane that needs a destination, a recipient, an amount or a format from the owner says so here rather than choosing.
   - **The check**, which is the acceptance test the work will be held to, written before the work.
   - **The reading of the ambiguous parts.** For every gap in the brief that the lane filled, one line: what was ambiguous, what the lane read it as, and how confident it is. This is the section the owner reads first, because it is the list of things that could be wrong in a way the lane cannot see.
3. **Send the plan to the owner of the task, and say what kind of answer is wanted.** Not "here is my plan": a question. "Three readings in section 6 are mine; if any is wrong, say which before I start." A plan sent without a question gets an acknowledgement, and an acknowledgement is not a correction.
4. **Wait for the correction, or for an explicit go-ahead.** A go-ahead with no correction is allowed and is recorded as "read, no corrections" - the owner read it and had nothing to change, which is different from nobody reading it and is why the record distinguishes the two.
5. **Mark the correction rather than applying it silently.** The form: keep the original line, and add below it `CORRECTION (owner, <date>): <what changed and why>`. The plan then reads as a history of a decision rather than as a document that was always right, and the close can name the correction.
6. **Amend the plan when the work changes it, with a date.** A plan that is edited to match what happened is a plan that has become a report. An amendment is additive: `AMENDMENT (<date>): <what changed>`.
7. **Name the correction at the close.** One line in the report: what the owner corrected, and what changed as a result. This is the artifact that proves the plan was read, and it is the one line a reviewer looks for.
8. **For a small task, the plan is small.** Three lines: what, where, and the one decision. The rule scales down; it does not switch off. A one-line fix has no plan because it has no decisions, which is a legitimate answer stated in one line rather than an omission.

**The one line a lane pastes into its report.** `Plan: <path>, written <time> before first commit <time>; read by <owner> <date>; corrections <n> (<what>); amendments <n>.`

### The plan's timestamp, and why the check is a clock

The check in section 4 is unusual among this repository's rules because its primary instrument is a timestamp rather than a measurement, and it is worth saying why that is not a loophole.

A plan's value is entirely in its being earlier than the work. A plan written after the work describes what happened, and a description of what happened is a report; it cannot be corrected before it is acted on, because it was acted on first. The timestamp is the only cheap way to tell the two apart, and it is exact: `stat` and `git log` disagree by hours when the plan is real, and by nothing at all when the plan was reconstructed.

Two consequences follow for how a lane works. The plan file is created first, even if its sections are empty, because the file's creation time is the evidence and the content can be filled in the next ten minutes. And a plan that is revised does not get its timestamp reset by rewriting it in place, which is why amendments are appended rather than edited in: the original time survives, and the amendment carries its own.

A lane that wants to game this could create an empty file early and write the plan later. That is not a loophole in the check; it is a lane choosing to satisfy the letter of a rule it could have satisfied in full for the same effort. The rule is not enforced by the clock; the clock is what makes an honest lane's compliance visible, and a dishonest lane has already lost the thing the rule was protecting.

### What a correction looks like in practice

A correction is a line in the plan, not a message. The message may carry the correction's words, but the artifact is the line, because the line is what the next reader finds.

The form, and it is deliberately plain:

```
3. The batch will be five skills in the order 7.20, 5.12, 7.22, 7.24, 14.5.
   CORRECTION (owner, 24 Dec 19:04): start the batch at 7.17 instead of 7.20's
   successor, and treat 7.1 as done - "its remaining work" was loose phrasing.
```

Three properties of a good correction line. It quotes the owner's words where the words matter, because a paraphrase loses the reason. It says what changes in the work, not only what changes in the plan. And it carries a date and a name, so the close can cite it without reconstructing who said what.

A plan with three correction lines is a plan that was read three times, which is the best thing a plan can be. A plan with none is either a plan the owner agreed with entirely or a plan nobody read, and the record distinguishes them with one phrase: "read, no corrections", with the reader and the date.

### A plan for a batch of five skills, filled in

The worked example in section 7 says what was missing. This is what the plan would have looked like, in the six sections, at the length a plan should be.

1. **The task.** Write five rule skills in full, to the template, in the order the owner named.
2. **What will be produced.** Five files at `skills/rule-<n>/SKILL.md`, each with the eight sections, plus the index rows updated and one change-log line.
3. **The decisions that are mine.** The word count is a floor and not a target, so a rule that cannot carry it gets a note rather than padding. Each skill's worked example uses our own measurements rather than invented numbers. A rule with no artifact says "no artifact yet" in its status line rather than claiming a pass. The check in each skill is written as a command a second lane can run.
4. **The decisions that are not mine.** Which rules come next, and whether a rule that cannot carry the length is skipped or written short. Both are the owner's.
5. **The check.** Each skill is read against the template's four-step self-check: section 1 readable as a rule, section 4 run and seen failing, the word count, and every claim against its artifact.
6. **The readings of ambiguous parts.** "Written in full" means the eight sections and a runnable check, not a run of the check - confidence high, because the first three skills were accepted on that basis. "The rest of the 29" means the remaining numbered rules that can carry the length, not the held ones - confidence medium, because the count depends on the honest-length answer that has not arrived.

That plan is twenty lines, and the one question worth asking is in section 6: whether a skill may ship with "no artifact yet" when its gate has not been run. A single answer to that would have settled two of the five before they were written.
### How a plan dies, in three ways

- **The plan that is a restatement of the brief.** It has no decisions in it, so there is nothing to correct, so nobody reads it closely, so the real decisions happen in the code. The fix is the sixth section: the readings of the ambiguous parts, which forces the lane to name what it decided.
- **The plan that grows into a document.** Someone adds context, examples, a schedule, a risk list, and by the time it is sent it is eight pages and the owner skims it. The fix is the six sections and nothing else; context belongs in the brief.
- **The plan that is amended until it matches what happened.** Each change is reasonable, and the file at the end is a description of the work rather than a record of a decision. The fix is additive amendments with dates, so the history stays visible.

A plan that dies in the first way was never a plan; one that dies in the second was a plan that lost its reader; one that dies in the third was a plan that was rewritten to be right, which is the same as not having had one.

### The plan and the brief, when the brief is long

A long brief from the owner is not a plan, and the difference matters. The brief says what is wanted; the plan says what the lane will do about it, which decisions are the lane's, which are the owner's, and what the lane read the ambiguous parts as.

When the brief is long, the plan is short: it is the diff between the brief and the work, and it is the only place the owner can see what the lane added to their instruction. A lane that treats a detailed brief as its plan has skipped the step where its own readings become visible, and the readings are exactly what a detailed brief leaves out, because the person writing it did not know they were ambiguous.
### When the owner reads and says nothing

Silence is the commonest answer to a plan, and it has two very different meanings that the record has to distinguish.

- **Read and agreed.** The owner read the plan, had nothing to change, and expects the work to proceed. The record says `read, no corrections` with the reader's name and the date, and the lane proceeds.
- **Not read.** The owner has not opened it, and the lane proceeding on silence is proceeding on an unapproved plan. The record says `sent, not read`, and the lane does one of two things: waits, or proceeds only on the reversible parts and says so.

The distinction is made by asking, once, in one line: "I read your silence as read-and-agreed; say if it was not read." That message is the whole mechanism. It costs one line, it cannot be mistaken for nagging, and it converts an ambiguous silence into a recorded fact. A lane that never asks has chosen the interpretation that lets it keep working, which is the one interpretation the rule exists to prevent.

### The plan for a task that arrives as a conversation

Many tasks do not arrive as a brief; they arrive as a thread, with the request in the middle and the constraints scattered around it. The plan for those is a summarising act: the six sections, built from the thread rather than from a document, and sent back with the one line that matters - "this is what I understood you to want; the readings in section 6 are mine."

That message is worth sending even when the lane is confident, because a thread read by a lane and a thread written by a person are two different documents, and the differences are exactly the readings the lane made. The owner's correction is often a single word, and it arrives before the work rather than after it.
### What a good plan question sounds like

A plan sent without a question gets an acknowledgement, and an acknowledgement is not a correction. The question has to name the decision the lane is least sure of, so the owner knows what they are being asked and can answer in one line.

Three forms that work, in rising order of usefulness:

- **"Here is the plan; anything wrong?"** Weak, because it asks the owner to read everything and find the problem. It is better than no plan and it produces acknowledgements.
- **"Section 3 has three decisions that are mine; section 6 has two readings of ambiguous parts. If either reading is wrong, say which before I start."** Good, because it points at the parts that are guesses rather than at the parts that are facts.
- **"The reading I am least sure of is X. If it is wrong, the work changes in this specific way, so it is the one thing worth your answer."** Best, because it says what the correction would cost, which is what lets an owner decide whether to answer now or let it stand.

A plan question with five questions in it is a plan that has not been thought about. One question, naming the decision with the largest consequence, is the shape.

### The plan for a task that is mostly reading

Not every task produces files. A task that reads a batch of material and reports has decisions too, and they are the ones that get made silently: what counts as in scope, what counts as a duplicate, what to do with an item that is interesting but not actionable, and how much of the source to quote.

The plan for such a task is short and it is all decisions:

- **The scope line**: what will be read and what will not, with the reason for the exclusion.
- **The outcome classes**: new rule, credit to an existing rule, collapse into another, or carried with a reason. Naming the classes before the reading is what stops each item from being decided on its own terms.
- **The numbering authority**: who owns the numbers, so a lane does not invent one. This is the correction that arrived in our own work: a rule number that was already taken, and the lane that renumbered rather than reusing it.
- **The length policy**: what to do with an item that cannot carry a rule, which is a decision about honesty rather than about volume.

That plan takes five minutes and it prevents the four silent decisions above, each of which is otherwise made once per item and inconsistently.

## 4. The check

- **What to measure:** three things. The plan file's modification time against the first commit's timestamp. The number of corrections in the plan. The number of amendments.
- **Where the numbers come from:** `stat -c %Y plan/<task>.md` against `git log --format=%ct --reverse | head -1`, and a count of `CORRECTION` lines in the file. Both are exact, which is why the rule uses them rather than a judgement about whether a plan was good.
- **What passing looks like:** the plan predates the first commit; there is at least one correction, or an explicit "read, no corrections" with the reader's name and date; every correction names what changed; the close names it.
- **What failing looks like:** a plan whose timestamp is after the first commit; a plan with no corrections and no record of a read; corrections that were edited into the original lines, so the file reads as if it always said the corrected thing; a plan that is a restatement of the brief with no decisions in it, which cannot be corrected because there is nothing to correct; a plan whose sixth section is missing, which means the lane's silent readings were never surfaced.
- **Watch it fail first:** take a finished task, write its plan after the fact, and run the check. It fails on the timestamp, which is the point: the check can distinguish a plan from a report, and that is the only thing it needs to do.
- **The second half:** ask the owner, a week later, what they corrected. If they cannot remember and the plan has no correction line, the read did not happen in a way that left a trace, and the rule is being satisfied in words.

## 5. The failure it prevents

- **The failure:** a lane fills the brief's gaps silently, builds the whole thing on its own reading, and hands over an artifact whose central decision the owner never approved.
- **The evidence:** the source's sequence, which exists because the failure is common enough to have a named remedy. Ours is in section 7, and it is partial rather than dramatic: the plan exists in some tasks and not others, and the corrections are recorded in messages rather than in files.
- **What it cost:** in the general case, a rebuild. The artifact is finished, the decision is wrong, and the work to change it is the work of the whole task. The specific cost is the one that hurts: the lane did good work on the wrong reading, and both the lane and the owner know it.
- **The version of this that is ours, and it is small but exact:** a guide written for one surface was applied to another, and the fifth of its five checks had nothing to test on the second surface. Nothing was wrong with the guide; the plan for applying it did not say which passes would be vacuous, and the correction came after the guide had been handed over. That is the rule's failure in miniature: the reading was the lane's, it was reasonable, and one sentence in a plan would have surfaced it before the handover instead of after.

Three shapes worth recognising:

1. **The plan that is a task list.** It says what will be done and not what will be decided, so there is nothing in it to correct and the read is a formality.
2. **The plan that decides the money.** A lane chooses a subscription tier, a paid tool or a recipient inside a plan that nobody reads closely. The decision was visible and it was not seen, which is the same as invisible.
3. **The plan that arrives perfect.** Written after the work, describing exactly what was done, with no correction because there was nothing to correct. It reads as diligence and it is a report with a plan's filename.

## 6. When it does not apply

- **A one-line fix with no decisions in it** - because there is nothing to correct; state that in one line in the record rather than writing a plan with three headings.
- **An emergency where the state is already broken** - because the recovery is the priority and the plan would be written while the site is down; the substitute is a two-line plan in the first message ("I am restoring X by doing Y") and the full plan after. The substitute is not skipping the review; it is doing it in one line.
- **A task whose decisions were all made in the brief** - because the brief is the plan and the owner wrote it; record the brief's path and the date as the plan, and say that no correction is owed because there is nothing the lane decided.
- **A task the owner is watching live**, where the correction happens in the conversation as the work proceeds - because the read is happening continuously; record the live corrections with their times rather than pretending a plan file exists.
- **Never** is the answer for "the plan would slow it down". The plan is the cheap half: ten minutes of writing against a rebuild. A lane that skips it is trading the owner's attention for its own speed, which is the wrong trade in every case where the work matters.
- **When the rule seems impossible** because the owner is unreachable, the substitute is to write the plan, name the readings, and proceed only on the parts that are reversible. The irreversible parts wait. That is the honest version of working without a reader: the lane's silent readings are at least written down, so the correction can happen before anything is lost.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 in this repository, and it is a partial pass rather than a clean one.**

- **The plan exists in the parent's messages and not as a file.** The order for this work - batch 1 of five skills in a named order, then the rest - was written by the owner of the task and amended twice: once to say that "7.1's remaining work" was loose phrasing rather than an item, and once to add that the dashboard guide's fifth pass has nothing to test on our homepage. Both corrections were marked, both changed the work, and both are in the record.
- **What is missing is the lane's own plan file.** The five skills were written from the order without a file that said, for each rule, what its check would be and which of our measurements it would use. That plan existed in the lane's reasoning and in its reports after the fact. The check in section 4 would fail on it: no file, no timestamp, no corrections in the artifact.
- **The cost of the gap, in this instance, was small and specific.** Two of the five skills (5.12 and 14.5) came out with a status of "no artifact yet" because their gates had not been run. A plan file would have said, before the first word, "these two cannot be proven today, and here is what would prove them", which is exactly the kind of decision a reader can correct. Instead the finding arrived with the deliverable, which is later and less useful.

**What a lane should have done differently.** Write `plan/skill-batch-1.md` with six sections: the five rules, the eight-section shape each would follow, the decisions (word floor treatment, which of our measurements each would use, what to do when a rule has no artifact), the readings of the ambiguous parts (does "written in full" include running the gate, or only writing it), and the check. Then send it with one question: "the reading I am least sure of is whether a skill may ship with 'no artifact yet'; say if that is wrong before I start." That is four minutes, and it would have moved the finding to the start.

**The positive instance, from the same evening.** The site lane's CSP work had a plan with its own decisions named: which of the three routes to try first, why the frame header must be `'self'` rather than `'none'`, and what would be deferred to the next release rather than crammed into this one. The corrections that came back - the hash route before the refactor, the measurement of the real header size rather than the arithmetic estimate - changed the plan before the work, which is the rule working exactly as written.

**What to do the next time a batch starts.** One plan file per batch, six sections, one question to the owner, and the correction marked in the file. The report's last line names the correction. That is the whole cost, and it is the difference between a lane that decides and a lane that proposes.

## 8. Provenance

- **Source:** Faisal Al Anqoudi (فيصل العنقودي), "دليل Cursor AI العملي", updated 4 Oct 2026, https://anqoudi.com/ar/guides/cursor-ai-guide. Read at the source on 24 Dec 2026 by the research lane. Batch record: `intake/batches/01-arabic.md`, item AR-5; decision record `intake/batch-ledger.md` (7.16). No reel.
- **Transcript status:** not applicable; the source is a written guide in Arabic, read at the source. The line quoted is his.
- **What is mine:** the plan's six required sections, the rule that a correction is marked rather than edited in, the "already perfect" test, the timestamp comparison as the check, the amendment rule, the three shapes in section 5, and the worked example.
- **What is his:** the sequence - plan first, then read it and correct it before any change.
- **The adaptation, and why it is not a dilution:** his instruction says a person reads the plan. In this repository most work is a lane under a delegating agent, and the reader is that agent. The rule's purpose is not the reader's species; it is that a plan is reviewed by someone who did not write it before the work starts. On a task with no delegating agent the reader is the person who asked for the work, which is the case the source was written for.
- **Where the claim was checked:** the guide was read at its source on 24 Dec 2026 and the sentence is as quoted. The corrections in section 7 are the owner's own words in this task's record, with their dates, and they are not reconstructed.
- **What this file does not have:** a plan file of its own. Section 7 says so, and the check in section 4 fails on this repository's own work today, which is the honest status line at the top.
