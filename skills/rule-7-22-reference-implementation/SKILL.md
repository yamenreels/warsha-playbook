---
name: rule-7-22-reference-implementation
description: "Rule 7.22 of the Warsha playbook: build a working reference of the target state first, then port one file at a time, each file with its own verify command in the record. Use before any migration, refactor, framework change or bulk edit that touches more than a handful of files, when a lane proposes to 'convert the whole thing', and when a change has already gone wrong and the question is how to restart it. Carries the source, the steps, the check, the failure it prevents, and a worked example from our own repository."
primary-agent-roles: [task_agent]
---

# Rule 7.22: A reference implementation, then one file at a time

**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026)
**Status:** proven in principle by its source; in this repository it has one live instance with a count in section 7 and no completed migration yet

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Before a migration, a refactor or any change that touches many files, build a small working reference of the target state, then port the real tree to it one file at a time, and record the command that verifies each file. No file is ported without its verify command written down first, and no batch port happens at all.

Stated as what it forbids:

- It is broken by a lane that starts editing the real tree toward a target it has never seen work.
- It is broken by a lane that ports ten files and then runs one test at the end, because the failure tells it the batch is broken and not which file broke it.
- It is broken by a migration with no reference project, so the first real file is also the experiment.
- It is broken by a per-file step whose verification is "looks right", or a screenshot with no name, or a command that was run once by hand and not recorded.
- It is broken by a port whose order is alphabetical rather than dependency-first, so the first file depends on five that have not been ported.
- It is broken by a reference that is the whole app, because then the reference is the migration and there is nothing to compare against.
- It is not broken by a reference of one page, one route or one module, provided it exercises the parts of the target state the migration depends on.
- It is not broken by a migration that finishes with a batch step, such as deleting the old dependency, provided that step comes after every file is ported and verified.
- It is not broken by a file that has no verification possible beyond its own type check, provided the record says that is all it has.
- It is not broken by a reference that is deleted once the port is finished, provided the port's last file was verified against it and the migration document says the date.

The unit is the file, and the record is per file. That is the whole rule: the granularity is what makes a failure local, and a local failure is the difference between a bad ten minutes and a bad week.

## 2. Why it exists

The rule comes from a Japanese practitioner's writeup of a paid job: modernizing a create-react-app project to Vite, in public, with the method spelled out.

- Source: JA-2, mizchi, "create-react-app から Vite へ移行する", 16 May 2025, https://zenn.dev/mizchi/articles/irusiru-modernize-cra-to-vite. Read at the source by the research lane on 24 Dec 2026. Batch record: `intake/batches/06-chinese-japanese-korean.md`.
- His method, in his own sequence: build a reference project of the target setup, write a migration document, give every file its own command, and let the agent port one file at a time. The gloss: the reference is what the migration is compared against, and the per-file command is what makes each step reversible.
- His line, quoted from the article's own framing of the work: the migration is done file by file, with a command per file. The Japanese in the source states it as a per-file command attached to each step rather than as a plan for the whole.
- Door: instruction. The rule entered because the source states it as a method with a reason, not because something of ours broke.
- **My reading:** the dependency-first ordering in step 3, the rule about what the reference must exercise, the rollback rule in step 6, the record format, and the worked example are mine. The reference-then-port method, the migration document and the per-file command are his. The claim that a batch failure tells you the batch is broken but not which file is mine, and it is the reason the rule is written at file granularity rather than at commit granularity.

What the rule is protecting: the ability to stop. A migration without a reference has no target to compare against, and a migration without per-file verification has no point at which stopping is cheap. The rule exists so that a lane that gets it wrong loses one file, not one afternoon.

There is a second thing it protects, and it is the one that matters for how our lanes work. An agent porting files is fast and confident, and its confidence is not evidence. Per-file verification is the mechanism that converts confidence into a checked claim, one file at a time, at a cost of seconds per file. The alternative is the shape 7.24 exists for: an agent that fixes blind, three things break, and nobody can say which change did it.

## 3. The steps

