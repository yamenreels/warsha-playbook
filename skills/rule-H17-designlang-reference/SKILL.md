---
name: rule-H17-designlang-reference
description: "Rule H17 of the Warsha playbook, held until the owner names a reference site: when he says match this site, the brief is the tokens designlang reads off the live DOM, not a lane's impression of it - and the tokens are the floor, never the ceiling. Use when the owner sends a URL and says 'match it', when a redesign brief is being written, and when a page's distinctness is being judged. Carries his words, both commands, every output file, the slop score as a regression gate, and what the score cannot see."
primary-agent-roles: [task_agent]
---

# Rule H17: a reference site is measured, not imitated - and the tokens are the floor

**Scope:** [site]
**Door:** instruction, in the owner's own words, 24 Dec 2026: «لما اقلك بدي موقع مطابق لدا الموقع، استخدم دي `npx designlang <رابط الموقع>` تمام؟ احفظها بملف الذاكرة» - "when I tell you I want a site matching this site, use this: `npx designlang <the site's link>`, right? Save it in the memory file."
**Status:** **held until its trigger** - the first time the owner names a reference site and asks for a match - and **owed** on its own artifacts: no `designlang` run against a reference site has been made by this lane, and the two scores recorded below are the site lane's measurements of our own pages, not mine. The command, the outputs and the numbers are his, relayed on 24 Dec 2026, and the file says so in section 12.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**When the owner names a reference site, the brief is the tokens the tool reads off the live DOM, and the build is ours.** Concretely: run `npx designlang <url>` before writing a word of the brief; keep every output file as the artifact; name what the reference does that we would not have done on our own; then build with our own accent, our own type and our own direction, and record in the file which values came from the reference and which are ours.

The rule as a list of what it forbids:

- It is **broken** by a brief written from a lane's impression of the reference - "clean, modern, lots of white space" - when the tool would have produced exact values for the colours, the type scale, the radii, the spacing, the motion and the breakpoints.
- It is **broken** by copying the extracted tokens wholesale. A site built on another site's palette, type and radii is the other site, which is the same failure as looking like the template, one step removed: the lane has replaced one default with another default.
- It is **broken** by a lane that names the reference's values but not the one thing the reference does that we would not have thought of, because that observation is the only part of the exercise that improves us.
- It is **broken** by an unlabelled mix: a file in which nobody can tell which hex, which size and which radius came from the reference and which were chosen here.
- It is **broken** by a page whose `designlang slop` score rises against the recorded before number, because the score is a regression gate and a rise is a regression whatever the page looks like.
- It is **not broken** by adopting a reference's grid, its spacing scale, or its contrast decisions, provided the file says which and why.
- It is **not broken** by a page that scores 0 and still looks generated: the score is a floor, and section 9 lists exactly what it cannot see.

The one-line form: **reference <url>, tokens extracted <date>, kept <n> of <n> values, replaced <accent + type>, what it does that we would not have done <one sentence>, slop <before> to <after>**.

## 2. Why it exists

Two failures sit on either side of this rule and a lane can fall into both in the same week.

The first is the one 14.6 names: a page that looks like the tool that made it. The second is the one a reference site invites: a page that looks like the site it was told to match, because the lane read the palette off a screenshot and copied it, then called the result a design. Both are the same mistake - the lane has not made a decision, it has transferred one.

The tool changes what the first step can be. Instead of a lane describing a site, the tool opens it in a real browser and writes down what is actually there: the tokens as W3C design tokens, a Tailwind config, CSS variables, Figma variables, a shadcn theme, motion tokens and a design document, plus layout patterns, four breakpoints, hover/focus/active states and a WCAG contrast pass. That is a measurement, and it is the right starting point: it removes the argument about what the reference's grey actually is.

But a measurement is not a direction. That is the second half of the rule and the reason the file is called "the floor": the tokens tell a lane what the reference is made of, and the two questions 14.6 and 14.7 ask - where does the light come from, and where does the eye go - are still unanswered by any token file. A lane that stops at the tokens has built the reference site with our logo on it.

- **His words:** «لما اقلك بدي موقع مطابق لدا الموقع، استخدم دي `npx designlang <رابط الموقع>` تمام؟ احفظها بملف الذاكرة» - when I tell you I want a site matching this site, use `npx designlang <the site's link>`, right? Save it in the memory file.
- **Door:** instruction, his, 24 Dec 2026, relayed with the tool's own description and two measured scores.
- **My reading:** the "floor, not ceiling" clause, the labelling requirement, the regression gate and the list of what the score cannot see are mine. The command, the outputs and the two scores are his.

