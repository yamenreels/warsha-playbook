---
name: rule-7-12-five-steps-one-line-to-video
description: "Rule 7.12 of the Warsha playbook: five steps from one line to a video. Use when a video, a reel or a scene has to be produced from a brief, and when a production process is being described as a memory rather than as files. Carries the five step files, the hook rule, the per-scene burn-in, the caption that follows the words, and the cut-before-you-see rule."
primary-agent-roles: [task_agent]
---

# Rule 7.12: five steps from one line to a video

**Scope:** [site]
**Door:** incident. Reel `Df9mzFGjS-b`, 20 Nov 2026.
**Status:** **owed with its producer named.** The five steps exist as a described sequence in this file, and the check this rule carries - "the five steps exist as files in the job's guide, not as a sequence remembered by the lane" - has not been run against a real job's guide, because no Warsha video job has been produced through this repository yet. **The artifact owed:** one job folder with the five step files in it, produced by the site lane, and the guide that lists them. Until then this rule is a design, and its status line says so.

The rule's whole point is that the five steps are *files*, not a sequence a lane remembers. A rule that describes the sequence and has no job folder behind it is exactly the thing it warns about, which is why the status line is the first paragraph of this file.

## 1. The rule, stated so it can be broken

**A video is produced by five steps, each with its own file in the job's folder: the skill folder and the one-line brief, the hook, the voice, the per-scene burn-in, and the caption that follows the words. Weak scenes are cut before the video is watched.**

Read as an order of work:

1. **The skill folder and the one-line brief.** The job starts with the skill that governs it and a single line saying what the video is about. One line, not a paragraph: the brief is a seed, and everything else grows from it.
2. **The hook.** The first two seconds, written and decided before anything else is made. A video whose hook is chosen after the edit is a video that was assembled and then sold.
3. **The voice.** The narration, recorded or generated, as its own artifact. The voice file is the spine the rest is timed against.
4. **The per-scene burn-in.** Each scene carries its own text, burned in, timed to the voice - one file per scene, so a scene can be replaced without re-cutting the video.
5. **The caption that follows the words.** The caption is timed to the words, not to the scene boundaries, and it moves when the voice does.

And the rule that sits across all five: **weak scenes are cut before the video is watched.** The first viewing is the one that matters, and a lane that watches its own draft with its weak scenes still in it spends the only honest viewing it gets.

Broken by:

- A video made by opening an editor and assembling, with the hook decided at the end.
- A brief that is a paragraph of intentions, from which five different videos could be made.
- A caption timed to the scene grid rather than to the voice.
- A burn-in applied to the assembled video rather than per scene.
- A first viewing that happens after the upload.

## 2. Why it exists

The source reel is a production walkthrough, and its claim is structural: five artifacts, in this order, each one a file. The reason to believe it is not that it is elegant but that each of the five is independently replaceable. A hook can be rewritten without touching the voice. A scene can be re-shot without re-timing the caption. A voice can be re-recorded and the burn-in re-timed against it. A single-file production makes every change a re-edit; five files make every change a swap.

The second claim is about attention. "Cut the weak scenes before you see them" is a rule about the first viewing being scarce: a lane that watches its draft repeatedly loses the ability to see which scene is weak, because it has seen the weakness and accepted it. Cutting first, on the written list, keeps the viewing honest.

- **Source:** reel `Df9mzFGjS-b`, 20 Nov 2026, as recorded in the merged playbook: "a skill folder, a one-line brief, then hook, voice, per-scene burn-in and a caption that follows the words, weak scenes cut before you see them."
- **My reading:** the five step files, the replaceability argument, the first-viewing rule, and the checks are mine. The sequence is the reel's.

## 3. The steps

1. **Open the job folder** and copy the skill that governs the job into it. The skill is the job's constitution; a job without one is a job whose rules live in a lane's memory.
2. **Write the brief in one line.** If it takes two lines, the video is two videos.
3. **Write the hook as its own file**, before the script. Two seconds, written as the first frame's claim.
4. **Produce the voice as its own file**, and time everything else against its actual duration, not its estimated one.
5. **Cut the weak scenes from the written list**, before any render exists.
6. **Burn in per scene**, one file per scene, with the scene's text and its in/out points.
7. **Time the caption to the words**, not to the scenes, and check it against the voice file's own timings.
8. **Watch once**, and write what changed in the same session - 7.14 applies here: the correction goes into the job's guide, not into a memory.

**Gate:** the job's folder listing is the gate. Five step files, or the job is not a job yet.

## 4. The check

