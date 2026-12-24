---
name: rule-14-3-mobile-first-base-stylesheet
description: "Rule 14.3 of the Warsha playbook: mobile-first means the base stylesheet is the small screen. Use when writing or reviewing layout CSS, when a max-width media query appears, when a design is adapted down from a desktop comp, and when a reference site sizes its whole page off one scaled unit. Carries the query direction, the breakpoint set for our catalogue, the named trade of a scaled page, and the check."
primary-agent-roles: [task_agent]
---

# Rule 14.3: mobile-first means the base stylesheet is the small screen

**Scope:** [site]
**Door:** instruction, from ES-3 (Carlos Azaustre, on `max-width` media queries as a sign of a desktop-first design), extended on 24 Dec 2026 with the reference site whose whole page is one layout scaled off a single viewport unit.
**Status:** **owed.** The rule is written and its source is cited; our stylesheet has not been audited for `max-width` media queries, and the page has not been checked at 320, 360 and 390 with every measurement asserted. The artifacts that would close it are named in section 8: the count of `max-width` queries, and one screenshot and one assertion per breakpoint on both language sides.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**The base stylesheet is the smallest screen, and every wider layout is added with `min-width`.** Concretely: no `max-width` media query anywhere in the stylesheet; the base rules style 320px and everything above it; each wider breakpoint adds or overrides rather than undoing; and the page is checked at every named breakpoint with the measurement asserted rather than eyeballed.

The rule as a list of what it forbids:

- It is **broken** by a `max-width` media query, because it means the base was written for a wide screen and the small screen is the exception.
- It is **broken** by a desktop-first cascade in disguise: `min-width` queries that undo desktop defaults, which is the same design with the syntax reversed.
- It is **broken** by a layout that has one state and scales it - the reference's single `--u` unit - because a catalogue has to change at 320, 360 and 390 rather than shrink uniformly.
- It is **broken** by a breakpoint that exists because a device exists ("iPhone 14") rather than because the content breaks there.
- It is **not broken** by `max-width` on a container or an image, which is a width limit and not a media query.
- It is **not broken** by a `min-width` query whose value is in rem, which is the form that respects the reader's font size (14.2).

The one-line form: **max-width queries <count, target 0>, breakpoints <list>, base styles the smallest <yes|no>, assertions per breakpoint <n>, checked at <list>**.

## 2. Why it exists

The direction of a media query tells you which design was the real one. A `min-width` query says: this is the page, and here is what it gains when there is room. A `max-width` query says: this is the page, and here is what I had to take away when there was not.

The second is not a syntax preference. It is a design process: someone drew a desktop comp, built it, opened it on a phone, and started subtracting. What gets subtracted first is whatever was least considered - a label, a second line of a heading, the spacing that made the page breathe - because the desktop comp never had to justify them. The result is a phone layout that is the desktop layout with parts removed, and it reads that way.

The other reason is arithmetic. A page designed at 320 first has to answer the hard questions early: what is the smallest type that is still readable, how many cards fit, what happens to a four-word app name. Those answers constrain the wide layout in a way that a desktop design never constrains the narrow one.

- **Source:** ES-3, Carlos Azaustre, "¿Es tu web realmente mobile-first?", https://carlosazaustre.es/blog/es-tu-web-realmente-mobile-first - read 24 Dec 2026 by the batch lane. The check it gives is the one this rule carries: a `max-width` query means the design was written desktop-first and adapted down.
- **Source for the scaled-page example:** the reference site `https://sorvine.openship.mdxcorp.net/`, measured by the parent with `designlang` on 24 Dec 2026: `--u: clamp(0.8px, min(100vw/1470, 100vh/936), 1.4px)`, every measurement multiplied by it, headings 35 to 39px at 700 on a measure of about 39 characters.
- **My reading:** the breakpoint set in section 10, the assertions-per-breakpoint requirement, the named trade in section 11, and the check are mine. The query direction is Azaustre's; the scaled page is the reference's, measured by the parent.

## 3. The steps

1. **Count the `max-width` media queries.** One grep, and the count is the rule's headline number:

   ```
   grep -nE '@media[^{]*max-width' site.css
   ```

   Every hit is either a violation or a container query written in the wrong syntax; both need looking at.
