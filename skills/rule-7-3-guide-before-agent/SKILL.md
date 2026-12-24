---
name: rule-7-3-guide-before-agent
description: "Rule 7.3 of the Warsha playbook: write the guide before you build the agent, and do not let the agent stand in for it. Use before building any automation, when someone proposes an agent to replace a procedure, when a procedure lives only in someone's head, and when a lane is about to automate a job nobody has written down. Carries the order, the test for whether a guide exists, the three guides this repository has, and what an agent must cite."
primary-agent-roles: [task_agent]
---

# Rule 7.3: write the guide before you build the agent

**Scope:** [agents]
**Door:** instruction - the playbook's own line, arrived at from the agent work rather than from a reel, and confirmed by the three guides this repository already runs on.
**Status:** **owed** on its own artifact, and honest about which half is proven. The three guides exist (`guides/security-checklist.md`, `guides/two-builders.md`, `guides/dashboard-audit.md`) and each was written from a procedure before any automation of it, so the "guide first" half has three instances. The half that is owed is the second: **no agent in this repository has been built from a guide in a way that can be shown** - the lanes here are task agents given briefs, not agents built on a written procedure - so the rule's own claim, that a guide is what an agent is built from, has no artifact yet. Section 8 names what would produce one.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**No agent is built for a job whose procedure has not been written down as a guide a person could follow without the agent.** Concretely: before any automation, the procedure exists as steps with inputs, outputs, a check and the exceptions; the agent is built from that text rather than from the builder's memory of it; and the guide stays, as the thing the agent is measured against and the thing a person uses when the agent is wrong.

The rule as a list of what it forbids:

- It is **broken** by an agent built on a procedure that exists only in the builder's head, because the first person to debug it has no specification and the first person to inherit it has no training.
- It is **broken** by a guide that is a description of what the agent does ("the agent reads the page and decides") rather than a procedure a person could follow.
- It is **broken** by a guide written after the agent, from the agent's own behaviour, because it will document the agent's bugs as the procedure.
- It is **broken** by an agent that stands in for the guide: the team stops writing it down because "the agent knows", and the knowledge becomes unauditable.
- It is **broken** by a guide with no check, because then neither the person nor the agent can tell whether the job was done.
- It is **not broken** by an agent that does the job faster than the guide, because the guide's purpose is not to be the fastest path; it is to be the path that can be inspected, taught and replaced.
- It is **not broken** by a short guide. Three steps and a check is a guide; a page of intent is not.

The one-line form: **guide <path>, steps <n>, check <what passing is>, written <before the agent>, agent <built from it | none yet>**.

## 2. Why it exists

An agent is a procedure with the person removed. That is the whole of what it is: a sequence of decisions and actions, encoded. If the procedure was never written down, the agent encodes the builder's memory of it - and memory is selective in a specific way, keeping the steps that were interesting and dropping the ones that were routine, which are usually the ones that fail.

The second reason is the one that bites teams rather than builders: once the agent exists, the pressure to write the guide disappears. "It is automated" becomes the answer to "how does this work", and the knowledge moves into a system nobody can read. Then the agent breaks, and the team discovers it has neither a procedure nor the ability to reconstruct one, because the person who knew it has moved on and the agent's code is a worse specification than a page of prose.

- **Door:** the playbook's own line, from the agent work. It is confirmed by the three guides in this repository, each written from a procedure that existed before any automation: the security checklist, the two-builders comparison, and the dashboard audit.
- **My reading:** the "description of the agent is not a guide" test, the three questions in section 4, and the record in section 15 are mine. The line is the playbook's.

## 3. The steps