1. **Write down what the target state is, in one page, before any file is touched.** Not a plan of work: a description of the destination. Which framework, which build tool, which module system, which test runner, which file extensions, which import style, which output directory. The page is short and it is the thing every ported file is checked against. A migration whose target is described only in a chat message is a migration with a moving target, because the description will change and nothing will record that it did.
2. **Build the reference in a separate directory, and make it work.** One route, one module, or one component that exercises the parts the migration depends on: the import style, the build tool's config, the test runner, the asset pipeline, and whatever the project's framework does that is not standard. The reference is small on purpose. Its job is to be a thing that works which the real tree is compared to, and its size is the only thing keeping it from becoming the migration.
   - *What the reference must exercise, at minimum:* one import across directories; one asset that goes through the pipeline; one test that runs and passes; one build that produces the output directory; one runtime behaviour that is the reason the framework was chosen.
   - *What the reference does not need:* every page, every component, the real content, or the real data. A reference that has grown to the real app is a rewrite with a different name.
3. **Write the migration document, and in it the port order.** The document has four parts: the target state page from step 1; the reference's location and how to run it; the per-file record table (file, verify command, result, date); and the order. The order is dependency-first: leaf modules before the modules that import them, shared components before pages, config before code that reads the config. Alphabetical order is the default failure, because the first file alphabetically is usually a page that imports five modules that do not exist yet in the target state.
4. **Write each file's verify command before porting it.** Not after. The command is what makes the port a step rather than a hope, and writing it first is what stops a lane from porting a file whose correctness it cannot state. The commands are usually a small set, applied per file:
   - a type check or a lint pass scoped to the file, which catches the mechanical half;
   - the unit test that covers the file, if one exists;
   - an import-graph check, which catches the file importing something the target state does not have;
   - for a file whose behaviour is visible, a screenshot of the route that renders it, with the route named and the date.
   A file whose verification is genuinely only the type check is allowed; a file with no verification and no statement of why is not.
5. **Port one file, run its command, record the result, then port the next.** The record row is: file, command, exit code, one line of output, date. A row that says "ok" without the command is a row a second person cannot reproduce, which is the same as no row.
6. **Keep the tree runnable after every file.** The port is not allowed to leave the build broken while the next three files are ported, because a broken build hides the next file's failure inside the previous one's noise. If a file cannot be ported without breaking the build, it waits: the file goes back in the queue with the reason, and the reason is a line in the migration document. The old code path stays until the new one is proven, which is 4.2's backward-compatible-before-cut-over read at file scale.
7. **Roll back by reverting one file, and prove it once.** Before the port starts, take one file, port it, revert it, and confirm the tree is where it was. That single rehearsal is what makes the per-file granularity real: a lane that has never reverted a ported file does not know whether its port is reversible, and a migration whose rollback is "revert the branch" is a migration with one rollback for a hundred steps.
8. **Close with the batch step, and only then.** Delete the old dependency, remove the shim, rename the extensions, update the docs. These are the steps that cannot be done per file, and they come last, when every file is ported and verified. A batch step in the middle of a port is a batch failure with extra steps.

**The one line a lane pastes into its report.** `Port: <n> files in the order, <n> verified, <n> deferred (reasons in the doc), reference at <path> on <build>, rollback rehearsed on <file> on <date>.`

### The migration document's shape

One file, `migrations/<name>.md`, with four parts and nothing else. Its value is that a second lane can pick the port up mid-way without a conversation.

1. **The target state**, in the form of a short list of decisions: framework and version, build tool and its config file, module system, file extensions, import style, test runner and how a test is run, output directory, and the one behaviour that is not standard. Each decision carries a date, because a target state that changes without a record is a port that is chasing something.
2. **The reference**, as a path and a command: where it lives, how to run it, what it proves, and the date it last ran green. If the reference stops running, the port stops, because the comparison object is gone.
3. **The order**, as a numbered list of files or globs, dependency-first, with a one-line reason for the first five entries. The reasons are what let the next lane re-order safely if a dependency turns out to be different from the plan.
4. **The table**, one row per file: `file | command | exit | note | date`. The note is one line, and it is where the surprises go ("imported the old helper, shim needed", "test needed a fake clock"). The table is the artifact a reviewer reads instead of reading the diff twice.

What the document does not contain: a schedule, an estimate, or a list of risks. Those belong in the brief that authorised the migration. The document is the record of a port, and a record that mixes plans with results is a record nobody can check.

### A verify command per kind of file

The command has to be specific enough that it fails for the file and not for the tree. Five kinds, with the command that actually discriminates:

