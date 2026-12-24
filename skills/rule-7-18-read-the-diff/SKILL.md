---
name: rule-7-18-read-the-diff
description: "Rule 7.18 of the Warsha playbook: no change is accepted until someone other than its author has read the diff and can say why it works, and commits are small enough that the read is possible. Use before a merge, when a lane hands back a change, when a diff touches more files than the task explains, and when someone asks whether tests are enough. Carries the two sources, the steps, the read protocol, the check, the failure it prevents, and a worked example from our own repository."
primary-agent-roles: [task_agent]
---

# Rule 7.18: The diff is read before it is accepted

**Scope:** [agents]
**Door:** instruction (two external sources, 24 Dec 2026), with a gap of our own named in section 7
**Status:** proven as a practice by two independent sources; in this repository it is **not** satisfied today - the only reader is the author, and section 7 says so in those words

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

No change is accepted until a named reader who is not its author has read the diff and can explain at least one behaviour in it back to the intent it serves. Commits are small and frequent enough that the read is possible, and a merge with no read behind it is not accepted, whatever the tests say.

Stated as what it forbids:

- It is broken by a merge whose reviewer is the author.
- It is broken by a review note that says "looks good", "LGTM", or "tests pass", because none of those is a claim about the change.
- It is broken by a commit that touches twenty files, because nobody read it and the granularity is what makes the read possible.
- It is broken by a change accepted because the test suite was green, which says the cases the tests cover still pass and nothing about the code the tests do not reach.
- It is broken by a reviewer who read the summary the author wrote rather than the diff itself, because the summary is the author's account of the change and the diff is the change.
- It is broken by a review that only checks style, since a formatting pass and a read are different activities and the second is the one this rule asks for.
- It is broken by a change that arrives already merged, with the read promised afterwards.
- It is not broken by a one-line change read by a second person in thirty seconds, because the rule is about the read and not its size.
- It is not broken by a diff read by the delegating agent rather than a person, because the reader's species is not the point; a second reader is.
- It is not broken by a generated file, a lockfile or a formatting-only commit being read quickly or skipped, provided the commit says it is generated and the reviewer confirms nothing hand-written is inside it.

The unit is the commit, and the evidence is the note. A commit whose only evidence is a green check is a commit nobody read, and that is the whole rule.

## 2. Why it exists

The rule comes from two writers in two languages, saying the same thing from opposite ends: one from the side of the person accepting the change, one from the side of what the change is.

- Source one: Faisal Al Anqoudi (فيصل العنقودي), "دليل Cursor AI العملي", updated 4 Oct 2026, https://anqoudi.com/ar/guides/cursor-ai-guide, read at the source on 24 Dec 2026. Batch record: `intake/batches/01-arabic.md`, item AR-7.
- His lines: «اقرأ الفروقات قبل القبول، فأنت ما زلت المهندس» - read the differences before accepting; you are still the engineer. And «نفّذ commit كثيراً لتتمكن من الرجوع دائماً» - commit often so you can always go back.
- Source two: Addy Osmani, "Treat AI-Generated Code as a Draft", 25 Nov 2025, https://addyosmani.com/blog/treat-ai-generated-code-as-a-draft/, batch record `intake/batches/02-english.md`, item EN-1. His line: "Treat AI-generated code as a draft. It can write the first version, but never outsource the reading."
- Door: instruction. Two sources, two languages, one practice. The rule entered because the two together state it as a condition of shipping rather than as advice, and because the failure it prevents is the one our own work has today.
- **My reading:** the read protocol in section 3, the list of what a reader looks for, the rule that the reviewer reads the diff and not the summary, the granularity threshold in step 1, the check's two numbers, and the worked example are mine. Theirs are the sentences. The claim that a green test suite is the most common substitute for a read is mine, and section 5 gives the case that earns it.

What the rule is protecting: the difference between a change that was understood and a change that passed. A model writes code that runs, and running is not the same as correct: it can run while swallowing an error, while widening a type until the bug is legal, while falling back silently to a default that hides a failure. None of those fail a test that only covers the happy path, and all of them are visible in a diff to a reader who is looking for them. The read is the only instrument that sees them, and it is cheap: five minutes per commit, against a defect that costs a day to find.

There is a second thing it protects, which is the tree's history. Small commits that each carry a read are commits that can be reverted one at a time, which is 7.22's rollback and 7.24's recoverable state. A single commit of forty files is a rollback of the whole job, which is the same as no rollback at all when the job is large.

## 3. The steps