2. **Write the base rules for 320.** No media query around them. One column, the smallest readable type, the tightest spacing that still separates things, the app name allowed to wrap.
3. **Add `min-width` queries in the order the content breaks.** Not in the order devices exist. A group of cards that goes from one column to two at 480, to three at 768, to four at 1100 - each breakpoint justified by the content, and each value in rem.
4. **Name the breakpoints once, in a comment at the top of the stylesheet**, with the reason for each. A breakpoint with no reason is a breakpoint nobody can defend or remove.
5. **Check every breakpoint, with an assertion.** At 320, 360, 390, 768, 1024 and 1440: the number of columns, the left edge of the first card, the measure of the lede, and the absence of a horizontal scrollbar. Written down, not eyeballed.
6. **Check the small end twice.** 320 is the narrowest phone still in use and the one that breaks first; 360 and 390 are the common Android and iPhone widths. If the page holds at 320, it holds above it.
7. **Do not scale the page instead of breaking it.** If a single unit sizes everything, there is no breakpoint at which the layout changes, and the small screen gets a shrunken desktop rather than a small-screen design - section 11 is the full trade.
8. **Record the numbers** per breakpoint, per language side, with screenshots.

**No gate yet.** A lint rule that fails on `@media (max-width` in the stylesheet is one line, and it is not written here.

## 4. The check

- **What to measure:** the count of `max-width` queries, the breakpoint list with its reasons, and the assertions at each breakpoint.
- **Where the number comes from:** the grep, the stylesheet's own comment, and the browser at each width.
- **What passing looks like:** zero `max-width` queries; the base rules outside any query; breakpoints in rem with reasons; six widths asserted on both sides.
- **What failing looks like:** `@media (max-width: 768px) { ... }`; a base rule that styles a 1200px container and a query that reduces it; a phone layout with a label removed that the desktop had.
- **Watch it fail first:** the reference site is the demonstration of the subtler failure. It has no `max-width` queries and no `min-width` queries either: it has one layout scaled by `--u`, so it passes a naive "no max-width" check and fails the rule's purpose, because at 320 the page is a 0.8x-scale of the desktop rather than a design for 320.

**The report line a lane pastes:**

```
14.3: max-width queries <n> (target 0), breakpoints <list with reasons>, base at 320 <yes|no>,
asserted <n> widths x <2 languages>, horizontal scrollbar <none|at which width>, screenshots <paths>
```

## 5. The failure it prevents

- **The failure:** a phone layout that is the desktop layout with pieces removed, and a small screen that gets a shrunken page rather than a designed one.
- **The evidence:** the rule's source names the mechanism (`max-width` means desktop-first), and the reference site is a live instance of the scaled version - a page that looks perfect at every window size and has no small-screen design at all, only a smaller copy of the large one.
- **What it cost:** nothing measured. The risk is specific to a catalogue of 311 apps: each app name has to fit a card at 320, and a layout designed at 1440 will have chosen a card width that makes those names wrap to three lines on the narrowest phone.

## 6. When it does not apply

- **A page whose content only exists on a wide screen** - a data table with twelve columns, an editor - because the small screen is not a target; the page then says so and offers a different view rather than a shrunken one.
- **An email** - because email clients do not support media queries consistently; the base is a single column and that is the whole design.
- **A print stylesheet** - because the medium is fixed.
- **A container query** - because it asks about the container's width rather than the viewport's, and it is the better tool when a component appears in several contexts.
- **Never** is the answer for a page a phone will open. If a `max-width` query is the only way to make the page work, the base was written for the wrong screen and the fix is the base.

## 7. Worked example, from our own site

**What exists:** no audit. The repository does not record whether our stylesheet uses `max-width` queries, and the page has not been asserted at 320, 360 or 390. That is the honest state, and it is a grep and six screenshots away from being closed.

**What the measurements we do have say:** the homepage's cards sit at 323, 640 and 957 with a width of 305 and 12px gutters at 1600px wide (measured 24 Dec 2026 during the 14.7 run), and the page's total height at that width is 4,050px. At 320 wide, three columns of 305 plus gutters cannot fit, so the layout must already change somewhere - and whether that change is a `min-width` that adds columns or a `max-width` that removes them is exactly what the audit would say.

**The reference's numbers, for comparison:** one layout, scaled by `--u`, with headings at 35 to 39px on a 39-character measure and a 2px spacing base. It is beautiful at every width and it has no breakpoints at all, which is the trade section 11 names.

**What a lane should do next time:** run the grep and the six widths before the first layout change, because the answer decides whether the redesign is an addition or a rewrite.

## 15. Rewriting a desktop-first stylesheet, in order

A lane that finds a `max-width` cascade does not have to rewrite the page from scratch. Five steps, and the order matters because each one makes the next cheaper.