- **What to measure:** the presence of five step artifacts in the job folder, and the order in which they were written.
- **Where the number comes from:** `ls` on the job folder, plus the file timestamps.
- **What passing looks like:** `brief.md`, `hook.md`, `voice.wav`, `scenes/*.mp4` with one file per scene, `captions.srt`, and the five timestamps in order.
- **What failing looks like:** one `final.mp4` and a memory of how it was made; a caption file with the same duration granularity as the scene list; a hook written after the first render.
- **Watch it fail first:** not run. No Warsha job has been produced through this repository, so the failing state has not been observed here. The nearest observation is the site lane's own report, which describes renders made and watched before the pins were written - a draft-first order, which is this rule's failure mode in a different medium.

## 5. The failure it prevents

- **The failure:** a video that cannot be changed without being remade, made by a lane that also cannot say which part is weak because it has watched the whole thing nine times.
- **The evidence:** the reel's own sequence is the evidence that the five-file form is how the work is done by someone who does it for a living; the failure case is inferred, and this file says so.
- **What it costs:** a remake, and the first viewing.

## 6. When it does not apply

- **A video under about ten seconds**, where the hook is the whole video: the five steps collapse into one, and the file says which one it was.
- **A repost or a re-cut of existing footage**, where the voice and the scenes already exist: steps three and four are inherited.
- **A job whose deliverable is a still frame** - a thumbnail, a cover: the rule does not apply.
- **Never** is the answer for a video with a voice track, because the caption-follows-the-words step is the one that is always skipped and always visible.

## 7. The job folder, in full

The five steps are only real if the folder is. This is the layout the check expects, and the reason for each part:

```
jobs/<job-slug>/
  SKILL.md          # the governing skill, copied in at open
  brief.md          # one line, then nothing else
  hook.md           # the first two seconds, written before the script
  voice.wav         # the spine; every other timing derives from it
  scenes/
    01-<slug>.mp4   # one file per scene, burned in, with its own in/out
    02-<slug>.mp4
  captions.srt      # timed to the words
  cut.md            # what was cut before the first viewing, and why
  notes.md          # the close, written in the same session
```

**Why the skill is copied in:** a job outlives the repository's current state. A job opened in March and finished in April must be governed by the rules it started under, and a copy in the folder is the only way to know what those were.

**Why the brief is a file with one line in it:** a brief that grows into a paragraph becomes a design document, and a design document is where the video's own claim gets diluted. One line, and if the line needs a clause, the line is two videos.

**Why `cut.md` exists:** the cut list has to be written down before the first viewing, or the "cut before you see" rule has nothing to check. `cut.md` is a list of scene numbers and the reason each was cut - "03, the second half repeats the hook"; "07, the demo does not show the result".

**Why `notes.md` is not optional:** 7.14 says the lesson goes into the session's artifact. For a video job, the artifact is the notes: what was cut, what was re-recorded, what the first viewing showed. A job that ends without notes has taught the next job nothing.

## 8. The hook, in detail

The hook is the only step that is a *decision* rather than a production. Everything else can be improved by working; the hook is either the right claim or it is not, and no amount of editing rescues a hook that says the wrong thing.

Three properties the hook file must state:

1. **The claim.** One sentence, in the viewer's terms: what they will know or be able to do in ninety seconds that they cannot now.
2. **The first frame.** What is on screen at 0:00, described in a line, because the first frame is the hook's visible half.
3. **The counter-claim.** What a viewer who does not care would say, and why the video answers it. This is the field most often left out, and it is the one that tells a lane whether the hook is a hook or a title.

**The failure the hook file prevents:** a video assembled from good scenes whose opening is a logo, a title card, or a restatement of the topic. Those openings are what a lane produces when the hook is decided last, because the last thing decided is the thing that seems safest.

**The test:** read the hook file's claim aloud. If it could open any video in the channel, it is a topic, not a hook.

## 9. The voice as the spine

The voice file is what the rest of the job is timed against, and the reason it is step three rather than step five is that everything downstream needs a duration that will not change.

- **Record or generate the voice once, then freeze it.** A re-recorded voice invalidates the burn-in timings and the caption timings, which is two steps of rework. If a line must change, change the line in the voice file and accept the re-time as the cost.
- **The voice file carries its own timings.** A word-level transcript - even a rough one - turns step five from a manual pass into a check.
- **The voice is not the script.** The script is what was written; the voice is what was said. The caption follows the second, which is why the file that matters is the audio and not the text.

