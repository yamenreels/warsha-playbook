---
name: rule-14-8-the-ai-look-audit
description: "Rule 14.8 of the Warsha playbook (number provisional, the owner numbers it): the eighteen-item AI-look audit. Use when judging whether a page still reads as machine-made, when scoring a take before it ships, and when a lane is about to remove tells without replacing what they were doing. Carries the eighteen items with a measurable check and a replacement for each, the score as a directional summary rather than a measurement, and the conflict record against 14.6."
primary-agent-roles: [task_agent]
---

# Rule 14.8: the eighteen-item AI-look audit

**Scope:** [site]
**Door:** instruction, 24 Dec 2026. Reel https://www.instagram.com/reel/DhVnbmBTDdo/, 56.7 s, 1080x1920, Arabic with English terms, forwarded by the owner with no words attached and read as a rule for us because the pages it grades are ours.
**Status:** **proven by its source, not by us.** The eighteen items and their order are the reel's, transcribed by the parent's own frame sample: the counter reads 100, 72, 40, 11, 0 at the sampled frames, so each item subtracts roughly five to six points and the score is the sum of what has not been fixed. This lane has not watched the reel; the items, the order, the counter values and the imperative wording are the parent's reading of it, recorded here as his. What is mine is the measurable check per item, the replacement per item, the score's status as a summary, and the conflict record. **Owed:** one run of the eighteen against a page of ours, scored and dated, and a second run after the rebuild to show the number move.

**The number in the filename is provisional.** This repository's rule numbers are the owner's to assign; 14.8 is the next free slot in section 14 and the file says so rather than presenting it as settled.

## 1. The rule, stated so it can be broken

**A page is judged against eighteen known signatures of the machine-made look, each one scored, and every signature removed is replaced by the design decision it was standing in for.**

The eighteen, in the reel's order, with the action it names, a check a lane can run, and what goes in its place:

| # | The item | The action | The check | What replaces it |
| --- | --- | --- | --- | --- |
| 1 | Generic templates | remove them | the template's own markers: a starter kit's class names, a section order identical to the kit's demo | a real design system, built from this page's own needs (item 6) |
| 2 | Gradients | lighten | count the gradients; each one names the light source it models | a light source, or nothing - a gradient with no source is a fill |
| 3 | Glassmorphism | remove | count `backdrop-filter`, `blur`, translucent panels with a border and a shadow | hierarchy and white space: a layer that matters is raised by contrast and space, not by a frosted box |
| 4 | Typography | change | how many faces, how many sizes, is the measure in characters, is the scale a ratio | one display face and one text face, a scale with a rule, a measure of 45-75 characters |
| 5 | Visual hierarchy | lighten | count the competing signals on the first screen: size, weight, colour, boxes, borders | one primary action, one heading level at a time, space as the separator |
| 6 | Design system | build one | are spacing, type, colour and radii tokens, or are they literals scattered in the CSS | tokens with names, one spacing base, one radius set, one palette |
| 7 | Colour palette | change | count the colours, count the accents, measure the accent's contrast | one ground, one ink, one accent on state and action only, a contrast floor |
| 8 | White space | change | measure the gaps: are they a scale or a guess | a spacing scale applied to the gaps between things that differ |
| 9 | Custom icons | add | count the emoji, count the icon set, is it one set or three | one icon set, drawn at one weight, at one optical size |
| 10 | Fit the brand | (see section 6) | can a stranger say what this page sells in one sentence, from the page alone | the page's own subject, named in its own words |
| 11 | Micro interactions | add | does the primary action answer - focus, hover, press, success, error | a state for each of the five, on the action only |
| 12 | Animations | lighten | count the animations; does each one explain a change | motion only where something moved, under 200 ms, and none for decoration |
| 13 | Responsive design | turn on | the breakpoints actually rendered and inspected: 320, 360, 390, 768, 1024, 1440 | a base stylesheet for the smallest screen and one breakpoint per real change |
| 14 | Accessibility | improve | contrast ratios, focus visibility, heading order, labels, `lang`, zoom to 200% | the four checks in 14.5 and 14.2, run rather than assumed |
| 15 | Loading speed | speed up | LCP, TTFB, long tasks, transfer size, from a named instrument and a named state | the budgets in 5.3 and 5.12, measured warm and stated |
| 16 | User journey | simplify | count the steps from landing to the thing done, and the choices at each | the shortest path to the primary action, with the choices that remain made visible |
| 17 | Conversion rate | strengthen | is the primary action above the fold, unique, and repeated where the reader hesitates | one action, stated once per screen, with its cost in the open |
| 18 | UI and UX | fix | the list of the seventeen above, unresolved | nothing new - this item is the sum |

