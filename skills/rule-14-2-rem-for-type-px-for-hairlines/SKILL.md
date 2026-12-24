---
name: rule-14-2-rem-for-type-px-for-hairlines
description: "Rule 14.2 of the Warsha playbook: font sizes in rem, borders and hairlines in px. Use when writing or reviewing CSS, when a design system sets a base size, when a page must survive 200% zoom and a raised default font size, and when a reference site sizes everything off one scaled unit. Carries the units, the zoom test, the clamp-unit trap with the sorvine example, and the check."
primary-agent-roles: [task_agent]
---

# Rule 14.2: font sizes in rem, borders and hairlines in px

**Scope:** [site]
**Door:** instruction, from EN-7 (Josh Comeau, 17 May 2022, updated 15 May 2025), extended on 24 Dec 2026 with the reference site whose whole layout is sized off one clamp unit.
**Status:** **owed.** The rule is written and its source is cited; our own stylesheet has not been audited for `font-size` declarations in px, and the zoom test has not been run on either language side. The artifacts that would close it are named in section 8: a grep of the stylesheet for `font-size:` in px, and the page at 200% zoom with a raised default font size, screenshotted.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Type is sized in rem, and borders and hairlines are sized in px.** Concretely: no `font-size` is declared in px anywhere in the stylesheet; every border, outline, divider and hairline is 1px or 2px in px so it stays one device pixel regardless of the visitor's text size; and the page survives 200% browser zoom and a raised default font size without clipping, overlap or a horizontal scrollbar.

The rule as a list of what it forbids:

- It is **broken** by `font-size: 16px` on the root, because it overrides the visitor's browser setting and every rem after it inherits the override.
- It is **broken** by any `font-size` in px on a component, because the visitor who raised their default text size gets nothing.
- It is **broken** by a border declared in rem, because a 0.0625rem border becomes two device pixels at one zoom level and a blur at another.
- It is **broken** by a layout sized off a viewport-derived unit that ignores the user's font size - the reference site's `--u: clamp(0.8px, min(100vw/1470, 100vh/936), 1.4px)` is the example - because at 200% zoom the page scales with the window and the text does not.
- It is **not broken** by px on a `1px` hairline, an `outline-width`, a `border-radius` of 2px, or a fixed aspect ratio.
- It is **not broken** by a `clamp()` on a font size, provided the bounds are in rem - `clamp(1rem, 2.5vw, 2rem)` is compliant; `clamp(16px, 2.5vw, 32px)` is not.

The one-line form: **font-size in px <count, target 0>, root font-size set <yes|no>, borders in px <yes>, zoom 200% holds <yes|no>, raised default size holds <yes|no>**.

## 2. Why it exists

The visitor's browser has a default font size, and it is a setting they chose. `rem` is relative to that setting; `px` ignores it. A stylesheet written entirely in px therefore says to every visitor: "your preference is noted and overridden". A stylesheet written in rem says: "your 20px default is the base, and my type scale is relative to it".

The border half is the mirror image. A hairline should look like a hairline at every text size, so it must be in device pixels rather than in a unit that grows with the text. If a 1px border is declared as 0.0625rem, a visitor with a 32px default gets a 2px border, and the page's rules get heavier as their text gets bigger - which is the opposite of what a design wants.

The third thing, which the reference site made concrete: a layout sized off a single viewport-derived unit looks perfect at any width and is invisible to the visitor's font setting. It is a different failure from px type, and it is worse in one respect - the page scales so smoothly that nobody notices the text never got bigger when the visitor asked for it.

