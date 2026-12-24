---
name: rule-14-1-tests-not-too-many-mostly-integration
description: "Rule 14.1 of the Warsha playbook: write tests, not too many, mostly integration - and a design direction is not settled until it has been rendered, because the verdict arrives at the rendered level. Use when adding tests, when deciding what to test, and when a design decision is being made from a description rather than from a page. Carries the trophy, the levels, the two design clauses from the owner's own behaviour, and the check."
primary-agent-roles: [task_agent]
---

# Rule 14.1: write tests, not too many, mostly integration

**Scope:** [site]
**Door:** instruction, from EN-6 (Kent C. Dodds, the testing trophy, 3 Jun 2021), extended on 24 Dec 2026 with the owner's own behaviour around design decisions: two direction changes in twenty minutes, both after seeing a render, both in four words or fewer.
**Status:** **owed.** The rule is written and its source is cited; no test suite for our own site exists in this repository, and no rendered-verdict log exists either. The artifacts that would close it are named in section 8: an integration test per user flow, and a record of each design direction shown with the verdict that came back.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Test at the level the visitor experiences, in the proportion the trophy gives, and settle a design decision only after it has been rendered.** Concretely: every user flow has an integration test that drives the page the way a person does; unit tests exist for logic that is awkward to reach through the page, and do not outnumber the integration tests without a written reason; and no design direction is called settled until a rendered page has been shown and a verdict has come back.

The rule as a list of what it forbids:

- It is **broken** by a test suite that is mostly unit tests over internal functions, because it passes while the page is broken.
- It is **broken** by a flow with no integration test - the search, the app list, a form that must submit - because that is where the visitor's experience lives.
- It is **broken** by a unit test written for something a person never does, and by a test that asserts an implementation rather than an outcome.
- It is **broken** by a design direction agreed in words: "clean, modern, one accent, generous spacing" is a description, and a description cannot be rejected precisely enough to be useful.
- It is **broken** by a lane that has built one direction and has nothing ready for the next, because the verdict on a rendered page arrives fast and in few words, and the cost of a rebuild is the price of getting a real verdict.
- It is **not broken** by a small suite. Ten integration tests over the flows that matter beat two hundred unit tests over the internals.
- It is **not broken** by a unit test for a parser, a formatter or a date calculation, provided it is there because the flow test would be slow or awkward, not because units are easier to write.

The one-line form: **flows <n>, integration tests <n>, unit tests <n> (reason for any excess), rendered directions shown <n>, verdicts recorded <n>**.

## 2. Why it exists

Two halves, one principle: **the thing being judged has to be the thing the person experiences.**

The testing half is Kent C. Dodds' trophy. The argument is that a test's value is proportional to how closely it resembles the way the software is used: a static check catches typos, a unit test catches a function's edge cases, an integration test catches the wiring, and an end-to-end test catches the deployment. The trophy weights integration highest because that is where most bugs live - not in the function, but in the way the function is called with the wrong thing, at the wrong time, by a component that expected something else. A suite that is mostly unit tests is a suite that is confident about the parts that rarely break.

The design half came from watching the owner work on 24 Dec 2026. He changed direction twice in twenty minutes, both times after seeing a render, both times in four words or fewer. That is not indecision; it is the normal shape of a design decision made by a person with taste and a working page in front of them. The verdict arrives as a feeling about a rendered thing, and it arrives fast. A lane that produces three described directions gets three paragraphs of opinion; a lane that produces one rendered take gets a verdict, and the verdict is worth more than the description.

- **Source:** EN-6, Kent C. Dodds, "The Testing Trophy and Testing Classifications", 3 Jun 2021, https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications - read 24 Dec 2026 by the batch lane.
- **Source for the design half:** the owner's behaviour, relayed by the parent on 24 Dec 2026: two direction changes in twenty minutes, both after a render, both in four words or fewer.
- **My reading:** the mapping of "settle it at the rendered level" onto the trophy's argument, the verdict log, and the check are mine. The trophy is Dodds'; the behaviour is the owner's.

## 3. The steps