**The rule's second half is the one a lane forgets.** Removing a tell is not the same as adding a design. Item 3 alone cost us a whole take: the owner rejected the hairlines and the boxed chrome in four words before this reel arrived, and the reel explains why - the boxes were glass by another name. A lane that reads only the action column deletes until the page is empty, and a page with nothing on it is not a page with no tells.

Broken by: removing a tell and leaving the space it filled; scoring the page by feel; treating the eighteen as a design brief rather than a list of symptoms.

## 2. Why it exists

The page we shipped had hairlines and boxed chrome on every card, a frosted layer under the header, and a gradient in the hero. None of that was decided; it came with the template and it survived because nothing was checking. The owner's rejection was four words long and arrived before the reel, and the reel is the same judgement with eighteen items and a number attached.

The second reason is that the eighteen are *gradeable*. A design review produces opinions; this produces a number a person can watch fall across two takes, which is exactly what a rebuild needs to show.

- **Source:** reel `DhVnbmBTDdo`, 24 Dec 2026, 56.7 s, forwarded with no words. The eighteen items and their imperative wording are the parent's reading of the frames.
- **My reading:** the check column, the replacement column, the score's status, the brand reading in section 6, and the conflict record against 14.6.

## 3. The score, and what it is not

**The score is directional, not a measurement.** Nobody can compute 72 from a page. The reel's counter moves in five-to-six-point steps because eighteen items into a hundred points is roughly that, and the number is a summary of how many signatures are still there - not a quality score, not a percentage of anything.

What a lane can do instead, item by item, is measure. The check column in section 1 is that list: gradient count, glass count, emoji count, icon sets, colour count, accent count, breakpoints inspected, contrast ratios, LCP, steps to the action. **The score is then a summary of measurements rather than an opinion**, and the honest way to report it is both numbers: "score 61, from: 2 gradients, 4 glass panels, 11 emoji, 3 icon sets, 246 accent carriers, 2 of 6 breakpoints inspected, LCP 376 ms warm".

**Why the number is still worth having:** a page that scores 90 and a page that scores 40 are different pages, and the difference survives the argument about whether 61 or 58 is right. The number's job is to make the direction of travel visible across two takes, and a lane that argues about the exact figure has missed the point of it.

**The one thing the score must never do:** stand in for the measurements. A report that says "we went from 40 to 88" with no counts behind it is the failure this section exists to prevent.

## 4. What replaces each removal, in more than a line

The table in section 1 gives each item a replacement in a phrase. This section is the argument, for the items where a lane will be tempted to remove and stop.

**1 - Templates.** A template is not a sin; a template that shows through is. What replaces it is a system built for this page's own content: the spacing base the page needs, the two type roles it uses, the one accent its states require. The test is that a stranger cannot find the starter kit's demo section order in our page.

**2 - Gradients.** A gradient is a claim about light. If the page has a light source - a glow from a screen, a lamp, a window - a gradient can model it and it earns its place. If there is no source, the gradient is a fill that says "we had a flat area", and what replaces it is either a flat colour or a real image. **The test:** name the light source in one sentence, or remove the gradient.

**3 - Glassmorphism.** Frosted panels, translucent boxes with a hairline and a soft shadow - these are the visual grammar of a template, and they were on our page. What replaces them is hierarchy and white space: the thing that matters is raised by contrast and by the space around it, not by a frosted box. **The test:** count `backdrop-filter` and count the panels that have a border, a translucent fill and a shadow together. The number should be zero, and every place one was, the design has to answer "what separates this from that" with space, weight or contrast instead.

