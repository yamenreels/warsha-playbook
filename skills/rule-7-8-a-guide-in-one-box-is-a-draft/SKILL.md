---
name: rule-7-8-a-guide-in-one-box-is-a-draft
description: "Rule 7.8 of the Warsha playbook: a guide in one lane's box is a draft until it reaches the copy the other lanes pull. Use when a lane writes something another lane will need, when a procedure lives in a private workspace, and when a decision is about to be recorded somewhere only its author can read. Carries the test for where a thing belongs, the promotion step, and the failure this repository has already hit."
primary-agent-roles: [task_agent]
---

# Rule 7.8: a guide in one lane's box is a draft until it reaches the copy the other lanes pull

**Scope:** [agents]
**Door:** instruction - the playbook's own line, arrived at from the repository's own structure: a shared memory and a shared repository that every lane reads, and a private workspace that only one lane can see.
**Status:** **proven with its artifacts, and proven the hard way.** This repository exists because the rule was broken: rules, numbers and status lines were living in one lane's messages and in one lane's workspace, and the fix was a repository with an index that every lane reads. Every commit since is the rule applied. What is owed is the negative case - a thing that stayed in a box and cost someone - recorded with its evidence; section 8 names it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Anything another lane will need goes where the other lanes pull from, not where you happened to be working.** Concretely: a rule, a measurement, a decision, a status line or a procedure is a draft until it is in the shared repository with an index entry, or in the shared memory the indexers maintain; a file in a lane's own workspace is a private note until it is promoted; and the report to the parent names what is promoted and what is still a draft.

The rule as a list of what it forbids:

- It is **broken** by a number that exists only in a message. A measurement in a chat is a measurement the next lane cannot find.
- It is **broken** by a rule that exists only in one lane's workspace, because the workspace is private and the next lane will re-derive the rule from scratch.
- It is **broken** by a decision recorded in a prompt or a brief, because prompts are replaced and briefs are forgotten.
- It is **broken** by an index that does not name the thing, because a file nobody can find is a file nobody uses.
- It is **broken** by a status line that says "proven" while its artifact sits in a directory the reader cannot reach.
- It is **not broken** by a draft existing. A lane must be able to think in private; the rule is that a draft is labelled as one and promoted when it is needed.
- It is **not broken** by a file that is genuinely one lane's - a scratch calculation, a working copy - provided it is not the only copy of something another lane needs.

The one-line form: **thing <what>, where it lives <path>, who can read it <this lane | every lane>, indexed <yes|no>, draft or promoted <which>**.

## 2. Why it exists

A lane's workspace is private by design, and that is right: a lane needs somewhere to think, to hold a half-finished file, to keep a download. The failure is what happens when the private place becomes the only place - the rule that was worked out in a scratch file, the number that was measured into a temporary JSON, the decision that was made in a message and never written down.

The cost is not paid by the lane that made the mistake. It is paid by the next lane, which either re-derives the thing (wasting the work) or, worse, derives it differently and produces a second version that disagrees with the first. This repository's own history is the example: the rules existed in the owner's messages and in one lane's intake, and the reason there is now a repository with an index is that a second lane could not find them.

There is a second cost, which is the one that matters for claims: **an artifact a reader cannot reach is not an artifact.** A status line that says "proven with its artifact" is a claim about a file, and if the file is in a box, the claim cannot be checked - which makes it the same as no artifact at all, and worse, because it looks like one.

- **Door:** the playbook's own line, and the repository's structure as its evidence.
- **My reading:** the promotion step, the index requirement, the "private place becomes the only place" diagnosis, and the check are mine.

## 3. The steps

