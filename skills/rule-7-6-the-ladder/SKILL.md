---
name: rule-7-6-the-ladder
description: "Rule 7.6 of the Warsha playbook: the ladder is guide, then skill, then agent. Use when deciding what form a procedure should take, when someone proposes an agent for a job that has no guide, and when a team is about to automate something for the first time. Carries the three rungs, what each adds and removes, how to tell which rung a job needs, and the cost of skipping one."
primary-agent-roles: [task_agent]
---

# Rule 7.6: the ladder is guide, then skill, then agent

**Scope:** [agents]
**Door:** instruction - the playbook's own line, and the order this repository has actually followed: three guides, then 28 skills, and agents only where a lane's work needed one.
**Status:** **proven for the first two rungs, owed for the third.** The repository has three guides and 28 skills, each built on the rung below it, and that is the ladder's first two steps with artifacts. The third rung - an agent built from a skill and run without a person in the loop - does not exist here in a form that can be shown, so the rule's last step is owed. Section 8 names what would close it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A procedure climbs the ladder one rung at a time: a guide a person follows, then a skill a lane loads, then an agent that runs without a person.** No rung is skipped, because each one removes something the one below it supplied - the reader's ability to ask, then the person's ability to judge - and a rung built on an incomplete one inherits the gap silently.

The rule as a list of what it forbids:

- It is **broken** by an agent built for a job that has no guide, because the agent encodes a procedure that was never written and nobody can audit what it does.
- It is **broken** by a skill written before the guide exists, because the skill's trigger and check are guesses until the procedure is known.
- It is **broken** by an agent built from a skill that has no acceptance, because the agent then has nothing to be judged by and every run needs a person anyway.
- It is **broken** by a guide that is never turned into a skill when it is used repeatedly, because the guide's steps are then re-derived every time by whoever is doing the job.
- It is **not broken** by stopping at a rung. Most procedures should stop at a guide; some at a skill; very few need an agent.
- It is **not broken** by an agent that a person reviews afterwards, provided the acceptance is the skill's and the review is a check rather than a read.

The one-line form: **job <name>, rung <guide | skill | agent>, the rung below exists <yes | n/a>, the acceptance came from <the rung below>, reviewed <by whom>**.

## 2. Why it exists

The ladder is a way of asking "what form does this procedure need?" and the answer is almost always lower than the person asking expects.

Each rung removes a person, and each removal is a real gain: a guide is followed slowly and inconsistently; a skill is loaded and executed the same way every time; an agent runs without being asked. But each removal also removes a way of catching a gap - a person reading a guide notices something missing and asks; a lane following a skill guesses; an agent running alone fails silently - which is why the rungs cannot be climbed out of order.

**The economics are the argument:** a guide costs an hour, a skill costs a day, an agent costs a week and then maintenance forever. A team that builds an agent for a job that needed a guide has spent eight times the effort and created a system that cannot be inspected, on a procedure nobody wrote down.

- **Door:** the playbook's own line, confirmed by the order this repository followed.
- **My reading:** what each rung adds and removes, the "which rung does this job need" questions in section 13, and the record in section 17 are mine. The ladder is the playbook's.

## 3. The steps

1. **Write the guide first.** The procedure, in order, with inputs, outputs, exceptions and an acceptance - per 7.3 and 7.4.
2. **Use the guide at least twice.** A procedure followed once has not been tested; the second use is where the gaps appear, and the gaps are what the skill has to close.
3. **Decide whether it needs to be a skill.** The question is frequency and audience: is this procedure needed often enough that re-reading the guide is a cost, and by more than one lane? If yes, write the skill - the same three parts, with a trigger and a provenance.
4. **Use the skill, and record where it was guessed.** Every place a lane had to interpret rather than execute is a place the guide is incomplete; fix it at the lower rung and re-copy.
5. **Decide whether it needs an agent.** The question is whether the work can run without a person in the loop and be judged by the acceptance alone. If the acceptance needs a judgement, the rung is the skill.
6. **Build the agent from the skill, citing its steps**, and keep the skill as the specification and the fallback.
7. **Record the rung in the artifact**, so a later reader knows what form the procedure takes and what it is measured against.
8. **Revisit the rung when the job changes.** A job that becomes rarer goes back down; a job that becomes routine goes up. The ladder is not a one-way promotion.

