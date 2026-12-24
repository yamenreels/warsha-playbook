---
name: rule-7-10-hold-the-direction-in-a-file
description: "Rule 7.10 of the Warsha playbook: hold the direction in a file, not in a prompt. Use when the owner changes direction, when a standing instruction is given, when a brief carries a decision, and when a lane is about to rely on something it was told rather than something it can read. Carries the file shapes for a direction, the test for what belongs in a file, and tonight's three directions as the worked example."
primary-agent-roles: [main_agent, task_agent]
---

# Rule 7.10: hold the direction in a file, not in a prompt

**Scope:** [both] - the site half is the design direction a page is built to; the agents half is the standing instruction a lane works under.
**Door:** instruction - the playbook's own line, and the owner's own behaviour on 24 Dec 2026: two direction changes in twenty minutes, a reference site sent with "I want the site exactly like this", and a standing instruction to save a command to memory.
**Status:** **proven with its artifacts, in this repository.** Three directions arrived tonight and all three are in files: the design direction is in 14.1's verdict log and 14.3's trade, the reference is in H17 and in `intake/rule-H17-designlang-reference.md`, and the "no tarball until the sync lane reports" instruction is in the reports and in this batch's plan. What is owed is the direction file itself - one page that holds the current direction, its date and its superseded versions - which does not exist yet; section 8 names it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A direction lives in a file with a date, and a prompt carries a reference to it rather than the direction itself.** Concretely: when the owner decides how something should be - a design direction, a tone, a standing instruction, a rule about what a lane may do - the decision is written to a file that names it, dates it, and says what it supersedes; and the prompt, brief or message that carries it points at the file.

The rule as a list of what it forbids:

- It is **broken** by a direction that exists only in a message, because the message is a record of what was said and not a place a lane can read the current state.
- It is **broken** by a direction with no date, because two directions that disagree cannot be ordered without one.
- It is **broken** by a new direction that replaces an old one without saying so, because the old one is still in the repository and a reader will find it.
- It is **broken** by a brief that restates the direction in its own words, because the restatement is a second version and the second version drifts.
- It is **broken** by a lane that follows the latest thing it was told in a prompt while the file says something else, because the file is what the next lane will read.
- It is **not broken** by a direction that changes often. Frequent change is why the file exists: it keeps the sequence rather than losing it.
- It is **not broken** by a direction that is one sentence. A one-sentence file with a date and a supersedes line is a direction file.

The one-line form: **direction <path>, dated <date>, supersedes <path or "nothing">, current <yes|no>, prompt references it <yes|no>**.

## 2. Why it exists

A prompt is a window, not a shelf. It carries what the lane needs for this task, and it is replaced when the task changes or the context compacts. A direction - how the owner wants something to be - outlives the task, and a thing that outlives its carrier has to live somewhere that persists.

Tonight made the point three times in one evening. The owner changed design direction twice in twenty minutes, both times after seeing a render. Each change is a decision that supersedes the previous one, and only a file can hold the sequence: which direction, when, what it replaced, and what the page looked like when the verdict came. A conversation holds the latest message and loses the order.

The second reason is the one that bites silently: **a direction that lives in a prompt is re-transmitted, and re-transmission is re-interpretation.** Each brief that restates the direction paraphrases it slightly, and after three hops the lane is building something the owner never asked for, with a chain of messages that each look faithful.

- **Door:** the playbook's own line, and the owner's three directions on 24 Dec 2026.
- **My reading:** the direction-file shape, the supersedes line, the "a prompt is a window, not a shelf" framing, and the check are mine.

## 3. The steps

1. **Recognise a direction when one arrives.** A direction is not a task. "Add a search box" is a task; "the site should feel like a tool, not a brochure" is a direction. A task ends; a direction governs everything after it.
2. **Write it to a file the same day**, in one of the shapes in section 9: a design direction, a standing instruction, a rule, a decision log. The shape matters less than the date and the supersedes line.
3. **Date it and say what it supersedes.** Two directions that disagree are ordered by their dates, and the supersedes line is what tells a reader that the old one is history rather than an alternative.
4. **Point the prompt at it.** The brief says "the direction is in `<path>`, dated <date>"; it does not restate the direction. One carrier, many references.
5. **When the direction changes, write the new one and mark the old one superseded** - do not delete it. The sequence is the record, and a deleted direction is a decision nobody can reconstruct.
6. **Check the file before starting work that the direction governs.** A lane that begins a design task without reading the current direction file is a lane that will build the previous one.
7. **Report the direction you worked to**, with its date, so the parent can catch a lane working to the wrong version.