**What a lane gets wrong:** timing the scenes to the script's estimated read time. Scripts read faster in the head than in the mouth, and every scene cut to the estimate drifts by the end. The voice file's actual duration is the only number that holds.

## 10. The per-scene burn-in

Burning in per scene rather than over the assembled video is the step that makes the job editable, and it is the step most often collapsed.

**Per scene, one file:** each scene's text is burned into that scene's own render. The result is a set of clips that can be reordered, replaced or dropped without re-rendering the others.

**Per scene, its own in/out:** the text enters and leaves within the scene's own duration, so a scene moved later does not drag its text out of sync.

**Per scene, its own check:** a scene's burn-in can be inspected on its own - the text is legible at the target size, it does not collide with the safe area, it does not sit on top of the thing it is describing. A burn-in over the assembled video can only be inspected by watching the whole thing.

**The cost:** more files and more renders. **The return:** a scene can be replaced in a minute, which is what makes the cut-before-you-see rule affordable - cutting a weak scene costs a deletion, not a re-edit.

**The one thing to keep consistent across scenes:** the position and size of the text. Per-scene burn-in makes it easy to drift, so the job's `notes.md` records the position and size once and every scene uses it.

## 11. The caption that follows the words

The caption is step five and it is timed to the voice, not to the scenes. The distinction is the whole of the step.

**Scene-timed captions** start and stop at the scene boundaries. They are easy to produce and they look wrong, because a sentence that runs across a cut gets split at the cut and the viewer reads a broken line.

**Word-timed captions** follow the speech. They are harder to produce - they need the voice's own timings - and they are the only form that survives a cut, because a scene removed takes its words with it and the captions re-time from the remaining audio.

**What the file must contain:** the text as spoken, with the voice's word boundaries, and nothing the voice did not say. A caption that paraphrases is a second script, and the viewer will notice the difference between the words they hear and the words they read.

**The check on the caption:** play the voice and read the caption together. Every caption block must be on screen for as long as its words take to say, and no block may appear before its first word is spoken. A block that appears early is a scene-timed block that survived into a word-timed file.

## 12. Cut before you see it

This is the rule that is easy to state and hard to obey, because it asks a lane to remove work before it has had the reward of seeing the work in place.

**The mechanics:**

1. **The cut list is written from the written list, before any render.** Scene numbers, and the reason for each cut.
2. **The cut is applied before the first playback.** The scenes are removed from the assembly, and only then is the video watched.
3. **The first viewing is a single viewing.** Not a rewind, not a scrub. One pass, and what it shows is written into `notes.md`.
4. **A scene cut by mistake is restored from its file** - which is why per-scene burn-in matters. Cutting is cheap; the rule depends on it being cheap.

**Why before and not after:** the first viewing is the only one that approximates a viewer's. After that, the lane is watching a thing it has seen, and the weaknesses it has already accepted become invisible. A lane that watches its draft four times and cuts on the fifth has cut the wrong scenes, because the fourth viewing taught it to tolerate them.

**The honest limit:** a lane cannot fully approximate a viewer, because it knows what the video is trying to do. The rule is a mitigation, not a solution, and the file says so rather than claiming the lane can watch as a stranger.

## 13. The guide, and why the steps live in it

The check for this rule is not "did the lane follow the five steps". It is "do the five steps exist as files in the job's guide". The difference is the point of the rule: a process that lives in a lane's memory is a process that runs differently every time, and a lane cannot audit its own memory.

**The guide is the job folder's own README**, listing the five steps, the order, and the artifact each one produces. It is written once and copied into each job, and it is what the check reads.

**What the guide must not be:** a description of the process in prose. A guide that says "first think about the hook, then record" is a memory with a file extension. The guide lists files and the order in which they are created, and each entry names a path.

**What the guide carries beyond the five steps:** the naming convention for scenes, the text position and size from section 10, and the caption's timing source. Those three are the things that drift between jobs, and the guide is where they are fixed.

## 14. How this rule meets the repository's other rules

- **7.13 (plan first, test first):** the brief and the hook are this rule's plan. A job that opens with the brief written is a job with a plan file, which is what 7.13 asks for in a different medium.
- **7.14 (apply in the session):** the notes step is the application. A job whose lesson stays in the lane's head has not been applied.
- **7.16 (plan read before the first edit):** the hook file is the plan a person can read and correct before the scenes exist, which is the video version of 7.16's sequence.
- **5.5 and 5.3 (formats and weight):** a video job's output weight matters for the same reason a page's does - the smallest format that works, and the number recorded.
- **7.12 is the only rule in this repository whose artifacts are media.** Every other rule's artifact is a page, a file or a measurement. That makes its checks weaker tonight, because no media job has been run through the repository, and the status line says so.