1. **List the flows, not the functions.** A flow is something a visitor does: search for an app, open it, use it, come back. Write the list down; it is usually five to ten items for a site like ours, and it is the whole basis for the proportion.
2. **Write one integration test per flow**, driving the page the way a person does - the input, the click, the visible result. Not the internal call, and not a snapshot of the DOM.
3. **Add unit tests only where the flow test is slow, awkward or impossible**, and write the reason beside the test. A date formatter, a slug generator, a hashing helper: each earns a unit test because driving it through a page would take seconds and prove less.
4. **Keep the end-to-end set small and real.** One test per deployment path - the site loads, the app opens, the language switches - against the deployed site, because that is the only level that catches a build that forgot to include a file.
5. **Do not let the unit count drift past the integration count without a written reason.** The proportion is the rule; a repository whose unit tests outnumber its integration tests ten to one has told you where its confidence is misplaced.
6. **Render before settling a design.** Build the direction, screenshot it at a real viewport, and show it. A design decision made from a description is a guess that has not been tested at the level it will be judged.
7. **Have the next move ready.** The verdict on a rendered page arrives in minutes and in few words, so the lane that showed the page should already know what it would change first. That is not permission to build three takes at once; it is the opposite - one rendered take, and a prepared next step.
8. **Record the verdict.** The direction shown, the date, the verdict in the owner's own words, and what changed as a result. That log is the artifact, and it is what turns "he changed his mind twice" into a record of what the design is.

**No gate: this rule governs proportion and judgement, and neither is a build step.** The nearest thing to a gate is a count in the release record - flows, integration tests, unit tests - which is one query against the test runner.

## 4. The check

- **What to measure:** the number of flows, the number of integration tests per flow, the ratio of unit to integration tests, and whether each design direction was rendered before it was settled.
- **Where the number comes from:** the test runner's own list, and the verdict log.
- **What passing looks like:** every flow has an integration test; unit tests do not outnumber integration tests without a written reason; every settled direction has a screenshot and a dated verdict.
- **What failing looks like:** a suite of 200 unit tests and no integration test; a flow with a test that asserts a function was called rather than a result appearing; a direction settled in a message with no page attached.
- **Watch it fail first:** the design half has been seen failing on our own site, twice in one evening: a direction agreed in words was changed within twenty minutes of the first render. That is the check working - the words passed and the render failed - and it is why the clause exists.

**The report line a lane pastes:**

```
14.1: flows <n>, integration <n>, unit <n> (reason <if unit > integration>), e2e <n>;
directions rendered <n>, verdicts recorded <n> (<dates>), next move prepared <yes|no>
```

## 5. The failure it prevents

- **The failure:** a green test suite over a page that does not work, and a design agreed in prose that is rejected the moment it is seen.
- **The evidence:** the trophy's argument - most bugs live in the wiring, which only an integration test exercises - and the owner's two changes in twenty minutes after a render, which is the design version of the same point: the verdict happens at the level the thing is experienced.
- **What it cost:** for the tests, nothing measured, because no suite exists here. For the design, two direction changes in one evening, each of which was the price of getting a real verdict - and each of which a lane that had shown a page earlier would have collected in one round instead of two.

## 6. When it does not apply

- **A pure function with no page** - a hashing helper, a slug generator - because there is no flow to drive it through; the unit test is the integration test for a function.
- **A page with no interaction** - an article, a legal page - because the flow is "it loads and reads"; one end-to-end check covers it.
- **A design decision the owner has already made in words** - "use the reference's grid" - because the verdict has arrived; the render is then confirmation rather than a decision.
- **Never** is the answer for a flow a visitor can complete, or for a direction a lane intends to call settled. Those are the two cases the rule is about.

## 7. Worked example, from our own site

**The tests half:** no suite exists in this repository. The flows a suite would cover are visible from the site itself: the search box (which filters 63 links to 6 on `/en/`), the app list on the homepage, the language switch, the app pages behind the list, and the share card on a forwarded link. Five flows, five integration tests, and the repository has none of them - which is the honest state of this rule and the reason its status is owed.

**The design half, which has an artifact:** on 24 Dec 2026 the owner changed direction twice in twenty minutes, both times after seeing a render, both times in four words or fewer. That is recorded here as the parent relayed it, and it is the rule's worked example in the sense that matters: the verdict came from the page, not from the description.

**And the reference site that arrived twenty minutes after the second sign-off** (`https://sorvine.openship.mdxcorp.net/`, measured by the parent with `designlang`: slop 0/100, WCAG 100%, design 94/100, one accent `#8db8ff`, pure black ground, Geist self-hosted in one file) is the third instance in the same evening. A lane that had three described directions would have produced three paragraphs; what the evening produced instead was three rendered pages and three verdicts.

**What a lane should do next time:** render the direction before writing the paragraph, keep the screenshot, and write the verdict down with the date. The paragraph can come after, as the record of what the render taught.