- **A pure module** (a function or a small library). The command is its unit test, scoped: `node --test test/<file>.test.js`. If no test exists, the port of that file is the moment to write one, and the test is the verify command; a module ported with no test has no verification at all, whatever the type check says.
- **A component or a template**. The command is a render plus an assertion on the rendered output: a snapshot that is read rather than blindly accepted, or a query for the one element the component exists to produce. A snapshot accepted without reading is a command that passes by recording the bug.
- **A config file**. The command is the tool that consumes it: `npx vite build` for a build config, `npx tsc --noEmit` for a tsconfig, the linter for a lint config. A config ported without running its consumer is a file that looks right and does nothing, which is the specific failure mode of config files.
- **An asset or a stylesheet**. The command is a build that references it plus a check that the output contains it, and for a stylesheet a visual check of one route with the route named. A CSS port whose only evidence is the file existing is a port with no evidence.
- **A test file**. The command is the test runner on that file, and the expectation is that it fails before the corresponding source file is ported and passes after. A ported test that passes both before and after is testing the old code.

Two rules about the command itself. It runs on the ported file and fails when that file is wrong, which is what the "watch it fail" rehearsal in section 4 proves. And it is short enough to paste, because a command nobody can retype is a command nobody re-runs.

### What the per-file record looks like after ten files

Ten rows, and the shape that tells a reviewer the port is healthy:

```
src/lib/date.js      | node --test test/date.test.js | 0 | test added in this port | 24 Dec
src/lib/api.js       | node --test test/api.test.js  | 0 | shim for old fetch import | 24 Dec
src/ui/card.js       | snapshot read, route /en/app/x/ | 0 | h2 inside shell | 24 Dec
src/ui/toolbar.js    | playwright /en/app/x/ click  | 0 | div action -> button | 24 Dec
vite.config.js       | npx vite build                | 0 | alias for src/ | 24 Dec
```

The three properties a reviewer looks for: every row has a command that could fail; the notes carry the surprises rather than the routine; and the dates are all the same day, which means the port is moving rather than stalled. A record where the notes are all empty is a record where nothing was learned, and a record where the dates span a week with four rows is a port that stopped without saying so.

### Porting a file that has no test

Most of a real tree has no test on the file being ported, and the rule does not pretend otherwise. Three honest options, in order:

1. **Write the test as part of the port.** The port is the moment the file's behaviour is understood well enough to state it, and a test written then is the verify command and the regression guard at once. This is the preferred option and it is why ports are a good time to raise coverage, which is 7.23's floor.
2. **Verify by comparison with the reference.** If the file's behaviour is visible, run the old route and the new route side by side and compare the rendered output. The comparison is the artifact, and it is a screenshot with both routes named, not a memory of how the page looked.
3. **Verify by type check and an import-graph check, and say so.** This is the floor: the file compiles and imports only things the target state has. A file verified this way is marked in the table as `typecheck only`, so a reviewer knows which files have real evidence and which have the floor.

What is not an option is porting a file and writing "ok" with no command, because that row is indistinguishable from a row that was never run.

### The reference's checklist

The reference is done when five things are true, and they are written in the migration document beside its path: it builds with the target tool's own command; one import crosses a directory boundary; one asset goes through the pipeline; one test runs and passes; and one behaviour that is the reason the framework was chosen works. Five lines, each with the command that shows it. A reference that is done in the lane's judgement but has no five lines is a reference that will be discovered to be incomplete on file forty.

### When the port stalls

A port stalls in three ways, and each has one response.

- **A file that cannot be ported without breaking the build.** Defer it: put it back in the queue with the reason, keep the old path alive, and continue with files that do not depend on it. A port that stops entirely because one file is hard is a port that will be restarted from scratch in a month.
- **The reference turns out to be wrong.** Stop the port, fix the reference, re-run the files already ported against the corrected reference. This is the one case where re-verifying finished work is right: the comparison object changed, so the earlier verdicts are void.
- **The target state moves.** Someone decides the destination is different. Record the change with its date in the migration document, and decide explicitly whether the ported files are re-ported or whether the difference is absorbed later. A target that moves silently is a port that will be judged against a destination nobody wrote down.

## 4. The check