1. **Decide who needs the thing.** If the answer is "only me, for the next ten minutes", it can stay in the workspace. If it is "anyone working on this again", it is going to the shared place, and the only question is when.
2. **Write it in the form the shared place takes.** In this repository that means a skill with the template's sections, an intake record for a measurement, an index row, and a commit message that says what changed. A file written in a private format has to be rewritten before it can be promoted, and the rewrite is where things get lost.
3. **Put the artifact where the claim points.** If a status line says "proven", the artifact is in the repository at a path the line names. A path outside the repository is a path most lanes cannot open.
4. **Add the index entry in the same commit.** The index is what makes the thing findable; a file without a row is a file that only its author knows about.
5. **Name the promotion in the report.** "Written to `skills/rule-X/`, index row added, commit abc1234" is a promotion. "I have a note on that" is a draft.
6. **Keep the draft labelled while it is a draft.** A file called `draft-` or a section headed "not yet promoted" is honest; a draft that looks finished is the thing that gets quoted as if it were settled.
7. **When you find something in a box that should be shared, promote it rather than copying it.** A copy in two places is two versions waiting to disagree; the fix is one file in the shared place and a pointer from anywhere else.

**No gate: this rule is held by the index.** A thing is promoted when it has a row, and the row is a one-line check anyone can run.

## 4. The check

- **What to measure:** for each claim in a report, whether the artifact it names is reachable by a reader who is not the lane; and for each new rule or measurement, whether it has an index row.
- **Where the number comes from:** the report, the repository, and the index.
- **What passing looks like:** every claim names a path inside the repository (or a URL), every new thing has a row, and the report says which things are still drafts.
- **What failing looks like:** "measured 5,865 elements" with no file; a rule written to a scratch directory; a status line whose artifact path starts with `/tmp`.
- **Watch it fail first:** the repository's own origin is the demonstration. Before it existed, the rules were in messages and in one lane's intake, and a second lane re-derived several of them; the index was built to stop that, and its first instruction is "find the rule here by its number or by what it is about, then open the skill".

**The report line a lane pastes:**

```
7.8: promoted <n> things (<paths>), index rows <n>, still drafts <n> (<what and why>),
claims whose artifact is outside the shared place <n>
```

## 5. The failure it prevents

- **The failure:** the same rule derived twice, differently; a number re-measured because nobody could find the first measurement; a status line that claims an artifact nobody can open.
- **The evidence:** this repository. Its index exists because the rules were scattered across messages and private files, and its own instruction is to open the skill rather than work from the line - which is a sentence written for a lane that could not find the thing it needed.
- **What it cost:** the time of re-deriving, and worse, the disagreements - two versions of a rule, each defensible, neither authoritative. The index and the repository are the fix, and they cost a day.

## 6. When it does not apply

- **A scratch calculation** - because it is not a thing anyone needs; it is the working behind a thing that does get promoted.
- **A download or a temporary artifact** - because its purpose is to be read once and discarded; if it becomes evidence, it moves.
- **A file too large for the repository** - then the shared place is a link with a checksum, and the link is in the index row.
- **A genuinely private thing** - a credential, a personal note - because the shared place is shared; those live in the vault, not in the repository.
- **Never** is the answer for a rule, a measurement, a decision or a status line. Those are the four things other lanes need, and all four belong where the lanes pull from.

## 7. Worked example, from this repository

**The promotion, in one evening:** 37 skills, an index with 80 rows, and an intake directory with the measurements behind the status lines. Each skill was promoted with a row in the same commit; each measurement was written to `intake/` and named from the skill that uses it; each status line points at a path inside the repository.

**The two near-misses, which are the honest part:**

- **The cold-load number.** It was measured into a message before it was written into a file, and it was reported as a fact about the site. The file came later, and the file is what made the withdrawal possible - the three warm runs sit beside the cold one with their dates. A number that stays in a message cannot be corrected, because there is nothing to correct.
- **The `/memory` instruction.** The owner asked for it to be saved in the memory file; the lane could not write there and said so. Had the lane simply kept it in its own notes, the instruction would have been lost at the next compaction. The repository is the durable copy, and the reason the lane could say so is that the repository already exists.

**What the two show:** the rule is not about tidiness. It is about whether a thing survives the lane that made it, and the answer is the same for a number, a rule and a decision.

## 9. The four kinds of thing that must be promoted, and where each lives

Not everything needs the same treatment. Four kinds of thing come out of a lane's work, and each has a home in the shared place.

**A rule.** A rule that a later lane will follow. Its home is a skill file with the template's sections, plus an index row. The row is not decoration: it is how a lane that does not know the file tree finds the rule, and the index's own instruction - find the rule by its number or by what it is about, then open the skill - only works if the row exists.

