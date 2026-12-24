# 14.7 - One direction, carried from the image to the button

**Status:** proven on our own homepage, 24 Dec 2026 - it fails three of its five questions there, which is the rule working rather than the rule being wrong. Its skill is not written.
**Scope:** [site]
**Door:** instruction (external source, 24 Dec 2026).
**Source:** reel `DhI32iizJ28`, 60.5 s, 24 Dec 2026, watched with a 16 kHz mono Arabic transcription and fifteen frames read for the before-and-after.

## The rule

A page carries one visual direction, and the direction runs from the primary image to the primary action. The image sets the light and the mood; the type, the grid and the spacing follow it; and the accent lands on the action and nowhere else that does not serve the same path. A page whose image is one world and whose button is another has two designs on it, and the visitor's eye finds neither.

Stated as what it forbids:

- It is broken by a hero image lit from one direction while the type's colour and the button's accent come from no source at all, because the eye has no path from the picture to the action.
- It is broken by a badge above the headline that says nothing ("New · Opening March 2027" over a title that already says what the thing is), because it is the first thing read and it is the least informative.
- It is broken by an image inside a card beside a column of text, when the image could carry the height of the hero, because the card shrinks the one element that sets the direction.
- It is broken by two accents: one on the wordmark, one on the button, and a third on a highlighted stat, none of them on the same path.
- It is broken by content that does not sit on one grid: a text block, a button and a row of stats each aligned to nothing, so the eye cannot tell where a line starts.
- It is not broken by an accent that appears on a wordmark and on the button, provided the wordmark is part of the same path and the page says so.
- It is not broken by a photographic hero with no image-side lighting at all, provided the rest of the page is one direction - a flat, bright design is a direction.
- It is not broken by a page whose direction is deliberately broken once, as a device, provided the record names the device.

## Two tells, kept in their own words

These came out of the run on our own homepage and they are the two that explain why a person calls a page "AI-made". They are stated here as their own tells rather than folded into the general failure, because both recur.

**1. A palette is not a direction.** "Cool grey page, white cards, one blue, one type family" names ingredients. Nothing in that sentence says where the light comes from or where the eye should go, and a page built from it can be tidy and still have no composition. The test: a lane must be able to finish the sentence "the direction is ..., and the eye travels from ... to ..." before it designs anything. If it cannot, it has chosen ingredients.

**2. A colour that is everywhere is not an accent, it is a default.** Our accent was on **246 text elements** as a link colour, plus a 2px dot and the active language pill. A colour that marks every link marks nothing: the visitor's eye has no signal to follow, and the page reads as one flat surface. The test: count the elements carrying the accent and name what each one is for. If the answer for most of them is "it is a link", the accent is a default and the page has none.

**And the clause that matters most for us, kept prominent because Warsha has no hero image and will not get one: when there is no image, the path runs from the headline to the primary action.** A lane reading only the image clause would conclude the rule does not apply to this site, which is the opposite of true - it applies, with the headline as the origin.

## What the reel actually argues

The reel is a before-and-after of the same fictional exhibition site, "MIRAGE", with the same image and the same words, and its claim is that the difference is not decoration but a decision:

- «شيل البادج لفوق العنوان - هو أصلا بيقول أي جديد» - take the badge off the headline; it only says "new".
- «طلع الصورة من الكارت وخليها تاخد ارتفاع الهيرو كله على اليمين» - take the image out of the card and let it take the full hero height on the right.
- «كبر الوجه وعدّل النور - وخلي النور اللي على الحروف جاي من الصورة نفسها» - enlarge the face, adjust the light, and let the light on the letters come from the image itself.
- «اختار خطة للعنوان - لو شخصية وخط مريح للكلام - عينك تعرف تبدأ منين وتروح فين» - choose a typeface for the headline with personality and a comfortable one for the body, so the eye knows where to start and where to go.
- «وربط الكلام والزرار على جريد اتناشر» - put the text and the button on a twelve-column grid.
- «بص الحواف» - watch the edges.
- «اختار لون أكسنت واحد - هنا على الزرار» - choose one accent colour, here on the button.
- «الاستايل ده اسمه الرترو سيبر بانك - فكر بليد رانر - الدنيا ضلمة والنور اللي على الوش هو اللي بيرسم المشهد، عشان كده العين بتوحّل الفيشر وبعدين على الزرار» - the style is retro cyberpunk: think Blade Runner, the world is dark and the light on the face draws the scene, which is why the eye goes to the face and then to the button.
- «نفس الموقع، الفرق إنك اخترت اتجاه واحد ومشيت عليه من أول الصورة لحد آخر الزرار» - the same site; the difference is that you chose one direction and followed it from the image to the last button.

That last line is the rule, and everything above it is the mechanism.

## The check a lane runs

Five questions, each answerable from the page:

1. **Name the direction in one sentence.** "Dark, single-source light from the right, one warm accent on the action." If the sentence needs two unrelated clauses, the page has two directions.
2. **Trace the path from the image to the button.** Does the light, the accent or the composition carry the eye from the primary image to the primary action? If the path has to cross an element that belongs to neither, the path is broken.
3. **Count the accents.** Every element carrying the accent, and what each one is for. The pass is: all of them are on the path. The reel's own "after" puts the accent on the wordmark and the button, which is defensible as one path; a third on a stat badge is not.
4. **Check the grid.** Do the text, the button and any stat row share a column edge? A page where the button is centred and the text is left-aligned has no grid, whatever the CSS says.
5. **Check the first element read.** Is it the most informative thing on the page, or a badge that says "new"? The reel's first move is removing a badge that said nothing.

## Where it lands against what we already hold