- **What to measure:** three numbers. Files ported. Files with a verify command and a recorded result. Files ported without either. The last must be zero.
- **Where the numbers come from:** the migration document's table, the diff against the base commit, and the CI log. The table is checked against the diff rather than trusted: every file in the diff that is part of the migration must have a row, and every row must point at a command whose output exists.
- **What passing looks like:** the reference exists at a path the document names and runs; the port order is dependency-first and the document says why; every ported file has a command, an exit code and a date; the tree builds after every row; the rollback was rehearsed on one file and recorded.
- **What failing looks like:** a diff touching twelve files and a table with four rows; a verify command that is `npm test` for every file, which verifies the tree and not the file; a reference that does not exist yet because "we will build it as we go"; a port order that starts at `src/App.tsx` because it is first alphabetically; a row whose result is "ok" with no command.
- **Watch it fail first:** take the reference, break it on purpose in the way the migration is most likely to break - a wrong import path, a missing extension, a config that no longer resolves - and confirm that the per-file command for the file that depends on it fails. Then fix it and confirm the command passes. A per-file command that passes while the reference is broken is a command that measures the tree's mood rather than the file.
- **The second half:** pick the file the lane ported last and ask a person who did not port it to run its command and read the result. If they cannot, the record is a diary and not a verification.

## 5. The failure it prevents

- **The failure:** a migration that is 80 per cent done, does not build, and cannot be finished or abandoned, because nobody knows which of two hundred edits broke which behaviour.
- **The evidence:** the source's method is the evidence that this failure is common enough to have a discipline named for it. The source's own framing is that the migration is done file by file with a command per file, which is a method written by someone who has done the other kind.
- **What it cost:** in the general case, a rewrite. In the specific case the rule is written for our tree, the cost would be a site that cannot deploy while the port is half finished, which is a worse outcome than not migrating.
- **Our own near-miss, which is the honest evidence we have:** on 24 Dec 2026 this repository's own files were being written by more than one lane at once, and one lane's edits and another's were separated only by the discipline of committing and reporting rather than by a per-file check. Nothing was lost, and the reason nothing was lost is that the work was small enough to compare by hand. At a hundred files it would not have been, which is the boundary this rule draws.

Three shapes of the same failure, worth recognising:

1. **The framework upgrade that stops at 80 per cent.** Every file imports the new API except six, and those six fail at runtime in a way that looks like a data problem.
2. **The bulk rename.** A rename across the tree, one commit, one test run at the end, and a failure that names a file which was correct before the rename.
3. **The agent-driven conversion.** A lane asked to convert a directory, which does it in one pass because it can, and reports success because the type check passed on the parts it happened to check.
4. **The shim that stays forever.** The port finishes, the old path keeps working through a shim nobody deletes, and two years later the tree is two trees with a bridge between them. This is the failure the batch step at the end of the steps exists to prevent, and it is the one nobody notices because nothing is broken.

All three are one failure: no reference, no granularity, no per-file evidence.

## 6. When it does not apply

- **A change to one file.** The rule is about many files; a single-file change has its verification in the commit that makes it. Do not build a reference to change one file.
- **A change that is entirely mechanical and reversible by one command**, such as formatting, a lockfile refresh, or a dependency bump with no API change - because the whole change is its own rollback; run the command that reverses it once to prove it works, then proceed.
- **A port of fewer than five files** - because the granularity the rule buys is the ability to stop cheaply, and five files is already a size a person can compare by eye; still write the verify command for each, since the record is what makes the port reviewable, and skip only the reference project.
- **A throwaway prototype** that will not be kept - because a reference exists to be compared to a real tree, and a prototype has no real tree; do not confuse the two, and delete the prototype.
- **A migration whose target is not knowable in advance**, such as an exploratory change where the destination is discovered by trying - because the rule needs a target; the substitute is a time box with a written stopping point, and the work is a spike rather than a migration.
- **Never** is the answer for "the port is small enough to do in one pass". That sentence is the first line of the 80-per-cent story, and it is always true at the start.
- **When the rule seems impossible**, the substitute is to shrink the reference until it is possible: one module, one route, one import. A reference of one file that works beats no reference and a plan.

## 7. Worked example, from our own site

**The live instance, measured 24 Dec 2026.** This repository is itself a port, and it is the honest example because its count is visible. The merged playbook is a single file with 82 rule entries. The target state is one skill file per rule, written to `template/SKILL.md`. The reference implementation was the first three skills: 5.5 (mechanical, site), 7.1 (behaviour, agents) and 6.4 (judgment, with a paid boundary), each written in full against the template and each checked against the template's own four-step self-check.