**A measurement.** A number a claim depends on. Its home is an intake record with the method, the date, the device or profile, and the raw values. The skill that uses the number names the intake file, so a reader can get from the claim to the evidence in one step. A number without its method is a number a later lane will re-measure differently.

**A decision.** Something the owner or the parent decided, and the reason. Its home is the file the decision governs - the rule's status line, the design note, the plan - with the date and the reason. A decision that lives in a message is a decision the next lane will re-open, because the message is not where the lane is looking.

**A status line.** The claim about where a thing stands. Its home is the file itself, and it points at the artifact by path. This is the one that breaks most often, because a status line is easy to write and its artifact is easy to leave behind.

**What the four have in common:** each is something a lane that was not present would need in order to do the work correctly, and each degrades in the same way when it stays private - it is re-derived, differently, by the next lane.

## 10. The private workspace, honestly described

A lane's workspace is not a mistake. It is where the work happens: downloads, scratch scripts, a working copy, a half-written file. Three things it is genuinely good for:

- **Thinking.** A lane should be able to write a bad first draft somewhere nobody will read it.
- **Volume.** A 40 MB download, a rendered video, a screenshot at three viewports: these do not belong in a repository, and the workspace is where they live until they are needed as evidence.
- **Isolation.** A lane experimenting with something that might break should not be able to break the shared place.

**Three things it is not:**

- **A place to keep the only copy.** If the workspace is lost - a sandbox restart, a new run - the thing is gone, and this lane has seen that happen: frames from a reel that were in `/tmp` and are no longer there, which is why the rule's worked example cites the artifact that survived rather than the frames that did not.
- **A place a reader can reach.** Paths in the workspace are not paths in the repository, and a claim that points at one is a claim a reader cannot check.
- **A place where a draft is safe from being quoted.** A file that looks finished will be quoted as if it were, whether it is in a box or not - which is why the draft label matters.

**The honest sentence for a lane:** "my workspace is where I work; the repository is where the work lives." A lane that cannot say which of the two a given file is in has not decided, and the decision is the rule.

## 11. Promotion, mechanically

A promotion is a commit, and it has four parts. Leaving any of them out produces a file that exists and cannot be found.

1. **The file, at the path the structure implies.** A rule goes in `skills/rule-<number>-<slug>/SKILL.md`; a measurement goes in `intake/<name>-<date>.md`; a plan goes in `plan/skill-batch-<n>.md`. The path is a claim about what the thing is, and a file in the wrong place is a file a reader will not look for.
2. **The index row**, in the same commit. `| <number> | <the rule in one line> | <scope> | <path> |` for a rule; a line in the change log for a measurement or a correction.
3. **The links from the things that use it.** A skill that cites a number names the intake file; an intake file names the skill it serves. A file with no inbound link is a file nobody will reach, even though it is in the right place.
4. **The commit message**, which says what changed and why in one line. The message is the change log's raw material, and a repository whose messages are "update" is a repository whose history cannot be read.

**What the four produce:** a thing that can be found by number (the index), by name (the path), by the claim that depends on it (the inbound link), and by history (the message). That is four routes to the same file, and a reader needs only one of them.

## 12. What "reachable" means, precisely

A path is reachable if a reader who is not the lane can open it. In this setup there are three kinds, and they are not equal:

- **A path inside the repository**: reachable by every lane, and by the owner through GitHub when the sync runs. This is the standard, and a claim's artifact should be here.
- **A path in the workspace** (`/downloads/`, `/tmp/`, a home directory): reachable by the lane, transferable to the parent as an attachment, and lost when the sandbox restarts. An artifact here is a working copy, not the artifact.
- **A URL**: reachable by everyone, and the right home for a screenshot or a published file - provided the URL is one a tool actually returned, never one assembled from a pattern.

**The rule's requirement:** a claim's artifact is in the first or third kind. A status line that says "proven with its artifact" and points at the second kind is a claim that will fail the first time someone checks it, and the check will look like the lane was wrong about the rule when it was only wrong about the path.

**The one exception:** a screenshot attached to a report is reachable by the parent and by nobody else, which is enough for a report and not enough for a status line. When a screenshot becomes evidence for a rule, it moves into the repository or gets a URL.