**No gate: this rule is held by the file's existence.** A direction with no file is the failure, and it is visible in one look at the repository.

## 4. The check

- **What to measure:** for each direction in play, whether a file holds it, whether it is dated, whether it names what it supersedes, and whether the prompts reference it rather than restate it.
- **Where the number comes from:** the file, the brief, and the report.
- **What passing looks like:** "the direction is `plan/direction-2026-12-24.md`, dated 24 Dec 2026, supersedes the 20 Dec direction; the brief points at it; the report names it."
- **What failing looks like:** a brief that says "make it feel premium"; two direction files with no dates; a lane that built the previous direction because it read the message rather than the file.
- **Watch it fail first:** tonight's two changes in twenty minutes are the demonstration. Each was a direction that superseded one twenty minutes older, and the only reason the sequence is knowable is that it was written down with its dates. A conversation would have kept the last one and lost the reason the first was abandoned.

**The report line a lane pastes:**

```
7.10: direction <path> (<date>), supersedes <path|nothing>, prompt references it <yes|no>,
worked to <path> in this task, superseded directions kept <yes|no>
```

## 5. The failure it prevents

- **The failure:** the lane builds the previous direction, or a paraphrase of the current one, and nobody can tell which until the owner sees the render.
- **The evidence:** three directions in one evening, each of which needed a file to survive: the design direction (changed twice, each change after a render), the reference site ("exactly like this", with its tokens measured and extracted), and the standing instruction about tarballs and the sync lane.
- **What it cost:** nothing measurable tonight, because each direction was written down within the hour. The cost of the failure is visible in any project where the design brief is a thread: the last message wins, the reasoning is lost, and the next lane re-litigates a decision that was already made.

## 6. When it does not apply

- **A task instruction** - "run the audit" - because it ends when the task does; the brief is enough.
- **A one-off correction** - "use the other file" - because there is nothing to govern afterwards.
- **A conversation about options** - because no direction has been chosen yet; the file appears when one is.
- **Never** is the answer for a design direction, a standing instruction, a tone, or a rule about what a lane may do. Those four outlive their messages, and a thing that outlives its message needs a file.

## 7. Worked example: tonight's three directions

**1. The design direction, changed twice.** The owner changed direction twice in twenty minutes, both times after seeing a render, both times in four words or fewer. What the repository holds: 14.1's verdict log (the direction shown, the verdict, what changed) and 14.3's named trade (the scaled page and what it costs). What it does not yet hold: one page that says "the current direction is X, dated Y, superseding Z". That is the file this rule is owed.

**2. The reference site.** "I want the site exactly like this", with a URL. What the repository holds: H17 - the command, the outputs, the floor clause, the slop score as a regression gate - and `intake/rule-H17-designlang-reference.md` with the two scores. The direction is therefore a file a lane can read and follow, and the URL is inside it rather than in a message.

**3. The standing instruction about the repository.** "Do not send another tarball until the sync lane reports." That is a direction about how this lane works, and it is in this batch's plan and in the reports. It is also the kind of direction that would have been lost in a conversation: it modifies an earlier instruction ("attach the tarball to every report"), and the modification is the whole content.

**What the three show:** a direction can be about a page, a reference or a way of working, and all three need the same treatment - a file, a date, and what it supersedes.

## 9. The four shapes a direction file takes

A direction is not always the same kind of thing, and the file's shape should match what it governs.

**A design direction.** What the page should be, in the owner's words, with the render that produced it. It carries: the direction in one or two sentences (his phrasing where possible), the date, what it supersedes, the reference if there is one, and the verdict log - each render, its date, the verdict, what changed.

**A standing instruction.** How a lane works: which channels, what needs approval, what must never happen. It carries: the instruction in his words, the date, what it modifies or replaces, and the exceptions. This is the shape that most often goes missing, because it arrives in a sentence in the middle of a conversation and feels like a remark rather than a rule.

**A rule.** A constraint with a check, which is what this repository's skills are. It carries everything a standing instruction does, plus the steps, the check and the provenance - and its own status line, which is a direction about how far it can be relied on.