1. **Make the commits small enough to read, before asking anyone to read them.** The threshold that matters: a commit a reader can hold in their head in one pass, which in practice is one intent. If a commit's message needs "and" to describe it, it is two commits. A commit that touches twenty files is a finding in the check, and the fix is to split it before the read, not after.
2. **Name the reader before the change is finished, not after.** The reader is the person or agent who owns the task: a person on work a person asked for, the delegating agent on delegated work. Naming the reader early has a second effect: a lane that knows who will read its diff writes a smaller one.
3. **The author reads its own diff first, and that does not count.** The author's read catches the accidental file, the debug line, the leftover comment. It is not the review; it is what makes the review short. A lane that sends an unread diff to a reader is asking the reader to do the author's work.
4. **The reviewer reads the diff, not the summary, and looks for seven things.** In this order, because the first three are the ones a test suite cannot catch:
   - **Intent trace.** Can the reviewer say, for at least one hunk, why it is there and what it serves? If not, the change is not understood and the review fails on that alone.
   - **Swallowed failure.** A `try` with an empty `catch`, a `.catch(() => {})`, an `if (!x) return` that turns a failure into a silent success, a fallback to a default that hides a missing value.
   - **Widened types and loosened checks.** `any`, `unknown` casts, a validation removed, a `!=` where `!==` was, a required field made optional. Each is a way of making a defect legal rather than fixing it.
   - **Scope creep.** Files touched that the intent does not explain: a config change inside a feature commit, a dependency added for one call, a formatting pass mixed into a fix.
   - **Deleted guards.** A condition, a null check, a permission check, an early return that the diff removes. The question is what it was protecting.
   - **New dependencies.** Every new package is a new attack surface and a new thing to maintain; the review asks what it does that the platform cannot.
   - **Test changes.** A test that was changed or deleted inside a commit whose message is about something else is the single most reliable sign of a change that was made to pass rather than to work.
5. **The reviewer writes one note per commit, in the form "this does X because Y".** The note is the artifact. "This loop deletes the card's cache key because the card is rebuilt on every deploy" is a read. "Looks fine" is not, and neither is a list of things the reviewer would have written differently.
6. **A finding blocks the merge until it is answered.** Three outcomes: the author explains why the hunk is right and the note records the explanation; the author changes it; the change is reverted. What does not happen is a finding that is noted and merged anyway, because a review whose findings do not block is a review that produces prose rather than safety.
7. **The merge records the reader and the note.** In the commit or the merge message: the reader's name, the date, and the one-line note. A repository where the reads are recorded is a repository where the question "who checked this" has an answer a year later.
8. **When the reader cannot be found, the change waits.** Not "merges with a note to review later". A change with no available reader is a change that waits for one, which is the honest version of a rule that would otherwise be satisfied by the author reviewing itself.

**The one line a lane pastes into its report.** `Diff: <n> commits, <n> files, largest <n> files; reader <name>; notes <n>; findings <n> open, <n> answered; intent trace on <file>:<hunk>.`

## 4. The check

- **What to measure:** two numbers per merge: the number of commits with a reader who is not the author, and the largest commit's file count. A third number for the quality of the read: notes that trace an intent, against notes that do not.
- **Where the numbers come from:** `git log --format='%h %s'` for the commits, `git show --stat` for the file counts, and the review notes in the record. The note is checked against the diff: a note that could have been written without opening the diff is a note that was.
- **What passing looks like:** every commit has a reader; the largest commit is small enough that its note names a hunk; the notes contain at least one "because"; the findings are zero or answered; the merge message carries the reader and the date.
- **What failing looks like:** a merge whose message says "tests pass"; a note reading "LGTM" on a commit of thirty files; a reviewer who is the author under a second account; a review that lists style comments only; a test deleted in a commit whose message is about a copy change.
- **Watch it fail first:** take a commit known to contain one of the seven defects - a swallowed catch is the easiest to find in any history - and run the read on it. If the protocol does not name the defect, the protocol is a checklist that gets ticked rather than a read. Every repository has such a commit, and finding it is the rehearsal.
- **The second half:** ask the reviewer, a week later, to explain one hunk from the change without opening it. A read that leaves no trace in the reader's memory was a scroll.

## 5. The failure it prevents

- **The failure:** a change that runs, passes its tests, and is wrong in a way the tests do not cover, merged because nobody read it.
- **The evidence:** the two sources' sentences, and the case both of them are written against, which is AI-written code accepted at the speed it was produced. Ours: the honest gap in section 7.
- **What it cost:** in the general case, a defect that surfaces weeks later in a path nobody suspected, with the change that caused it buried in a commit of thirty files. The specific cost is always the same shape: the diagnosis costs more than the read would have, and the read was five minutes.
- **Our own near-miss, from 24 Dec 2026:** a change to a checkout flow that broke every email address containing a plus sign, found by a customer rather than by a test. That is the archetype: a one-character class of input the tests did not cover, in a diff a reader would have caught in the ten seconds it takes to ask "what inputs does this regex not match". The case is in the two-builders guide as one of the eight differences, and it is here because it is the cleanest example of a defect that is invisible to a green suite and obvious in a diff.