## 15. What each testing level catches, with our own defects as the examples

The trophy is easier to apply when each level is described by the defects it would have caught on this site. All four examples below are real: they were found by measurement on 24 Dec 2026, not invented for the rule.

**Static (types and lint).** Catches a misspelled property, a wrong import path, a type that does not fit. It would not have caught any of our defects, because none of them were type errors - which is the argument for not counting on it.

**Unit.** Catches a function's edge case: the slug generator that mishandles an Arabic letter, the date formatter that breaks on a Hijri page, the hashing helper that returns the wrong digest for an empty file. It would have caught the 48 coerced values on the Hijri pages only if someone had thought to unit-test the numeric coercion - which is the limit of the level: it tests what you thought of.

**Integration.** Catches the wiring: the search box that fires `input` and does not filter because the framework ignores a value it has not seen change; the menu button that reads "Menü" on every English page because the label came from the wrong locale file; the card list that renders three children per group because the grid was set once. **Three of the four defects we found tonight were integration-level, and one integration test each would have caught them.**

**End-to-end.** Catches the deployment: the page that 404s after a build, the share card that renders as a bare link because the `og:` tags were added to the template and the build did not include it, the font that is not served because the file was not in the output directory.

**What the four examples show:** the level that would have caught the most is integration, and the level that would have caught the fewest is the one most suites are made of.

## 16. Writing the test at the visitor's level

A test at the visitor's level has four properties, and each is a decision:

**It drives the page the way a person does.** Type into the field, click the button, press the key. Not `element.value = 'pdf'` and a dispatched event - that is how the synthetic-input mistake was made during the 5.11 trace, where the value was set, the event fired, and the list did not filter. The test that types real characters would have caught it because it would have failed.

**It asserts what a person sees.** The visible text, the count of visible cards, the element's presence in the accessibility tree - not the internal state, not a call to a function, not a snapshot of markup that changes whenever a class is renamed.

**It names the flow in its title.** "search narrows the list to matching apps" tells a reader what broke when it fails; "renders" does not.

**It can fail for the reason it is testing.** Before committing it, break the thing deliberately and watch the test go red. A test that stays green when the feature is removed is a test that asserts the page exists.

**The one exception:** a test for an accessibility property may need to assert a structure rather than a visible result - `lang` on `html`, `alt` on an image. That is still what a person experiences, through a screen reader, and it is the level at which the defect appears.

## 17. Flakiness, and why it is usually the test's fault

An integration test that fails intermittently is usually asserting something a person does not experience: a timing, an animation frame, a network order. Four rules that remove most of it:

- **Wait for the result, not for a duration.** Wait until the visible thing appears; never `sleep(500)`.
- **Assert on the settled state.** After typing, wait for the list to stop changing, then count.
- **Do not assert order the page does not guarantee.** A list of cards may render in any order that matches the data; assert the set, not the sequence, unless the order is the feature.
- **Do not test a third party.** A share card's preview comes from a service that may be slow; assert the tags, and check the rendered card by hand once.

**Why this belongs in a rule about proportions:** a flaky integration test is the reason teams retreat to unit tests, and the retreat is the wrong fix. The fix is to write the integration test at the level a person experiences, which is also the level at which it stops being flaky.

## 18. The verdict loop, worked through with the reference

The design half of the rule is a loop, and the evening of 24 Dec ran it three times. Written out, it looks like this:

**Round one.** A direction was built and rendered. The verdict came back in four words, and the direction changed. The words had passed earlier; the render did not.

**Round two.** The second direction was built and rendered. The verdict came back in four words again, and the direction changed again - this time to a reference the owner sent twenty minutes after the second sign-off: `https://sorvine.openship.mdxcorp.net/`.

**Round three.** The reference arrived with "I want the site exactly like this", and the parent measured it rather than describing it: slop 0/100 with no tells, WCAG 100% with zero failing pairs, design 94/100, a pure black ground with white text, one accent `#8db8ff`, Geist self-hosted in a single file, glass lines at 7% white with 20% edges, inset 1px white highlights instead of drop shadows, a light `#fcfcfc` surface with `#111` ink, headings 35 to 39 px at 700 on a measure of about 39 characters, and a 2px spacing base. Those are the parent's measurements, dated 24 Dec 2026, and they are the third render's evidence.

**What the loop shows:** each verdict was about a page, not a description, and each arrived fast. A lane that had prepared its next move could have acted on each within minutes; a lane that had described three directions would have received three approvals and learned nothing.