1. **Write the base as if the query did not exist.** Take the query's body - the narrow rules - and move them into the base. The page now looks right at 320 and wrong at 1440, which is the correct intermediate state: the small screen is the design and the wide screen is the addition.
2. **Move the wide rules into `min-width` queries at the widths where the content breaks.** The rules that were in the base and described a wide layout become the additions. The value is the width at which the content needs them, not the width the original query used.
3. **Delete the `max-width` queries.** If any remain, they were doing something the base cannot, and that is a finding rather than a leftover.
4. **Re-check the six widths**, with the five assertions from section 13. The page will have changed at every width, and the assertions are what stop the change from being a regression.
5. **Write the breakpoint comment.** The widths, in order, with the reason for each, at the top of the stylesheet. A lane that rewrote the cascade and did not write the comment has left the next lane to infer the reasons from the numbers.

**What this costs:** a day for a page with three components, and it is a day that removes a class of bug - the label that vanished on a phone, the column that stacked in the wrong order - rather than one instance of it.

**What it does not fix:** the design decisions the desktop comp made. If the phone layout needs a different card - a shorter description, a different order - that is a design change, and the rule makes it possible rather than doing it.

## 16. The small screen as a design constraint, not a degraded one

The rule's real claim is not about media query syntax. It is that **the small screen is where the design decisions have to be made, because it is where there is no room to avoid them.**

Three questions a 320-wide screen forces, and a 1440-wide one lets you defer:

- **What is the app called, and does it fit?** At 1440 a card is 305px wide and an app name fits on one line. At 320 the card is 288 and a four-word name wraps to three lines, which changes the row height and the rhythm. The design has to decide: truncate, allow two lines, or shorten the names.
- **What is the one thing on this screen?** At 1440 the page can show a hero, three paragraphs, a search field and three groups. At 320 it shows a heading, one line of copy and the search field, and everything else is below the fold. Which of those is the page is a decision the wide screen never had to make.
- **What does the visitor's thumb reach?** At 320 the search field and the first card are both in reach; at 1440 they are in a different relationship to the hand. The wide design is a design for a pointer.

**A lane that starts at 1440 answers none of these**, and the phone layout becomes whatever is left after the removals - which is why a phone layout written that way has a heading with no copy, a search field with no label, and a card row that shows one and a half cards.

## 17. The measure at each width, and the reference's 39 characters

The reference sets its headings on a measure of about 39 characters, which is a display decision and a good one. Our catalogue has a different problem: the measure of a card's description at 320, 390 and 768, and whether it stays readable as the columns change.

**The rule of thumb:** 45 to 75 characters for body text, shorter for display. A card description at 320 is often 30 to 40 characters across three lines, which is fine; the failure is a card that at 768 sits in a column so wide that the description runs to 90 characters on one line.

**The fix is not a `max-width` on the paragraph alone**, because that is a container limit and the layout should have handled it. The fix is the column width: a three-column grid at 768 with a 640px container gives 200px columns, and the description wraps. A two-column grid gives 310px, which is where a 60-character measure lives.

**What to assert:** characters per line in the longest card description at each width, and the number of lines it occupies. Both are one query in the browser, and both change visibly when a breakpoint is wrong.

## 18. The relationship between this rule and the design rules

- **14.6 and 14.7** own what the page looks like at the width the owner will look at it, which is usually a desktop. This rule owns whether that look survives at every other width.
- **14.2** owns the units; this rule owns the widths. A breakpoint in px ignores the reader's font size in exactly the way a font size in px does.
- **5.10** owns the DOM budget; a mobile-first layout is usually a smaller DOM at small widths, because it does not render columns it hides.
- **H17** owns the reference: extract the tokens, take the craft, replace the identity - and do not take the scaling unit, which is this rule's subject.

**The boundary in one line:** a page can be beautiful at 1440 and unusable at 320, and both rules are satisfied only when the same page is checked at both.

## 19. The record

```
14.3 - layout, <page>, <date>

max-width queries:   <n>   (target 0)
base styles:         320   <yes|no>
breakpoints:         <list with the reason for each, in rem>

width   columns   first-card-left   lede chars/line   tallest card   h-scroll
320     <n>       <px>              <n>               <px>           <none|yes>
360     ...
390     ...
768     ...
1024    ...
1440    ...

language sides checked: <en|ar|both>
screenshots: <paths>
```

**The column that matters most is the horizontal scrollbar**, because it is the one failure that makes a phone page feel broken rather than merely tight. The second is the tallest card, because it is where the catalogue's own content - app names of different lengths - breaks the rhythm the design assumed.
## 20. Provenance