- **Source:** EN-7, Josh Comeau, "The surprising truth about pixels and accessibility", 17 May 2022, updated 15 May 2025, https://www.joshwcomeau.com/css/surprising-truth-about-pixels-and-accessibility/ - read 24 Dec 2026 by the batch lane. The check it gives is the one this rule carries: no `font-size` in px, and the layout holds at 200% zoom and with a raised default font size.
- **Source for the clamp example:** the reference site `https://sorvine.openship.mdxcorp.net/`, measured by the parent with `designlang` on 24 Dec 2026: `--u: clamp(0.8px, min(100vw/1470, 100vh/936), 1.4px)`, with every measurement multiplied by it, headings 35 to 39px at 700 on a measure of about 39 characters, and a 2px spacing base.
- **My reading:** the split between "px type is a failure" and "px borders are correct", the clamp-bounds rule, the zoom test procedure, and the check are mine. The units are Comeau's argument; the clamp example is the reference's, measured by the parent.

## 3. The steps

1. **Audit the stylesheet for px font sizes.** One grep, and the count is the rule's headline number:

   ```
   grep -n 'font-size:[^;]*px' site.css
   ```

   Every hit is a violation. The root `html { font-size: 16px }` is the worst of them, because it overrides the visitor's setting for the whole page.
2. **Set the root to the browser default, or to nothing.** `html { }` with no font-size is correct: the browser's default applies, and rem is relative to it. If a root size is needed for a scale, use `100%` rather than a px value.
3. **Convert the type scale to rem.** A 16px body becomes `1rem`; a 40px headline becomes `2.5rem`; a 14px caption becomes `0.875rem`. The numbers are the same at the default setting and they grow with the visitor's.
4. **Convert borders to px.** Every `border`, `outline`, `box-shadow` spread used as a hairline, and every `hr` height: 1px or 2px, in px. A 1px border should be 1px at any text size.
5. **Check any `clamp()` on a font size.** Both bounds in rem: `clamp(1rem, 2.5vw, 2rem)` is compliant, `clamp(16px, 2.5vw, 32px)` is not, because the lower bound is a px value that ignores the setting.
6. **Run the zoom test.** Set the browser to 200% zoom, load the page, and look for clipping, overlap, a horizontal scrollbar and text that has not grown. Screenshot it.
7. **Run the raised-default test.** Set the browser's default font size to 20px or 24px, load the page, and check the same four things. This is the test that catches a root font-size in px, because everything looks fine at 200% zoom but not when the default changes.
8. **Record the numbers**: px font-size count, the two screenshots, and any element that failed.

**No gate yet.** A build could fail on a `font-size` in px in the compiled CSS, and it is a one-line lint rule; it is not written here.

## 4. The check

- **What to measure:** the count of `font-size` declarations in px, whether the root sets a px size, whether borders are in px, and whether the page holds at 200% zoom and a raised default font size.
- **Where the number comes from:** the grep in step 1, the stylesheet for the root and the borders, and two screenshots for the two tests.
- **What passing looks like:** zero px font sizes, no px root size, hairlines in px, and both tests holding on both language sides.
- **What failing looks like:** `html { font-size: 16px }`; a caption at `12px`; a `0.0625rem` border; a page that at 200% zoom shows a horizontal scrollbar or text clipped in a card.
- **Watch it fail first:** the reference site is the demonstration of the failure in its subtler form - a page sized entirely off `clamp(0.8px, min(100vw/1470, 100vh/936), 1.4px)`, which scales perfectly with the window and does not respond to the visitor's font size at all. Nobody notices, because the page always looks right; the visitor who asked for bigger text simply did not get it.

**The report line a lane pastes:**

```
14.2: px font-sizes <n> (target 0), root px <yes|no>, hairlines px <yes|no>, clamp bounds rem <yes|no>;
zoom 200% holds <en|ar>, default size 20px holds <en|ar>; screenshots <paths>
```

## 5. The failure it prevents

- **The failure:** a visitor raises their default text size or zooms to 200%, and the page either ignores them or breaks - text clipped in a fixed-height card, a headline overlapping a button, a horizontal scrollbar that makes the page feel broken on the phone it was designed for.
- **The evidence:** the rule's source documents the mechanism (px ignores the setting; rem respects it), and the reference site is a live instance of the subtler version (a page that scales with the window and not with the text). Our own stylesheet has not been audited, which is why the status is owed.
- **What it cost:** nothing measured. The risk is specific to a catalogue with 311 app pages: one card component with a fixed height and a px font size breaks on every page at once, and the fix is one line in the shared layer - which is exactly the layer rule 7.5 now says a constraint belongs in.