- **The accent half is 14.6's, not new.** 14.6 already says one accent colour, named, and since `Dfc-Q-0yy0W` it says the accent goes on the button and nowhere else. 14.7 does not restate that; it adds the path requirement - the accent has to be *on the way* from the image to the action, which is a different question from how many accents there are.
- **The typography half is new.** No rule here owns "the headline face carries personality and the body face is comfortable, so the eye knows where to start". 14.2 owns sizes in rem and 14.3 owns the mobile-first base; neither owns the pairing.
- **The grid half is new.** Nothing in the playbook says the text, the button and the data row share a column edge.
- **The image half touches 5.5**, which owns how an image loads, not how much of the hero it occupies. 14.7 says the hero image takes the hero's height rather than sitting in a card, which is a layout rule and not a loading one.
- **A contradiction worth naming, because it is the interesting part.** 14.6's first tell is a purple gradient, and the reel's own "after" carries a purple gradient wordmark. Both can be right: 14.6's tell is about the page's chrome - the top bar, the buttons, the chart fills all carrying the same meaningless gradient - and a display face with a filled gradient is a different thing, on the path, doing work. But a lane reading only 14.6 will call the reel's own example a violation, so the distinction is written here rather than left to be rediscovered.

## Why this is a rule and not a guide

The five questions are a check, and a page can fail them: a page with two accents, no grid and a badge over the headline fails three of the five by inspection. That is what separates it from the dashboard audit, which is five passes over one screen in an order. 14.7 is one property - a single direction - measured five ways.

## What is mine, and what is his

- **His:** the eight moves, the two screenshots, and the sentence about choosing one direction and following it from the image to the button.
- **Mine:** the five questions as the check, the placement of the accent half against 14.6 and the grid and type halves as new, the note about the wordmark gradient, and the framing of the rule as one property measured five ways.
- **The frames I read:** the before (a rounded card, a "New · Opening March 2027" badge over the headline, a gradient wordmark, two buttons, a stat row, no image), the retro-cyberpunk reference (a neck and jaw lit blue from one side), and the after (the same words, the image at full hero height on the right, text and button on one grid, the accent on the wordmark and the primary button).

## The verdict, run on our own homepage

**Measured 24 Dec 2026, `https://warsha-4ye.pages.dev/en/`, 1600×813, after load, with a screenshot (`cloud-browser-20261224-190919.png`) and one script that read computed styles, bounding boxes and the first elements in DOM order.** The Arabic side was not measured, and that is a bound on the verdict rather than a detail.

**1. Name the direction in one sentence.** "Cool grey page (rgb 245,247,251), white cards, one blue (rgb 32,107,196), one type family." That is a palette, not a direction: nothing in the sentence says where the light comes from or where the eye should go. **Fails, in the way the rule exists to catch** - one hue and one family are the ingredients the reel starts from, and the reel's whole argument is that the ingredients are not the direction.

**2. Trace the path from the image to the button.** There is no image: 0 `<img>`, 0 CSS background images, 0 canvas or video, which matches the four-checks artifact. So the path has no origin, and the rule as written has no subject on this page. The path that does exist runs from the `h1` ("Apps that run on your device", 40px, `rgb 24,36,51`) into a search field and then a grid of white cards; nothing in the composition carries the eye from one to the next beyond the reading order. **Fails, with the note that this page is the case the rule needs a clause for: when there is no image, the path has to run from the headline to the primary action.**

**3. Count the accents and what each is for.** One hue, blue `rgb(32,107,196)`, and it is on **246 text elements** as a link colour, on a **2px dot** beside the wordmark, and on the **active language pill** ("EN", filled). The rule's test is not how many hues but whether every carrier is on the path; here the accent marks every link on the page, which means it marks nothing. **Fails.** This is 14.6's accent sentence failing in its own terms: the accent is not on the action, it is on the interface.

**4. Check the grid.** Passes, and it is the one thing the page does well: the `h1`, all three paragraphs, the search field, the "All 26 in this group" control and every card share a left edge at 323 px; cards sit at 323 / 640 / 957 with a 305 px width and 12 px gutters. That is one grid, measured rather than eyeballed.

**5. Check the first thing read.** The first element in DOM order is a screen-reader-only `span.sr-only.pair-ref` containing "10 KB"; the first *visible* read is the wordmark "Warsha" and its dot, then four nav links, then the `h1`. So the most informative line on the page is read third. **Partial** - it is not a badge saying "new", but it is also not the page's subject.

**Verdict: 14.7 fails on three of five questions and passes one, with one partial.** The page has a palette, a grid and a type family, and no direction: the accent is a link colour, there is no image to set a light, and the eye is given nothing to follow. That is the same finding the four browser checks produced from the other side - a page whose parts are each reasonable and whose whole is not composed.

**What a redesign has to satisfy, in the rule's terms:** name the direction in one sentence that says where the light comes from; give the path an origin (an image, or the headline as the subject); reduce the accent to the primary action and whatever else is literally on the way to it; keep the grid it already has; and make the first visible thing the page's subject rather than its brand.

## How to tell a gradient on the path from a gradient on the chrome

One line, so a lane reading only 14.6 can apply both rules without calling this reel's own example a violation:

**A gradient is on the path when it appears only on the page's subject - a display headline, the hero image - and the eye travels from it to the primary action; it is on the chrome when the same fill appears on the top bar, every button, the chart fills and the page background, where it marks nothing.**

Testable form: list every element carrying the gradient and ask, for each, whether it is the subject or on the way to the action. Two or more elements that are neither is a 14.6 violation, whatever the gradient looks like.

## What it would take to prove it

A measured pass on our own homepage: name the direction, trace the path, count the accents and their purposes, check the grid, and check what is read first. That is five answers and a screenshot, and it is the same shape as the four checks that ran tonight. Until it runs, the rule is proven by its source and not by us, and the status line says so.
