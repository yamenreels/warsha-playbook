---
name: rule-7-14-apply-in-the-session
description: "Rule 7.14 of the Warsha playbook: apply a technique in the session you read it. Use when a lane reads a technique, is given one, or finds one mid-task, and when a closeout is about to report a lesson with no artifact behind it. Carries the commit test, the second check for techniques with no code consequence, and the honest case where a technique is read and not applied."
primary-agent-roles: [task_agent]
---

# Rule 7.14: apply a technique in the session you read it

**Scope:** [agents]
**Door:** instruction, from Osama Elzero (Elzero Web School, Egypt), "نصائح مهمة جدا لك في مرحلة التعلم", read 24 Dec 2026. The first rule in this repository from a creator outside the reels.
**Status:** **proven with its artifacts, tonight.** Every technique this lane met in the session was applied in it: the main-thread trace procedure (5.11), the rendered-direction loop (14.1), the designlang extraction as a floor (H17), the conflict rule (7.5), and the closeout (7.9) - each has a commit inside the session's window. The case the rule leaves open - a technique with no code consequence - is named in section 8 and has a candidate check rather than a verdict.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A technique a lane reads, is told, or finds during a session is applied in that same session, and a lesson with no diff behind it counts as not learned.** Concretely: at close, the session's own commit window shows at least one commit for every technique the session introduced, listed as a pair - technique, then commit - and a technique with no commit is reported as "read, not applied" rather than as learned.

The rule as a list of what it forbids:

- It is **broken** by a session that reads a technique, writes it into a rule, and finishes without using it on the work at hand.
- It is **broken** by a closeout that reports a lesson with no artifact behind it - "learned to use `scheduler.yield()`" with no code that yields.
- It is **broken** by a technique recorded as applied because a file mentions it, when the file merely cites it.
- It is **not broken** by reporting a technique as "read, not applied", provided the reason is given and the next session is named - that is a finding, and the rule wants it visible rather than hidden.
- It is **not broken** by a technique that has no code consequence, provided the second check in section 10 is used.

The one-line form: **techniques introduced <n>, each paired with a commit <n>, read-not-applied <n> with reasons**.

## 2. Why it exists

Elzero's line is the whole argument: «وكل ما تعلم معلومة جديدة قم بتطبيقها مباشرة فإن التطبيق هو أكثر شيء يزيد مستواك، وإذا لم تقم بالتطبيق العملي سوف تنسى كل ما تعلمته» - every time you learn something new, apply it immediately; applying is what raises your level, and without practice you forget everything you learned.

The version of that argument for a lane is sharper than for a person, because a lane's "memory" is a file and its "practice" is a commit. A technique that is written into a skill and never used is a technique that has been described rather than tested: the description may be wrong, and nobody finds out until the next lane follows it and discovers the step that does not work. Applying it in the same session is how the description gets corrected while the technique is still fresh - which is exactly what happened tonight, three times, when a rule written from a source turned out to need a clause the source did not have.

The second reason is that the session is the only place where the technique and the work are both present. A lane that reads a technique on Monday and intends to use it on Wednesday will have forgotten the context that made it relevant, and the intention will not survive the next compaction.

- **Source:** Osama Elzero, Elzero Web School, "نصائح مهمة جدا لك في مرحلة التعلم", undated, read 24 Dec 2026, https://elzero.org/نصائح-مهمة-جدا-لك-في-مرحلة-التعلم/
- **My reading:** the commit test, the pairing in the closeout, the "read, not applied" verdict, and the second check in section 10 are mine. The instruction is his.

## 3. The steps

1. **Notice when a technique arrives.** Three ways: a source the lane reads, a parent's instruction, or a discovery mid-task (a flag that works, a query that is faster, a way of reading a page). All three count.
2. **Name it in one line, in the session's own notes**, so the close can pair it. "Technique: `PerformanceObserver` with `buffered: true` to catch load-time long tasks."
3. **Apply it to the work at hand, not to a toy example.** The application is what tests the technique; a toy proves the syntax and not the fit.
4. **Record the pair: technique, then commit.** At close, `git log --since=<session start>` is the evidence, and each technique has one commit where it was used.
5. **If it could not be applied, say why and when it will be.** "Read, not applied: no throttled profile is available in this surface; the Lighthouse mobile run is the next session's first task." That is a finding, and the rule wants it in the close.
6. **If applying it showed it was wrong, write that into the rule.** The technique's own file gets the correction, which is the point of applying it early.
7. **At close, list the pairs.** One line per technique, and one line for the ones read and not applied with their reasons.