Three more shapes worth recognising:

1. **The error that was caught and ignored.** A `catch` added to make a test stop failing. The test passes, the failure is now silent, and the next person sees a feature that "sometimes does not work".
2. **The validation that moved.** A check removed from one layer because another layer "already validates", in a commit whose message is about performance. Both layers are now trusting the other.
3. **The dependency that arrived with a feature.** A package added for one function, in a commit about a card. It is the review's job to ask what it does, and nobody asked.

## 6. When it does not apply

- **A generated file or a lockfile** - because nobody wrote it; the review confirms it is generated and that no hand-written file is inside the same commit.
- **A formatting-only commit** - because the read would be a diff of whitespace; the rule is satisfied by the reviewer confirming the commit is formatting-only, which is a claim they can check with `git diff -w`.
- **A revert** - because the read already happened on the change being reverted; the review confirms the revert is clean and complete.
- **A one-line change by the author, in a file the author owns, at a moment when no reader is reachable** - this is the case the rule is tempted by, and the answer is that it waits, or that the author records it as unreviewed in the merge message so the next reader knows. What is not allowed is calling it reviewed.
- **Never** is the answer for "the tests are green, so the read is a formality". The tests are the case list; the read is the change. They measure different things, and the whole rule exists because the first is mistaken for the second.
- **When the rule seems impossible** because no second reader exists, the substitute is a delayed read: merge behind a flag, record the change as unreviewed, and name the reader and the date the read will happen. A flag plus a named reader is a real substitute; a promise to read it later is not.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 in this repository, and the measurement is the finding.**

- The repository holds five commits from one lane: `6f1402c`, `0fcbc61`, `9623e62`, `ff56f13`, then `5c4e53d`, `b05ae4c` and `84d25da`. The largest of them touched more than thirty files at once, because it merged a harvest batch: an index, a harvest record, several intake files and verbatim batch copies in one commit.
- The reader for every one of them is the delegating agent, and what that reader read was the **report**, not the diff. The reports carry what changed and why, in prose, with numbers. The diffs were never opened by anyone but their author.
- So the rule is not satisfied in this repository today, and the honest statement is stronger than "partially": the practice we have is 7.1's, applied to reports. A report that says "five skills written, 5,035 to 5,177 words" is a claim with an artifact. It is not a read of the change, and the two are not interchangeable.

### The granularity rule, in numbers

"Small enough to read" is a judgement until it has a number, and the number that works in practice is one intent per commit, which lands at these sizes: a fix is one commit of one to three files; a feature is a commit per layer (the change, its test, its config) or per file when the files are large; a data or content change is one commit per kind of change; a merge of someone else's work is one commit, reviewed as its own range. The failure threshold is a commit that a reviewer cannot hold in one pass, and the reliable proxy for that is twenty files or four hundred changed lines, whichever comes first. Beyond it, the review becomes a skim, and a skim is not a read.

Two things follow. A commit over the threshold is not rejected on principle; it is split before the review, which is a mechanical operation (`git reset` and stage in pieces) that costs the author five minutes and saves the reviewer twenty. And a repository that routinely exceeds the threshold is telling you something about its review, not about its work: nobody is reading.

### When the reader is the person who asked

On work a person asked for, the reader is that person, and the rule has to survive the fact that they may not read code. Three adaptations, all of them real reads rather than substitutes.

- **Read the effect, not the syntax.** The person reads what the change does: the route before and after, the screenshot, the sentence the page now shows. That is a read of the behaviour, and the note says what changed in behaviour rather than in code.
- **Ask for the intent trace in plain words.** "Tell me in one sentence why this line is here" is a question a non-programmer can ask and a lane can answer, and the answer is the note.
- **Name a technical reader when the change is technical.** A person who cannot read the diff can still name someone who can, and the rule is satisfied by that reader's note. What does not satisfy it is the person approving on the strength of the summary alone.

### The reviewer's five minutes, written out

The protocol in step 4 is abstract until it is walked. This is what five minutes on an ordinary diff looks like, in order, and it is short because the reader is not trying to understand everything: they are trying to find the one thing that is wrong.