## 15. The five steps as a general shape

Strip the video out and the five steps are a shape for any produced deliverable: **a governing skill, a one-line brief, the decision that goes first, the spine everything is timed against, the per-part assembly, and the layer that follows the content rather than the structure.**

That shape is why this rule is worth having even before a video job exists. A deck has the same problem - the hook is the title slide, the spine is the outline, the per-part assembly is one file per section, and the caption is the notes that follow the speaker's words. A page has it too: the brief, the hero claim, the content, the sections, the annotations.

**The transfer, stated carefully:** the reel's five steps are for video, and the generalisation is my reading. It is offered as a way to use the rule before the video job exists, not as a claim the reel makes.

## 16. The brief in one line, with examples

A brief that fits on one line and a brief that does not, from the same subject:

- **One line:** "Why the site's first shelf loads in under 400 ms and the fourth does not."
- **Not a brief:** "A video about performance, covering LCP, TTFB, long tasks, the reference's numbers, what we changed, and how we measured it, aimed at people who build pages and people who run them."

The second is five videos and no hook. The first is one video with a claim that can be right or wrong, which is what a hook needs.

Three more, in the repository's own subjects:

- "What the page says to a browser before it says anything to a person." (a video about the document head)
- "One spacing base, four breakpoints, and the bug that appears at the third." (a video about the spacing system)
- "Why a page that installs nothing still works with the network off." (a video about the offline claim, which is the case the direction file settled)

Each of those is a claim. A claim can be checked against the finished video, which is the point: a brief that is a claim gives the job a test at the end, and a brief that is a topic gives the job a mood.

**The one-line rule has one exception:** a series. A series brief names the series and the episode's claim in one line - "Shelf: episode 3, the fourth shelf does not fit at 390". The series name is not a second line of brief; it is an identifier.

## 17. Naming, and why it is part of the rule

The five steps are only checkable if the files can be found. The convention:

- **The job folder:** `jobs/<yyyy-mm-dd>-<slug>/` - the date the job opened, and a slug of the brief's claim. The date is there so two jobs about the same subject do not collide.
- **The scenes:** `NN-<slug>.mp4`, zero-padded, numbered from the assembly order. A scene cut and re-added keeps its number and gets a letter - `03b`. The number is the scene's identity, not its position, which is what makes `cut.md` readable.
- **The voice:** `voice.wav`, always, with no version suffix. A re-recorded voice replaces the file and `notes.md` records the replacement. Two voice files in a folder means the timings are ambiguous, which is the one thing the spine cannot afford.
- **The captions:** `captions.srt`, and the timing source is recorded in `notes.md` - which voice file's timings they follow.
- **The cut list:** `cut.md`, and it is never deleted. A cut list is the record of a judgement, and the judgement is worth keeping.

**Why the convention is in the rule rather than in a style guide:** the check reads the folder. A convention that lives elsewhere makes the check a matter of interpretation, and a check that needs interpretation is not a gate.

## 18. What the lane reports at close

```
7.12 job <slug>:
  brief: <the one line>
  hook: <the claim> / first frame: <one line> / counter-claim: <one line>
  voice: <duration> / <recorded|generated> / timings: <word-level|estimate>
  scenes: <n> produced, <n> cut (<numbers, reasons in cut.md>)
  captions: <word-timed|scene-timed> / source: <voice file>
  first viewing: <one line on what it showed>
  status: five step files present / <missing>
```

The `first viewing` line is the one that cannot be faked: a job that watched its draft nine times cannot produce a single line about what one viewing showed, because there was no single viewing.

## 19. A job, in order, with the clock

A worked sequence for a ninety-second video, with the time each step takes when it is done in the rule's order:

**0:00 - open.** Copy the skill into `jobs/2026-12-27-shelf-four/`, write `brief.md` with one line. Two minutes.

**0:02 - hook.** Write `hook.md`: claim, first frame, counter-claim. Ten minutes, and it is the most valuable ten in the job.

**0:12 - voice.** Write the script from the hook, record it, freeze `voice.wav`. Thirty minutes for ninety seconds, including two retakes.

**0:42 - scenes.** Cut the written scene list, write `cut.md`, then produce scenes one at a time with their own burn-in. An hour for six scenes.

**1:42 - cut.** Delete the scenes on `cut.md`. Five minutes.

**1:47 - captions.** Time `captions.srt` to the voice's word boundaries. Fifteen minutes.