**No gate: this rule governs which form a procedure takes.** The nearest thing to a gate is a repository rule that an agent's directory must link to the skill it was built from, and it is not written.

## 4. The check

- **What to measure:** whether the rung below exists; whether the acceptance came from it; whether the form matches the job's frequency and audience.
- **Where the number comes from:** the artifacts - the guide's file, the skill's file, the agent's directory with its citations.
- **What passing looks like:** a guide that predates the skill, a skill that predates the agent, an agent whose actions cite the skill's steps, and an acceptance that came from the rung below.
- **What failing looks like:** an agent with no skill; a skill whose trigger was invented because the procedure was never written; a guide that is re-derived every week because it was never turned into a skill.
- **Watch it fail first:** this repository is the demonstration of the first two rungs and the absence of the third. Three guides exist, 28 skills were built from them and from the rules, and no agent has been built from a skill with citations - which is why the status is owed and not proven.

**The report line a lane pastes:**

```
7.6: job <name>, rung <guide|skill|agent>, rung below <path, date>, acceptance from <the rung below>,
agent cites steps <n of n>, reviewed by <person or check>, <date>
```

## 5. The failure it prevents

- **The failure:** an agent is built for a job nobody wrote down, it runs, it is believed, and the day it is wrong there is no procedure to check it against and no guide to fall back on.
- **The evidence:** the two rungs below have artifacts here (three guides, 28 skills) and the third does not; the pattern in the industry is the reverse - agents built first, guides written afterwards from the agent's behaviour, which documents the agent's bugs as procedure.
- **What it cost:** nothing measured, because this repository has not made the mistake. The cost is prospective: an agent built on an unwritten procedure is a system whose behaviour nobody can describe, and describing it is the first thing anyone will need when it fails.

## 6. When it does not apply

- **A one-off job** - because there is no second use to justify a rung; the brief with its acceptance is enough.
- **A job whose whole content is judgement** - because an agent cannot hold a judgement, and the ladder stops at a skill with a person in the loop.
- **A job that changes shape every time** - because there is no stable procedure to climb; the record of each instance is the artifact until a pattern emerges.
- **Never** is the answer for a job that will run unattended. Those need the top rung, and the top rung needs the two below it.

## 7. Worked example, from this repository

**The ladder as it actually happened here, with the artifacts:**

| Rung | Artifact | What it is |
| --- | --- | --- |
| Guide | `guides/security-checklist.md` | a pass over headers, fields and permissions, in order, with a check |
| Guide | `guides/two-builders.md` | eight differences between a build that held and one that collapsed, as a sequence |
| Guide | `guides/dashboard-audit.md` | five passes over one screen, each with its fix and its check |
| Skill | 28 skills in `skills/` | the same three parts, a trigger in the description, a provenance section, an index row |
| Agent | **none built from a skill** | the third rung is owed |

**What the ladder produced:** the guides made the procedures explicit; the skills made them loadable at the moment they are needed; and the index made them findable. Each rung was built on the one below, and the two rungs that exist are checkable against each other - a skill's steps can be read against the guide it came from.

**What is missing, and it is one afternoon:** take `guides/dashboard-audit.md`, which has five passes with a fix and a check for each, and build one agent whose five actions cite those five passes. That would fill the third rung with an artifact, and the rule would move from "proven for two rungs" to proven.

## 18. How a guide becomes a skill, concretely

The climb from the first rung to the second is the one this repository has done 28 times, and it has a shape worth writing down because it is the step most teams skip.

**Start from the guide's steps.** They are already in order with inputs and outputs, so the work is not writing the procedure again - it is adding what a lane needs that a person did not.

**Add the trigger.** The guide is handed over; the skill has to be found. The trigger comes from asking when the guide was last used, and what the person was doing at the time. "When a card ships an image" is a moment taken from the job, not invented.

**Add the example.** The guide's example may be a paragraph; the skill's has to be a real instance with numbers, because a lane cannot fill in a shape it has never seen. In this repository that meant going and measuring - the 5,865, the 246, the 328 to 376 ms - and putting the numbers in.

**Add the acceptance as four fields.** The guide's check may be a sentence; the skill's needs what, instrument, passing and failing, because a lane has to run it rather than understand it.

**Add the provenance.** A guide handed to a colleague does not need to say whose opinion each sentence is; a skill quoted back by a lane does. This is the one part a guide has no equivalent of.