**No gate: this rule is held by the closeout's own list.** A session with no technique list either introduced nothing - which is worth saying - or did not notice.

## 4. The check

- **What to measure:** the techniques introduced in the session, the commits that used them, and the ones read and not applied with reasons.
- **Where the number comes from:** the session's notes, the commit window, and the closeout.
- **What passing looks like:** "four techniques, four commits, none unapplied", with the pairs named.
- **What failing looks like:** "learned about `scheduler.yield()`" with no code that yields; a technique recorded as applied because a skill file mentions it; a session that introduced six techniques and committed none.
- **Watch it fail first:** tonight's own case is the demonstration. The trace procedure was read from a rule and applied in the same session, and applying it showed the observer had to be installed at document start rather than after load - a correction the rule now carries. Had it been written down and not used, the rule would still say "install the observers" without saying when, and the next lane would have made the same mistake.

**The report line a lane pastes:**

```
7.14: techniques <n> (<name -> commit>), read-not-applied <n> (<name, why, when>), window <since>
```

## 5. The failure it prevents

- **The failure:** a repository of rules that were never used, each of which sounds right and none of which has been tested by the work it governs.
- **The evidence:** tonight's three corrections, each of which came from applying a technique in the session it arrived in - the observer's installation point, the warm-versus-cold distinction, the "one page is not the population" correction. None of them would have surfaced from reading alone.
- **What it cost:** nothing, because the applications happened. The cost of the failure is visible in any rules repository: rules that were written carefully, read by nobody, and wrong in the one place that mattered.

## 6. When it does not apply

- **A technique with no code consequence** - a naming convention, a review habit - because the commit test does not fit; section 10 gives the second check.
- **A technique that needs an instrument the session does not have** - because it cannot be applied; it is reported as read-not-applied with the instrument named.
- **A technique for a different stack** - because applying it would be a category error; the record says why it does not transfer.
- **Never** is the answer for a technique the session's own work could have used. That is the case the rule exists for, and it is the common one.

## 7. Worked example, from this session

**Five techniques, five commits, one window:**

| Technique | Where it arrived | Where it was applied |
| --- | --- | --- |
| `PerformanceObserver` for long tasks and event timing | 5.11's source (ID-1, IT-1) | `intake/main-thread-2026-12-24.md` - the four loads, the withdrawal, the warm numbers |
| The rendered-direction loop | the parent's account of the owner's evening | 14.1's verdict log and its worked example |
| Extract a reference's tokens, take the craft and not the identity | H17's instruction | H17's skill, with the three lists and the provenance table |
| The layer rule for a constraint | the parent's two incidents | 7.5's conflict section |
| Closeout writes the steps back | 7.9's own line | three corrections written into 5.8, 5.10 and the trace artifact |

**What the applications produced that reading would not have:** the observer's installation point, the POP as a fact to record rather than a region to assume, the 5,865-is-two-pages correction, and the discovery that a `max-width`-free page can still be a scaled desktop (the reference). Each of those is now in a file because the technique was used in the session it arrived in.

**What was read and not applied:** the throttled profile. The cloud browser exposes no CPU throttle and the PageSpeed API returned 429, so it is reported as read-not-applied with the instrument named - which is the honest version of the rule, not a failure of it.

## 8. Provenance

- **Source:** Osama Elzero, Elzero Web School, Egypt, "نصائح مهمة جدا لك في مرحلة التعلم", undated, read 24 Dec 2026. His line is quoted in section 2.
- **Transcript status:** a written source read rather than transcribed; the Arabic is quoted from the article.
- **What is mine:** the commit test, the pairing, the "read, not applied" verdict, and the second check.
- **Where the claim was checked:** in this session, on five techniques with five commits, with one read and not applied and its reason named.
- **Owed:** the second check exercised on a technique with no code consequence - a naming convention or a review habit - and a recorded case of a session where a technique was read and genuinely not applied for a good reason.

## 9. Why the session and not the week

The obvious objection: some techniques need more than a session to show their value. A caching strategy is judged over days; a naming convention over a codebase's lifetime; a review habit over a month of reviews. Why does the rule say "in that same session"?

Because the rule is not about *judging* the technique. It is about *using* it once, while the context that made it relevant is still in front of the lane. Using it once does three things that reading cannot:

1. **It finds the step that does not work.** Every technique written down by someone else has at least one step that is only correct in their context. The install point of the performance observers, the warm-versus-cold distinction, the difference between a page's population and one page's layout - all three were steps that read fine and broke on first use.
2. **It makes the technique's file carry a real example.** A rule with a worked example from the lane's own work is a rule the next lane can follow; a rule with a hypothetical example is a rule the next lane has to interpret.
3. **It settles whether the technique fits this repository at all.** Some techniques are for a different stack, and one use is enough to see it. That is a finding worth writing down: "read, does not transfer, because the surface has no such control."

