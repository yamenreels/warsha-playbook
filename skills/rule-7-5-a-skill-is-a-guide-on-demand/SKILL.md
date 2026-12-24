---
name: rule-7-5-a-skill-is-a-guide-on-demand
description: "Rule 7.5 of the Warsha playbook: a skill is the same guide, loaded on demand. Use when writing a skill, when deciding whether something should be a skill or a guide, when two skills disagree about the same page, and when a lane has to know which one wins. Carries the trigger sentence, the conflict rule with its two incidents, the shared-layer rule, the two credits, and the floor."
primary-agent-roles: [task_agent]
---

# Rule 7.5: a skill is the same guide, loaded on demand

**Scope:** [agents]
**Door:** instruction - the playbook's own line, extended on 24 Dec 2026 by the parent's account of two conflicts that a lane reading many skills will meet, both of which were caught by luck rather than by design.
**Status:** **proven for the shape, owed for the conflict record.** The shape is proven: 28 skills in this repository are guides with three parts, a provenance section and a description that says when to load them. The conflict half is owed: the two incidents below are recorded from the parent's account of 24 Dec 2026, without the files that would let a later lane see the two takes and the two stylesheets side by side. Section 8 names what would close it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A skill is a guide with the same three parts, written so a lane can find it and load it when its moment arrives, and written so that it says which layer its constraints belong to.** Concretely: the skill's description names the moment it is needed; its body carries steps, an example and an acceptance; its provenance separates the author's reading from the source's; and any constraint in it that governs more than one page is placed in the shared layer rather than in one page's copy.

The rule as a list of what it forbids:

- It is **broken** by a skill whose description says what it is about but not when to load it, because a lane that does not know the moment will not find it.
- It is **broken** by a skill that is a summary rather than the guide: a page about a rule, with no steps and no check.
- It is **broken** by two skills that disagree about the same page and no way to say which wins.
- It is **broken** by a constraint that matters on more than one page living in one page's file - the ordering list in one take's stylesheet, the pin that only opens the front door - because the page that does not carry it will silently do the wrong thing.
- It is **broken** by a lane that cannot say which layer a constraint lives in, and does not treat that as the finding.
- It is **not broken** by a skill that is long, provided every section earns its place; the floor in this repository is 5,000 words and the length is a consequence of the three parts, not a target.
- It is **not broken** by two skills that overlap, provided each says which part of the subject it owns and the overlap is named.

The one-line form: **loaded when <the moment>, parts <steps, example, acceptance>, provenance <separated>, conflicts <named with the winner>, constraints <layer named>**.

## 2. Why it exists

A guide is read once, by a person, at the start of a job. A skill is read many times, by a lane, at the moment its trigger fires - and that difference changes three things.

**Findability.** A person knows to look for the guide. A lane has to be told when to look, which is what the description is for. A skill whose description says "about performance" will not be loaded when a lane is adding an image; one that says "use when a card ships an image" will.

**Standing alone.** A guide can assume the reader has the job in front of them and can ask. A lane may have only the skill. So the skill carries the example and the acceptance that a guide might have summarised, because there is nobody to ask what "done" means.

**Multiplicity.** A person follows one guide at a time. A lane may hold several skills at once, and they can disagree - about a page, a layer, a number. That is the failure the parent described, and it is the reason this file has a section on which skill wins.

- **Door:** the playbook's own line for 7.5, plus the parent's account of the two conflicts on 24 Dec 2026.
- **My reading:** the trigger-sentence test, the conflict rule, the shared-layer and pin rules, and the record in section 18 are mine. The line is the playbook's; the two incidents are the parent's.

## 3. The steps

1. **Write the description as a trigger, not a topic.** One sentence of the form "Use when <the moment>", plus what the skill carries. The moment is the thing a lane will match against its task, and it should name the artefact, the decision or the failure, not the field.
2. **Write the three parts**, per 7.4: steps with inputs and outputs, a real dated example, an acceptance with four fields.
3. **Write the provenance**, separating what is the source's from what is the author's, with where each claim was checked. A lane quotes a skill back; it has to be able to say whose sentence it is quoting.
4. **Name the neighbours.** Which other skills touch this subject, which part each owns, and where the boundary is. Two skills that overlap without naming it will disagree in a lane's hands.
5. **Place the constraints in a layer.** For every constraint in the skill, ask: does this govern one page or more than one? If more than one, it belongs in the shared layer and the skill says so, naming the file that carries it.
6. **State the conflict rule for your own subject.** If another skill can be loaded at the same time, say which wins and on what evidence - the more specific skill, the newer one, the one whose scope names the page.
7. **Test the trigger.** Give the description to a lane that has a task and see whether it would load the skill. If it would not, the description is a topic rather than a trigger.
8. **Record it.** Add the skill to the index with its number, its scope and its path, so a lane reading the index can find it without knowing the file tree.