**Add the boundaries.** Which other skills touch the subject, which part each owns, and which wins when they disagree - the section 11 rule of 7.5.

**What the climb costs:** about a day per skill in this repository, most of it the example (going and measuring) and the provenance (finding where each claim was checked). What it buys: the procedure can be loaded at the moment it is needed, by a lane that cannot ask, and judged by a check it can run.

## 19. What an agent actually costs to keep

The third rung is described in most writing as a build, and it is really a subscription. Four costs, none of them in the build estimate:

- **The maintenance of the guide and the skill underneath it.** When the procedure changes, both change, and the agent is rebuilt. An agent whose guide has stopped matching is an agent whose acceptance no longer means anything.
- **The monitoring.** An agent that runs unattended needs something to notice when it stops, and something to notice when it produces a wrong result silently - which is the harder case, because a stopped agent is obvious.
- **The failures nobody sees.** A guide's gap produces a question; a skill's gap produces a guess a person may catch; an agent's gap produces a result that looks like every other result. The cost of that is the cost of the checks that have to exist around it.
- **The replacement cost.** An agent built from a memory cannot be replaced, only rewritten. An agent built from a skill can be rebuilt in a day, which is the property that makes the ladder worth climbing in the first place.

**The arithmetic a team should do before the third rung:** the job's frequency times the time it takes, against the build plus the four costs above. For a weekly job that takes an hour, the agent is justified at about a year; for a quarterly job, it never is.

## 20. Three cases from this repository, at three rungs

**The security checklist, at the guide rung.** `guides/security-checklist.md` is a pass over headers, fields and permissions, in order, with a check. It is followed by a person who can look at a scan and decide. It has not been turned into a skill, and the reason is that the scan's output needs reading rather than executing - the judgement is the job. **The rung is correct, and the rule says so rather than pushing it up.**

**The dashboard audit, at the guide rung, one step from a skill.** Five passes over one screen, each with a sign, a fix and a check. It could be a skill - the passes are mechanical enough - and it has not been written as one because no lane has needed it yet. **The candidate for the third rung**, if a dashboard audit ever becomes routine.

**The rules, at the skill rung.** The 28 skills are the repository's own climb from the index's lines to loadable procedures, and they are the demonstration that the second rung works: each carries a trigger, three parts, a provenance and an index row, and each was built from material that existed before it.

**What the three cases show:** the ladder is not a queue in which everything moves up. Most things stay where they are, one thing is one step from moving, and one thing has moved 28 times. That distribution is what a working ladder looks like.

## 21. The rung a repository is on, and why it matters

A repository, like a procedure, has a rung. This one is at the skill rung: it has guides, it has skills, and it has no agents. That matters for three reasons a lane should know:

- **What it can promise:** procedures that a lane can load and execute, with checks a lane can run. That is a strong promise and it is the one the skills keep.
- **What it cannot promise:** procedures that run without being asked. Nothing here does that, and a report that implies otherwise is overclaiming.
- **What it is ready for:** one agent, built from one skill, with its actions citing the steps. The repository is at the point where the third rung is a decision rather than a project.

**The honest sentence for the index:** "this repository is at the skill rung; the ladder's third rung is owed one artifact." A reader who knows the ladder can place the repository in one line, which is the same service the index provides for the rules.

## 22. The objections about the ladder itself

**"This is just a maturity model."** It is a decision procedure: four questions that set the form of a procedure. A maturity model tells a team where it should be; this tells a procedure what it should be, which is a smaller and more useful question.

**"We are not ready for agents, so the ladder does not apply."** Then the ladder has done its job: it has told you that the rung you are on is the right one, and that is an answer.

**"The rungs are not really separate."** In practice a skill contains a guide and an agent contains a skill, which is why the rule is about which one *governs* rather than which one exists. The governing artifact is the one a lane is judged against, and it is always the lowest rung that is complete.

**"Who decides the rung?"** The owner of the job, with the four questions in section 13 in front of them. A lane can recommend; the decision is about how much a mistake costs, and that is the owner's to make.

## 23. The one artifact the third rung needs here

If this repository builds one agent, it should be built to prove the ladder rather than to save time: from `guides/dashboard-audit.md`, with five actions citing five passes, an acceptance taken from the guide's checks, a record in its own directory naming the guide and the date it was built from, and a run against the live site with the output kept.