## 6. When it does not apply

- **A 1px hairline** - because it should be one device pixel at every text size; px is correct and rem is the bug.
- **A fixed aspect ratio or a media query breakpoint** - because neither scales with text; `@media (min-width: 60rem)` is the exception that proves the rule, since it does scale with the root size on purpose.
- **An SVG's internal coordinates** - because they are drawing units, not text.
- **A `clamp()` whose bounds are in rem** - because it respects the setting at both ends; only the px-bounded form is a violation.
- **Never** is the answer for a font size on a page a visitor reads. If a design requires a px type size, the design is requiring that the visitor's setting be ignored, and that is the finding.

## 7. Worked example, from our own site

**What exists:** no audit. The repository does not record whether our stylesheet uses px or rem, and the zoom test has not been run on `/en/` or `/ar/`. That is the honest state, and it is one grep and two screenshots away from being closed.

**What the measurements we do have say about the type:** the homepage's `h1` is 40px at `rgb(24,36,51)` (measured 24 Dec 2026 during the 14.7 run), and the LCP element on `/en/` is the lede paragraph. A 40px `h1` is a plausible design decision and, if it is declared in px, it is a 14.2 violation at the same time - the two facts are not in conflict, they are the same fact seen from two rules.

**The reference's numbers, for comparison:** headings 35 to 39px at 700 on a measure of about 39 characters, a 2px spacing base, and a `--u` unit that multiplies every measurement. The type is well proportioned and the measure is disciplined; the sizing unit is the part we must not copy, and 14.3 owns why.

**What a lane should do next time:** run the grep and the two tests before the first design change, not after. A stylesheet that fails the grep will fail the zoom test on some component, and finding which component is cheaper before the redesign than during it.

## 13. The audit, as a script a lane can run

Three greps and a browser, and the whole rule is measurable in ten minutes:

```bash
# 1. every font-size in px, which is the rule's headline number
grep -nE 'font-size:[^;}]*[0-9]px' site.css

# 2. a root size in px, which overrides the visitor's setting
grep -nE 'html[^{]*\{[^}]*font-size' site.css

# 3. borders and hairlines declared in rem, which is the mirror failure
grep -nE '(border|outline|box-shadow)[^;}]*[0-9.]+rem' site.css
```

**What each result means:**

- **Hits on the first grep:** each one is a place the visitor's setting is ignored. The count is the number the release record carries, and the target is zero.
- **A hit on the second:** the worst single line in the stylesheet. `html { font-size: 16px }` overrides the default for every element that uses rem, so the entire rem scale becomes decorative.
- **Hits on the third:** hairlines that thicken with the text. Less common and just as visible to a visitor who raised their default size.

**Then the browser, twice.** 200% zoom, and a default font size of 20px or 24px. Four things to look at in each: a horizontal scrollbar, clipped text, overlap, and text that did not grow. Screenshot both, on both language sides.

## 14. The conversion, with the numbers

A px scale converts to rem by dividing by the root size, and the ratios are what the design actually depends on. For a 16px root:

| px | rem | Typical use |
| --- | --- | --- |
| 12 | 0.75 | caption, legal |
| 14 | 0.875 | small text, labels |
| 16 | 1 | body |
| 18 | 1.125 | lede |
| 20 | 1.25 | h3 |
| 24 | 1.5 | h2 |
| 32 | 2 | h1 on mobile |
| 40 | 2.5 | h1 on desktop |

**Two things to notice about the table.** First, the ratios are what the design chose - 1.5, 1.125, 1.25 - and they survive the conversion exactly, so nothing about the page's proportions changes at the default setting. Second, the top of the scale is where a px value hurts most: a 40px `h1` stays 40px for a visitor who asked for 24px text, so the heading and the body converge and the page loses its hierarchy for exactly the reader who needed it.

