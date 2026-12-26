---
name: rule-7-24-three-attempts
description: "Rule 7.24 of the Warsha playbook: three failed attempts at a fix is a stop, and the state before the first edit is recoverable by name. Use when a fix has failed once and a lane is about to try again, when an error keeps changing shape, when a build refuses a change, when a fix is about to be attempted on an error the lane has only heard described, and when a lane is deciding whether to keep going or report. Carries the source, the steps, the check, the failure it prevents, and a worked example from our own lanes."
primary-agent-roles: [task_agent]
---

# Rule 7.24: Three failed attempts is a stop

**Scope:** [agents]
**Door:** incident (a lane's own retry loop), confirmed by instruction (external source, 24 Dec 2026)
**Status:** proven on our own lanes, with the stop counted in section 7. **The instrument and the rewind, added 25 Dec 2026 from the same reel, are instruction only:** they are his moves, no lane of ours has run them yet, and section 4 names what a lane's record has to show for each. **The instrument's second route, added 26 Dec 2026, changes no rule:** it is a route beside the first, and section 4's capability-and-route line is what a lane's record has to show.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

A lane gets three attempts at a fix. If the third attempt fails, the lane stops, restores the state it named before the first edit, and reports: the error, the three causes it considered, what each attempt changed, and what it thinks the next attempt should be. The state before the first edit is named before the first edit, in a form that can be restored by name alone.

Stated as what it forbids:

- It is broken by a fourth attempt, whatever the reason and however small the change looks.
- It is broken by a second attempt that changes the same line in a different way without a new cause named in between, because that is the same attempt wearing a hat.
- It is broken by a fix applied before the error text with its `file:line` is in the record, because an attempt at an error nobody has read is a guess.
- It is broken by an attempt made on a paraphrase of the error when the error could have been read directly: "it doesn't work" is a summary, and a summary loses the `file:line` and the frame that names the cause. The lane reads the failure with its own instrument, or the record says the text came from someone else.
- It is broken by stacking a second patch on a failed first when the session could have been returned to the version that last ran, because every later attempt is then measured against a tree that has already drifted.
- It is broken by an attempt that touches files the named cause does not explain, since that attempt cannot teach anything even if the error goes away.
- It is broken by a first edit made with no named recoverable state: no commit, no branch, no copy, no snapshot id, no stash named.
- It is broken by "recoverable" meaning "I can undo it", because undo history is not a name and it disappears when the session does.
- It is broken by a lane that keeps going because the user is watching and stopping would look like failure. The rule is not about effort; it is about the difference between a lane that reports and a lane that flails.
- It is not broken by stopping after one attempt, when the first failure is understood well enough to say what the second would be.
- It is not broken by more than three attempts across a series of *different* errors, each with its own cause, provided the record shows three distinct causes and not one cause re-tried.
- It is not broken by a lane that asks for help after the first attempt, because asking is the cheap version of stopping.
- It is not broken by rewinding the session to the last version that ran, provided the name from step 1 still exists outside the session: the rewind is the cheap half of restoring, and the name is the half that survives.

The unit is the attempt at a named cause. A lane that changes three things in one attempt has used one attempt and learned nothing about which of the three mattered, which is its own failure and is why the third attempt is where the rule bites.

## 2. Why it exists

The rule comes from a reel about why an agent makes an error worse instead of fixing it.

- Reel: `DhTRtG5kaA5`, 23 Dec 2026, @misarahamed.webdeveloper, watched as part of the twelve-reel harvest.
- His diagnosis, in Arabic as transcribed and checked against the caption: the agent fixes blind, so a fix lands and three things break. His line for the mechanism is that the fix is applied to the symptom rather than to the cause, and the record of the twelve reels is `intake/harvest-misarahamed.md`.
- His five moves, of which two were already rules elsewhere in the playbook: write the three probable causes before touching code (7.16), and send the whole error with file and line rather than "it doesn't work" (7.21). What this file owns is the stop and the named recoverable state, and, since 25 Dec 2026, the two moves that make the error readable and the failure reversible: the instrument and the rewind.
- Door: incident, confirmed by instruction. The incident is ours: a lane ran a retry loop on 24 Dec 2026 that this rule would have ended at attempt three. The instruction is his, the same day.
- **My reading:** the three-attempt count is his. The requirement that the pre-edit state be recoverable *by name* rather than by undo, the escalation report's required fields, the rule that an attempt which touches files outside its named cause does not count as learning, and the worked example are mine. The claim that a lane keeps going because someone is watching is my reading of how our lanes behave under a person's attention, and it is marked as an inference. The instrument and the rewind, added 25 Dec 2026, are his moves and not mine; what is mine in them is the rule that a rewind does not satisfy step 1's name, and the substitution for a lane that cannot reach the console at all.

What the rule is protecting: the tree, and the lane's credibility. A retry loop is expensive twice: it makes the tree worse with each attempt, and it spends the trust that lets a lane work unattended. A lane that stops and reports is a lane that can be given the next task; a lane that flails until it accidentally passes is a lane nobody can leave alone.

There is a subtler thing it protects, which is the quality of the evidence. Three attempts with three named causes is an experiment: it narrows the cause even when all three fail, and the report is worth reading. Three attempts at the same unnamed cause is a slot machine, and the report says only that the lane was unlucky.

## 3. The steps

1. **Name the recoverable state before the first edit.** The name is one of: a commit hash on a branch, a tag, a named stash, a copy at a path, a snapshot id from the host, or a patch file the lane wrote itself. Write the name in the task record before touching anything, in the form `pre-fix state: <name>`. The test of a good name is that a different lane, with no access to the first lane's session, can restore it.
   - *A commit hash* is the best name for a tree that is already in git: `git rev-parse HEAD` before the first edit, written down.
   - *A copy at a path* is the right name for work that is not committed, and it must be outside the tree being edited (`/tmp/pre-fix-<task>/`), not beside it, or the edit will reach it.
   - *A patch file* is the right name for a change that is already applied but not committed: `git diff > /tmp/pre-fix.patch` before reverting, and the revert is `git apply /tmp/pre-fix.patch`.
2. **Read the error, and write it down with its `file:line`.** The full text, the command that produced it, the exit code, and the timestamp. This is 7.21's move and it is a precondition for counting an attempt: an attempt made before the error is in the record is not attempt one, it is noise that happens to have run.
   - *The instrument, when the error is in a browser.* A lane told "it doesn't work" is being asked to fix a summary, so give it the instrument that prints the line itself. **The capability is browser error reading: a driver that opens the page and hands the lane the console and the failing `file:line`.** Open the page and quote what the console printed; the lane's next read is the console's own line, `Cart.jsx:42 - TypeError: Cannot read properties of undefined (reading 'map')`, with the stack under it.
      - *The routes seen so far, each with the source that gave it.* `claude mcp add chrome-devtools npx chrome-devtools-mcp@latest` (reel `DhTRtG5kaA5`, 23 Dec 2026; the connection answers `chrome-devtools connected`), and `/plugin install chrome-devtools-mcp` (reel `DhXsG7uhGea`, 25 Dec 2026, the same capability installed as a plugin rather than as an MCP server). One capability, two routes, one day apart.
      - *The general form, and it is why the routes are listed rather than chosen between.* An entry that records a command records one route to a capability and goes stale the week the route changes: name the capability, list the routes seen, and mark which source gave each, because a route is a dated example and never the rule (7.15). Any driver that hands the lane the console and the failing `file:line` satisfies this step, and its replacement edits the route list and not the rule. Where the lane's stack has no such driver, a complete paste from the person is the substitute and the record marks it second-hand.
3. **Write three probable causes before any code changes.** Three, not one, and each stated as a falsifiable sentence: "the import resolves to the old package because the alias in the config points at `src/`", not "maybe it is a config problem". The three are the experiment's hypotheses. If the lane cannot write three, that is the finding: it does not understand the failure well enough to fix it, and the report goes up now rather than after three tries.
4. **Make one attempt per cause, and only touch what the cause explains.** One attempt = one cause = the files that cause implicates. If the attempt touches a file the cause does not explain, the attempt is not evidence about the cause, whatever happens to the error.
5. **Record each attempt as it happens.** Three fields per attempt: the cause being tested, the files changed, the result (the same error, a different error, or gone). The result line is what makes the count meaningful: "same error" means the cause is not it; "different error" means the cause was partly it and the new error is the next thing; "gone" means stop and verify, because a passing build after a fix is a claim that needs its check (7.1).
6. **Stop at three, restore by name, and report.** Restoring is not a punishment and it is not a rollback of the lane's work: it returns the tree to a state someone can reason about, and the lane's three attempts stay in the record as the evidence for the report. If the lane cannot restore because the name turns out not to work, that is a finding about the name and it goes in the report too.
   - *The rewind comes first, and it is not the name.* When the failure is inside a session the lane owns, return that session to the last version that ran before restoring anything else: `Esc Esc`, or `/rewind`, and pick the entry the menu marks as the last working version (`آخر نسخة شغالة`). It is the cheap half of this step. It is not step 1's name, because a rewind lives and dies with the session and a different lane cannot restore it, so the record carries both: the version the rewind returned to, and the name from step 1, which must still exist after the rewind.
7. **Write the report in the fixed shape.** Five lines: the error with `file:line`; the three causes with what each attempt did; what the lane now believes, with its confidence marked; the state it restored to; and the one thing it wants from the person or the parent (a decision, a piece of information, or permission to try a fourth attempt with a different method). A report that says only "it still fails" is the failure this rule exists to prevent, one level up.
8. **The fourth attempt is a different method or a different person.** After the report, a fourth attempt is allowed if it is one of: a method the first three did not try (a different tool, a bisect, a minimal reproduction, a search of the current documentation per 7.25), a person's instruction, or a scoped diagnostic whose job is to produce information rather than to fix. A fourth attempt that is the third attempt with different wording is the loop again, and it does not become allowed because a report was written.

**The one line a lane pastes into its report.** `Attempts: <n> of 3; causes: <three>; last result: <same|different|gone>; pre-fix state: <name>; restored: <yes|no>; next: <method|question|stop>.`

### Writing the three causes so they can be falsified

A cause is only useful if the attempt can come out against it. The test: could a run make this cause false? If not, it is a feeling. Four examples, from weak to strong, on the same error (`TypeError: x is undefined` in a render function):

- **Weak:** "something is wrong with the data." Nothing can make this false, so no attempt teaches anything.
- **Better:** "the component renders before the data arrives." Falsifiable: add a guard and see whether the error moves to a different place.
- **Strong:** "`x` is read on line 42 before the fetch resolves, because the state initialises to `{}` and the render reads `state.user.name`." Falsifiable in one run: change the initial state to `null` and add an optional chain; if the error persists, this cause is wrong and the next cause is worth testing.
- **Strongest:** the same, with the command that shows it: "the console log at line 40 prints `{}` on first render, so the read at 42 is on an empty object." Now the attempt is a fix, not an experiment, and it is the first attempt rather than the third.

Three causes written to the strong form is most of the fix. A lane that writes them and finds it can only produce weak ones has learned something worth reporting before any edit: it does not yet understand the failure, and the cheapest next step is 7.25 (read the current documentation) or a person, not an attempt.

### What a stop is not

Three misreadings, because each one makes the rule worse rather than better.

- **A stop is not a rollback of the work.** The lane's three attempts stay in the record and their diff stays in the history; what is restored is the tree, so the next person reasons from a state that can be described. A lane that deletes its own attempts has deleted the evidence the report needs.
- **A stop is not an admission that the lane cannot do it.** The report's last line is a proposal, and a proposal from a lane that has tested three causes is worth more than a fourth guess from a lane that has tested none. The rule exists because stopping early is cheap and flailing is not.
- **A stop is not the end of the task.** The task continues with a different method or a person's input. What ends is the guess-and-run loop, and what begins is the diagnostic: a bisect, a minimal reproduction, a log line whose only job is to answer one question.

### When the failure is a decision, not a bug

Some third attempts fail for a reason no fourth attempt can fix, and the lane should recognise the shape: the failure is that two requirements conflict, and no change to the code satisfies both. The tell is that each attempt fixes one and breaks the other. When that happens the count is irrelevant; the report goes up after the first attempt, because the lane has found a decision rather than a defect, and the decision is the person's. Two requirements that conflict is not a bug the lane can be three attempts deep into; it is a question with two answers and an owner.

### The record after ten files, and what it should look like

A healthy record for a long task reads like a list of small, closed questions: cause, attempt, result, next. The unhealthy one reads like a diary: long entries, restated errors, and a conclusion at the end of each that the next entry contradicts. The difference shows up in the first ten entries, and a parent reading the record can tell which one it has in about a minute, which is the practical reason to keep it short.

### The named state for work that is not in git

Three cases where `git rev-parse HEAD` is not the name, and each needs its own form:

- **A working directory outside a repository**, such as a build output or a scratch folder: the name is a copy at a path outside the tree, `cp -a <dir> /tmp/pre-fix-<task>/`, made before the first edit and written down with its path. A copy beside the tree is not a name, because the edit will reach it.
- **A deployed site**: the name is the deployment id or the commit the deployment was built from, and the restore is a redeploy of that id. The lane writes the id before the first deploy, because a deployment is the one edit that cannot be undone by editing a file.
- **A database**: the name is a snapshot id or a dump path, taken before the first statement, and the restore is tested once before the change is attempted. A migration whose rollback has never been run is a migration with no named state, which is why 5.1's restore half is the same discipline applied to data.

### The three attempts a lane does not get

One category of action has zero attempts, and it belongs here because the rule's arithmetic invites the opposite reading. A destructive action - a delete, a force-push, a drop, a bulk update with no `where`, a purchase - is not something to try three times. Its first attempt is its only attempt, and it requires the state named, the scope written, and the owner's approval before it runs. The three attempts in this rule are for hypotheses about a failure, not for changes that cannot be undone; a lane that reads "three attempts" as permission to retry a delete has read it backwards.

### When a parent lane takes over

A stopped lane reports to its parent, and the parent is then a lane with a fresh count, which is the loophole worth closing. Three rules keep the handoff honest: the report carries the three causes and the restored state, so the parent starts from evidence rather than from the beginning; the parent's first move is a different method or a person, not a re-run of the same three causes; and the record keeps the child's attempts under the parent's attempt count, so a failure that took three attempts in one lane and three in the next reads as six in the task, not as two clean tries. A parent that quietly retries the child's third attempt has moved the loop one level up rather than ended it.

### The report, filled in

An example of the five lines, for a build that refuses a header change:

```
Error: build refused csp.txt change at build/headers.mjs:88 (exit 1), 24 Dec 18:57
Cause 1: the directive name is wrong            -> same error
Cause 2: the directive is valid but the order matters -> same error
Cause 3: the change requires a new build stamp  -> different error (stamp mismatch reported)
Now believe: the third is right, confidence high; the first two cost 4 minutes.
Pre-fix state: 32404c484c977b85 (csp.txt reverted, tree clean).
Next: either take a new stamp and re-walk the cache, or defer the directive to the next release.
```

That report is readable in twenty seconds and it answers the question a person actually has, which is not "did you fix it" but "should I spend anything on this". The same report written as "still failing, tried a few things" costs the person the whole diagnosis again.

### Attempts a tool makes for you

Some of a lane's attempts are not the lane's: a build that retries, a test runner that re-runs a flake, a fetch that retries three times with backoff. Those are not attempts at a hypothesis and they do not count against the three, but they do hide the error, which is worse.

- **A retry that hides the first failure.** A build that retries a flaky step and passes on the second try has produced a green run and no information. The lane records the retry count, because a step that needs a retry is a finding even when it passes.
- **A cache that serves the previous result.** The most expensive form of hidden attempt: the lane changes code, the build serves a cached artefact, and the error looks unchanged. Before counting an attempt as failed, confirm the change reached the thing that ran, which is a one-line check of the output's timestamp or content.
- **An agent's own tool loop.** Some tools retry internally and report only the final failure. When that happens, the lane's record says the error it saw, not the attempts the tool made, and the three-attempt count applies to the lane's hypotheses rather than to the tool's retries.

A lane that cannot tell whether its change ran has not made an attempt; it has made a wish. That check takes ten seconds and it is the difference between the three-attempt rule working and the rule counting attempts that never happened.

## 4. The check

- **What to measure:** attempts made, causes named, and whether the pre-fix state's name exists in the record before the first attempt's timestamp.
- **Where the numbers come from:** the task record's attempt rows, the git log or the copy path, and the timestamps on both. The order matters more than the count: a name written after the first edit is not a recoverable state, it is a note about a state that no longer exists.
- **What passing looks like:** `attempts=3, causes=3, pre_fix_state=<name> written before first edit, restored=yes, report=5 lines`. Or `attempts=1, causes=3, stopped because the cause was identified` - stopping early passes for the same reason the third attempt does, and the report says which.
- **What failing looks like:** four attempts in the log with no report between the third and fourth; three attempts whose "causes" are the same sentence rephrased; a `pre-fix state: I'll revert if needed`; a diff that touches six files for a one-line error; a lane that reports success after an attempt whose result line says "different error" and never checked whether the new error matters.
- **The error's provenance:** the line in the record is the instrument's own text, with its `file:line` and the frame under it, not a sentence somebody wrote about it. `Cart.jsx:42 - TypeError: Cannot read properties of undefined (reading 'map')` passes; "it doesn't work on the cart page" fails, and the repair is to open the console rather than to ask for a better description.
- **The instrument's capability and its route:** the record names the capability it used (browser error reading) and the route the session installed it by, and both are read from the session's own plugin or tool list rather than remembered. Either route passes, because the check is the capability; the route is what dates the record and what a reader replaces when it changes. A record whose only evidence is a command quoted from a brief has not shown the capability was in the session at all.
- **The restore, both halves:** if the session was rewound, the record names the version it returned to, and step 1's name must still exist afterwards. A record with a rewind and no name has restored a session, not a tree.
- **Watch it fail first:** before trusting the check, run it on a lane that flails on purpose: break a file in a way the lane will not find, let it make three attempts, and confirm the check fires on the fourth and names the missing report. A check for a stop has to be seen catching a lane that did not stop, or it is a check that measures how tired a lane looks. The rehearsal is cheap and it is worth doing once per lane, because the failure mode is a check that passes a lane which never wrote a pre-fix state at all, and that reads as a clean record.
- **The second half:** read the report and ask whether a person could make the next attempt from it without re-reading the transcript. If not, the report is a status line and not an escalation, and the stop has bought nothing.

## 5. The failure it prevents

- **The failure:** a lane that keeps trying, each attempt making the tree slightly worse, until the original error is buried under three new ones and nobody can say what the first one was.
- **The evidence:** the source's diagnosis (the agent fixes blind, so a fix lands and three things break) is the general case. Ours is a lane that ran a retry loop on 24 Dec 2026; the count and the shape are in section 7.
- **What it cost:** the tree, first: each attempt left something behind, and the diff that finally got reviewed was not the change anyone intended. Then time, because the diagnosis afterwards took longer than the report would have. Then trust, which is the expensive one: a lane that flails under a person's eyes is a lane that gets checked line by line afterwards, and that cost is permanent in a way the other two are not.

Three shapes worth recognising, all of them the same failure, and a fourth that is the same failure with a longer fuse:

1. **The cache that was not cleared.** Attempt one changes the code; the build is cached; the error persists; attempt two changes the code again, and the third attempt discovers the cache. The first two attempts were noise and the error never changed.
2. **The error that moved.** Attempt one fixes error A and produces error B. Attempt two fixes B and produces C. The lane reads this as progress and keeps going, when what it has is a chain of different errors that each needed their own three causes.
3. **The refactor in the middle.** Attempt two decides the real problem is structural and rewrites a module. The original error is now one of six, and the recoverable state named at the start is the only reason the tree is not lost.
4. **The fix that works and is wrong.** The third attempt makes the error go away by catching it, or by widening a type, or by adding a delay. The build is green and the cause is still there, and the next lane inherits a defect with a comment above it explaining why the workaround exists. This is the shape that no build gate catches, and it is why the rule's sixth step asks for the result line rather than for the green.

## 6. When it does not apply

- **A known-and-understood failure with a known fix.** If the cause is certain and the fix is the documented one, that is not an attempt at a hypothesis, it is applying a known step. Say which it is in the record: "known fix, not an attempt" is an honest line and it keeps the count meaningful.
- **An external service that is down.** Retries against a service are governed by backoff and a timeout, not by this rule; three attempts is far too few for a network and far too many for a hypothesis. Name which kind of retry the lane is doing.
- **A test that is flaky by construction.** A flaky test is a finding, not an attempt: the lane reports the flake with its rate and its seed rather than trying to make it pass.
- **A one-character typo the lane can see.** Reading the error and fixing the typo is attempt one and it succeeds. The rule does not add ceremony to a fix that is understood; it applies to fixes that are guesses.
- **A failure outside the lane's own session.** A CI run, a remote build, a page already deployed: there is nothing to rewind, and the named state is the only restore. The rule still applies; only the rewind is unavailable, and the record says which restore it used.
- **A console the lane cannot reach.** No browser driver in the stack, a device in someone else's hands, an error that only appears for one person: a complete paste from that person, stack included, is the substitute, and the record marks it second-hand. What is not allowed is an attempt on a paraphrase when the paste was available.
- **Never** is the answer for "one more try will probably do it". That sentence is the rule's exact target, and the substitute is to write the fourth cause down and ask for permission to test it, which costs one message.
- **A lane running unattended, with nobody to report to until morning.** The stop still applies, and the report is written when it stops and sent when the person is back. A lane that keeps trying overnight because nobody is watching is the case the rule was written for, not an exception to it; the difference between an unattended lane and a supervised one is who reads the report, not whether one is written.
- **When the rule seems impossible** because the tree is already broken beyond the named state, the substitute is to stop and report the state as it is, with the name of the last state that worked. A lane that tries to repair an unnameable state is the failure case, not the exception.

## 7. Worked example, from our own site

**Measured 24 Dec 2026, from our own lanes' records.**

- **The retry loop.** A lane working on the site hit a failure and tried a fix, then a second, then a third, with the error text never written down in one place and the tree drifting with each attempt. Nothing was destroyed, because the work was committed, and the pre-fix state existed by accident rather than by name. The cost was one lane's afternoon and one parent's attention, and the finding written into the harvest that evening was that the three-attempts stop is the headline check of the reel rather than a footnote. That is the honest form of our own incident: no data loss, a real cost in time and attention, and a rule that would have ended it at attempt three.
- **The stop that worked, and it is worth recording because it is the counter-example.** The site lane added one directive to the CSP and the build refused it. That lane stopped at attempt one, reverted rather than restarting the build walk, and reported the refusal with its reason: the caches under the current build stamp carry 255 of 311 precache rows, 311 weight rows and 311 first-paint rows, and a new stamp for one directive would throw all of them away. That is the rule applied well and it took one attempt, not three, because the first failure was understood: the cause was named, the cost of the alternatives was measured, and the decision went up. The refusal cost five minutes; a restart would have cost the caches.
- **The recoverable state that was not a backup.** The same evening, a working directory did not survive a restart, and the repository in it was recovered from a transcript rather than from a copy. The work came back because a record existed somewhere else. That is 5.1's worked example and it is also this rule's: the pre-fix state was recoverable by name only because a name happened to exist, and the lane that lost the directory had not written one.

**What a lane should have done differently in the retry loop.** Written `pre-fix state: <commit>` before the first edit, written the error with `file:line`, written three causes, and stopped at three with a five-line report. That is ten minutes of discipline against an afternoon. The report would also have been the artifact this rule needs: three causes, three results, one restored state, and a next step a person could act on without re-reading anything.

**What to do the next time a build refuses a change.** Treat the refusal as the error, name the state, write the three causes (the change is wrong; the stamp is wrong; the cache is stale), and test them in that order, because the first is the most likely and the cheapest. That is what the site lane did, and it is the shape the rule asks for.

## 8. Provenance

- **Reel:** `DhTRtG5kaA5`, 23 Dec 2026, @misarahamed.webdeveloper, https://www.instagram.com/misarahamed.webdeveloper/reel/DhTRtG5kaA5/ - watched in the twelve-reel harvest on 24 Dec 2026: audio transcribed at 16 kHz mono, six frames read, the diagnosis checked against the caption. Record: `intake/harvest-misarahamed.md`, item 6. Re-extracted from the reel on 25 Dec 2026 for the two moves this file did not yet carry.
- **Transcript status:** machine Arabic from the audio, cross-checked against the on-screen captions for the lines quoted. The reel's Arabic lines are paraphrased here rather than quoted at length because the caption and the audio agreed on the claim and not on every word.
- **What is mine:** the requirement that the pre-edit state be recoverable by name rather than by undo, the three forms a name can take, the five-line escalation report, the rule that an attempt touching files outside its cause is not evidence, the "fourth attempt is a different method" rule, and both halves of the worked example, which are our own lanes' records.
- **What is his:** the three attempts, the three probable causes written before the code, and the whole-error-with-file-and-line move, the last two of which are 7.16's and 7.21's and are credited there. Added 25 Dec 2026: the instrument that lets the lane read the console itself, and the rewind to the last working version. **What is mine in those two:** the rule that a rewind does not satisfy step 1's name, and the substitution for a lane that cannot reach the console.
- **Where audio and frames disagree, 25 Dec 2026:** the key in item 4 is rendered "سكيب" (skip) in the machine transcript of the audio; the frame shows `Esc Esc` and `/rewind`. Taken from the frame, because a key that is shown on screen is a key that was pressed. Everything else in the voiceover matched the cards and the caption.
- **Second route and the general form, added 26 Dec 2026:** reel `DhXsG7uhGea` (25 Dec 2026, @misarahamed.webdeveloper, https://www.instagram.com/misarahamed.webdeveloper/reel/DhXsG7uhGea/) installs the same browser capability as a plugin, `/plugin install chrome-devtools-mcp`, where the 23 Dec reel installed it as an MCP server. The reel's own cross-reference calls this a wording correction and not a correction of substance, and this file takes it that way: the entry was narrow, not wrong. **What is mine in it:** the shape of the route list inside step 2, the check line that reads the session's own list, and the decision to keep both routes here rather than give the plugin its own number - 7.30 owns the set of five capabilities a session starts with and credits this rule for the one it shares.
- **Where the claim was checked:** the reel was watched on 24 Dec 2026 and its five moves are as recorded in the harvest; the two that became other rules are named above rather than duplicated. The site lane's refusal and the cache counts are its own report of the same evening, quoted with its numbers.
- **What this file does not have:** a log of the retry loop's three attempts, because the loop's attempts were never recorded in one place, which is the incident. Section 7 says that plainly rather than reconstructing them.