**What that artifact would prove:** that a guide here can become a skill and a skill can become an agent without losing the acceptance - which is the whole claim of the ladder, and the only claim in this file that is currently owed.
## 24. Provenance

- **Source:** the playbook's own line for 7.6, confirmed by the order this repository followed (guides, then skills, then no agents yet).
- **Transcript status:** no reel for this rule; it is the playbook's practice stated as a rule.
- **What is mine:** the economics in section 2, what each rung adds and removes, the "which rung does this job need" questions, the record in section 17, and the report line.
- **Where the claim was checked:** the first two rungs, against the three guides and 28 skills in this repository on 24 Dec 2026; the third rung, nowhere.
- **Owed:** one agent built from one skill with its actions citing the steps, and a recorded case of a job that climbed a rung and one that went back down.

## 9. The three rungs, defined by what they assume

The rungs are easiest to tell apart by what each one assumes about its reader.

**A guide assumes a person who can ask.** It can have gaps, because the reader fills them by asking the author or by working it out. Its acceptance can be a paragraph, because the reader will check it with someone.

**A skill assumes a lane that cannot ask.** Every gap becomes a guess, so the skill carries the example and the acceptance in full, and its description has to say when to load it, because nobody will hand it over at the right moment.

**An agent assumes nobody at all.** There is no reader to notice a gap, so the procedure has to be complete, the acceptance has to be runnable, and the exceptions have to be enumerated - because the agent will meet them and choose something.

**The test that follows:** if the procedure has a gap a person would fill by asking, the rung is the guide. If the gaps are closed but the acceptance needs a judgement, the rung is the skill. If both are closed, the agent is possible - and still not necessarily worth it.

## 10. What each rung adds, and what it removes

| Rung | Adds | Removes |
| --- | --- | --- |
| Guide | a procedure that can be taught, audited and handed on | the author's tacit knowledge, which was faster |
| Skill | a trigger, a provenance, a check that a lane can run | the reader who would have asked |
| Agent | execution without being asked | the person who would have noticed |

**Read the third column as the cost of each rung.** The guide loses speed; the skill loses the questions; the agent loses the noticing. Every incident in this playbook's agent rules is an instance of one of those three losses - a procedure that was never written (the guide's loss), a lane that guessed at a gap (the skill's), an agent that did something nobody reviewed (the agent's).

**And the fourth column that is not in the table:** what each rung keeps. The guide keeps the reasoning; the skill keeps the check; the agent keeps the record. A rung that drops its predecessor's keep is a rung built on nothing.

## 11. The cost of skipping a rung

Skipping is common and it is expensive in a specific way: the cost arrives later and lands on someone who did not make the decision.

- **Agent without a skill:** the acceptance is invented by the builder, so every run needs a person to judge it. The agent does the work and the person does the job.
- **Agent without a guide:** the procedure is the builder's memory, so the agent cannot be audited and cannot be rebuilt by anyone else. When it fails, the fix is a rewrite.
- **Skill without a guide:** the trigger and the check are guesses, so the skill is loaded at the wrong moment and passes the wrong thing. It looks complete and behaves as a summary.
- **Skill without a check:** the lane stops when it feels finished, which is a different place for every lane and every task.

**The pattern:** each skip moves a decision from a place where it can be inspected to a place where it cannot. The guide's decisions are in prose a person can argue with; the skill's are in a check a lane can run; the agent's are in code nobody reads. Skipping the middle rung moves the decision from prose to code, which is the largest single jump available.

## 12. The cost of stopping too early

The ladder is not an argument for agents. Stopping at a guide is correct for most procedures, and the failure in the other direction is just as real: an agent built for a job that happens twice a year is a system to maintain for the other 363 days.

**Three signs a job should stay at a guide:**

- **It happens rarely.** Twice a year, the guide is faster than the automation and it does not break.
- **It needs a judgement at each step.** The agent would have to be told what to prefer, and the preference changes.
- **Its inputs are different every time.** The guide adapts; the agent needs a new branch.

**Three signs it has outgrown the guide:**

- **It is done weekly or more**, and the same steps are re-derived each time.
- **More than one person does it**, and they do it differently.
- **Its result is compared across instances**, which requires the same acceptance every time.