1. **Write the procedure as a person would do it, in the order they do it.** Not the ideal order, the actual one. If a step is "open the dashboard and look at the number", write that, because the agent will have to do the equivalent and the guide is where the equivalent gets decided.
2. **Give every step an input and an output.** "Check the headers" has neither. "Fetch `https://<origin>` with `curl -sI` and read `X-Frame-Options` and `Content-Security-Policy`" has both, and it is the version an agent can be built from.
3. **Write the check before the agent exists.** The guide's acceptance is the same four fields 7.2 requires: what, with what instrument, passing, failing. A guide without one cannot be followed by a person or verified in an agent.
4. **Write the exceptions.** The cases where the procedure does not apply, and what to do instead. These are the parts that live in a person's head and never reach a document, and they are the parts an agent gets wrong first.
5. **Test the guide on a person who has not done the job.** Give it to someone who has never done it and watch where they stop. Every stop is a missing step or an unstated assumption, and it is cheaper to find now than after the agent encodes it.
6. **Build the agent from the guide, citing it step by step.** Each action in the agent should be traceable to a numbered step. An action with no step behind it is a decision the agent made that nobody specified.
7. **Keep the guide after the agent exists.** It is the specification, the training material and the fallback. The agent's code is none of those things, because code says what happens and the guide says what should.
8. **Revise the guide when the agent is wrong**, and then the agent. A fix applied only to the agent leaves the guide describing a procedure that no longer exists, and the next agent built from it inherits the bug.

**No gate: this rule governs the order of two pieces of work.** The nearest thing to a gate is a repository rule that an agent's directory must contain a link to its guide, and it is not written.

## 4. The check

- **What to measure:** whether the guide existed before the agent; whether it is a procedure rather than a description; whether it has a check; whether the agent's actions cite steps.
- **Where the number comes from:** the git history of the guide against the git history of the agent, and the agent's own instructions.
- **What passing looks like:** a guide committed before the agent's first commit, with numbered steps, inputs and outputs, a check, and an exceptions list; an agent whose actions map to those steps.
- **What failing looks like:** an agent with no guide; a guide committed the same day as the agent by the same person from the agent's behaviour; a guide whose steps say "assess" or "handle" without saying how.
- **Watch it fail first:** the three questions in section 6 are the failure test, applied to any guide in this repository. The dashboard audit passes them; a paragraph saying "review the dashboard for issues" would not, and the difference is visible in one reading.

**The report line a lane pastes:**

```
7.3: guide <path> committed <date>, agent first commit <date>, steps <n>, each step has input+output <yes|no>,
check <what passing is>, exceptions <n>, agent actions citing steps <n of n>
```

## 5. The failure it prevents

- **The failure:** a job is automated, the procedure is never written, the automation becomes the only description of the job, and when it breaks nobody can say what it was supposed to do.
- **The evidence:** the three guides in this repository exist because three procedures were written down before they were automated or handed on - the security checklist (a pass over headers, fields and permissions), the two-builders comparison (a sequence for a build that held), and the dashboard audit (five passes over one screen). Each is a procedure a person can follow, and each is what a lane is given instead of a paragraph of intent.
- **What it cost:** nothing measured, because the repository has not built an agent from a guide yet. The cost is prospective and it is the specific cost of the alternative: a lane given "audit the dashboard" produces a different audit every time, and nobody can compare two of them.

## 6. When it does not apply

- **A one-off task** - because a procedure for something done once is a document nobody reads twice; the brief with its acceptance check is enough.
- **A job that is genuinely new every time** - because there is no procedure to write; the right artifact is a record of what was done, which becomes the guide after the third time.
- **An emergency fix** - because acting first is correct; the guide is written in the incident record and becomes the rule afterwards.
- **A task whose whole content is a judgement** - "pick the better of these two designs" - because a procedure cannot contain the judgement; the guide then covers the inputs to the judgement and the record of it, not the judgement itself.
- **Never** is the answer for a job that will be done more than twice, or by more than one person, or by an agent. Those three conditions are the definition of a job that needs a guide.

## 7. Worked example, from this repository

**The three guides, and what each is:**

| Guide | The procedure it encodes | The check it carries |
| --- | --- | --- |
| `guides/security-checklist.md` | a pass over headers, fields, permissions and the two framing headers, in order | the header present, the field labelled, the query refusing a foreign id |
| `guides/two-builders.md` | eight differences between a build that held and one that collapsed, as a sequence | the build holds at each of the eight, or the difference is named |
| `guides/dashboard-audit.md` | five passes over one screen: gradient, coloured icon boxes, four identical cards, shadow on everything, filler copy with unaligned numbers | each pass's fix applied, or the screen's exception recorded |

**What they have in common, and it is the rule's shape:** each is a sequence a person follows, each names what it is looking at, and each carries the state that means done. None of them says "assess the dashboard"; the dashboard guide says which five things to look at, in order, with the fix for each.