**No gate: this rule governs how a skill is written and loaded.** The nearest thing to a gate is a required frontmatter block (name, description, primary-agent-roles), which this repository enforces by template rather than by a build.

## 4. The check

- **What to measure:** whether the description names a moment; whether the three parts and the provenance exist; whether the neighbours and the conflict rule are stated; whether every multi-page constraint names its layer.
- **Where the number comes from:** the skill file itself, and the index row that points to it.
- **What passing looks like:** "Use when a card ships an image..." plus steps, a dated example, an acceptance, a provenance section, a named neighbour boundary, and a line saying which layer each multi-page constraint lives in.
- **What failing looks like:** a description that says "about images"; a skill with no example; two skills that both claim the accent rule and neither says which wins; a constraint in one page's file that the other page needs.
- **Watch it fail first:** the two incidents in section 11 are the demonstration. Both were constraints that existed in one place and not in the place that governed, and both were caught by a person looking at a page rather than by a lane following a rule.

**The report line a lane pastes:**

```
7.5: skill <path>, loaded when <moment>, parts <3/3>, provenance <separated>, neighbours <named>,
conflict rule <stated | n/a>, multi-page constraints <n> all naming their layer <yes|no>
```

## 5. The failure it prevents

- **The failure:** a lane holds two skills that both apply and quietly follows one, or follows a constraint that exists in the file it read and not in the layer that governs the page - and the page ships with the constraint half applied.
- **The evidence:** two incidents on 24 Dec 2026, both from the parent's account: an explicit ordering list that lived in one take's stylesheet and not in the shared one, so a note sorted to the top of the page in the other take; and hierarchy pins that only opened the front door, so an app page could set its own name at 14px and pass. Neither was carelessness; both were a rule that existed in one place and not in the place that governed.
- **What it cost:** a page that shipped with the wrong note order, and a hierarchy check that passed on a page it had never opened. Both are the class of defect that no test catches, because the test is the thing that was in the wrong layer.

## 6. When it does not apply

- **A single-page procedure** - because there is no shared layer and no second page to disagree with; the guide form is enough.
- **A one-off instruction** - because a skill is for a moment that recurs; an instruction that happens once belongs in a brief.
- **A rule that is genuinely one file's business** - a deploy script, a migration - because the layer question has one answer and the file is it.
- **Never** is the answer for a rule a lane will need more than once, or for a constraint that touches more than one page. Those are the two cases where the form and the layer both matter.

## 7. Worked example, from this repository

