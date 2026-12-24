---
name: rule-<section>-<number>-<slug>
description: "Rule <n.n> of the Warsha playbook: <the rule in one sentence, stated so it can be broken>. Use when <the moment a lane needs it: a card ships an image, a lane reports a security fix, someone proposes a subscription>. Carries the reel it came from, the steps, the check, the failure it prevents, and a worked example from our own site."
primary-agent-roles: [task_agent]
---

# Rule <n.n>: <short name>

**Scope:** [site] | [agents] | [both] | [server] | [paid]
**Door:** incident | instruction (his, <date>) | incident, confirmed by instruction
**Status:** proven with its artifact | owed, with the artifact named and its producer named | not enforceable with what we have, with what would move it

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

<One paragraph, no hedging. It must be possible to read a diff, a page or a report and say "this breaks the rule" without asking anyone. Bad: "images should be fast". Good: "no image the visitor sees first may carry loading="lazy", and every image must be served in WebP or AVIF at no more than the width it renders at".>

<Then the same rule as a list of what it forbids, because a rule is easier to hold to when its violations are enumerable:>
- It is broken by ...
- It is broken by ...
- It is not broken by ...

## 2. Why it exists

<The reel, the date, his Arabic line, a gloss. Then what the rule is protecting, in one sentence, without repeating the rule.>

- Reel: `<code>`, <date>, <length>, <author>.
- His line: «<the Arabic, verbatim>» - <gloss>.
- Door: <incident or instruction>. <If instruction, name whose and when. If incident, name the failure in one line; the detail goes in section 5.>
- **My reading:** <anything in this file that is my inference rather than his sentence, said so here and not left to the reader to work out. If there is none, say "none of this is my reading; the rule is his sentence and the steps are the mechanical consequence of it.">

## 3. The steps

<Numbered, in the order a lane does them, each one an action with its input and its output. No "consider" or "ensure" without saying how. Every step that touches a file names the file; every step that runs a command gives the command.>

1. **<Step name>.** <What to do, exactly. What it takes in, what it produces, where the output goes.>
2. **<Step name>.** ...
3. **<Step name>.** ...

<If the rule has a build-time gate, its own subsection: what the gate reads, what it prints on failure, and the one line a lane pastes into its report. If the rule has no gate, say "no gate: this rule is held by the check in section 4 and by review.">

## 4. The check

<The number, the read-back, the fetched page, or the sample that says the job is done right. Written so a second person can run it without the first person's notes.>

- **What to measure:** ...
- **Where the number comes from:** <the command, the URL, the file>
- **What passing looks like:** <a value, a shape, a state>
- **What failing looks like:** <the exact line or value that means no>
- **Watch it fail first:** <how the check was proven to be able to fail. A check never seen failing is a check that might be measuring nothing.>

## 5. The failure it prevents

<The incident or the number, not a hypothetical. If there is no incident yet, say "no incident yet" and give the number that would be at risk.>

- **The failure:** <what goes wrong, in one line>
- **The evidence:** <the failing line, the measured value, the date it was measured, who measured it>
- **What it cost:** <time, a bad deploy, a wrong report, a card that looked done and was not>

## 6. When it does not apply

<The cases where a lane may set the rule aside, each with the reason and the substitute. If the honest answer is "never", say never, and say what a lane should do instead when the rule seems impossible: stop and report, not improvise.>

- <Case> - because <reason>; do <substitute> instead.
- <Case> - because <reason>.

## 7. Worked example, from our own site

<Measured, dated, with the numbers as they came out. Not an invented example, and not a hypothetical card. If the rule has no live instance yet, say so and use the measurement that shows there is none: that is a result too.>

**Measured <date> on <what>:** <the numbers, the commands, the finding>. <What a lane should have done differently, and what it should do the next time.>

## 8. Provenance

- **Reel:** `<code>`, <date>, <how it was watched: audio transcription plus frames, how many frames>.
- **Transcript status:** <machine transcript, checked against the caption and the on-screen text, or not>.
- **What is mine:** <the steps, the check, the worked example: named as mine, so nobody quotes them back as his>.
- **Where the reel's claim was checked:** <the vendor page, the repository, the measurement, with the date>.

---

## How this template is used

A lane writing the next rule skill copies this file, keeps the section order, and fills it. The order is not decoration: a reader who wants the rule reads section 1, a reader who wants to know whether to trust it reads section 5, and a reader executing it reads section 3 and 4.

**The length rule.** Five thousand words is the floor for a rule skill in this repository, and it is not a target to be reached by repeating. The ways a rule skill honestly reaches it:

**A rule that arrives as a product gets two lines, not one.** What we can take is the practice; what blocks the package is named beside it, with the reason. A credit that says only "credited" hides the useful half, which is why the thing is not adoptable here: React only, paid, server-side, a vendor whose data we cannot check. The practice is ours to use; the package waits for the stack that could carry it.

**The shape of the work, which is why the floor is five thousand and not two:** the first draft is the *what* - the rule, its source, the failure. The additions are the *how* - the per-case handling, the command that produces each number, the exception path, the walkthrough. A skill that stops at the first draft is a skill a lane can agree with and cannot execute, and the floor is set where the how becomes unavoidable.

- The steps carry the exceptions and the per-case handling, not one happy path.
- The check is written out per claim class, with the command that produces it.
- The failure section carries the real incident, the real numbers, and what the fix looked like.
- The worked example walks the measurement, including the parts that came out boring or wrong.
- The "when it does not apply" section is written from cases that actually came up.

The ways it dishonestly reaches it, which 7.1 would catch us doing:

- Restating the rule in different words in two sections.
- A "best practices" list that repeats the steps as imperatives.
- Examples that are plausible rather than measured.
- Explaining what a term means twice.

If a rule cannot honestly carry the floor, the skill says so in section 1, in one sentence, with the reason: "this rule is a paragraph and the paragraph is here; padding it would make it worse." The index records that, and the next person does not have to discover it.

**The self-check before a rule skill is called done**, in this order:

1. Read section 1 aloud. Could a stranger say "this breaks the rule" about a diff? If not, rewrite it.
2. Run section 4's check. It must fail on the un-fixed thing and pass on the fixed thing, and both runs go in the report.
3. Count the words. If the count is under the floor, do not pad: find the missing case, the missing command, or the missing number.
4. Check every claim in the file against its artifact. A claim with no artifact is deleted, not softened.