**What the repository does not have:** an agent built from one of them, with its actions citing the steps. That is the artifact this rule is owed, and it is the next thing to build rather than the next thing to write.

## 17. How to test a guide without building the agent

The rule asks for a guide before an agent, and the guide can be tested before either exists. Four tests, each cheap:

**The stranger test.** Give the guide to someone who has not done the job, with the inputs the guide names, and watch. Where they stop is a missing step; what they ask is an unstated assumption. This is the test that finds the most and costs an hour.

**The absence test.** Remove one step and ask whether the reader would notice. If not, the step is doing nothing - or the guide is not specific enough for the omission to matter. Both are findings.

**The exception test.** Take each exception the guide names and ask whether the check would catch it if it were ignored. An exception the check cannot see is a note rather than a rule.

**The replay test.** Follow the guide on a case whose answer is known - a page whose header is missing, a dashboard whose cards are identical - and confirm the guide produces the known answer. This is the "watch it fail first" clause applied to a procedure rather than to an instrument, and it is the test that catches a guide written from memory.

**What the four tests produce:** a guide that a person can follow, that names what it needs, that fails visibly when a step is skipped, and that reproduces a known result. An agent built on that guide starts from a specification; an agent built on a memory starts from a guess.

## 18. What the guide has to contain for an agent to be built from it

Five properties, and an agent built from a guide missing any of them will have to make a decision the guide does not cover:

1. **Every step is an action with a verb**, not a state to be in. "The headers are checked" is a state; "fetch the headers and read these two" is an action.
2. **Every action names its target precisely** - the URL, the file, the field, the query. An agent cannot infer a target from a category.
3. **Every branch is written**, including the one that says "if the page has no images, record not-applicable". That branch is what stops an agent inventing work.
4. **The check is a command or a query**, so an agent can run it rather than interpret it.
5. **The exceptions are ordered by likelihood**, because an agent meeting an unlisted exception will pick the first branch that seems to apply.

**The test for an agent-ready guide:** read it as if you were going to encode each sentence. Every sentence you would have to interpret rather than encode is a gap, and the gaps are what the agent will fill with something you did not choose.

## 19. Why the order matters more as the automation grows

One agent built on a memory is a nuisance. Ten agents built on ten memories is a system whose behaviour nobody can describe, and the failure is not any single agent - it is that the ten were never written down, so they cannot be compared, deduplicated or replaced.

**The compounding effect, in order:**

- The first agent encodes a procedure and its builder's shortcuts.
- The second agent encodes a similar procedure with different shortcuts, because the builder is different or the day is different.
- The third reuses part of the first, and the shortcuts propagate without anyone deciding they should.
- By the tenth, the team has ten behaviours and no specification, and the only way to know what the system does is to run it.

**A guide per procedure is what stops the compounding**, because it gives the ten agents one text to be compared against. The comparison is where the differences become visible, and the differences are where the bugs live.

## 20. The record for this repository

Three guides, no agents built from them yet, and the honest statement of what that means: the repository has the first half of the ladder (guides and skills) and not the third (agents), so this rule's claim is confirmed by its guides and unproven for its agents.

**What would change it, in one afternoon:** take `guides/dashboard-audit.md`, which is five passes with a fix and a check for each, and build one agent whose actions cite those five passes. The guide is already specific enough - it names the passes, the sign each looks for, and the fix. The agent's five actions would map one to one, and the record in section 15 would have its three lines filled.

**Why that is worth doing before the next guide is written:** it converts the rule from a principle into a demonstration, and a demonstration is what a later lane reads when it is deciding whether to write the guide first.
## 21. Provenance

- **Source:** the playbook's own line for 7.3, confirmed by the three guides in this repository (each committed before any automation of its procedure).
- **Transcript status:** no reel for this rule; it is the playbook's practice stated as a rule.
- **What is mine:** the three questions in section 6, the "description is not a guide" test, the citation requirement, the record in section 15, and the report line.
- **Where the claim was checked:** the three guides were read against the test in section 6 on 24 Dec 2026 and all three pass it; no agent in this repository has been built from a guide, which is why the status is owed.
- **Owed:** one agent built from one guide, with each action citing a step; and a guide revised after an agent got something wrong, with both versions kept.

## 9. What a guide is, and what it is not

**A guide is a procedure a person can follow without the author present.** That is the whole test, and it has three consequences:

- It is written in the imperative, in order, with the actual steps rather than the ideal ones.
- It names its inputs and outputs at each step, so a reader knows what to have in hand and what they should be holding afterwards.
- It carries the exceptions, because the exceptions are where a reader without the author will stop.

**A guide is not:**

- **A description of a system.** "The pipeline runs three stages" describes; it does not tell a person what to do on Monday.
- **A description of an agent.** "The agent reads the page and decides what to change" is a description of a program, and it is the failure this rule names: it looks like documentation and it teaches nothing.
- **A checklist of things to consider.** "Consider accessibility" is not a step; "run the five queries in 14.5 and record the counts" is.
- **A rationale.** The reasoning belongs beside the steps, in a sentence, not instead of them.

**The test that separates them:** hand the document to someone who has never done the job and ask them to do it. If they can, it is a guide. If they come back with questions, the questions are the missing steps - and that is the cheapest way to find them.

## 10. The order, and why it cannot be reversed

Guide, then skill, then agent - the ladder 7.6 owns - and the order is not a preference. Each step down the ladder removes a person from the loop, and each removal requires the previous step to be complete:

- **A guide** is read by a person who can ask questions. It can have gaps, because the reader fills them by asking.
- **A skill** is loaded on demand by a lane that may not be able to ask. Its gaps become the lane's guesses, which is why 7.4 requires steps, examples and acceptance.
- **An agent** runs without a person in the loop. Its gaps become silent failures, which is why it is built from a skill rather than from a memory.

**The reversal that fails:** an agent built first, a guide written afterwards from the agent's behaviour. The guide then documents the agent's bugs as procedure, and the next person to follow it reproduces them faithfully. That is worse than having no guide, because it has the authority of documentation.

**The reversal that half-works and is still wrong:** a guide written first, then abandoned once the agent exists. The agent drifts, the guide stops matching, and after a year the guide is a historical document that a new team member reads and cannot reconcile with what the system does.

## 11. What an agent must cite

An agent built from a guide should be able to answer, for every action it takes, "which step is this?" Three properties follow:

- **Traceability.** Each action names its step. An action with no step is an unspecified decision, and it is the first place to look when the agent does something unexpected.
- **Revisability.** When a step changes, the actions that cite it are the ones to change. Without citations, a change to the guide requires reading the whole agent.
- **Testability.** The guide's check is the agent's acceptance test, and the citation is what connects the two. An agent whose actions do not cite steps has no acceptance test beyond "it seemed to work".

**The failure this catches:** an agent that quietly does something the guide never mentions - retries three times, picks a default, skips a step when a condition is not met. Each of those is a decision, and a decision with no step behind it is a decision nobody reviewed.

## 12. The guide's shelf life, and who owns it

A guide has an owner and a review trigger, and both are worth writing at the top:

- **The owner** is the person who answers for the procedure. Without one, the guide drifts and nobody notices.
- **The trigger** is the event that makes the guide wrong: a tool changing, a policy changing, an incident, or an agent being built from it. A guide with no trigger is reviewed when someone remembers.

**In this repository the triggers are visible in the index's change log:** every time a rule's status changes against an artifact, the guide or skill that carries it is either confirmed or revised, and the change log is the record. That is a working version of the shelf-life idea, and it is worth stating so a later lane does not invent a second one.

## 13. The objections a lane will raise

**"The procedure is obvious, it does not need writing."** Then it takes ten minutes to write, and the ten minutes is the test of whether it is obvious. Procedures that are obvious to the person who does them are exactly the ones that surprise everyone else.

**"The agent is the documentation."** Code says what happens; it does not say what should. An agent's code is a description of its bugs as well as its behaviour, and a reader cannot tell which is which.

**"We will write it after."** Then it will be written from the agent's behaviour, and it will document the behaviour rather than the procedure. The difference shows up the first time the agent is wrong.

**"Nobody reads guides."** Then they read them once, when they are new, and the once is when they matter. A guide is read at the moment of starting a job and the moment of inheriting one, and both are high-value moments.

**"The guide will go stale."** It will, and that is why it has an owner and a trigger. A stale guide with a named owner is a problem someone can fix; no guide is a problem nobody can see.

**"The agent does it better than the guide says."** Then the guide is wrong and should be revised, and the revision is the record of what was learned. An agent that is right where the guide is wrong is a finding, not an argument for dropping the guide.