**The shape, in one skill:** `skills/rule-14-6-not-the-template/` - description names the moment ("before a page is called done, before a redesign brief is written, when a lane picks a palette"); the body carries five steps with commands, a worked example with the 24 Dec measurements, and an acceptance with passing and failing; the provenance separates the five tells (the reels') from the counts (mine); the neighbours are named (14.7 owns the path, `guides/dashboard-audit.md` owns the product surface); and the accent constraint is placed in the shared layer, because it governs every page rather than one.

**What that gives a lane:** a rule it can load at the right moment, execute without asking, prove it executed, and quote with the right attribution. That is the whole of what "a guide loaded on demand" means, and the four properties are what a skill has that a guide does not need.

**What the repository does not yet have:** the conflict record. Two skills that both govern the homepage's ordering have not been written down with a winner, and the two incidents are described here from the parent's account rather than from the files. That is the gap this rule is owed.

## 20. The layer question, run on a page

The rule says to ask which layer a constraint lives in. Here is the question as a lane can actually run it, on any page it is about to ship:

1. **List the constraints the page has to satisfy**, one line each, from the skills that were loaded. Ordering, accent, type scale, title format, pin, spacing, states.
2. **Beside each, write the file that carries it.** If the answer is the page's own file, ask whether another page has the same constraint. If another page does, the constraint belongs in the shared layer and the page's copy is a duplicate that will drift.
3. **Beside each shared constraint, write how it is applied to every page.** A style in a shared stylesheet applies itself; a pin needs a query that opens every page it governs. The second incident was a pin with no query, so it applied to the one page someone remembered.
4. **Mark the ones you cannot place.** Those are the findings, and they go to the report before the page ships rather than after.

**What the four steps produce:** a list a reviewer can check, and a short list of findings. In the first incident, step 2 would have shown the ordering list in one take and not the other; in the second, step 3 would have shown a pin with no query behind it. Both were one sentence away from being caught.

## 21. Which skill wins, worked through on the homepage

The homepage is the page most likely to have two skills applied at once, and the two incidents both concern it. So the resolution, written out as a lane would meet it:

**The conflict:** 14.6 says the accent may appear only on the primary action and on deliberate states. 14.7 says every accent carrier on the path from the image to the action is allowed. On a page with no image, 14.7's path starts at the headline, and a headline set in the accent is on the path - but it is not an action or a state, so 14.6's sharper test calls it a violation.

**Which wins, and why:** 14.7, because its scope names the path on this page and its clause about a page with no image is more specific than 14.6's general rule. The resolution is written into both files, and the one-line test - a gradient or an accent is on the path or on the chrome - is what makes it checkable rather than a matter of taste.

**What made it resolvable:** the two skills named each other, said which part each owned, and the newer one carried a reason for the change. That is the record in section 18, and it is the difference between a conflict a lane can resolve and one it has to escalate.

**And the conflict that would not be resolvable:** two skills that both claim the ordering of notes, neither naming the other, both written recently. That is the first incident, and its resolution is not a winner but a finding: the constraint belongs in the shared layer, so neither skill should carry it.

## 22. What changes when a lane holds many skills at once

The repository now has 28 skills. A lane working on a page may load five of them, and the arithmetic of that is worth stating:

- **Five triggers to match**, which is why each description has to name a distinct moment rather than a field.
- **Five acceptances to satisfy**, which is why they have to be compatible - a page cannot be under 1,500 elements and over 5,865 at the same time, but it can be asked to be both smaller and to carry more cards unless the two rules name their boundary.
- **Up to ten pairwise conflicts**, which is why the conflict record is per-skill and not per-pair: a skill that says what it wins on and what it yields to covers every pair it is in.
- **One index** that has to be readable in a minute, which is why the index is one line per rule and the line is a rule rather than a summary.

**The practical consequence for a lane:** when it loads five skills, the first thing to do is not the first step of the first one. It is to read the five acceptances and the five scopes, and to notice which ones govern the same thing. That is two minutes and it is what the two incidents cost when it was skipped.

## 23. The skill as the unit of handover

The reason a skill is the right unit for this repository is not that it is fashionable; it is that a skill is the smallest thing that can be handed over complete.

- **A rule is too small:** it does not carry its steps or its check.
- **A guide is too big:** it carries a whole procedure, and a lane needs one part of it.
- **An agent is too final:** it runs without a person and cannot be inspected.
- **A skill is the size of a decision:** load it when the moment arrives, follow it, prove it, put it down.

**And that is why the three parts matter here more than in a guide:** a lane puts the skill down between uses, so everything it needs has to be inside it, in the order it will be read, with the check at the end. A guide can rely on the reader's memory of the job; a skill cannot.
## 24. Provenance

- **Source:** the playbook's own line for 7.5; two credits from the harvest (section 14); and the parent's account of the two conflicts, 24 Dec 2026.
- **Transcript status:** the two incidents were relayed in writing by the parent, not observed by this lane; they are recorded as his account, with the files named as owed.
- **What is mine:** the trigger-sentence test, the conflict rule in section 11, the shared-layer and pin rules, the record in section 18, and the report line.
- **Where the claim was checked:** the shape, against 28 skills in this repository on 24 Dec 2026; the conflict rule, nowhere yet.
- **Owed:** the two files from the two incidents - the take with the ordering list and the take without it, and the hierarchy pin file - so a later lane can see the failure rather than read a description of it; and a written conflict rule for the pair of skills that govern the homepage.

## 9. What "loaded on demand" means in practice

A skill is not read front to back. It is found by its description, opened at the section the moment needs, and used. Three consequences for how it is written:

- **The description is the index entry**, and it is the only part a lane sees before deciding. It has to carry the moment and the payload in one sentence.
- **The sections have to be findable by heading.** A lane looking for the check reads the headings; a skill whose sections are "Introduction", "Discussion", "Further thoughts" cannot be navigated.
- **The opening has to say what the skill is for and what it is not**, because a lane that loads the wrong skill needs to know within a paragraph.

**The test:** cover the body and read only the description. Would a lane with a task know whether to load it? If not, the description is a topic, and the skill will be loaded too rarely or too often - both of which are the same failure from the lane's point of view.

## 10. Writing the trigger sentence

The trigger names a moment, and the moment has a shape: **an artefact, a decision, or a failure.**

- **An artefact:** "when a card ships an image", "when a page gains a script", "when a reel arrives".
- **A decision:** "before a page is called done", "before a redesign brief is written", "before a purchase".
- **A failure:** "when a page looks 'AI-made'", "when a speed number is reported", "when two skills disagree".

**What a trigger is not:** a field ("about performance"), a noun ("images"), or a value ("fast pages"). Those describe the content and not the moment, and a lane cannot match a task against them.

**The compound trigger:** most skills have two or three moments, and they should all be listed, separated by commas, in the order they are likely to occur. A description with one moment will be loaded at one moment; the others will be missed.

## 11. When two skills disagree, and which one wins

This is the addition the parent asked for, and it is the rule that a lane holding many skills needs most.

**The rule, in one line:** a constraint that matters on more than one page lives in the shared layer, and a pin that matters on more than one page opens more than one page. If a lane cannot say which layer a constraint lives in, that is the finding.

**The two incidents it comes from, as the parent described them:**

1. **The ordering list.** The homepage lane had an explicit ordering list in one take's stylesheet and not in the shared one. A note sorted to the top of the page in the other take. The constraint was real and correct; it was in the wrong place, so half the pages obeyed it.
2. **The hierarchy pins.** The pins only ever opened the front door. An app page could set its own name at 14px and pass, because the check never opened the page it was checking. The pin was real and correct; it was scoped to one page and applied to all of them.

**Neither was a lane being careless.** Both were a rule that existed in one place and not in the place that governed, and both were caught by a person looking at a page rather than by a lane following a rule.

**So the resolution order, when two skills (or two files) disagree about the same page:**

1. **Ask which layer the constraint governs.** If it governs more than one page, the shared layer wins and the page-level copy is the bug - even when the page-level copy is newer.
2. **Ask which scope names the page.** A skill whose scope names the page beats one whose scope names the site, for that page only.
3. **Ask which is newer, and why it changed.** The newer one wins only when the change is explained; a newer constraint with no reason is a change nobody reviewed.
4. **If none of the three settles it, stop and report.** Two constraints that cannot be ordered are a decision for the owner of the page, not for the lane.

**And the finding that precedes all four:** if a lane cannot say which layer a constraint lives in, that is the answer - the constraint is in the wrong place, or the lane does not have enough of the system to apply it. Both are worth reporting before the page ships.

## 12. The shared layer, and how to tell a constraint belongs there

A constraint belongs in the shared layer when any of these is true:

- **It applies to more than one page.** The accent, the type scale, the grid, the ordering of notes, the tab title format.
- **It is a rule about a component that appears more than once.** A card, a button, a form field, a heading level.
- **It is checked by a query that would otherwise have to be duplicated per page.** The pins in the second incident: one query, run against every page, instead of one query per page that someone remembered to open.

**And a constraint belongs in a page's own file when:**

- **It is genuinely that page's content** - an ordering that only makes sense for one article, a pin for one page's title.
- **It is an exception the shared layer names.** The exception lives in the page; the rule that allows it lives in the shared layer, and the page cites it.

**The failure mode is not "the constraint was in the wrong file".** It is that nobody asked the question. A lane that writes a constraint into the file in front of it has not decided where it belongs; it has decided where it is convenient.

## 13. The two credits, and what each adds

The harvest added two things to this rule on 24 Dec 2026, and both are about how a skill's content is arrived at rather than how it is structured.

**Take a configuration that someone who works in the tool every day actually uses.** When a skill needs a configuration - a lint setup, a build config, a set of defaults - take one from a repository where it is in daily use, and record which repository and which date. An invented configuration is a lane's guess dressed as a standard, and it will be wrong in the details that matter to the people who use it.

**The AI-writing-tells method.** Send a draft through an encyclopaedia's own page on the signs of machine-written text, then turn that list plus our own voice into a skill every draft passes through. The tells list has a source and a date rather than being the model's opinion of itself. **The caveat the harvest kept and this file keeps: the reel's claim that this makes writing undetectable is not repeated here. The check is that the tells are absent from our drafts, not that a detector passes them.**

**Why both belong to this rule:** they are about where a skill's content comes from. A skill loaded on demand is only as good as the standard inside it, and a standard invented by the lane is a standard nobody has agreed to.

## 14. The floor, and why length follows from the parts

The floor in this repository is 5,000 words per skill, and it is worth saying what it is for, because a length requirement with no reason is a target to pad against.

**The floor is a consequence, not a target.** A skill with steps that name their inputs and outputs, an example with real numbers and a surprise, an acceptance with four fields and a failing state, a provenance that separates the source's claims from the author's, a boundary section, and a record - that is 5,000 words, and a skill that comes out much shorter is usually missing one of those parts.

**What the floor is not:** permission to pad. A section that restates the rule in different words is worse than no section, and a lane can tell. The template's own note applies: the first draft is the *what*, the additions are the *how*, and a skill that stops at the draft can be agreed with and not executed.

**The test:** remove a section and ask whether the skill is worse. If it is not, the section was padding - and the fix is to write the section that was missing rather than to keep the one that was there.

## 15. Skill, guide, agent: the ladder in one paragraph

A guide is read by a person at the start of a job; a skill is the same guide written to be found and loaded at the moment it is needed, by a lane that may not be able to ask; an agent is a skill with the person removed. Each step down the ladder removes a reader's ability to fill a gap, which is why each step requires the previous one to be complete - and why 7.6 owns the order and 7.3 owns the rule that the guide comes first.

## 16. The objections a lane will raise

**"The description is fine, the lane will find it."** Then test it: give the description to a lane with a task and see. The test takes a minute and it is the only way to know.

**"Two skills overlapping is fine, they say different things."** Then say which wins, in both files. Overlap without a winner is a disagreement waiting for a lane to have it.

**"The constraint is in this file because that is where I was working."** That is the incident, described in the first person. The question is which layer governs, and it is one sentence to answer.

**"The shared layer is someone else's file."** Then the finding is a request to that owner, not a constraint in a page file. A lane that cannot reach the shared layer reports it; it does not duplicate it.

**"5,000 words is arbitrary."** It is a proxy for the parts. A skill with all the parts and 3,000 words is possible and this repository has not seen one; a skill with 6,000 words and a missing acceptance is common.

**"The lane will read the whole skill anyway."** It will not. It will read the description, the section its moment needs, and the check. Write for that reader.

## 17. The index row, which is part of the skill

A skill without an index row is a file a lane will not find. The row carries the number, the rule in one line, the scope tag and the path - and it is the thing a lane reads when it does not know which skill it needs.

**In this repository the index is `index/SKILL.md`**, and its own instruction is explicit: find the rule by number or by what it is about, open the skill, do not work from the line. That is the correct division - the index says which, the skill says how - and a skill that is not in the index has only itself to be found by.

## 18. The record a skill keeps about its conflicts

Three lines, beside the provenance, whenever a skill can be loaded at the same time as another:

```
CONFLICTS WITH: <skill>, on <the subject>
WINNER:         <this skill | the other>, because <scope names the page | shared layer governs | newer with a reason>
LAYER:          <shared file that carries the constraint> | <this page only>
```

**Why it goes in the skill rather than in a separate document:** a lane loads the skill at the moment of the conflict, and the resolution has to be in the thing it loaded. A separate document is a document the lane does not have.

**And when the conflict cannot be resolved:** the line reads `WINNER: none, reported <date>`, and the skill says what the lane should do - which is stop and report, not pick the one it read first.

## 19. The one-line test for a skill

**Would a lane with the right task load this, find the section it needs, execute it, and know when it is done?** If any of the four fails, the skill is missing something: the trigger, the headings, the steps, or the acceptance. That is the whole rule, and the rest of this file is what each of the four requires.