1. **Read the message first, then the stat.** `git show --stat` gives the shape: how many files, which ones, how many lines. A file that the message does not explain is the first thing to look at, before any code.
2. **Open the smallest hunk first.** The smallest hunk is where a defect hides, because a large hunk announces itself and a small one is read as a formality: a one-line condition change, a `.catch` added, a default changed from `null` to `{}`.
3. **For each hunk, ask the three questions in order.** What did this do before? What does it do now? What inputs does the new version not handle? The third question is the one that finds the plus-sign class of defect, and it is asked about the code as written rather than about the intention.
4. **Look for what is missing rather than only at what is there.** A diff shows additions and deletions; a defect can be an addition that should have been accompanied by a guard, a test, a migration, a header. The reader asks what else this change implies.
5. **Check the deletions one at a time.** Every deleted line was protecting something, even if badly. The question is what it was protecting, and whether the thing that replaces it is visible in the same diff.
6. **Read the test changes last, and treat them as evidence about the author.** A test added alongside a fix is a good sign. A test weakened inside an unrelated commit is the strongest signal in the diff.
7. **Write the note.** One line, "this does X because Y", plus any findings. Then stop: a review that keeps going after the note is a review that will start rewriting the change, which is a different activity.

Five minutes is the honest estimate for a commit of ordinary size, and it is the estimate the rule is calibrated to. A commit that needs twenty minutes is a commit that should have been three, and the reviewer's difficulty is itself a finding.

### Why a green suite is not a read

The case that earns this section is a regex, in a checkout flow, that broke every email address containing a plus sign. The tests passed, because the tests used an address without a plus. The change ran, the flow worked for the person who wrote it, and the defect reached a customer.

Nothing about that is unusual. A test suite is a list of cases somebody thought of, and the cases a person thinks of are the cases that look like their own. The read is the only instrument that asks about the cases nobody thought of, because the reader is looking at the code's shape rather than at its results. The regex `[a-z]+@` and the regex `[a-z+]+@` differ by one character, and a reader who is asked "what inputs does this not match" finds the difference in ten seconds; a test that only ever passes a plain address finds it never.

The same argument applies to the other six things the reader looks for. A swallowed error passes every test that does not force the error. A widened type passes because the compiler stops complaining. A removed guard passes because the case the guard protected is not in the suite. The suite is a floor, and the read is what stands on it.

### What a bad review looks like, and why it happens

Bad reviews are not usually lazy; they are produced by four ordinary pressures.

- **Size.** A commit of thirty files gets a review proportional to the reviewer's patience, which is not proportional to its risk. This is why the granularity rule is in step 1 and not in a style guide.
- **The author's summary.** A good summary is persuasive, and a reviewer who reads it first reads the diff through it. The fix is procedural: the summary is read after the diff, or the reviewer writes their own one-liner before opening the summary at all.
- **Familiarity.** A reviewer who has read this author's last twenty changes reads the twenty-first by pattern. The protocol's first step, the intent trace on one hunk, is there to break the pattern.
- **Approval as a social act.** In a two-person team, a review is often a courtesy, and a finding feels like an objection. The rule's answer is that a finding is a question, and the author answers it in the note. That framing keeps the review about the code.

### The read that finds nothing, and why it still counts

A review that finds nothing is not a failed review, and the record has to say so or reviewers will start inventing findings to look useful. The note for a clean read is the intent trace plus one line: "read all hunks, the one that mattered was X, it does Y because Z, no findings." That is a read, and it is the commonest kind on a change that was written carefully.

The failure mode to avoid is the opposite: a review that finds nothing because it looked at nothing, and reports the same words. The two are distinguishable in one question - "which hunk did you spend the most time on, and why" - and the answer separates a read from a scroll faster than any checklist.
### The review of the review

A read is a claim like any other, and 7.1 applies to it: the note is the artifact. Three checks keep the notes honest, and they take a minute at the end of a batch of merges.

- **Every note names something the diff does.** A note that could have been written from the commit message is a note that was written from the commit message. The test is whether it mentions a file, a line or a behaviour that only the diff shows.
- **Every finding has a disposition.** Answered, changed, or reverted, with the author's reply in the record. A finding with no disposition is a finding that was merged past, and the next reader cannot tell whether it was considered.
- **The reader's name is on the merge.** Not because blame matters, but because the question "who read this" is the only way to know whether the practice is in force. A repository where the reader is never recorded is a repository where the rule cannot be checked at all, and an uncheckable rule is a preference.

A batch of merges reviewed this way produces a record that reads like a list of small, closed questions. That is the same shape 7.24 asks of a lane's attempts, and for the same reason: a record of closed questions is what lets the next person reason without re-reading everything.