- **Sources:** ES-3 (Carlos Azaustre, mobile-first and the `max-width` tell) for the query direction; the reference site's measurements (parent's `designlang` run, 24 Dec 2026) for the scaled-page trade; our own card measurements (24 Dec 2026) for the worked example.
- **Transcript status:** a written source read rather than transcribed; the reference's numbers are the parent's, not this lane's.
- **What is mine:** the breakpoint set, the assertion requirement, the named trade, and the check.
- **Where the claim was checked:** nowhere on our own pages; the scaled failure is demonstrated by the reference's own unit.
- **Owed:** the `max-width` count, the breakpoint list with reasons, and six widths asserted on both language sides.

## 9. What a `max-width` query actually reveals

A `max-width` query is not always a mistake in isolation - a component may legitimately ask for less room. But in a stylesheet it is a reliable tell, because of what has to be true for it to be written: the base rules describe a wide layout, and the query describes the narrower one as an exception.

**Three things it reveals, in order of how often they are true:**

1. **The design was drawn wide.** The comp was a desktop frame, and the phone was imagined later. The tell is a base rule with a `max-width` on the container and a query that changes it.
2. **The narrow layout is subtractive.** Something was removed - a label, a column, a piece of copy - rather than rearranged. The tell is a query whose body is mostly `display: none`.
3. **The breakpoints came from devices.** `max-width: 375px` and `max-width: 414px` are iPhone widths from two generations ago; a layout designed from its content breaks at 480 and 768, not at a device name.

**What to do with each:** rewrite the base for 320, move the removals into additions, and delete the device breakpoints in favour of the content ones. None of that is a refactor of the syntax; it is a redo of the order in which the layout was thought about.

## 10. The breakpoints for our catalogue

Six widths, each with a reason, and each written in rem so the reader's font size moves them (14.2):

| Width | Reason |
| --- | --- |
| 320 | the narrowest phone still in use, and the one that breaks first |
| 360 | the common Android width; the first width at which a two-line app name fits |
| 390 | the common iPhone width; the first width at which a card can hold a description |
| 768 | a tablet in portrait; the first width at which two columns of cards are comfortable |
| 1024 | a laptop; three columns |
| 1440 | a wide desktop; four columns, and the point at which the measure stops growing |

**What makes this set defensible:** each width is where the content changes, not where a device exists. A 320 phone and a 390 phone get different layouts because a 320 phone cannot hold the same card, not because they are different products.

**What it does not cover:** the space between 390 and 768, where a large phone in landscape sits. That is fine - the layout at 390 holds up to 768 by design, and a breakpoint that exists only to fill a gap is a breakpoint nobody can defend.

## 11. The scaled page, and the trade it makes

The reference does something no stylesheet in this playbook does, and it does it beautifully:

```css
--u: clamp(0.8px, min(100vw / 1470, 100vh / 936), 1.4px);
```

Every measurement - type, spacing, radius, card width, line height - is a multiple of `--u`. The page was drawn at 1470 by 936 and it renders proportionally at any window size, clamped so it never gets smaller than 0.8x or larger than 1.4x. That is why it looks perfect at every width, why it scores 0/100 on the genericness check with a design score of 94, and why the front door of a landing page can be built this way.

**What it buys:**

- **Proportional fidelity.** The composition holds at any window size, because everything scales together. A hero that is balanced at 1470 is balanced at 1100.
- **One set of numbers.** A designer's measurements transfer directly, because there is one unit.
- **No breakpoint bugs**, because there are no breakpoints.

**What it costs, and this is the trade in full:**

- **Every breakpoint.** A catalogue must break at 320, 360 and 390 with every measurement assertable. A scaled page has no breakpoint at which the layout changes; at 320 the type is 0.8x of the desktop's, which is 12px body text and a 28px heading - smaller than the design intended and smaller than the reader needs.
- **Every pin.** A check that says "the card padding is 12px" cannot be written against `calc(6 * var(--u))`, because the value depends on the window. The assertion becomes a range, and a range is a weaker check.
- **Every density decision.** Spacing, type and padding move together, so a lane cannot tighten the cards without shrinking the headings. In a catalogue of 311 apps, density is the thing that most needs independent control.
- **The reader's font size.** `--u` is derived from the viewport in px, so it ignores the setting 14.2 exists to respect.

**The trade in one sentence:** a scaled page buys proportional fidelity and pays for it with every breakpoint, every pin and every density decision. A lane that copies a reference's scaling has copied the thing that will break it.

**What to take instead:** the proportions. The reference's type ratios, its measure and its spacing rhythm can all be expressed in rem with breakpoints, and the page will look like the reference at the widths the reference was drawn for while remaining a design at every other width.

## 12. Container queries, which are not a loophole

A container query asks about the container's width rather than the viewport's, and it is the right tool when a component appears in several contexts - a card in a three-column grid and the same card in a sidebar.