**4 - Typography.** One display face, one text face, a scale with a ratio, a measure of 45-75 characters, and line height that changes with size. What replaces a default type stack is a decision about the two roles and the scale, not a third face.

**5 - Visual hierarchy.** Hierarchy is the reader's path through the page. What replaces competing signals is one primary action per screen, one heading level at a time, and space as the separator instead of lines. **The test:** cover the page and count how many things shout on the first screen. One.

**6 - Design system.** Tokens: spacing, type, colour, radii, motion durations. One spacing base, applied; one radius set; one palette with named roles. What replaces literals scattered through the CSS is a small set of names that the page uses everywhere.

**7 - Colour palette.** One ground, one ink, one accent used only for state and action, a contrast floor recorded as a decision. What replaces a palette that grew by addition is a palette with roles and a measured floor - the direction file's `#8db8ff` at an 8:1 floor is the shape.

**8 - White space.** A scale, not a guess: the gaps between things that differ are a token, and the gap inside a thing is smaller than the gap between things. What replaces uneven padding is the scale applied where it belongs.

**9 - Custom icons.** One set, one weight, one optical size, drawn or chosen deliberately. What replaces emoji is not "any icons" - it is one set, used consistently, at the size the text needs.

**11 - Micro interactions.** The action answers: focus ring visible, hover state, pressed state, a success state, an error state. Five states on the primary action, and they are the page's whole interaction vocabulary.

**12 - Animations.** Motion where something moved: a panel opening, a list reordering, a save completing. Under 200 ms, and nothing that moves to look alive.

**13 - Responsive design.** A base stylesheet for the smallest screen, one breakpoint per real change in the layout, and every breakpoint inspected rather than assumed. What replaces "it looks fine on my laptop" is a list of widths with a screenshot at each.

**14 - Accessibility.** Contrast, focus, heading order, labels, `lang`, zoom. What replaces "we will do an audit" is the four checks in 14.5 run and dated.

**15 - Loading speed.** Budgets, measured with a named instrument in a named state, warm and repeated. What replaces a number from a fresh browser is the same number from the same browser twice.

**16 - User journey.** The shortest path from landing to done, with the choices that remain made visible. What replaces a five-step flow is a count of the steps and a reason for each one that survives.

**17 - Conversion rate.** One action, above the fold, stated once per screen, with its cost in the open. What replaces a page that asks for three things is a page that asks for one.

**18 - UI and UX.** The sum: the seventeen above, unresolved, listed. It is the item that exists so the audit has a closing line.

## 5. How to run the audit

1. **Measure first, in one pass.** Open the page and run the checks in the check column: counts, contrast, breakpoints, LCP, steps. Twenty minutes for a page, and the counts go into the sheet.
2. **Score from the sheet.** Each item scores 0 if the signature is absent, half if it is present but has a reason recorded, full if it is present and unexamined. Sum to a hundred by the reel's own weighting (roughly five to six per item).
3. **Fix in the order that costs least.** Items 1-9 are the look; 11-13 are the behaviour; 14-17 are the quality. A lane with one afternoon does 3, 5, 7, 8, 9 and 12, because those are the ones a visitor sees in the first two seconds.
4. **Replace, do not delete.** Every removal gets its replacement from section 4 in the same commit. A commit that only removes is a commit that has not finished.
5. **Re-measure and re-score.** Same instrument, same state, second number. The pair is the artifact.
6. **Write the two numbers and the counts behind them** into the report, and date the run.

**The gate:** a take does not ship with an unexamined item in the look group (1-10). Everything else can ship with its score named.

## 6. Item 10: fit the brand, and our reading of it

Item 10 is the one that cannot be scored from the page, and it is the one that matters most.

**The parent's framing, which is the repository's:** for us the brand is a utility catalogue whose whole claim is that nothing leaves the device. Anything that reads as fashion, as an agency portfolio, or as a landing page for a product that does not exist is off-brand even when it is beautiful.