**What the loop costs, and it is the honest part:** three renders in one evening is three rebuilds, and the rebuild is the price of a real verdict. The rule does not pretend otherwise; it says the price is worth paying because a verdict on a description is not a verdict.

## 19. What a lane should have ready before showing a render

"Have the next one's first move ready" is a specific preparation, not a general state of alert. Five things, in order of what a verdict is most likely to be about:

1. **The first thing you would change.** Usually the hero, the density, or the accent - and knowing which is the answer to the most common verdict.
2. **The screenshot's successor.** The same viewport, the same page, so the next render is comparable rather than a new thing.
3. **The one number that would justify the change**, if the verdict is "too much" or "too little" - a spacing value, a type size, a measure.
4. **The thing you would refuse to change, and why.** A verdict can be wrong, and a lane that knows which part of the design is load-bearing can say so with a reason instead of complying and making it worse.
5. **The question you would ask if the verdict is unclear.** "Do you mean the type or the spacing?" is a better response to a four-word verdict than a guess.

**What this is not:** a plan for three takes. It is one page, one screenshot, and the knowledge of what comes next - which is what makes the loop fast.

## 20. The count in the release record

```
14.1 - tests and verdicts, <release>

flows:              <n>   <list>
integration tests:  <n>   <one per flow>
unit tests:         <n>   <reason if greater than integration>
end-to-end:         <n>   <what each covers>

directions shown:   <n>
verdicts recorded:  <n>   <dates>
```

**The two lines that matter:** the ratio between unit and integration tests, and the count of verdicts recorded against the count of directions shown. A direction shown with no verdict recorded is a render nobody judged; a verdict with no screenshot is a sentence with no referent.

## 21. Why the two halves are one rule

They look unrelated - a testing proportion and a design decision process - and they are the same principle applied twice: **judge the thing at the level it is experienced.**

A unit test judges a function that nobody uses directly; an integration test judges the page a person uses. A design described in words judges an idea nobody has seen; a rendered direction judges the page a person will look at. In both cases the lower level is cheaper, more precise about the wrong thing, and unable to produce the verdict that matters.

**The sentence that holds both:** the test and the render are the same move - put the thing in front of the judge, in the form the judge will meet it, and let the answer come back from there.
## 22. Provenance

- **Sources:** EN-6 (Kent C. Dodds, the testing trophy, 3 Jun 2021); the owner's behaviour on 24 Dec 2026 as relayed by the parent; and the sorvine reference's measurements, which are the parent's `designlang` run, not this lane's.
- **Transcript status:** a written source read rather than transcribed; the design behaviour is a written relay, not audio.
- **What is mine:** the flows-not-functions procedure, the verdict log, the next-move clause read as the opposite of three parallel takes, and the check.
- **Where the claim was checked:** the design half, twice in one evening on our own pages; the testing half, nowhere in this repository, because there is no suite.
- **Owed:** one integration test per flow; the ratio recorded in the release record; the verdict log; and the sorvine tokens filed as an artifact under `intake/` rather than quoted from a message.

## 9. The trophy, in the proportions it actually recommends

Dodds' shape is a trophy rather than a pyramid, and the difference is the point: a pyramid puts the most tests at the bottom (units) and the fewest at the top (end-to-end); the trophy puts the most in the middle.

- **Static** - types and lint. Cheap, catches typos and shape errors, catches nothing about behaviour.
- **Unit** - one function or component in isolation. Fast, precise, and blind to the wiring.
- **Integration** - several units together, driven the way the software is used. The trophy's widest band, because most bugs live here.
- **End-to-end** - the deployed thing, driven by a browser. Slow, flaky, and the only level that catches a build that shipped without a file.

**What the proportions mean in practice for us:** five flows, five integration tests, a handful of unit tests for the helpers, and one or two end-to-end checks against the deployed site. That is a suite of about a dozen tests, and it would catch more than two hundred unit tests over the same code, because it would be testing the places where our bugs have actually been: the search that did not filter until the input was a real keystroke, the menu label that read Turkish on every English page, the share card that showed as a bare link.

**What the proportions do not mean:** that unit tests are bad. They mean a unit test is a tool for a specific job - pinning a function's edge cases - and a suite made mostly of them has optimised for the job that was easiest rather than the one that breaks.

## 10. What "integration" means for a static site with a browser tool

Our pages are static HTML with a script that makes them interactive, and the apps are browser tools. Integration, for us, means: **load the page, do what a visitor does, assert what the visitor sees.**