### Reading a diff you did not write, when you are an agent

Most of the reviews in this repository are done by an agent, and three things make that different.

- **An agent can read the whole diff, and should.** The human reviewer skims because attention is finite; an agent that skims is imitating a limitation it does not have. The protocol applies in full, hunk by hunk.
- **An agent must write the note down.** A human's read leaves a trace in a conversation; an agent's read leaves nothing unless it is written. The note is the artifact, and it is what makes the review checkable later.
- **An agent must not treat its own authoring as a review.** The lane that wrote the change and then reads it is doing step 3, not step 4, whatever it calls it. The distinction is the whole rule: the reader is someone who did not write it.

**What a lane should have done differently.** The harvest commit should have been three commits - the index rows, the harvest record, the verbatim batches - and the reader should have been asked for one note per commit, in the "this does X because Y" form. That is ten minutes of the parent's time against a change of thirty files, and it is the price the rule asks.

**What to do the next time a batch lands.** The lane commits in units of one intent, names the reader in its report, and asks for the note rather than for approval. The parent's note goes in the merge message. If the parent has no time, the change waits behind a flag, and the report says "unreviewed, reader named, read due <date>" rather than implying a review that did not happen. That sentence is the difference between a repository that is honest about its gaps and one that is not, and it costs one line.

**The positive instance, from the same evening.** The site lane's build refused a one-line CSP change, and the lane reverted and reported with its reasoning rather than pushing the change through. That is not this rule, but it is the same instinct at a smaller scale: the change was not accepted on the strength of it being small, and the record carries why.

### The one sentence a lane keeps from this rule

If a lane remembers nothing else: **the tests are the case list, the read is the change.** A green suite says the cases somebody thought of still pass; a read says whether the change is the one that was intended. The two instruments answer different questions, and a repository that has only the first is a repository that finds its defects in production, one customer at a time.
### The reader who is the author, and the honest way to say it

A lane that works alone has no second reader, and the rule has to say so rather than invent one. What such a lane can do is real and it is worth naming precisely, because it is easy to overclaim.

- **The read is real; the independence is not.** Reading your own diff hunk by hunk with the seven questions finds the swallowed catch, the widened type and the deleted guard, because those are properties of the code and not of who wrote it. What it does not find is the thing you did not think of, which is exactly what a second reader brings.
- **The note is the artifact either way.** A note in the "this does X because Y" form, written from the diff, proves the diff was read. It does not prove a second party read it, and the record says which: `reader: author (no second reader available)`.
- **The honest record is the point.** A file that says "every commit has a reader" when the reader is the author is the failure 7.1 exists for: a claim whose artifact does not support it. The status line at the top of this file says the rule is not satisfied in this repository, and that sentence stays until a second party reads a diff.
- **Commit in units of one intent, and if a change cannot be split, say why in the commit message.** "This touches the index and three skills because they are one change to the map" is an honest commit; the same commit with a message about one skill is a commit that will be read as three.
- **A second reader is worth arranging when the change is load-bearing.** The cost is one message to the person who owns the task, asking for a note on one commit. The substitute for a second reader is not a better self-read; it is asking.

## 8. Provenance

- **Sources:** Faisal Al Anqoudi, "دليل Cursor AI العملي", updated 4 Oct 2026, https://anqoudi.com/ar/guides/cursor-ai-guide (batch `01-arabic.md`, AR-7); Addy Osmani, "Treat AI-Generated Code as a Draft", 25 Nov 2025, https://addyosmani.com/blog/treat-ai-generated-code-as-a-draft/ (batch `02-english.md`, EN-1). Both read at the source on 24 Dec 2026.
- **Transcript status:** not applicable; both are written sources, read at the source, and the lines quoted are theirs.
- **What is mine:** the seven things a reader looks for, the note's required form, the finding-blocks-the-merge step, the merge-record step, the two numbers the check measures, the three shapes in section 5, and the worked example, which is this repository's own history.
- **What is theirs:** the practice, the sentence about still being the engineer, the instruction to commit often, and the framing of AI-written code as a draft whose reading is never outsourced. Credit 7.1 for the neighbouring rule: 7.1 asks a claim to carry its artifact, and this asks a change to carry a reader. They catch different failures and both stay.
- **Where the claim was checked:** both sources were read at their own pages on 24 Dec 2026. The commit hashes and the reader in section 7 are this repository's own log, read with `git log --format='%h %s'` on the same day.
- **What this file does not have:** a read. No diff in this repository has been read by a second party, and section 7 says so in those words rather than describing the practice as if it were in force.