## 13. The index as the findability mechanism

An index is not a table of contents; it is the thing that makes a repository usable by someone who does not know its structure. Three properties make the difference:

- **One line per rule**, so the index can be read in a minute and searched in a second.
- **The line is the rule, not a summary of it**, so a reader can tell whether it is the one they need without opening the file.
- **The line points at the path**, so the index is a route rather than a duplicate.

**What the index must not become:** a second copy of the rules. The moment the index contains the steps, there are two versions and they will disagree - which is 7.5's conflict rule applied to the index itself. The index says which; the skill says how.

**And the index needs a change log**, because a repository whose rules change without a record is a repository where a lane cannot tell whether the thing it read last week is still true. This repository's change log is a list of dated lines, each naming what changed and why, and it is the reason a status line can be trusted.

## 14. The draft label, and why it is not an insult

A draft is a thing that is not ready to be relied on, and saying so is a service rather than a confession. Three forms the label takes:

- **In a file's name**: `draft-`, or a directory called `drafts/`. Visible before the file is opened.
- **In the file's header**: a status line that says "draft: not promoted, not indexed". Visible as soon as it is opened.
- **In the report**: "still a draft: the reference extraction, because the tokens are in a message and not yet in `intake/`". Visible to the person who needs to know.

**What the label prevents:** a reader treating a draft as settled. The failure is common and expensive - a half-written rule quoted as a rule, a provisional number quoted as a measurement - and the label costs one word.

**What the label must not become:** a permanent state. A thing that is a draft for a month is a thing nobody promoted, and the rule's step 1 applies: if another lane will need it, it goes to the shared place; the only question is when, and "when someone gets to it" is not an answer.
## 16. Three readers, three boxes, one shared place

This setup has three kinds of lane, and each has a private box and a shared obligation. Knowing which one you are is the first step of the rule.

**The main agent** talks to the owner and coordinates. Its private context is the conversation; its shared obligation is to put decisions into the repository, because a decision that lives only in the conversation dies at the next compaction. The main agent's reports to the owner are not a shared place: they are a conversation, and conversations are not read by lanes.

**A task lane** works on one thing. Its private box is the workspace and its own transcript; its shared obligation is to promote the rule, the measurement and the status line, and to report the promotion to its parent. A task lane's transcript is durable but it is not a place another lane looks: it is a record, not a shelf.

**The i2i lane** handles peer exchanges. Its private box is the peer conversation; its shared obligation is to preserve the initiating person's identity and the references to the original messages, because a later lane recovering the request needs the source and not a summary.

**What the three share:** the repository and the memory. That is the whole architecture of "where things live", and it explains the rule in one sentence: **a lane's box is for working, and the shared place is for anything another lane will need.** The three boxes differ in what they hold; they do not differ in what they owe.

## 17. The owner's memory, and the box nobody can write to

There is a shared place that no lane writes: the memory the indexers maintain. It is read-only to the lanes, and it is the highest-value place in the system, because it is the one every lane reads first.

**What that means for this rule:** a lane cannot promote into memory, so the rule's promotion path is the repository, and the memory is fed by the conversation being indexed. A lane that wants something to reach the memory says so in its report - "this instruction should be in the memory; I have written it to the repository and the conversation will be indexed" - and that sentence is the honest version.

**What it must not do:** claim it saved something to the memory. Tonight's version of this is exact: the owner asked for an instruction to be saved in the memory file, the lane could not write there, said so, and named the repository as the durable copy. The alternative - "saved" - would have been false in a way nobody would notice until the instruction was needed and absent.

**And the read side matters as much as the write side.** A lane that does not search the memory before treating something as unknown is a lane that will re-derive a rule the memory already holds. The rule's promotion half is about writing; its other half is about reading the shared places before deciding a thing is missing.

## 18. What duplication costs, with an example

The argument for one shared copy is not tidiness; it is that two copies diverge, and the divergence is invisible until it matters.

**The pattern:** a rule is written in a skill, then paraphrased in a plan, then summarised in a report, then quoted in a message to the owner. Four copies, each slightly looser than the one before. A month later a lane reads the message version, applies it, and the result disagrees with the skill - and the argument about which is right takes longer than the work.