- Files ported: 6 of 66 numbered rules as of this writing (5.5, 6.4, 7.1, 7.20, 5.12, and this file), plus the two guides which are not rule skills.
- The reference existed before the port: 5.5 was written first, then 7.1 and 6.4, and the template's self-check was applied to each. The template's length rule came from that: three skills in, it was clear that a mechanical rule carries the floor easily and a one-decision rule does not, which is a finding the reference produced and a plan could not have.
- The per-file verify command, in this case, is the template's self-check: read section 1 aloud and ask whether a stranger could call a diff a violation; run section 4's check and see it fail on the unfixed thing and pass on the fixed one; count the words and find the missing case rather than padding; check every claim against its artifact. Every skill written so far carries the result of that check in its own provenance section.
- What the port has already taught, which is the argument for the rule: 6.4 came out at 5,001 words and 5.5 at 5,374, while a one-decision rule would have needed padding to reach the floor. That discovery came from the reference, and a lane that had started with 29 skills at once would have found it 29 times.

**The forward instance, with its numbers, and this is the one that matters.** The site's CSP fix is a migration of exactly the shape this rule is written for. The live policy allows `'unsafe-inline'` in `script-src`, and the reason it is still there is a count: 212 of the 251 remaining inline blocks belong to one app, piskel. So the migration is: build a reference of the target state on one app - a nonce or a hash, generated at build, applied to that app's inline blocks - and confirm the app runs with `'unsafe-inline'` removed for its route only. Then port the apps one at a time, each with its own verify command: the app loads, its main interaction works, its console is clean, and the CSP header for that route no longer needs the exemption. Only when every app is ported does the policy itself change, and that is the batch step at the end.

**What a lane should have done differently, and what to do next time.** The CSP fix has been carried in this repository for a day as a decision to be costed, with the piskel count attached and no reference built. The next step is not to start editing app files: it is to build the reference on one app and see whether the target state survives that app's own build. That is a two-hour job that decides whether the other 211 blocks are a port or a rewrite, and doing it first is the whole rule.

**And the reference should test the cheapest route first, which is not the refactor.** Three routes remove `'unsafe-inline'` on a static site, and the reference's job is to find out which one piskel survives:

1. **Build-time hashes.** Compute the sha256 of each inline block at build and list them in `script-src`. No app code changes at all, which makes it the cheapest route by a wide margin. Two costs to measure in the reference: the header's size, which is arithmetic and not a guess (212 hashes at roughly 54 characters each is about 11 KB for that route's header), and the catch that hashes cannot allow inline *event handlers* (`onclick="..."`), only inline `<script>` elements, so a grep of piskel's build output decides whether this route is available at all.
2. **A nonce, injected per response.** Possible on Cloudflare Pages through a function in `_middleware`, at the cost of making the page dynamic and of a nonce that must reach every inline block.
3. **The refactor.** Move the inline blocks to files or to a bundled entry. The most work and the most durable, and the only one of the three that also removes the maintenance of a hash list.

The reference is one app, one route, one of these three, and a written verdict. Building it on piskel rather than on one of the ten small apps is deliberate: piskel is 84 per cent of the problem, so the route that survives piskel is the route for the site, and the route that does not survive piskel is not worth testing on the other ten. The same reading applies to the apps behind piskel's 212 blocks: each one is a file's worth of work, and each gets its own verify command - the app loads, its main interaction works, its console is clean - before the next one starts.

## 8. Provenance

- **Source:** JA-2, mizchi, "create-react-app から Vite へ移行する", 16 May 2025, https://zenn.dev/mizchi/articles/irusiru-modernize-cra-to-vite. Read at the source by the research lane on 24 Dec 2026; batch record `intake/batches/06-chinese-japanese-korean.md`, decision record `intake/batch-ledger.md` (7.22). No reel.
- **Transcript status:** not applicable; the source is a written article in Japanese, read at the source. The method is summarised from his article and the per-file command is his term, not a machine transcript.
- **What is mine:** the dependency-first ordering, the minimum list of what the reference must exercise, the rollback rehearsal in step 7, the keep-the-tree-runnable rule in step 6, the record's required fields, the two numbers the check measures, the three failure shapes in section 5, and both worked examples, which are ours and measured.
- **What is his:** the reference project, the migration document, the per-file command, and the decision to port one file at a time. The rule's sentence is his method stated as a condition.
- **Where the claim was checked:** the article was read at its source on 24 Dec 2026 and its method is as summarised; the paid nature of the job is stated in the article's own framing. Our own counts in section 7 (6 of 66, 212 of 251) come from this repository's index and from the site lane's CSP measurement, both dated 24 Dec 2026.
- **What this file does not have:** a completed migration of our own. The instance in section 7 is at six files of sixty-six, and the CSP port has a reference still to be built. The status line says so, and a reader should treat the rule as proven by its source and by the shape of our live instance rather than by a finished port.