What the rule does **not** ask for is a judgement of the technique's long-run value. That is a different question, and a lane that confuses the two will refuse to apply anything whose payoff is not immediate. The rule asks for one use in the session; the evaluation can take as long as it takes.

**The practical form:** at the start of a session, the lane keeps a list of techniques it has met. At close, the list is paired with commits or with reasons. The list is three lines long in a normal session and six in a heavy one. It costs a minute and it converts a body of reading into a body of work.

## 10. The second check, for a technique with no code consequence

A naming convention, a review habit, a way of reading a page, a way of writing a commit message: none of these produce a diff, so the commit test does not apply and a lane that insists on it will either skip the rule or fake a commit. The candidate second check, from the intake file, is **a review note in the same session**:

1. **Name the technique and where it applies** in the session's notes, in one line, at the point where it is used: "naming: `useX` for a hook, applied to the three new hooks in `src/hooks/`."
2. **Point at the artifact it changed** - a file, a section, a review comment - not at a commit. The artifact is the note's own target.
3. **At close, the note is listed with the technique it belongs to**, in the same list as the commit pairs. The list mixes pairs and notes; the reader can tell which is which.
4. **If the technique changed nothing** - because the work already complied - say so and name what was checked: "naming: three hooks checked, all already compliant, no change." A technique that confirms existing practice is applied, not skipped.

**The gap in this second check, named:** a note is cheap to write and easy to write without doing anything, which is exactly the failure mode the commit test avoids. The mitigation is that the note must name its target - a file, a section, a line - so a reader can check whether the target was touched. A note with no target is not evidence, and the close should treat it as read-not-applied.

**Why it is still a candidate rather than settled:** this repository has not yet run the second check on a technique that genuinely has no code consequence. The candidate is written from the intake file's own suggestion, and it will be settled by the first session that uses it and reports whether the note actually changed anything.

## 11. What the rule does to a lane's reading

A lane that follows 7.14 reads differently. It stops collecting techniques and starts choosing them, because each one now costs a use. That is the intended effect: a session can hold four or five techniques, not twenty, and the ones it holds are the ones the work can absorb.

The consequence for research lanes is worth stating. A research lane that returns twenty techniques to the main thread has not applied any of them, and 7.14 says the return is worth less than five techniques with five uses. The right form of a research return is: the three that fit this repository's work, each with how it would be applied and what it would replace. The rest go in an appendix, marked as unapplied, so nobody mistakes the appendix for the finding.

**The rule's cost:** a lane that applies a technique spends time on the application. In a session with a deadline, that can mean one fewer technique read. The trade is deliberate - one applied technique beats four described ones - and the close should say which trade was made.

## 12. Questions this rule does not answer

- **How many techniques is a session allowed?** No limit, but the close's list is the pressure: a list of twelve with two applied is a session that read too much.
- **Does a technique applied twice count twice?** Once is enough; the second use is practice, not evidence.
- **What if the technique is the parent's instruction rather than a source's?** It counts the same way. An instruction applied in the session is the clearest case.
- **What if applying it breaks the work?** Then the session has found a technique that does not fit, which is a finding; the rule asks for the finding, not for the technique to work.
- **Does the rule apply to a lane that only reads and reports?** Yes, with the note check: a reading lane applies a technique by using it on the reading - a faster query, a better extraction - and notes the target.

## 13. The report line, in full

```
7.14 close:
  window: <session start> .. <now>
  techniques: <n>
    - <name> -> <commit sha> (<what it changed>)
    - <name> -> note: <file/section> (<what it changed>)
  read-not-applied: <n>
    - <name> -> <why> -> <when it will be applied, or "no instrument">
  introduced nothing: yes/no
```

A close with `introduced nothing: yes` is a legitimate close. It says the session did work it already knew how to do, which is most sessions, and it is better than inventing a technique to satisfy a rule.

## 14. Recipes by technique type

The rule is one sentence; the work of applying it changes with what kind of technique arrived. These are the five kinds this repository has met, each with the artifact it produces and the way it fails.

### 14.1 A performance technique

**What arrives:** an API, an attribute, a loading strategy - `buffered: true`, `content-visibility`, `fetchpriority`, `scheduler.yield()`, `preconnect`.

**Where to apply it:** on the page the session is already measuring, in the state the session is already in - warm, not fresh, if that is where the lane is. Applying it on a page the lane has not measured produces a number with nothing to compare it to.