## 14. The guide template

```
# <The job>, in order

**Owner:** <who answers for this>
**Trigger to review:** <the event that makes this wrong>
**Scope:** <what this covers, and what it does not>
**Acceptance:** measure <what>, with <instrument>, passing is <value>, failing is <value>

## Steps
1. **<Step name>.** Input: <what you have>. Do: <the action, with the command or the page>.
   Output: <what you should be holding>. If <exception>: <what to do instead>.
2. ...

## The check
<The same four fields as the acceptance, with the command that produces the number.>

## Worked example
<One real instance, dated, with the numbers as they came out.>

## What this does not cover
<The edges, named.>
```

**The two fields that make it a guide rather than a note:** the input and output on every step, and the exceptions. A step without them is an instruction to someone who already knows how.

## 15. The record an agent carries about its guide

When an agent is built, three lines go into its own directory:

```
GUIDE:   <path to the guide>, committed <date>
BUILT:   <date>, from the guide as of <commit>
CITES:   <n of n actions map to a numbered step>
```

**Why it matters:** the three lines make the rule checkable after the fact. A reader can see that the guide came first, which version the agent was built from, and whether every action is specified. Without them, the order is a matter of memory, and memory is what the rule exists to replace.

**And the fourth line, added when it happens:** `REVISED: <date>, guide changed at step <n> because <the agent got it wrong>, agent rebuilt`. That line is the evidence that the guide is the specification rather than a historical document.

## 16. Why an agent cannot stand in for its guide

An agent can be run; a guide can be read. Those are different capabilities and the second is the one that matters when something goes wrong at three in the morning.

- **An agent cannot explain itself to someone who does not trust it.** A guide can, because it is an argument in steps.
- **An agent cannot be audited for a step it does not take.** A guide names the steps, so a missing one is visible.
- **An agent cannot be handed to a new person as training.** A guide can, and the new person can follow it while they learn.
- **An agent cannot be reasoned about when it is wrong.** A guide can be argued with, and the argument is where the fix comes from.

**The practical consequence:** when a team says "the agent knows how", the honest question is "what does it know, written down?" If the answer is a document, the team has a guide and an agent. If the answer is the agent, the team has a single point of failure that cannot be inspected.

## 22. The sentence a team needs to hear once

**The agent is not the knowledge; the guide is.** Everything else in this file follows from that: the order, the citations, the record, the shelf life. A team that believes the agent is the knowledge will stop writing things down, and the day the agent breaks it will discover that its knowledge was a program nobody can read. A team that believes the guide is the knowledge keeps writing, and its agents become replaceable - which is the property that makes building them worth doing.

**And a corollary for this playbook:** the 28 skills in this repository are guides with acceptance checks, and every one of them is an agent waiting to be built. The order the playbook already follows - rule, then skill, then a lane - is this rule applied at the scale of a repository rather than a team.

## 23. What to do when a guide already has an agent behind it

Most teams meet this rule in the wrong order: the agent exists, the guide does not. The recovery is four steps and it is worth naming, because "you should have written the guide first" is not an instruction anyone can act on.

1. **Watch the agent do the job and write down what it does**, step by step, in the imperative - not what its code says, what it does. The code will show branches that never fire; the observation shows the procedure.
2. **Compare that record with what a person does** on the same job. The differences are the procedure's real content, and they are the parts the agent's behaviour cannot tell you.
3. **Write the guide from the comparison**, then run the four tests in section 17 against it, including the replay test on a case whose answer is known.
4. **Rebuild the agent from the guide, with citations**, and record which of its actions changed. An agent that survives the comparison unchanged has confirmed the guide; one that changes has been fixed by it.

**Why this works:** the guide is reconstructed from behaviour and corrected by a person, which is the reverse of the ideal order but produces the same artifact - a text a person can follow, that an agent can be built from, that a check can judge.

Which is why the rule is not a reproach to a team that automated first; it is the procedure for getting back to a state where the automation can be inspected.

The recovered guide is not as good as one written first, and it is far better than the agent alone, which is the choice a team actually has.

And that is the honest position for any team that has already built the thing: recover the guide, then let it govern.

A guide recovered in an afternoon is worth more than a principle applied too late, and it is the artifact this rule is owed.