**For a root other than 16px**, the table is wrong and the ratios are right: divide by whatever the root is, and the design keeps its proportions while the reader keeps their setting.

## 15. Arabic, which needs its own numbers

Warsha ships Arabic and English, and the same rem value does not read the same size in both. WarshaArabic at the same computed size reads smaller than the Latin face: the letterforms are shorter in the body, the diacritics sit above the baseline, and a line that fills the measure in English can look tight in Arabic.

**Three consequences for this rule:**

- **The scale is per language, the units are not.** Both sides use rem; the Arabic side's scale starts one step higher for body text, and the `h1` may be larger to hold the same visual weight.
- **The measure has to be checked in both.** The reference's headings sit on a measure of about 39 characters, which is a good number for Latin display type; Arabic at the same character count occupies less horizontal space per word and reads better on a slightly longer measure.
- **The zoom test has to be run in both.** An Arabic card with a fixed height clips sooner, because the ascenders and diacritics take vertical room the Latin version does not need.

**What a lane should do:** set the Arabic scale from a measurement rather than a translation - render the same paragraph in both, at the same rem, and compare the visual size. The adjustment is a decision for the owner, and the units rule is not.

## 16. The measure, and why it belongs here

The reference's headings sit at 35 to 39px at weight 700 on a measure of about 39 characters. That is a display setting with a deliberate line length, and it is the same decision this rule's units make possible: a measure in characters is a property of the type size and the container width together, so a page whose type is in rem and whose container is in rem keeps its measure when the reader's text grows, and a page whose type is in px does not.

**The practical test:** set the page to a 24px default and count the characters per line in the lede. If the measure has grown from 39 to 58, the container was in px and the type in rem, and the line is now too long to read comfortably. If it stayed near 39, both were in rem and the layout scaled with the text - which is what a reader who raised their size is asking for.

**The rule of thumb:** a measure between 45 and 75 characters for body text, and shorter for display type. The reference's 39 is at the short end and it is a display choice, not a body one.

## 17. The spacing base, and the same question

The reference uses a 2px spacing base, which is unusually fine and gives it the density it has. Our pages are coarser. Whichever base a lane chooses, the question is the same as for type: **should this grow when the reader asks for bigger text?**

- **Spacing around text** - padding inside a card, the gap between a heading and its paragraph - should be in rem, because it holds text and the text grows.
- **Spacing that is a layout decision** - a gutter between columns at a breakpoint, a fixed gap in a toolbar - can be in px, because it is about the grid rather than the words.

**The failure this prevents:** a card whose padding is in px and whose text is in rem, so at a 24px default the text crowds the edges. It is the most common form of the failure this rule exists for, and it is invisible at the default setting.

## 18. What the reference got right, and what to take

The reference is the cleanest object measured in this playbook so far: slop 0/100 with no tells, WCAG 100% with zero failing pairs, a design score of 94, a pure black ground with white text, one accent `#8db8ff`, Geist self-hosted in a single file, glass lines at 7% white with 20% edges, inset 1px white highlights instead of drop shadows, a light `#fcfcfc` surface with `#111` ink, headings at 35 to 39px on a measure of about 39 characters, and a 2px spacing base. All of that is the parent's measurement on 24 Dec 2026.