**What it does not do:** it does not rescue a desktop-first stylesheet. A component written for a wide container and queried with `max-width` on the container is the same failure one level down. The rule applies to the component as much as to the page: base for the smallest container, `min-width` from there.

**And it does not replace the page's breakpoints.** A page still has to decide its columns at 320, 390 and 768; the container query decides what a card does inside whatever column it lands in. Both, in that order.

## 13. The assertions, at each width

An assertion is a number a check can compare, and the five that matter for a card catalogue are:

- **The column count.** `getComputedStyle(grid).gridTemplateColumns.split(' ').length` at each width.
- **The left edge of the first card.** It should equal the container's left edge, at every width, which is the grid test 14.7 already runs at 1600.
- **The measure of the lede.** Characters per line at each width, which should stay within the readable range rather than growing with the container.
- **The absence of a horizontal scrollbar.** `document.documentElement.scrollWidth <= window.innerWidth`.
- **The height of the tallest card**, which is where a long app name wraps to three lines and the row grows.

**Why these five:** each corresponds to a failure that a screenshot shows and a person might miss. The column count catches a breakpoint that did not fire; the left edge catches a grid that drifted; the measure catches a container in px; the scrollbar catches an overflow; the tallest card catches the catalogue's specific problem, which is that app names are not the same length.

## 14. The objections a lane will raise

**"`max-width` is easier to think about from the desktop comp."** It is, and it produces the phone layout nobody designed.

**"Our base is fine, the query is just for one component."** Then it is a container query written as a media query, and it should be moved.

**"We support 320 but nobody uses it."** Then the page holds at 320 and nobody notices; the check costs one screenshot.

**"The reference does it with one unit and looks perfect."** At every window size, for a reader who has not changed their text size, on a page with no catalogue. Section 11 is the trade.

**"Breakpoints in px are standard."** They are common, and they ignore the reader's font size, which is 14.2's point applied to layout.

**"The design is responsive, it has media queries."** Having queries is not the test. The direction of the queries is, and the test is the count of `max-width` ones.

## 21. The Arabic side, which is a second layout at every breakpoint

A mobile-first layout in two languages is two layouts at every width, and the rule applies to both. Four things change on the RTL side, and each has a breakpoint consequence:

- **The grid mirrors.** The first card's left edge becomes the right edge, so an assertion written as "left edge equals container left" has to be written as "inline-start edge equals container inline-start", or it passes on one side and fails on the other for the wrong reason.
- **The text is shorter and the words are longer.** An Arabic sentence of the same meaning usually occupies fewer characters and more vertical room, so a card that holds one line in English can hold two in Arabic - and the tallest-card assertion is a different card on each side.
- **The type scale is different** (14.2), so the measure at each width is different, and a breakpoint that works for the English measure can leave the Arabic line too long.
- **The language switch moves.** In RTL it sits at the other end of the header, which at 320 is the difference between fitting beside the wordmark and wrapping under it.

**The practical instruction:** run the six widths and the five assertions on both sides, and write the record with a column for the language rather than a note at the bottom. A layout that is mobile-first in English and desktop-first in Arabic is a layout that is half done, and the half that is done is the one the lane happened to look at.

## 22. The sentence this rule exists to prevent

"It is responsive, it has media queries." Every stylesheet with a `max-width` query has media queries, and the phrase describes the syntax rather than the design. The question the rule asks is the one that has an answer in a number: how many `max-width` queries, what breaks at 320, and what does the page look like when the reader's text is bigger and the window is narrow at the same time.

**The answer that satisfies the rule** is short: no `max-width` queries, the base at 320, six widths asserted on both sides, and a horizontal scrollbar nowhere. That is one grep, six screenshots and a table - and it is the difference between a page that is responsive and a page that was designed to be.

Which is why the rule is checked with a grep and a table rather than with a screenshot at one width: the screenshot shows what the page looks like where the lane looked, and the table shows what it looks like everywhere.

And the table is the artifact that lets the next lane see the design at every width without re-taking a single screenshot.

Two rules, one number each: no max-width queries, and no width at which the page scrolls sideways.

## 23. The one-paragraph version

The base stylesheet is the smallest screen and every wider layout is added with `min-width`; a `max-width` query means the design was drawn wide and adapted down; a single scaled unit means it was not adapted at all. The check is a grep for `max-width`, a base that styles 320, and six widths asserted on both language sides with the column count, the inline-start edge, the measure, the tallest card and the horizontal scrollbar written down. The trade to refuse, when a reference site offers it, is proportional fidelity bought with every breakpoint, every pin and every density decision.

That is the rule, and the grep is the first thing a lane should run on any stylesheet it inherits.