- **The search.** Type three characters into the filter, assert the number of visible cards changes, and assert the first visible card's title. That test would have caught the synthetic-input mistake made while measuring 5.11, where a scripted value change fired `input` and did not filter.
- **The language switch.** Click "العربية", assert the document's `lang` and `dir` and that the `h1` is the Arabic one. That test would have caught the Turkish menu label on the English side, because it would have asserted the visible text.
- **An app page.** Open the photo compressor, drop a file, assert a result appears. Slow, and the only test that proves the tool works.
- **The share card.** Fetch the page as a crawler and assert the three `og:` tags and a 200 on the image. That is 6.5's check, expressed as a test.

**Each of those four is one test, and each of them corresponds to a defect this repository has actually recorded.** That is the trophy's argument made concrete: the tests worth writing are the ones that would have caught the bugs we had, and they are all at the integration level.

## 11. The design half, in the owner's terms

The clause is: **a direction is not settled until it has been shown, and a lane that has built one direction should have the next one's first move ready.**

Three parts, and each is doing work:

**"Not settled until it has been shown."** A direction described in words cannot be rejected precisely. "Clean, modern, one accent" is compatible with a page that looks generated and a page that does not, so the owner's verdict on the description is necessarily "yes, fine" - and the verdict on the render is the one that carries information. The two changes in twenty minutes are the evidence: the words passed and the page did not.

**"Have the next one's first move ready."** The verdict arrives fast and in few words, and the lane that has to go away and think before responding costs a round trip for every verdict. Knowing what you would change first is not pre-building three takes; it is being ready to act on the answer you asked for.

**"Not permission to build three takes at once."** This is the clause that keeps the rule from becoming an excuse. Three parallel takes are three half-finished pages and three sets of compromises; one rendered take that can be changed is faster to a real verdict and cheaper to abandon. The evidence from the evening is on this side too: each change was a change to one page, not a choice between three.

**What a lane does with it, concretely:** build the direction, screenshot it at a real viewport, send the screenshot with one sentence saying what it is, and have the first change ready. When the verdict comes back in four words, make the change, render again, send again. That loop is the rule, and it is the same loop the testing trophy describes one level down: judge the thing at the level it is experienced.

## 12. The verdict log, which is the artifact

```
14.1 - directions shown

date        direction (one line)              verdict (owner's words)     changed
2026-12-24  <what was rendered>               "<four words>"              <what changed>
2026-12-24  <the second render>               "<four words>"              <what changed>
```

**Why it matters:** the log is what turns a sequence of changes into a record of what the design is and why. Without it, the evening looks like indecision; with it, it looks like three verdicts and three decisions - which is what it was.

**What to keep beside it:** the screenshot of each render, with its path. A verdict without the page it was given about is a sentence with no referent, and six months later nobody will know what "too much" referred to.

## 13. The objections a lane will raise

**"Unit tests are faster to write."** They are, and they test the part that rarely breaks. The trophy is an argument about where the value is, not about what is easy.

**"Integration tests are flaky."** Bad ones are. The fix is to drive the page the way a person does and assert what a person sees, rather than to assert on timings and internals.

**"We have no test suite at all, so any test is an improvement."** True, and the first five should be the five flows, because that is where the value is and where our recorded defects have been.

**"The owner approves directions in words all the time."** He does, and the two changes on 24 Dec are what happens when the words are the only thing he has seen. Showing a render is not a request for permission; it is a request for the verdict that only a page can produce.

**"Rendering takes time."** It takes the time the page already takes, plus a screenshot. The alternative is a round of changes made against a description, which is the same time spent twice.

**"Three takes would be faster."** They would not. Three takes are three half-pages, and the owner's verdict would still be about one of them - the one he can see - with two wasted.

## 14. Where this rule sits against the others in section 14

- **14.2 owns the units** (rem for type, px for hairlines), which is what makes a rendered page testable at zoom and with a raised default font size.
- **14.3 owns mobile-first**, which is what makes the breakpoints real rather than retrofitted.
- **14.4 owns installability**, which is the only rule in the section with a pass/fail audit.
- **14.6 and 14.7 own how the page looks**, and this rule owns how a decision about how it looks gets made: rendered, shown, verdict, change.
- **7.2 owns the acceptance for a lane's work**, and this rule's verdict log is what that acceptance looks like when the work is a design.

**The boundary worth stating:** this rule does not say what the design should be. It says when a design decision is real - after a render - and how many tests a page needs before anyone believes it works.