**This is our reading, not the reel's.** The reel says "fit the brand"; it does not say what our brand is. The reading above is the parent's, and it is the one a lane should apply.

**How to check it without taste:** read the page as a stranger and answer three questions.

1. **What does this sell?** One sentence, in the page's own words. If the answer needs a second sentence, the page is selling a feeling.
2. **What does it cost me?** Money, an account, a file leaving the device. The answer must be on the page, not inferred.
3. **Who is it for?** A person with a job, named. "Everyone" is the answer that fails.

**The three off-brand shapes, named so a lane can spot them:**

- **The fashion shape:** large display type, a palette that reads as a season, photography of people rather than of the thing. It is beautiful and it says "we are a brand", which is the opposite of "this is a tool".
- **The agency shape:** a grid of case studies, a manifesto, an "our process" section. It says "we will design something for you", and we do not.
- **The imaginary-product shape:** a hero for a product that does not exist yet, a waitlist, a "coming soon". It asks the visitor to believe before they can use anything.

**Our page's version of fitting the brand:** a catalogue that opens with a search box, then the thing's name, then a shelf of tools that each do one job and say what they do, with the promise - nothing leaves your device - stated once and proven by the save. The direction file's structure is that shape, and item 10 is why the structure was approved rather than argued.

## 7. CONFLICTS WITH / WINNER / LAYER

**CONFLICTS WITH:** 14.6 (the page must not look like the template it was built from).
**WINNER:** neither, by default - they govern different acts. **14.6 governs a page we ship; 14.8 governs a page we are judging.** Where both apply to the same page at the same moment, **the stricter one wins**, and the record says which that was.
**LAYER:** the design rules, section 14, both scoped `[site]`.

**Why they overlap deliberately:** 14.6 asks "does this look like the tool that made it" and answers with five tells, each checkable on our own page. 14.8 asks "how much of the standard AI look is left" and answers with a number that can be watched across two takes. The five tells are a subset of the eighteen - the accent count, the emoji, the three-card row, the hero's promise, the tab title and favicon - and a page can pass 14.6's five and score 55 on 14.8, because the glass, the gradients and the type scale are not in 14.6's five.

**The four cases, worked:**

1. **A page we ship, judged by both.** 14.6's five are gates: a second accent, an emoji, an unforced three-card row, a promise hero, a framework tab title are each a defect to fix. 14.8's eighteen are a score: fix what the gate names, then score, then decide whether the score is good enough to ship. The stricter one wins where they touch, which in practice means the accent rule: 14.6's sharpened form (the accent on every link) is stricter than 14.8's item 7, so 14.6 wins that row and 14.8's score counts the carriers as its own measurement.
2. **A page we are judging, not shipping** - a reference, a competitor, a template we are considering. 14.6's five still describe defects, but the judgement is 14.8's: score it, name what is left, and decide. A reference that scores 40 on 14.8 and passes 14.6's five is a page whose craft we can take and whose signature we must refuse.
3. **A gradient.** 14.6 explicitly allows a gradient on the page's subject where the eye travels from it to the action, and refuses it as chrome wearing a meaningless fill. 14.8's item 2 asks for the light source. Both agree, and 14.8's test is the one that decides the case 14.6 leaves open.
4. **A hairline or a box.** 14.6 does not name them; 14.8's item 3 does, under glassmorphism. That is the case that cost us a take, and it is why 14.8 exists: 14.6's five could not see the boxes.

**What the record means for a lane:** load 14.6 first when the question is "is this ours", load 14.8 first when the question is "how far from done is this", and when a row appears in both, apply 14.6's value if it is stricter and record the decision in the report.

## 8. The score sheet