**A decision log.** The sequence, when the thing changes often: date, decision, reason, what it superseded. This is the shape for a design direction that moves, and it is the one that makes "he changed his mind twice" legible as three decisions rather than as indecision.

**How to choose:** if the direction governs one page and will not change, a design direction. If it governs how lanes work, a standing instruction. If it has a check, a rule. If it changes often, a decision log - and usually a decision log plus a short "current" header at the top, so a reader gets the state without reading the history.

## 10. What a direction file contains

Six fields, and the first two are the ones that make it a direction rather than a note.

1. **The direction, in the owner's words where possible.** His phrasing carries the intent; a paraphrase loses it. "I want the site exactly like this" plus the URL is more precise than "match the reference's aesthetic".
2. **The date**, because two directions that disagree are ordered by it and nothing else orders them.
3. **What it supersedes**, by path or by date. A new direction that does not say what it replaces leaves the old one live.
4. **Its scope**: which pages, which lanes, which part of the work. A direction without a scope spreads to everything.
5. **What it does not cover**, because the edges are where a lane will assume.
6. **How a lane proves it worked to it**: the render, the count, the quote, the check. A direction without this is an aspiration.

**What the six produce:** a file a lane can open at the start of a task, work to, and report against - which is the whole point, and which a message cannot do because it is not where the lane looks.

## 11. The re-transmission problem

A direction that lives in prompts is copied from prompt to prompt, and each copy is a lossy compression.

**The pattern:** the owner says something in a conversation. The main agent writes a brief that summarises it. The brief is passed to a task lane with a routing note. The task lane writes a plan that restates it. The plan is executed, and the result is compared against the brief rather than against what the owner said.

**What is lost at each hop:** the qualifier ("mostly", "for now", "except the app pages"), the reason (which is what lets a lane handle a case the direction did not anticipate), and the register (whether it was a firm decision or a thinking-out-loud).

**What the file does about it:** one copy, quoted, with the date. Every prompt points at it. The qualifiers survive because they were written down the first time, and the reason survives because the file has a field for it.

**The tell that a lane is working from a re-transmission:** it can quote the direction but not say where it is written. A lane that says "the direction is X" without a path is a lane that received a copy; a lane that says "the direction is `plan/direction-2026-12-24.md`, dated 24 Dec" is a lane that read the source.

## 12. Direction, task, preference: three kinds of instruction

They arrive in the same channel and in the same voice, and they need different treatment.

**A task** ends when it is done. "Run the five questions on the homepage" is a task. It needs a brief and an acceptance, not a file.

**A preference** shapes how work is done within a task and can be inferred from behaviour. "He likes short reports" is a preference; it does not need a file, it needs a lane that pays attention - and if it becomes a rule, it gets a file at that point.

**A direction** governs everything after it. "The site should feel like a tool" is a direction. It needs a file, a date and a supersedes line, because it will be relied on by lanes that were not present when it was given.

**The test:** does the thing outlive the task it arrived with? A task does not. A preference might. A direction always does, and the three are easy to confuse because the owner says all three in the same sentence structure.

**The practical consequence:** a lane that treats a direction as a task finishes the task and stops obeying. A lane that treats a preference as a direction writes a rule for something the owner would have been happy to leave to judgement. The middle case - a preference that turns out to govern everything - is the one that needs promoting, and the promotion is the file.

## 13. Keeping the superseded versions

The instinct is to delete a superseded direction, because it is no longer true. The rule says keep it, and there are three reasons.

- **The sequence is the reasoning.** A reader who sees that a direction was replaced twice in twenty minutes understands that the design is being found rather than specified, and treats the current one as provisional in the right way.
- **The old direction explains the current one.** "Exactly like this reference" makes sense only if you know that the previous direction was "match this other reference" and that it failed on a render.
- **A deleted direction is a decision nobody can reconstruct**, and the reconstruction is what a new lane does when it wonders why the page looks the way it does.

**How to keep it:** the superseded line stays, with a date and a pointer to what replaced it. The file's current section says "superseded by X on date Y". Nothing is lost and nothing is ambiguous.

**The one exception:** a direction that was withdrawn before anything was built from it. It never governed, so it does not belong in the sequence; the record says it was withdrawn and the date, which is enough.
## 15. When two direction files disagree

Two files can both claim to be current, and the resolution is the same one 7.5 uses for two skills, applied to directions:

1. **Order by date.** The newer direction supersedes the older one, provided it says so. A newer file that does not name what it replaces is not a supersession; it is a second direction, and that is the finding.
2. **Then by specificity.** A direction that names the page beats one that names the site, for that page only.
3. **Then by scope.** A direction about design does not override one about accessibility, because they govern different things; if they conflict on the same property, the more specific one wins.
4. **If none of the three settles it, stop and ask.** Two directions that cannot be ordered are a decision for the owner, and a lane that picks the one it read first has made a decision that is not its to make.

**The finding that precedes all four:** if a lane cannot say which file holds the current direction, that is the answer - the direction is in the wrong place, or there are two, and both are worth reporting before the work starts.

**What the rule wants in the repository:** one current direction per subject, a dated log of the superseded ones, and no second copy in a brief. Three files that disagree are worse than one file that is out of date, because the out-of-date one can be corrected and the disagreeing ones have to be adjudicated.

## 16. The direction file for our site, and what it would say today

The file this rule is owed is short. Written from tonight's record, it would say something like:

```
# Direction, 24 Dec 2026

**Current:** the site is built to a reference the owner named - a black ground, white text,
one accent, one self-hosted typeface, a measured rhythm - with our own identity in the accent
and the type, and the reference's proportions taken rather than its scaling unit.
**Date:** 24 Dec 2026.
**Supersedes:** the direction of 24 Dec 2026, 20 minutes earlier, which was abandoned after a render.
**Reference:** https://sorvine.openship.mdxcorp.net/, measured 24 Dec 2026 (slop 0/100, WCAG 100%,
design 94/100, accent #8db8ff, Geist self-hosted, 35-39px headings on a 39-character measure).
**Scope:** the front door and the page templates; not the app surfaces, which have their own guide.
**Does not cover:** the accent colour itself (the owner's), the copy (6.2's rules), the install claim (14.4, undecided).
**Proves it:** a render at 1600x813 with the accent count and the card-row count, and a slop score
that has not risen above 9/100.
```

**Why this shape works:** a lane opening it knows what to build, what it replaced, what the reference is, what it does not decide, and how to prove it worked to the direction. Five of those six are missing from a message, and the sixth - the reference URL - is in a message that will be scrolled past.

**What it deliberately does not do:** choose the accent, decide the install question, or write the copy. A direction that swallows every decision becomes a specification, and a specification that is wrong is harder to correct than a direction that leaves the edges open.

## 17. The objections a lane will raise

**"The owner changes his mind, so a file will always be out of date."** Then the file has a supersedes line and a date, and the sequence is the record. A file that is one version behind with its history is more useful than a conversation that is current for an hour.

**"The brief is the direction."** The brief is a reference to the direction, or it is a second copy. The rule asks which, and the answer decides whether the brief may paraphrase.

**"Writing it down slows the decision."** It takes two minutes and it is the only thing that makes the decision survive the task it arrived with.

**"He said it in a voice note, so it is already recorded."** A recording is a record, not a shelf: no lane reads it, and the date is the only thing that survives a search.

**"Two direction files is a merge problem."** It is a finding, and the finding is that one of them should have superseded the other and did not say so.

**"Our direction is obvious from the site."** Then the file is one line and the line is still needed, because the site is what the direction produced, not what it says - and the next lane has to know which parts of the site are the direction and which are accidents.
## 18. Provenance

- **Source:** the playbook's own line for 7.10, and the owner's three directions on 24 Dec 2026 as relayed by the parent.
- **Transcript status:** the directions arrived as text through the parent; they are quoted as relayed, and the reference site's measurements are the parent's `designlang` run.
- **What is mine:** the direction-file shape, the supersedes line, the "prompt is a window, not a shelf" framing, the check, and the three worked examples.
- **Where the claim was checked:** three directions in one evening, two of which are already in files and one of which (the design direction page) is owed.
- **Written 24 Dec 2026:** `plan/direction-2026-12-24.md`, with the content the parent supplied - the direction in his words, the palette with its contrast floor recorded as a decision, the type with the alternatives measured, the structure, what was refused from the reference and why, the install claim settled, and the one open item (the h1 size) stated as pending rather than guessed. **Still owed:** a rule that a brief points at that file rather than restating the direction.

## 19. Where the direction file sits against the other shared places

Three places hold durable things, and the direction file is the third of them:

- **The memory** holds what the owner has said about himself, his preferences and his history. It is read-only to lanes and maintained by the indexers. A direction is not a preference: it governs work rather than describing the person, so it does not belong here - though the conversation that produced it is indexed.
- **The repository** holds the rules, the measurements and the plans. The direction file lives here, because a lane reads the repository at the start of a task and the direction is the first thing it needs.
- **The prompt** holds what this task needs. It carries a path to the direction, and nothing else about it.

**Why the split matters:** a lane that puts a direction in the memory cannot edit it; a lane that puts it in a prompt loses it; a lane that puts it in the repository can do all three things a direction needs - read it, reference it, and supersede it.

## 20. How a lane reports against a direction

A report that does not name the direction it worked to is a report the parent cannot check against the owner's current intent. Three lines, at the top:

```
direction worked to: <path> (<date>)
superseded since:    <path|none>
what changed because of it: <one sentence>
```

**Why the first line is enough for most reports:** the parent can open the file and see the whole direction in a minute. The report does not need to restate it - which is the rule's own point, applied to the report.

**Why the third line exists:** a direction that changed nothing in the work is either a direction the lane ignored or a direction that was already satisfied. Both are worth knowing, and neither is visible without the line.

**What a report must not do:** describe the direction in its own words as if it were the direction. That is the re-transmission problem, and it is worse in a report than in a brief because the report is what the parent quotes to the owner.

## 21. The sentence this rule exists to prevent

"The direction is in the thread." A thread is a place things are said, not a place things are read, and every lane that needs the direction is looking somewhere else. The replacement sentence is one line longer and it is the whole rule: "the direction is `plan/direction-2026-12-24.md`, dated 24 Dec, superseding the direction of twenty minutes earlier, and the brief points at it."

## 22. One last thing about frequent change

A direction that changes often is not a failure of the direction; it is a design being found, and the file's job is to make the finding visible rather than to make it look settled. Tonight's two changes in twenty minutes are the case: each came after a render, each was four words or fewer, and each was a real decision that the next render tested. A file that recorded only the last one would make the design look like a single choice made confidently, which is the opposite of what happened and the opposite of what the next lane needs to know.

**So the rule's closing instruction:** when the owner changes direction, write the new one, date it, name what it supersedes, and leave the old one where it is. The sequence is the design's history, and the history is why the current direction can be trusted.

## 23. Who keeps the direction file current

A direction file with no owner is a file that describes the direction of three months ago, and a lane that reads it will build the wrong thing confidently.

**The owner is the main agent**, because the main agent is the one in the conversation where the direction is given. A task lane can report that a direction has changed and can draft the new file, but the file's authority comes from the agent that heard the owner say it - and that agent is the one who can quote him.

**The trigger to update is any of four events:** a render the owner reacts to, a reference he sends, a standing instruction he gives, or a decision he makes that contradicts the file. Each of those is a direction event, and each should produce a dated line rather than a memory.

**What a stale direction file looks like, and how a lane can tell:** the file's date is older than the last render the owner commented on; or the file's reference URL is not the one in the most recent message; or the file says a question is open that has since been decided. Any of the three means the file is behind, and a lane that notices should say so rather than build to it.

**The cost of a stale file is higher than the cost of no file**, because a stale file has authority. A lane with no direction asks; a lane with a stale one builds, and the build is confident and wrong.

## 24. The one-paragraph version

A direction is what the owner wants something to be, it outlives the task it arrived with, and it therefore lives in a dated file with a supersedes line that the prompts point at rather than restate. A task ends, a preference is inferred, a direction governs - and only the third needs the file. When it changes, the new one is written and the old one stays, because the sequence is the reasoning.

Which is why the file is two minutes and the absence of it is a rebuild.

Two minutes against a rebuild, every time a direction arrives.

## 25. The check a parent can run in ten seconds

Open the repository. Is there a file whose name says "direction" and whose first line carries a date? If yes, read the date and compare it with the last time the owner said anything about how the thing should be. If the file is older, it is stale, and the lane that reads it next will build the previous direction.

**Ten seconds, two questions, and the answer is either a file or a finding.** That is the whole rule in the form a parent uses it, and it is why the file is the deliverable rather than the conversation.

And a finding is worth more than a stale file, because it can be fixed in two minutes.

Which is the argument for the file, in one sentence and one ten-second check.

One sentence, one check, and the file that makes both possible.