**What to take:** the one accent, the inset highlight instead of a shadow (a shadow on everything is the dashboard guide's third tell), the self-hosted single font file, the disciplined measure, and the fine spacing base as an idea.

**What not to take:** the single scaled unit. It is the one part of the reference that cannot survive our catalogue, and 14.3 owns the argument in full.

**Why this belongs in the units rule:** because the unit is the thing a lane copies first and understands last. A lane that copies the palette gets a page that looks like the reference; a lane that copies `--u` gets a page that looks like the reference and cannot be made accessible, broken at 320, or pinned in a check.

## 19. The objections about the reference specifically

**"It scores 0/100, so it must be right."** The score measures how generic the page looks, not whether its units respect the reader. A page can be perfectly distinct and still ignore the font-size setting; H17's own section on what the score cannot see makes the same point.

**"Its type is beautiful at every width."** It is, at every *window* size, for a reader who has not changed their text size. Those are two conditions, and the second is the one the rule is about.

**"We can use `--u` for spacing only."** Then spacing grows with the window and not with the text, which is the same failure one step removed. Spacing that holds text should follow the text.

**"The owner wants it exactly like this."** Then the owner has asked for the reference's proportions, and the lane's job is to say what copying the unit costs - in one sentence, with the trade named - and then to build the proportions with units that survive. That is H17's floor clause applied to a unit rather than to a palette.

## 20. Where this rule sits

- **14.3** owns the breakpoints and the scaling trade in full; this rule owns the unit that makes a scaled page possible and wrong.
- **14.1** owns the render-and-verdict loop; the zoom test is the same move applied to accessibility - put the page in front of the condition and see.
- **14.6 and 14.7** own how the page looks; this rule owns whether the page still works when the reader changes the setting that governs how it looks.
- **5.7** owns the font file; this rule owns the size the file is set at.

**The boundary:** a lane that fixes the units and not the fonts has fixed half of it, and a lane that fixes the fonts and not the units has fixed the other half. They are two rules because they are two failures, and both are measured by the same two screenshots.
## 21. Provenance

- **Sources:** EN-7 (Josh Comeau, px and accessibility, 17 May 2022, updated 15 May 2025) for the units and the zoom test; the reference site's measurements (parent's `designlang` run, 24 Dec 2026) for the clamp example; our own `h1` measurement (24 Dec 2026) for the worked example.
- **Transcript status:** a written source read rather than transcribed; the reference's numbers are the parent's measurements, not this lane's.
- **What is mine:** the px-for-hairlines half, the clamp-bounds rule, the two-test procedure, and the check.
- **Where the claim was checked:** nowhere on our own pages; the clamp failure is demonstrated by the reference's own unit, which is a live instance rather than a measurement of ours.
- **Owed:** the grep count, the two screenshots per language side, and the list of components that fail.

## 9. Why the two units are not a style preference

A lane sometimes reads "rem for type, px for borders" as a house style and asks whether it can do otherwise. The answer is that the two units encode two different intentions:

- **Type is content.** Its size should follow the reader's preference, because the reader set that preference for a reason - eyesight, a screen at arm's length, a phone held at 20cm. A type size in px is a decision to override that, made by someone who has never met the reader.
- **A border is chrome.** Its size should be a device pixel, because it is a line, and a line that grows with the text is a line that gets heavier as the text gets bigger. A border in rem makes the page's rules thicken for the visitor who asked for bigger text, which is the opposite of accessible.

**The test that follows:** ask of any measurement "should this grow when the reader asks for bigger text?" If yes, rem; if no, px. That single question resolves every case, including the ones the rule does not name - icon sizes (usually rem, because they sit beside text), card padding (usually rem, because it holds text), a 1px divider (px), a focus ring (px).

## 10. The zoom test, and what it actually catches

200% zoom changes the CSS pixel size, so a layout with fixed pixel widths shows its assumptions: a 1200px container becomes 600 CSS px wide and overflows a 1280 screen; a card with a fixed height clips its text; a two-column grid becomes two cramped columns rather than one.

**What to look for, in order:**

1. **A horizontal scrollbar.** The most common failure and the easiest to see.
2. **Clipped text.** A card with `overflow: hidden` and a fixed height is the usual culprit.
3. **Overlap.** An absolutely positioned element that was placed relative to a px assumption.
4. **Text that did not grow.** The failure that only the raised-default test catches, because at 200% zoom a px type size does grow (the CSS pixel is bigger) while at a raised default it does not.

**Why both tests are needed:** they catch different bugs. Zoom catches layout assumptions in px; the raised default catches type in px. A page can pass one and fail the other, and a suite that runs only the zoom test will report a false pass on a stylesheet full of px font sizes.