```
page: <url>            run: <yyyy-mm-dd hh:mm>       instrument: <browser, config, viewport, warm/cold>

 1 templates        <0|0.5|1>   marker: <what showed it>
 2 gradients        <0|0.5|1>   count: <n>   light source named: <yes|no>
 3 glass            <0|0.5|1>   count: <n>
 4 typography       <0|0.5|1>   faces: <n>   sizes: <n>   measure: <chars>
 5 hierarchy        <0|0.5|1>   competing signals on first screen: <n>
 6 design system    <0|0.5|1>   tokens: <yes|partial|no>
 7 palette          <0|0.5|1>   colours: <n>   accents: <n>   accent carriers: <n>   contrast: <x:1>
 8 white space      <0|0.5|1>   scale applied: <yes|partial|no>
 9 icons            <0|0.5|1>   emoji: <n>   sets: <n>
10 brand fit        <0|0.5|1>   sells: <one sentence>   cost: <on page|not>   for: <who>
11 micro           <0|0.5|1>   states on the action: <n of 5>
12 animations      <0|0.5|1>   count: <n>   longest: <ms>
13 responsive      <0|0.5|1>   widths inspected: <list>
14 accessibility   <0|0.5|1>   contrast <x:1>  focus <yes|no>  headings <ok|no>  lang <ok|no>
15 speed           <0|0.5|1>   LCP <ms>  TTFB <ms>  long tasks <n>  transfer <kB>
16 journey         <0|0.5|1>   steps to done: <n>
17 conversion      <0|0.5|1>   action above fold: <yes|no>   cost stated: <yes|no>
18 sum             -           the unresolved list

score: <n>/100   from: <the counts above>
```

**How to read the sheet:** a row with a count is a measurement; a row with only a verdict is an opinion, and the rule's whole value is in the counts. A sheet with more than three rows lacking a count is a sheet that has not been run.

## 9. Worked example: our homepage, 24 Dec 2026

Not a full run - the numbers below are the ones this repository already holds, and the rest are named as unmeasured rather than guessed.

| # | Item | What we know | Score |
| --- | --- | --- | --- |
| 2 | Gradients | a gradient in the hero, no light source named | 1 |
| 3 | Glass | hairlines and boxed chrome on the cards, rejected by the owner in four words | 1 |
| 7 | Palette | the accent on **246 text elements**; the direction file sets an 8:1 floor | 1 |
| 9 | Icons | not counted; the owner's rejection did not mention emoji | unmeasured |
| 13 | Responsive | 320, 360, 390, 768, 1024, 1440 **not yet asserted** | 1 |
| 15 | Speed | LCP 328-376 ms warm, TTFB 272-292 ms warm, 0 long tasks, POP MXP | 0.5 - fast, and the cold number was withdrawn |
| 14 | Accessibility | contrast measured on the accent only; focus and heading order unmeasured | 0.5 |

**The reading:** the look group is where the page loses, and it loses on exactly the three items the owner named by rejecting the take. The behaviour and quality groups are mostly unmeasured rather than bad, which is a different problem: an unmeasured row scores full under section 5's rule, and that is deliberate - the audit's job is to make the unmeasured visible, not to give the page the benefit of the doubt.

**What the rebuild is scored against:** the same sheet, same instrument, after the lines and boxes come out. The number to beat is the one this run would produce, and the run that matters is the pair.

## 10. The items that a lane will get wrong, in order of likelihood

**Item 3, glass.** The most likely to be over-applied. Removing every border and shadow leaves a page with no separation at all, and the reader loses the grouping. The replacement is space and contrast, which means the lane has to do the harder work of deciding what groups with what. **The failure looks like:** a page that is flat, airy and impossible to scan.

**Item 2, gradients.** The second most likely to be over-applied. A page with no gradient at all can be right, and a page that removed a gradient which was doing real work - a glow behind the primary action, a fade that told the eye where the content ends - is worse than it was. **The failure looks like:** a flat area that used to have a subject.

**Item 5, hierarchy.** The easiest to declare fixed and the hardest to fix. A lane that removes competing signals without deciding what the reader should see first has made the page quieter and not clearer. **The failure looks like:** a page where nothing shouts and nothing is found.

**Item 12, animations.** Removing motion is easy; keeping the motion that explains a change is the work. A page with no transition on a panel that opens reads as broken, not as restrained.

**Item 13, responsive.** The most likely to be claimed. "It is responsive" without a list of widths inspected is the claim this repository has already made once and had to withdraw.