**The artifact:** a before-and-after pair of numbers from the same instrument, in the same session, with the instrument named. `intake/main-thread-2026-12-24.md` is the model: the loads before the observer, the loads after, the four-event trace, the withdrawal of the cold number.

**The failure:** applying the technique and reporting the technique's own metric as an improvement without the pair. "Long tasks: zero" means nothing unless the same instrument said something else before.

**The extra step this kind needs:** apply it twice, once in each direction - install and remove - because a performance technique that cannot be removed is a technique whose effect cannot be measured. If removing it changes nothing, the number was the page's, not the technique's.

### 14.2 A rendering or design technique

**What arrives:** a spacing system, a type scale, a colour rule, a way of measuring a reference, a way of refusing one.

**Where to apply it:** on the page in the session's own working copy, at the width the decision will be judged at. A spacing rule applied at 1440 and never seen at 390 has not been applied; it has been typed.

**The artifact:** a screenshot at the width that matters, plus the numbers the technique produces - a spacing base, a contrast ratio, a cell height. H17's provenance table and 14.1's pin table are the forms.

**The failure:** applying the technique to a mock or a description and calling the direction proven. A direction is proven by a rendered page, which is why 14.1 exists and why its status line separates "direction received" from "direction proven".

**The extra step:** look at the pixels. Not the DOM, not the computed styles, not the diff - the rendered result at the target width, inspected. The reference's `--u` clamp was found by measuring, and the discovery that it scaled everything was made by comparing two rendered widths, not by reading the CSS.

### 14.3 A security technique

**What arrives:** a way of testing a form, a way of reading a response, a way of structuring a request - the IDOR probe, the injection corpus, the marker that proves execution.

**Where to apply it:** on a page the session is authorised to test, with the corpus that is already in the repository, and with the count of what was sent recorded.

**The artifact:** the corpus file, the count of injections, and the count of executions - `intake/browser-checks-2026-12-24.md` carries 3,756 sent and 0 executed. A security technique applied without a count is a claim without a denominator.

**The failure:** applying the technique on the user's live account where a probe could change state, or reporting "no vulnerabilities found" from a corpus that never executed. Both are worse than not applying it.

**The extra step:** apply the technique to a control first - a page with a known reflection - so that "0 executed" means the corpus is quiet and not that the instrument is asleep. This repository has not yet run the control, which is why the artifact says "0 executed, control not yet run" rather than "clean".

### 14.4 A writing or communication technique

**What arrives:** a structure for a message, a way of opening, a way of cutting, a rule about what a report carries.

**Where to apply it:** on the next message the session sends, not on a draft kept aside. The session sends something every time it reports, so the application is always available.

**The artifact:** the sent message itself, quoted or linked, with the technique's effect named - "cut from 320 to 180 words by removing the restatement of the question."

**The failure:** writing the technique into a rule and sending the next message in the old shape. This is the most common failure of 7.14, because a writing technique costs nothing to skip and leaves no broken build behind.

**The extra step:** the next message is the test, and it is due immediately. A lane that reads a writing technique at 21:00 and reports at 21:05 has its test in five minutes; there is no reason to defer it.

### 14.5 A tooling technique

**What arrives:** a CLI flag, a query shape, a way of reading a file, a way of fanning out calls.

**Where to apply it:** on the next call the session makes, on real data. A flag applied to an example is a flag whose interaction with the real payload is unknown.

**The artifact:** the command in the session's notes with its real output, and the time it saved if that is the point.

**The failure:** applying it to a fixture and declaring it works. The `--include` flag is a good case: it works on the documented object and silently returns a compact field set on the gated one, which only real data shows.

**The extra step:** apply it to the largest payload the session will see, not the smallest. A query shape that is fast on ten rows and times out on ten thousand is a technique that has not been applied yet.

## 15. One session, in order

The rule is easier to hold when the session has a shape. This is the shape tonight's session took, and it is a normal one.

**21:40 - a technique arrives.** The parent's message describes how the owner works: send the brief, get the render back, look, send the correction. That is a technique, and it is written in the session's notes in one line.

**21:44 - the technique is applied.** The session has a page to work on, so the technique is applied to it: a pin list is written as a hypothesis, the page is measured, and the pins are reported as confirmed or refuted. The application is not a mock; it is the page.

**21:52 - the application corrects the technique.** Two of five pins fail, and the failure is not the page's. The technique as received assumed the owner would compare a render to his own memory; the actual mechanism is a pin list that can be checked. The correction goes into the rule that will carry the technique, in the same session.