**The honest middle:** most of what this repository has is at the skill rung, and that is the right rung for a procedure that is needed at a moment but still judged by a person. The third rung is for the jobs where the judgement has been reduced to a check.

## 13. Which rung does this job need

Four questions, in order, and the first one that answers "no" sets the rung:

1. **Is the procedure written down, with steps, an example and an acceptance?** No: the rung is the guide, and writing it is the work.
2. **Is it needed often enough that re-reading the guide is a cost, by more than one lane?** No: stay at the guide.
3. **Can the acceptance be run without a judgement?** No: the rung is the skill, with a person reviewing.
4. **Can the work run without a person in the loop and still be judged by that acceptance?** No: stay at the skill. Yes: the agent is possible.

**And the fifth question that is not on the list because it is not about the job:** what happens when it is wrong? An agent that is wrong at three in the morning needs a guide to fall back on and a check to find out. If neither exists, the answer to the fifth question is "nobody knows", and that is the answer that sets the rung.

## 14. The ladder for this repository, and what comes next

The repository has three guides and 28 skills. The next rung is one agent, and the candidate is obvious: `guides/dashboard-audit.md` has five passes, each with a sign to look for, a fix and a check. That is as close to an agent-ready procedure as the repository has.

**What building it would produce:** an artifact for the third rung, a record of which steps the agent had to interpret (which is the guide's gaps), and a demonstration that the ladder works in this repository rather than only in principle.

**What it would cost:** a day, plus the maintenance of a thing that runs. Which is why it should be built only when a dashboard audit is needed often enough to justify it - and the honest answer today is that it is not. The rung is owed because the rule says the third rung needs the two below it, not because the third rung is due.

## 15. The objections a lane will raise

**"The agent is the goal, the guide is the paperwork."** Then the goal is a system nobody can inspect, and the paperwork is the thing that makes it inspectable.

**"We already have an agent, it is too late for the guide."** Then recover the guide from the agent's behaviour and correct it with a person, per 7.3's section 23. It is the second-best order and it is much better than nothing.

**"The skill and the guide say the same thing."** They do, in different forms - one for a person who can ask, one for a lane that cannot. The duplication is the point: the guide is the specification, the skill is the loadable version.

**"We do not need a guide for something this simple."** Then it takes ten minutes and the ten minutes is the test of whether it is simple.

**"The ladder is bureaucratic."** It is four questions, and each one saves a week of building the wrong rung.

**"Our job changes too fast for a guide."** Then it is not ready for a skill either, and the record of each instance is the artifact until a pattern appears.

## 16. The rung in the record

One line, in the artifact's own header, wherever the procedure lives:

```
RUNG:     guide | skill | agent
BELOW:    <path to the rung below, and its date>
CHECK:    <where the acceptance lives>
JUDGED:   <by a person, by a lane, or by the check alone>
```

**Why the header and not a separate document:** the rung is the first thing a reader needs to know, because it tells them what to expect - a procedure they can adapt, a procedure they must follow exactly, or a system that runs and needs checking. A reader who does not know the rung will treat a skill as a guide and adapt it, which is the failure this whole section of the playbook is about.

## 17. The one-line test

**Which rung is this, and does the rung below it exist?** If a document cannot answer the first, it is not clear what it is for. If the answer to the second is no, the document is built on a procedure nobody wrote - and the fix is to write it, not to build the next rung on top of it.

That is the whole rule, and it applies to a single procedure and to a repository of 28 skills equally: every rung names the one below, and every rung can be traced to a guide a person could follow.

## 25. The ladder in one paragraph, for the index

A guide is a procedure a person follows; a skill is that procedure made findable and runnable by a lane that cannot ask; an agent is that procedure run without a person. Each rung removes a reader and therefore requires the rung below to be complete, and most procedures should never leave the first rung. The test is four questions - is it written, is it frequent, is the acceptance runnable, can it run unattended - and the first "no" sets the rung.

And the last thing worth saying about it: the ladder is not a judgement of a team's maturity, it is a way of asking one question about one procedure - what form does this need, given who has to follow it and what it costs to get it wrong.

Answered once per procedure, in the record, with the rung below it named, and the answer is the whole of this rule.

Which is why the file ends where it began: a guide, then a skill, then an agent, in that order, with the rung below named in every artifact that climbs.