**Item 14, accessibility.** The most likely to be replaced by a score from a tool. A 100 on an automated audit is not accessibility; it is the absence of the failures that tool knows about. The four checks in 14.5 are the ones a lane runs by hand.

**Item 17, conversion.** The one most likely to be gamed by making the button bigger. The rule is one action, stated once per screen, with its cost in the open - not a louder button.

## 11. What the audit does to a rebuild

A rebuild against these eighteen has a shape, and it is not "delete everything the audit names":

1. **Score the page as it is.** One run, dated, with counts. This is the baseline, and without it the rebuild cannot show anything.
2. **Take the look group first** (1-10), because the visitor's first two seconds are there.
3. **For each removal, write the replacement in the same commit.** The commit message says which item and what replaced it: "3 glass: removed the frosted header panel, added the content grid and the space token that separates the header from the lede".
4. **Re-score after the look group.** The number should move by ten or more points if the work was real. A move of two points means the removals were cosmetic.
5. **Then the behaviour group** (11-13), then the quality group (14-17).
6. **Score again at the end**, and put the two numbers side by side in the report with the counts behind them.

**What the rebuild must not do:** use the audit as the brief. The brief is the direction file; the audit is the check on the brief's execution. A lane that designs to the eighteen produces a page whose only property is the absence of eighteen things, which is section 1's second half.

## 12. The frames, and what this file does not have

The reel's counter reads 100, 72, 40, 11, 0 at the sampled frames. That is the parent's sample, and it is enough to establish the structure: a hundred points, eighteen items, each item worth roughly five to six, and the score falling as the items are counted.

**What this file does not have:** this lane's own frame timestamps, its own transcription of the audio, and its own reading of the imperative wording. The eighteen items, their order and their imperative form are the parent's, and the file records them as his rather than presenting them as a transcript this lane made.

**Why that is stated rather than smoothed over:** a rule about a reel whose frames this lane has not seen is a rule built on a summary, and 7.12's own status line names the same gap for the same reason. The fix is one lane watching the reel and filling the frame column, and it is owed.

## 13. Provenance

- **Source:** reel `DhVnbmBTDdo`, forwarded 24 Dec 2026, 56.7 s, 1080x1920, Arabic with English terms, no words attached. The eighteen items and the counter values are the parent's reading; the URL and the duration are from his message.
- **Transcript status:** not watched by this lane. Recorded as the parent's reading, dated, with the gap named in section 12.
- **What is his:** the eighteen items, their order, the imperative wording, the hundred-to-zero structure, and the instruction that the skill should sit beside 14.6 and say which wins.
- **What is mine:** the check column, the replacement column, the score sheet, the worked example, the failure list in section 10, and the conflict record.
- **Where the claim was checked:** nowhere as a full run. The three items the owner rejected - glass, gradients, the accent - have artifacts in this repository from tonight's work, and the rest are unmeasured.
- **Owed:** one full run with the sheet filled, on the rebuilt page, and a second run after it to show the number move.

## 14. The one thing to remember

Eighteen signatures, each one scored and each one replaced. Removing a tell is not a design; a page with nothing left is not a page with no tells.

## 15. The three items that are already doing work tonight

The front-door lane is rebuilding against these eighteen now, and three of them are load-bearing in that rebuild rather than theoretical:

- **Item 3 (glass).** The hairlines and boxed chrome the owner rejected in four words are this item. The rebuild removes them, and the replacement is the content grid and the space token - the direction file's structure, unchanged.
- **Item 5 (hierarchy).** With the boxes gone, the separation has to come from hierarchy: the shelf title, the cell, the note under the last shelf. That is why the structure was approved and why the boxes could go without the page collapsing.
- **Item 7 (palette).** The accent's 246 carriers are this item's measurement, and the direction file's 8:1 floor with the accent on state and action only is its replacement.

**What that means for the lane:** the skill is not a document written after the rebuild; it is the checklist the rebuild is being scored on. A lane that scores its own pair before the owner sees it has done the work this file exists for, and the score sheet in section 8 is what it fills.