**22:05 - a second technique arrives, in a source.** A rule about observers and long tasks. Applied on the next load, and the application shows the observer has to be installed at document start - a step the source does not mention. The rule gets that step.

**22:20 - a third technique, from the parent's own correction.** "A single cold run in a fresh browser measures the lab." Applied by withdrawing the cold number and keeping the warm ones, which changes the artifact's conclusion. Without the application, the artifact would have shipped a 1,947 ms TTFB that was a browser's first-run cost.

**22:29 - the close.** Five techniques, five commits, one read and not applied (the throttled profile, with the instrument named). The list is three lines in the report and it is the whole evidence that the session learned anything.

**What the shape shows:** every application happened within fifteen minutes of the technique arriving, on work already in hand, and every one of them changed something. That is not a coincidence; it is what "apply it now" produces when the work is already open.

## 16. The closeout checklist

Run this at close, in order, and paste the result.

1. **List the techniques the session met.** Sources read, instructions received, discoveries made. One line each.
2. **For each, name the artifact.** A commit sha, a note with a target, a sent message, a command with its output.
3. **For each with no artifact, write the reason and the next opportunity.** "No instrument", "wrong stack", "out of time - next session's first task".
4. **Check the window.** `git log --since=<session start> --oneline` and confirm every sha in the list is inside it.
5. **Check the corrections.** Did any application show the technique was wrong or incomplete? If yes, is the correction written into the file that carries the technique? If no, say so.
6. **Count.** Techniques, applied, not applied. Three numbers, in the report.
7. **Say if nothing was introduced.** A session that introduced nothing is a normal session; a session that claims four techniques and applies none is the failure this rule exists for.

## 17. What this rule is not

- **Not a reading quota.** It does not ask a lane to read more, and a session that reads nothing and applies nothing is compliant, provided it says so.
- **Not a demand for novelty.** Re-applying a known technique to new work is not "introducing" it, and the list should not inflate itself with things the lane already knew.
- **Not a substitute for 7.13.** A plan before the first edit is a different requirement: the plan orders the work, this rule makes sure the work uses what the session learned.
- **Not a claim that one use proves a technique.** One use proves the technique is applicable and finds its broken step; the long-run judgement is a different question and section 9 says why the rule does not ask for it.
- **Not satisfied by a skill file.** Writing a skill about a technique is the opposite of applying it - it is what a lane does with a technique it cannot use yet, and the file should say which it is.

## 18. Where the rule came from, and why it is the first of its kind here

Every rule before 7.14 arrived from a reel: a video the owner sent, transcribed, watched frame by frame, read against this playbook. 7.14 arrived from a written article by a creator the parent pointed at, and that difference matters to how the rule is held.

A reel rule carries a moment: the frame where the technique is shown, the audio where it is named. A written rule carries a claim and no demonstration. The article says "apply immediately" and shows nothing, so the only demonstration available is the lane's own session - which is exactly why this rule, of all of them, cannot be verified by reading. Its evidence is a commit window, and there was no commit window in the source.

That also makes it the rule most likely to be agreed with and not done, because agreeing costs nothing. The counter is the count in section 16: three numbers in every close, and the number that matters is the middle one.

## 19. The one thing to remember

If a lane remembers one sentence from this file: **a lesson with no diff behind it is not learned, and saying so is better than pretending.** The "read, not applied" line is not a confession; it is the rule working.

## 20. Applying it when the session is already late

The rule meets its hardest case when a session is nearly out of time and a technique has just arrived. The instinct is to write it down and use it next time, which is the failure the rule names. Three ways to apply it anyway, in order of preference:

1. **Apply it to the close itself.** A technique about reporting, planning or reviewing can be used on the closeout that is due in five minutes. That is the cheapest application available and it is real: the message that goes out carries the technique or it does not.
2. **Apply it to one instance, not the whole job.** A technique about a page's structure can be applied to one page in the last ten minutes, with the rest reported as not yet touched. One instance is evidence; the report says which one.
3. **Apply it as a check rather than a change.** If there is no time to change anything, the technique can still be used to check the work already done, and the check's result is the artifact. "Applied as a check: the technique says the response must be read before the body; the three handlers in `src/api/` were read, one of them did not."

If none of the three is possible, the technique is reported as read-not-applied with the next session named. That is the honest close, and it is better than a session that claims to have learned something it has not used.

**The one thing not to do:** write the technique into a skill file and count it. A skill file about an unapplied technique is a hypothesis in the repository's own voice, and the next lane will read it as a rule. If a technique has to be written before it can be used, the file must say so - "written from a source, not yet applied" - which is the same status line 7.14's own file carried until tonight.