**The repository's own guard against it:** the index says which, the skill says how, and the change log says when it changed. Three places, each with a different job, and none of them a paraphrase of the others. That is the structure the rule is trying to produce, and it is why the index is one line per rule rather than a paragraph.

**The practical test for a lane about to write a second copy:** is the thing you are writing going to be maintained in both places? If yes, do not write it; link to the first. If no, the second copy is a summary that will rot, and the honest version is a pointer plus a date.

## 19. The objections a lane will raise

**"It is faster to keep it in the workspace."** It is, for the ten minutes before someone else needs it. The repository costs a commit and saves a re-derivation.

**"The parent will relay it."** The parent relays reports to the owner, not rules to lanes. A rule that exists only in a relay is a rule the next lane cannot load.

**"The message is the record."** A message is a record of what was said, not a shelf a lane can find things on. The two are different, and this repository has both: the messages are the history, the files are the shelf.

**"Nobody else will need this."** Then it stays a draft, and it is labelled one. The claim that nobody will need it is the claim that is wrong most often, and the label costs a word.

**"Promoting takes a commit and a row and a link."** It takes four minutes, and the four minutes are the difference between a thing that survives the lane and a thing that does not.

**"The repository is behind the remote anyway."** That is a sync problem, not a reason to keep the only copy in a box. The lane's job is the promotion; the sync is a separate lane's.

## 20. The sentence this rule exists to prevent

"I measured it, it is in my workspace." The number is real, the work was done, and in a week the file is gone and the number is a claim with no evidence - or worse, it survives as a sentence in a report with no method beside it, and a later lane re-measures it differently and the two numbers disagree in a way nobody can resolve.

**The replacement sentence** is three clauses: what it is, where it lives, and who can read it. "The trace is in `intake/main-thread-2026-12-24.md`, with the four runs and their POP; every lane can read it." That sentence is the rule, and it is one line longer than the one it replaces.
## 21. Provenance

- **Source:** the playbook's own line for 7.8, and this repository's structure as its evidence (a shared index, a shared intake, a private workspace per lane).
- **Transcript status:** no reel; the rule is the playbook's practice stated as a rule.
- **What is mine:** the promotion step, the "draft until it has a row" test, the check, and the two near-misses as the worked example.
- **Where the claim was checked:** in this repository on 24 Dec 2026 - 37 skills, 80 index rows, and the intake files behind the status lines.
- **Owed:** a recorded case of a thing that stayed in a box and cost a lane time, with the file and the date - the two near-misses above are close to it but neither cost anything measurable.

## 22. The promotion checklist, for the lane that is about to finish

Five lines, and each is a question with a yes or a no:

1. **Is there anything in this report that another lane will need?** If yes, it is going to the repository before the report is sent, not after.
2. **Does it have a path that implies what it is?** A rule in `skills/`, a measurement in `intake/`, a plan in `plan/`.
3. **Does it have an index row or a change-log line, in the same commit?** If not, it is findable only by someone who already knows it exists.
4. **Do the things that depend on it link to it?** The skill names the intake file; the intake file names the skill.
5. **Is anything left as a draft, and does the report say so?** A draft is honest; an unlabelled draft is a trap.

**What the five produce:** a report whose every claim has a reachable artifact, and a list of the things that are still drafts with the reason. That is the whole of what this rule asks for, and it takes four minutes at the end of the work rather than an hour at the start of the next lane's.

## 23. One last distinction

A private note and a shared artifact can contain the same sentence, and they are not the same thing: the note is a thought, the artifact is a commitment someone else can rely on. The rule does not ask a lane to stop thinking in private; it asks the lane to know which of the two it has written, and to say so.

## 24. The rule in one line, for the index

Anything another lane will need goes where the lanes pull from; a file in a lane's own box is a private note until it is promoted with a path, a row, a link and a commit message - and a claim whose artifact is not reachable is not a claim with an artifact.

Which is why the four-minute promotion at the end is part of the work and not an afterthought to it.

And the floor of this file is itself an instance of the rule: a rule that stopped at the statement would be a draft in a box called a skill.

That sentence is the whole rule, and the four minutes are the whole cost of following it.