## 11. The clamp trap, named

A single scaled unit is the most elegant thing a landing page can do and the worst thing a catalogue can do. The reference's unit is:

```css
--u: clamp(0.8px, min(100vw / 1470, 100vh / 936), 1.4px);
```

Every measurement multiplies by it, so a page drawn at a fixed aspect ratio renders perfectly at any window size - the proportions hold, the type holds its relationship to the space, and nothing ever looks cramped or empty. That is a real achievement and it is why the reference scores 0/100 on the genericness check with a design score of 94.

**What it costs:**

- **It ignores the visitor's font size.** `--u` is derived from the viewport in px, so a visitor with a 24px default gets exactly the same text as one with 16px. 14.2's whole point, defeated by the unit.
- **It has no breakpoints.** There is one layout, scaled. A catalogue that must break at 320, 360 and 390 with every measurement assertable cannot be one layout scaled: at 320 the scaled type is unreadably small, and there is no breakpoint at which to change it.
- **It makes every density decision global.** Spacing, radius, type and padding all move together, so a lane cannot tighten the cards without shrinking the headings.
- **It makes pins unassertable.** A check that says "the card padding is 12px" cannot be written against a value that is `calc(6 * var(--u))`.

**The trade, in one sentence:** a scaled page buys proportional fidelity and pays for it with every breakpoint, every pin and every density decision. A lane that copies a reference's scaling has copied the thing that will break it.

## 12. The objections a lane will raise

**"px is easier to reason about."** It is, and it is easier for the reader to override, which is the point.

**"Our design system uses a px scale."** Then the scale can be expressed in rem - 14, 16, 18, 20 become 0.875, 1, 1.125, 1.25 - and the ratios survive.

**"The reference uses px-derived units and looks perfect."** It does, at one text size. The visitor who raised theirs got nothing, and nobody noticed because the page is beautiful.

**"Borders in px break on retina."** They do not: 1px is one CSS pixel, which is two device pixels on a 2x screen, which is what a hairline should be.

**"Zoom tests are a QA job."** They are two screenshots, and a lane can take them in a minute with the browser it is already using.

**"Our users do not change their font size."** Some do, and they are the ones for whom the page either works or does not. The setting exists because people need it.

## 22. The two screenshots are the artifact

The rule's evidence is not the grep count, it is the pair of screenshots - the page at 200% zoom and the page with a 24px default - on both language sides, taken after the change. A lane that reports "converted to rem" has reported an intention; a lane that attaches four screenshots has reported a result, and the difference is the same one 7.1 draws for every other claim in this playbook. Take them at the same viewport as the design screenshots, so a reader can compare the two sets, and keep them beside the page they belong to rather than in a folder of test output nobody opens.

And the last line: a page that only looks right at one text size is a page that is right for the people who already found it comfortable, which is the definition of a design that has not been tested against its readers.

Which is why the rule is about the unit rather than the value: the value is a design decision and the unit is whether that decision survives the reader.

That distinction is the whole of the rule, and it is one grep away from being checked.

## 23. What the lane reports when the audit finds nothing

It will happen: the grep returns zero, the root sets no px size, the borders are already in px, and both screenshots hold on both sides. That is a pass, and it should be reported as one - with the four screenshots and the grep output, because "we audited and found nothing" and "we did not audit" look identical in a report that carries no artifact. The screenshots are what make the difference, and they take a minute on a page the lane is already looking at. A rule whose passing state cannot be distinguished from its not having been run is a rule that will be marked passed by default, which is the failure 5.5 avoided by recording "not applicable" rather than "proven".

And the artifact is what lets a later lane tell the two apart without asking.

That is the rule: rem where the reader's setting should win, px where the device pixel should.

Both halves, or neither, and the screenshots to prove it.

Which is why the check is four screenshots and a grep rather than a paragraph of intent: the intent is easy and the screenshots are not.