**2:02 - the one viewing.** One pass, no rewind, and `notes.md` written from it. Ten minutes.

**2:12 - close.** The report in section 18. Five minutes.

**What the order buys:** the hook is decided before anything is made, so no scene is produced to serve a hook that does not exist; the voice is frozen before the scenes, so no scene is cut to a duration that moves; the cut happens before the viewing, so the viewing is honest; and the notes are written in the session, so the next job inherits the lesson rather than the memory.

**What the order costs:** the hook's ten minutes feel like a delay when the alternative is to start making scenes. That delay is the whole rule.

## 20. Status, and what is owed

**Proven:** nothing, in this repository, for this rule. The rule's form is the reel's; its checks are mine; and no job has been run.

**Owed, with the producer named:**

- **One job folder** with the five step files, produced by the site lane, on any subject. The producer is the site lane because the site is the only medium this repository has produced work in, and a page is close enough to a video to exercise the shape.
- **A `cut.md` with at least one cut in it**, so the rule's central step has been used once.
- **A first-viewing line** in `notes.md`, so the "one viewing" claim has an instance.

**Not enforceable with what we have:** the word-level timing check in section 11. The repository has no audio tooling in the lane's own surface, and a lane that cannot produce word timings cannot run the check. The rule says so here rather than pretending the check is available: a caption file can be checked for scene-alignment without word timings, and that is the weaker check a lane can run tonight.

## 21. Provenance

- **Source:** reel `Df9mzFGjS-b`, 20 Nov 2026, as recorded in the merged playbook's 7.12 entry: a skill folder, a one-line brief, then hook, voice, per-scene burn-in and a caption that follows the words, weak scenes cut before you see them.
- **Transcript status:** the reel was transcribed and read by the researching lane before this repository's batch work; this file quotes the merged playbook's summary rather than the reel's audio, and the audio's exact wording is not in this lane's hands. That is a gap worth naming: a rule about a video process whose source this lane has not watched is a rule built on a summary.
- **What is the reel's:** the five steps and their order, and the cut-before-you-see instruction.
- **What is mine:** the job folder layout, the naming convention, the hook's three fields, the voice-as-spine argument, the per-scene reasons, the transfer in section 15, and every check.
- **Where the claim was checked:** nowhere, for the five steps. The rule's own status line says so, and section 20 names what would change it.

## 22. The one thing to remember

Five files, in order, and the weak scene goes before the first viewing. A video made any other way is a video that cannot be changed and was watched too many times.

## 23. The step that is always skipped, and why it is the caption

Of the five, the caption is the one a lane drops when time runs short, because it looks like the least creative and the video still plays without it. It is also the step a viewer notices first: captions are read by most viewers with the sound off, and a caption that lags its words by half a second makes a good video look careless.

The same is true of the per-scene burn-in when it is collapsed into one pass over the assembled video: it works, until a scene has to change.

**The pattern:** the steps that survive time pressure are the ones that produce something visible (the scenes), and the steps that get dropped are the ones that produce something checkable (the cut list, the caption timings, the notes). A lane under pressure should drop scenes, not checks, because a scene can be added later and a check that was never run cannot be run retrospectively.

**The one-line form:** when the clock runs out, ship fewer scenes with honest captions, and say which step was cut.

## 24. Two objections, answered

**"This is a process for one person making a video, not for a repository of rules."** It is both. The five steps are a production process, and the repository's rule is that the process lives in files, which is what makes it a rule the repository can hold. The reel supplies the process; the repository supplies the insistence on files.

**"Five files for a ninety-second video is heavy."** It is heavier than one file and lighter than a remake. The measurement that matters is the cost of a change: with five files, changing the hook costs one file and a re-record of the voice; without them, it costs the video.

## 25. Closing

A one-line brief, a hook decided first, a frozen voice, scenes burned in one at a time, captions that follow the words, and the weak scenes gone before the first viewing. The rule's value is not that the sequence is clever; it is that every step leaves a file, and a file can be checked by someone who was not there.

## 26. What the site lane should do with this first

The next video job, whatever it is about, should be opened as a folder before any footage exists. That single act tests the rule: if the folder cannot be opened - because there is no skill to copy, or the brief will not fit on a line - the rule has found the thing that is missing, which is the most useful result it can produce before a video exists.

## 27. The one file that must not be missing

If the job folder has one file, it is the brief; if it has two, the second is `cut.md`. A brief with no cut list is a job that will be watched before it is cut, which is the failure this rule names first.