**On "save it in the memory file":** the playbook repository is where a rule becomes durable for a lane, so this file and its index row are the save. `/memory` itself is maintained by the indexing agents rather than written by hand, and the instruction will be indexed from the conversation; a lane reads it here.

## 3. The two commands

**Extract the reference:**

```
npx designlang <url>
```

It opens the page in a real browser and writes, in the working directory:

| File | What it is for |
| --- | --- |
| `design-tokens.json` | the tokens as W3C DTCG, the canonical machine-readable set |
| `tailwind.config.js` | the same values as a Tailwind theme, for a build that uses Tailwind |
| `variables.css` | the same values as CSS custom properties, for anything else |
| `figma-variables.json` | the same values importable into Figma, for a designer working beside the build |
| `shadcn-theme.css` | the same values as a shadcn theme, if the build uses shadcn components |
| `motion-tokens.json` | durations and easings, so motion is a decision rather than a guess |
| `DESIGN.md` | the written description: layout patterns, the four breakpoints, and the hover, focus and active states |

The tool is MIT, free, no account needed, version 13.4.x at the time of writing, and it also runs a WCAG contrast pass over the palette it extracted.

**Score a page for genericness:**

```
npx designlang slop <url>
```

A score out of 100 where **0 is distinct** and higher is more generic, plus the flags that produced the score.

**Neither command needs the owner's site to be ours.** The first runs on the reference, the second runs on ours. Running the second on the reference is also useful: a reference that scores 70 is a reference whose look is a stock look, and matching it deliberately is a different decision from matching it by accident.

## 4. The steps

1. **Run the extraction on the reference before anything else.** Not after the brief, not instead of the brief: first, so the brief is written against numbers.
2. **Read `DESIGN.md` before the JSON.** The token files say what the values are; the document says how they are used - the layout patterns, the breakpoints, and the states. A lane that reads only the JSON will use the palette correctly and the layout wrongly.
3. **Write the three lists.** What we keep from the reference (with the value), what we replace (our accent, our type, our radii if the reference's are its signature), and what the reference does that we would not have done. The third list is the one that earns the exercise; if it is empty, the reference taught us nothing and the brief should say so.
4. **Check the contrast pass against our own palette.** The tool's pass covers the reference's colours. Our accent, substituted in, has to pass on our background in both languages and, if there is one, in both themes.
5. **Build with our values, not the reference's.** The accent is ours, the type is ours, the direction sentence is 14.7's. What we take from the reference is the part that is craft rather than identity: spacing rhythm, the grid, the states, the motion durations.
6. **Label the values in the build.** A short table in the design note - `--accent: #… (ours)`, `--radius-card: 6px (reference)`, `--space-3: 12px (reference)` - so a later lane can see the provenance of every token that matters.
7. **Score our page, before and after.** `npx designlang slop <our url>` on the page as it was and as it is. The score may not go up; if it does, the change made the page more generic whatever it looks like.
8. **Write the two numbers and the flag list into the release record**, with the date, next to the two questions 14.6 asks.

**No gate yet, and the shape of one is clear:** the slop score is a number and a number can gate a build. That is 5.12's mechanism applied here, and it is not built. Until it is, the score is a manual step a lane records.

## 5. The check

- **What to measure:** whether the extraction ran before the brief; whether every output file is kept; the three lists; the contrast pass on our own palette; the provenance table; and the slop score before and after.
- **Where the number comes from:** the tool's own outputs in the working directory, and the two `slop` runs on our URL.
- **What passing looks like:** a brief whose colours, sizes, radii and breakpoints are quoted from `design-tokens.json` rather than described; a named thing the reference does that we would not have done; our accent and type in the build; a provenance table; a slop score that did not rise.
- **What failing looks like:** "the reference uses a warm off-white and a serif" with no values; a build whose palette is the reference's with our logo on it; a page that scores 12 where the before was 9; a design note with no provenance.
- **Watch it fail first:** the site lane's own measurement is the demonstration. Our live page scores **9/100 with one flag** - "one radius on everything, 68 of 69 rounded elements at 6px" - and the dark rebuild scores **0/100 with no flags on both languages and three pages**. So the tool's score moved from 9 to 0 on a change that was real, which is what makes it usable as a gate; and section 9 records the three things it did not catch on the way, which is what stops it being a verdict.

**The report line a lane pastes:**

```
H17: reference <url>, extracted <date>, kept <values>, replaced <accent, type>, new-to-us <sentence>,
slop <before> -> <after> (<flags>), contrast <pass|fail> on our palette, <page>
```

## 6. The failure it prevents

- **The failure:** the owner names a site, the lane builds a copy of it, and the result is a page that is neither ours nor the reference's - the same "nobody decided anything here" that 14.6 exists to catch, wearing a different palette.
- **The evidence:** two numbers from our own site, measured by the site lane on 24 Dec 2026 - the live page at **9/100** with one flag, the dark rebuild at **0/100** with none. The tool can see a stock look and score it; it cannot see a stock structure, which is why the rule keeps the human questions.
- **What it cost:** the risk is prospective. Every redesign brief written from impressions costs a round of review and produces an argument about what a colour is; the extraction removes that argument and costs one command.

## 7. When it does not apply

- **A page with no reference named** - because the rule's trigger is the owner naming one. Without a reference, 14.6 and 14.7 are the rules and this one is held.
- **A single component** - because the tool reads a page; for one button, read the page it lives on and take the values that matter.
- **A reference behind a sign-in or a captcha** - because the tool opens a real browser and cannot read what it cannot reach; then the lane says the extraction failed and asks for a screenshot or a public page, rather than describing the site from memory.
- **A reference the owner has asked to match exactly, for a specific reason** - because the decision is his; the record says which values were copied deliberately and why, and the provenance table is what makes that visible.
- **Never** is the answer for "I have seen this site, I know what it looks like". That is the impression the rule replaces.

## 8. Worked example: our own page, scored

**Measured by the site lane on 24 Dec 2026**, `npx designlang slop`:

| Page | Score | Flags |
| --- | --- | --- |
| the live site, both languages | **9 / 100** | one flag: "one radius on everything, 68 of 69 rounded elements at 6px" |
| the dark rebuild, both languages, three pages | **0 / 100** | none |

**What the 9 means:** the page is close to distinct by the tool's measure and it still has one visible signature - every rounded thing at one radius. That is a real finding and it is exactly the kind of thing a lane would not notice, because a consistent radius looks like discipline. The tool's eye and the owner's eye agreed on it.

**What the 0 means, and what it does not mean:** the rebuild is not generic by the tool's measure on either language, on three pages. It does not mean the rebuild is good. Section 9 is the list of what the score missed, and the owner's eye caught all three of those things on the live page before the tool was run.

**The before number is now the gate:** 9/100 with that flag is the number any future change is measured against, and a page that scores higher has become more generic whatever else improved.

## 9. What the score cannot see

The tool reads stock, not structure. Three things it did not catch on our own pages, all of which the owner's eye caught:

- **Three-card rows.** Every group on the homepage is a section with exactly three children, five of them down the page - 14.6's card-row tell - and the score did not flag it, because three cards in a row is a layout, not a stock token.
- **An eyebrow label over every section.** A small uppercase line above every heading is a stock pattern and it is a structural habit, so it reads as tokens that are consistent rather than as a repetition.
- **Everything being a rounded card at one radius and one padding.** The tool flagged the radius as a single flag; it did not flag that the page is *only* cards, which is the structural half of the same observation.

**So the score is a floor and never a verdict.** A page that scores 0 can still look generated, and this playbook must not let a good score stand in for the two questions in 14.6 - name the accent and count its carriers, and name the hero's subject and its job - or the five in 14.7. The rule's honest summary is: the tool catches the stock look, the questions catch the stock structure, and a page needs both.

## 10. The objections a lane will raise

**"I can see the site, why run a tool?"** Because a lane's impression of a colour is a guess with confidence, and the tool's is a value. The extraction takes one command and removes the argument.

**"The tool gives me everything, so I will use everything."** That is the ceiling mistake: the tokens are what the reference is made of, not what ours should be. Use the craft, replace the identity.

**"The reference's palette is nicer than ours."** Then that is a decision for the owner, not for a lane, and the file records the suggestion with its values so he can make it. 14.6 already says the choice of accent is his.

**"The slop score is 0, so the design is done."** Section 9. The score does not see structure, and the two questions are still open.

**"The score went up by 3 and the page is better."** Then the change traded distinctness for something else, and the record says what. The gate is not a veto; it is a number that has to be explained when it moves the wrong way.

**"The tool is a random npm package, why trust it?"** Because it is MIT, free, needs no account, and its output is files a lane can read and check - tokens, a config, a document. The trust is in the artifact, not in the tool, which is the same standard 7.1 applies to every other claim.

## 11. The three lists, with the shape they take

The lists in step 3 are the whole exercise, so here is the shape a lane should produce, with the values in it:

**Kept from the reference:**
- the spacing rhythm: 4 / 8 / 12 / 16 / 24 / 32 / 48, which is a scale rather than a set of one-off numbers
- the four breakpoints, quoted
- the focus state: a 2px outline offset 2px in the accent, on every interactive element
- the motion durations: 120 ms for a state change, 240 ms for a panel

**Replaced with ours:**
- the accent: ours, because the accent carries identity and 14.6 forbids a lane choosing it
- the type: ours, because the reference's pairing is its signature
- the radii: ours, because "one radius on everything" is the flag our own page already carries and copying the reference's would replace one signature with another

**What the reference does that we would not have done:**
- one sentence, and it has to be specific: "it puts the primary action inside the headline block, at the same left edge as the text, so the eye never leaves the column" - something a lane can then decide to adopt, adapt, or refuse, with a reason.

That third list is the reason the rule exists. Without it, the exercise produces a palette; with it, the exercise produces a decision.

## 13. Running it, in the order that wastes least

The command is one line, and the failures around it are all about order rather than about the tool.

1. **Work in a scratch directory, not in the repository.** The tool writes seven files into the working directory, and a repository that gains `tailwind.config.js` and `shadcn-theme.css` it does not use is a repository that later lanes will mistake for a build configuration. Run it in `/tmp/ref-<slug>/`, then copy into `intake/ref-<slug>/` the files that were actually used.
2. **Name the page, not only the domain.** `npx designlang https://example.com/pricing` reads the pricing page; `https://example.com` reads the homepage, which is a different set of patterns. The reference the owner means is usually a specific page, so ask which one if it is not obvious, and record the exact URL.
3. **Run it once more on a second page of the same site.** One page gives tokens; two pages show which values are the system and which are that page's exceptions. The difference is exactly what a lane needs to know before adopting a spacing scale.
4. **Read `DESIGN.md` first, then the JSON, then `variables.css`.** The document explains the layout and the states; the JSON is the canonical values; the CSS is what a build actually pastes.
5. **Diff the second run against the first.** Values that changed between two pages of the same site are page-level decisions, and copying them into a system is how a lane ends up with nine radii.
6. **Delete what you do not use.** Seven output files are a menu, not a requirement. A build with no Tailwind does not need `tailwind.config.js`, and keeping it "for reference" is how a later lane ends up with two sources of truth for the same colour.

**On a page that is behind a sign-in, a captcha or a cookie wall:** the tool opens a real browser, so it reads what the browser can reach. If it returns a login page's tokens, the extraction failed and the lane says so rather than describing the site from memory. The substitute is a public page from the same site, or a screenshot the owner provides.

**On an Arabic reference:** the extraction reads the page as served, which for an Arabic site means an RTL document. The tokens - colours, sizes, radii, motion - transfer; the layout patterns in `DESIGN.md` transfer only if our page is RTL too. A lane matching an Arabic reference for an English page takes the tokens and rebuilds the layout, and says which half it took.

## 14. What each output is for, in our build

Our site is a static shell with 311 app pages, a shared stylesheet and no framework requirement stated anywhere in this playbook. So of the seven files, four are useful and three are conditional:

- **`design-tokens.json`** is the record. It goes into `intake/ref-<slug>/` unchanged, because it is the artifact 7.1 asks for: the values as they were read, on the date they were read.
- **`variables.css`** is what the build actually uses. Our stylesheet is plain CSS, so the custom properties paste in, and the ones we keep are renamed to our own scheme rather than left with the reference's names - a token called `--ref-gray-200` in our stylesheet is a lane's note that escaped into production.
- **`DESIGN.md`** is the brief's evidence. Its layout patterns and four breakpoints are the part a lane would otherwise guess, and its hover/focus/active states are the part everyone forgets until an accessibility pass catches it.
- **`motion-tokens.json`** is the smallest file with the largest effect: two durations and two easings, applied consistently, are most of what makes a page feel deliberate rather than animated.
- **`tailwind.config.js`**, **`figma-variables.json`** and **`shadcn-theme.css`** are conditional: they matter if the build uses Tailwind, if a designer is working in Figma beside the build, or if the components are shadcn. Copying them "in case" is the same mistake as keeping an unused dependency.

**The WCAG contrast pass** covers the reference's palette against the reference's backgrounds. Two things it cannot do for us: it cannot know that our accent will be substituted into that palette, and it cannot know that our Arabic text is set at a different size. So the lane re-runs the contrast check on our own pairing - our accent on our background, our text colour on our cards, in both languages - and records the ratios rather than "the tool said it passes".

## 15. Matching a site without copying it

Three questions decide whether a match is a match or a copy, and a lane should be able to answer all three in the design note:

**What is the reference's identity, and what is its craft?** Identity is the accent, the typeface, the logo, the illustration style, the photography. Craft is the spacing rhythm, the grid, the states, the motion, the way a table is aligned, the way a form is laid out. Copying identity is copying; adopting craft is learning. The rule's default is: take the craft, replace the identity.

**Would the owner recognise this as the reference?** If a person shown both pages says "this is the same site with a different logo", the identity was copied. If they say "this feels like the same hand", the craft was adopted. The first is the failure; the second is the goal.

**What did we decide that the reference did not?** If the answer is nothing, the lane has not designed anything, it has transcribed. The third list in section 11 is that answer, and it is the only part of the exercise that improves the site rather than matching it.

**The licensing note, kept because it is real:** a palette and a set of spacing values are not copyrightable in the way a logo or a photograph is, but a distinctive visual identity can be, and copying one for a commercial site is a question for the owner rather than for a lane. The rule's structure - craft yes, identity no - keeps us on the safe side of that line without needing a legal opinion for every token.

## 16. The record this rule leaves

Four artifacts, and a lane that produces fewer than four has not finished:

1. **The extracted files**, in `intake/ref-<slug>/`, with the exact URL and the date in the directory name or a README beside them.
2. **The three lists** - kept, replaced, new-to-us - in the design note.
3. **The provenance table** in the build's own notes: which token came from the reference and which is ours, one line each.
4. **The two slop scores**, before and after, with the flag list and the date.

A later lane reading those four can tell in a minute what the reference contributed, what we decided, and whether the page became more or less generic as a result. That is the same standard this playbook applies to every claim: the artifact, not the impression.

## 17. One last thing about the score

The score's direction is counter-intuitive and worth stating once: **lower is better, and zero is not perfection.** A page can be distinct and bad - a page with four fonts, three accents and a broken grid is not generic at all - and the tool would score it low, because it measures stock, not quality. That is why the gate is one-directional: the score may not go up, and a fall in the score is not on its own evidence that the design improved. The evidence for improvement is the two questions in 14.6 and the five in 14.7, answered with numbers, on a page that a person has looked at.
## 18. Provenance

- **His words:** «لما اقلك بدي موقع مطابق لدا الموقع، استخدم دي `npx designlang <رابط الموقع>` تمام؟ احفظها بملف الذاكرة» - relayed 24 Dec 2026 with the tool's description (outputs, MIT, free, no account, version 13.4.x) and the two scores. This file quotes the instruction and the command; it did not run the tool.
- **Transcript status:** the instruction arrived as text from the owner through the main agent, not as audio; it is quoted as written.
- **What is mine:** the floor-not-ceiling clause, the three lists, the provenance table, the regression gate, the list of what the score cannot see, the check and the report line.
- **What is his:** the command, the outputs, the tool's properties, and the two measured scores (9/100 with one flag on the live page; 0/100 with none on the dark rebuild, both languages, three pages).
- **Owed:** a `designlang` run against a real reference site, kept as files in `intake/`; a `slop` score on our own pages run by this lane rather than relayed; the contrast pass with our accent substituted; and the gate, if the owner wants one, wired into a build.

## 19. Why this is a rule and not a tooltip

A tool name is not a rule; a rule is a decision that survives the tool being replaced. This one survives because its core sentence does not depend on `designlang` at all: **a reference is measured, not imitated, and the measurement is the floor rather than the ceiling.** If a better extractor exists next year, the rule keeps its shape and the command changes. If the tool disappears, the rule still says what a lane must produce - the values, the three lists, the provenance and the two scores - and a lane can produce them by hand.

That is why the file spends most of its length on the lists and the labelling rather than on the flags the tool takes: the flags will change, and the failure - a lane that copies a reference's identity and calls it a design - will not.

The last word belongs to the gate, because it is the part a lane will actually run: **a change that raises the score has made the page more generic, and that is a regression even when the page looks better to the lane that made it.** Record the number, explain the rise or revert the change, and let the two questions decide whether the page is good.

That sentence is the whole rule in one line, and a lane that remembers nothing else from this file should remember that one.

A rule held by its trigger is not a rule waiting to be argued with; it is one that fires the moment the trigger is met.

Which is why it is written down here rather than remembered.
