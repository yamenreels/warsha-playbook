---
name: rule-14-6-not-the-template
description: "Rule 14.6 of the Warsha playbook: the page must not look like the template it was built from. Use before a page is called done, before a redesign brief is written, when a lane picks a palette or a font, and when someone says a page looks 'AI-made'. Carries the five tells, the accent count, the CSS Overview method, the check a lane runs, and the measurement of our own homepage on 24 Dec 2026."
primary-agent-roles: [task_agent]
---

# Rule 14.6: the page must not look like the template it was built from

**Scope:** [site]
**Door:** incident, confirmed by instruction - reels `DgXgPrfBViI` (30 Nov 2026) and `DhD03Qekn0h` (17 Dec 2026) from @misarahamed.webdeveloper, forwarded by the owner on 24 Dec 2026 with no instruction attached, read as a rule for us because the pages it describes are ours.
**Status:** **proven with its artifact** on the English homepage, measured 24 Dec 2026: four of the five tells pass in their original form, the three-card row fails, and under the sharpened accent test from `Dfc-Q-0yy0W` the accent fails too. The Arabic side has not had its own pass and is owed; the dark theme, if there is one, is unmeasured. Both gaps are named in section 8 rather than left out.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

**A page we ship must not be identifiable as the template it was built from.** Concretely: it carries exactly one accent colour and that accent appears only on the primary action and on deliberate states; it carries no emoji standing in for an icon; its card row is not the same row every generated site has; its hero sentence names the customer and the job rather than the future; and its browser tab carries our name and our favicon rather than the framework's.

The same rule as a list of what it forbids, because a rule is easier to hold to when its violations are enumerable:

- It is **broken** by a second accent colour that is not a state, a hover, or an error - including a "secondary brand colour" that exists because the palette looked thin.
- It is **broken** by the accent appearing on every link on the page. A colour that marks everything marks nothing, and the visitor's eye has no signal to follow. Measured on our own homepage: **246 text elements** carry the accent as a link colour.
- It is **broken** by an emoji beside a heading, in a nav item, or as a list bullet, where an icon belongs.
- It is **broken** by a group of exactly three cards, three features, or three steps, when the content did not come in threes. If it did come in threes, the record says so and says which three things forced it.
- It is **broken** by a hero that promises a future ("the future of work", "unlock your potential", "AI-powered everything") instead of naming the person and the job ("shrink a photo before you send it").
- It is **broken** by a `<title>` that reads like a framework default, a `v0` deployment name, a localhost path, or the company's internal project name, and by a favicon that is the framework's logo or a blank default.
- It is **not broken** by a gradient, a display typeface, a dark background, an animation, or a big number - those are style, and the rule is about the signature the tool leaves, not about restraint for its own sake. The gradient question is owned by 14.6 only where it is chrome wearing one meaningless fill; where a gradient sits on the page's subject and the eye travels from it to the action, that is 14.7 and it is allowed.

Two lines have to be readable off a diff or a page without asking anyone: **"name the accent, count its carriers"** and **"name the hero's subject and its job"**. Everything else in the rule is a list of the same kind.


## CONFLICTS WITH / WINNER / LAYER

**CONFLICTS WITH:** 14.8 (the eighteen-item AI-look audit).
**WINNER:** 14.6 governs a page we ship; 14.8 governs a page we are judging; where both apply to the same page at the same moment, the stricter one wins and the report says which that was. On the accent row 14.6 is the stricter, because its sharpened form counts every carrier; on glass, gradients and the type scale 14.8 is the only one of the two that has a row at all.
**LAYER:** the design rules, section 14, both scoped `[site]`.

**Why the two exist side by side:** this file's five tells are the signature the tool leaves in the tab, the hero, the card row, the accent and the emoji. 14.8's eighteen are the same judgement with a score and thirteen more rows, written from a reel the owner sent on 24 Dec 2026 after he rejected our hairlines and boxed chrome - the case this file's five could not see. A page can pass all five here and still score 55 there.

## 2. Why it exists

The reels are not about taste. They are about the fact that a page built by a tool, left to itself, comes out looking like every other page built by that tool, and that a visitor reads that sameness as "nobody decided anything here". The owner's own word for it, when he looked at the site, was that the design reads as AI-made. That is the incident this rule answers, and it is not a compliment about the code.

- Reel: `DgXgPrfBViI`, 30 Nov 2026, @misarahamed.webdeveloper, 5 tells.
- Reel: `DhD03Qekn0h`, 17 Dec 2026, same account, the second half: the tab title and favicon, and the note that the search engine sees them too.
- Reel: `Dfc-Q-0yy0W`, 23.2 s, Diego Aranda, 24 Dec 2026: two colours that get along, one that does not, and the odd one goes on the button and nowhere else. Three worked palettes, read from the frames because the audio was unusable: **Cream `#F3EEE3` / Ink Black `#111111` / Burnt Orange `#D9541E`**, shown on a page where the orange is the call-to-action and nowhere else; **Navy / White / Hot Pink**; **Charcoal `#1E1E1E` / Sand `#D8CBB3` / Electric Blue `#2F6BFF`**, shown on a page where the blue is the call-to-action and a top strip - the one place the reel's own examples are looser than its sentence.
- Reel: `DhNTztEheWb`, 21 Dec 2026, the method: DevTools, More Tools, CSS Overview, Capture, and Inspect, Copy Styles.
- Door: incident. The failure is that the site looks like the tool that made it, and the owner said so.
- **My reading:** the mapping from "five tells" to the five checks in section 4 is mine, not his. He showed five defects on five pages; I turned each into a query or a count a lane can run. The accent count in its sharpened form comes from a different reel (`Dfc-Q-0yy0W`) and is credited, not restated as his.

Why the rule is worth a file rather than a paragraph: the tells are cheap to check and expensive to notice. A lane that has just built a page is the worst possible judge of whether the page has a signature, because the signature is what the lane's tool does by default. The check exists to be run by someone else, or by the same lane against a number rather than an impression.

## 3. The steps

The steps are ordered so that the two cheap ones come first and the two that force a decision come last. A lane that runs only steps 1 and 2 has already caught the accent and the emoji; a lane that stops there has not earned the word "done".

1. **Name the accent, then count its carriers.** Open the page. Open DevTools. Run the count in the console:

   ```js
   // every element whose computed colour or background is the accent
   const accent = 'rgb(32, 107, 196)';           // replace with the accent, read from CSS Overview
   const all = [...document.querySelectorAll('*')];
   const carriers = all.filter(el => {
     const s = getComputedStyle(el);
     return s.color === accent || s.backgroundColor === accent ||
            s.borderTopColor === accent || s.fill === accent;
   });
   console.log(carriers.length);
   carriers.forEach(el => console.log(el.tagName, el.className, el.textContent.trim().slice(0, 40)));
   ```

   The output is a list. Every entry is one of: the primary action, a deliberate state (active nav, selected filter, current language), or neither. **Any entry that is "neither" is a violation of the sharpened accent test.** Our own page produced 246 entries, of which all but three were links.

2. **Count the emoji.** One line, no DevTools needed:

   ```js
   [...document.querySelectorAll('h1,h2,h3,h4,nav a,li,button')]
     .map(el => el.textContent)
     .filter(t => /\p{Extended_Pictographic}/u.test(t))
   ```

   A non-empty array is a violation unless the emoji is the page's subject (a page about emoji, a reaction picker). An icon font or an inline SVG is not an emoji and is not a violation; the tell is the character, not the picture.

3. **Measure the card row.** For every group on the page - a `<section>`, a `<ul>`, a grid container - count its direct children and its rendered columns:

   ```js
   [...document.querySelectorAll('section, ul, [class*="grid"]')]
     .filter(el => el.children.length >= 2)
     .map(el => ({ tag: el.tagName, cls: el.className,
                   kids: el.children.length,
                   cols: getComputedStyle(el).gridTemplateColumns.split(' ').length }))
   ```

   Three children in three columns, repeated down the page, is the tell. One group of three is content; five groups of exactly three is a layout decision that came from the template.

4. **Read the hero aloud.** Write down the first sentence the visitor reads. Then ask two questions of that sentence: **who is it about** (the customer, or us?) and **what is the job** (a task the visitor has, or a feeling?). A hero that answers "us" and "a feeling" fails. This step is a person's judgement, so it needs a second reader or the record's own quote - the check is that the sentence is written in the file, not that the lane liked it.

5. **Read the tab.** The `<title>` and the favicon, checked as a visitor sees them, and as a crawler sees them:

   ```js
   ({ title: document.title,
      icon: [...document.querySelectorAll('link[rel*="icon"]')].map(l => l.href),
      og: [...document.querySelectorAll('meta[property^="og:"]')].map(m => [m.property, m.content]) })
   ```

   Then fetch the favicon URL and confirm it is 200 and not the framework's default. A title that names the business and a favicon that is ours is a pass; a title that names the deploy, the branch, or the tool is a fail even when it is pretty.

6. **Arrive at our own identity with the instrument, never copy someone else's.** DevTools, More Tools, CSS Overview, Capture gives every colour and every font on a page in one panel; Inspect, Copy Styles gives a component's CSS. Use it on a page you admire to understand **how** the palette and the type scale were arrived at - the number of colours, the range of sizes, which one is the accent. Then make our own. Copying a specific site's palette and fonts wholesale is a licensing question and a taste question, and the rule forbids it: the instrument is for learning the method, not for lifting the result.

7. **Record the five answers.** One line each, in the lane's report, in the same order as the steps, with the numbers. The report is the artifact; a lane that says "looks clean" has run nothing.

**No gate: this rule is held by the check in section 4 and by review.** There is no build step that can count an accent's carriers or judge a hero sentence, and pretending otherwise would produce a gate that passes everything. The nearest thing to a gate is step 2, which could be a test in the site's own suite; it has not been written.

## 4. The check

- **What to measure:** five things - the accent and its carrier count, the emoji count in headings and nav, the child count of every group, the hero sentence quoted, the title and favicon.
- **Where the number comes from:** the console snippets in section 3, run on the live page at a real viewport, plus `document.title` and the fetched favicon.
- **What passing looks like:** one accent; every carrier is the primary action or a deliberate state; zero emoji in headings and nav; no repeated group of exactly three without a record saying why; a hero that names the customer and the job; a title and favicon that are ours.
- **What failing looks like:** a carrier list where most entries are `A` tags; a non-empty emoji array; `kids: 3, cols: 3` five times; a hero sentence containing "future", "unlock", "powered by", or the word "we" as the subject; a `<title>` matching the deploy name.
- **Watch it fail first:** the check was run on our own homepage on 24 Dec 2026 and it produced two failures - the accent count (246 carriers) and the card row (five groups of exactly three). A check that has been seen failing on our own page is a check that measures something.

**The one-line summary a lane pastes into its report:**

```
14.6: accent <hex> on <n> carriers (<k> not the action or a state); emoji in headings <n>;
groups of exactly three <n>; hero subject <quote>; title <quote>, favicon <ours|default>.
```

## 5. The failure it prevents

- **The failure:** a page that works, passes its own tests, and reads to the person who paid for it as "the tool made this".
- **The evidence:** the owner's own word for the site, "AI-made", and the five tells measured on the live page on 24 Dec 2026 - 246 accent carriers, five groups of exactly three.
- **What it cost:** a redesign brief written before the rule existed, and a lane that could not tell whether it had fixed the problem because nothing was countable. The rule turns "make it look less like AI" into five numbers.
- **Why the artifact matters here more than elsewhere:** the rule's authority does not come from the reels' taste. It comes from the fact that the tool's output is predictable: Anthropic's own post says a model left to itself produces the same site every time - Inter, a purple gradient, white - and the author of Tailwind made the same joke about the same colour. Two independent sources saying "this is what the default looks like" is the artifact. *Gap, named honestly: the harvest recorded those two claims without a URL for either. A lane quoting them in a brief should find the post and the joke and put the links in this file; until then they are the harvest's record, not a citation we can defend line by line.*

## 6. When it does not apply

- **A product surface with dense data** - a dashboard, a table, a settings page - because 14.6's list is the marketing page's list; use `guides/dashboard-audit.md`, which carries the five signs for that surface (coloured icon boxes, four identical cards, a shadow on everything, filler copy, unaligned numbers). Only the gradient is on both lists.
- **A page whose subject is the colour itself** - a palette page, a theme picker, a design system's own documentation - because the accent is the content there; the check becomes "is every colour labelled and intentional" instead of "is there one".
- **An email, a card, a share image** - because 6.5 owns the share card and its 1200x630 rule; the accent sentence still applies to the card, but the card row and the hero do not.
- **A page the owner has explicitly asked to look like something** - because then the reference is his decision and the record says which reference. That is not a licence to lift a palette (step 6); it is a licence to match a layout he named.
- **Never** is the answer for a marketing page we are about to call done. If the rule seems impossible there, the lane stops and reports which of the five it cannot satisfy, rather than shipping and calling the exception taste.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `https://warsha-4ye.pages.dev/en/`**, at 1600x813, after load, by one script that read computed styles, bounding boxes and the first elements in DOM order, with a screenshot kept as the artifact.

| Tell | Measurement | Result |
| --- | --- | --- |
| Background gradient | computed `background-image` empty on body, header, sections, main; body background `rgb(245,247,251)` | pass |
| Emoji in headings | 64 headings, none carrying an emoji | pass |
| Hero | "Apps that run on your device", followed by "Shrink a photo, read a PDF, write an invoice, cut a clip. Everything you do here stays on your device." | pass: names the job, and the second line names the visitor's benefit |
| Tab and favicon | `<title>` "Warsha — Small apps that run inside your browser.", favicon `/favicon.svg` | pass |
| Card row | every group on the page is a section with exactly three children, five of them down the page; cards at 323 / 640 / 957, width 305 | **fail** |
| Accent, original form (one accent, named) | one accent, blue `rgb(32,107,196)`; one type family, WarshaArabic | pass in the original wording |
| Accent, sharpened form (every carrier is the action or a state) | 246 text elements carry it as a link colour, plus a 2px dot beside the wordmark and the active "EN" pill | **fail** |

So the honest count is **two of five failing, five of five measured**, and the difference between "one" and "two" is the accent test sharpening after the first measurement. The harvest's pass recorded one failure because its accent check was the original form ("one accent colour, named"); the 14.7 run on the same day counted the carriers and the count fails the sharpened form. Both numbers are kept here rather than the newer one overwriting the older, because a later lane reading only "one of five" would conclude the accent is fine.

What a lane should have done differently, and what it should do next time:

- The three-card row is the cheapest fix on the page and the one nobody made: vary the group sizes so the page's rhythm comes from the content (four apps here, two there) rather than from a grid that was set once. Five groups of exactly three is the signature.
- The accent needs to shrink to the primary action and the current state. On a page whose primary action is a search field and whose secondary action is "open an app", the accent belongs on the search button and on the active language, and nowhere else. 246 link colours is not a brand, it is a default that happens to be blue.
- The hero and the title are already right. That is worth knowing: the two tells that most generated sites fail are the two ours passes, which means the page was written by someone with something to say and styled by a default.

**The Arabic side is unmeasured.** `https://warsha-4ye.pages.dev/ar/` has not had this pass, and one English measurement does not stand for the site: RTL changes the grid, the type scale and the placement of the language pill, and the accent's carriers may differ because the nav is mirrored. A lane reporting against 14.6 names which side it measured. The same applies to any dark theme, if one exists: the accent has to hold in both themes, and no theme has been measured.

## 8. The five tells, one at a time

The list in section 1 is short on purpose. What follows is what each tell actually looks like on a page, why the default produces it, and the case that looks like a violation and is not. A lane that has read only the list will catch the obvious instance and miss the near one.

### 8.1 The gradient where one colour belongs

The default's signature is a soft multi-stop gradient - purple to blue, blue to teal, pink to orange - used as the page's ground, the button's fill, the heading's text, and the chart's bars, all at once. It appears because a gradient reads as "designed" at thumbnail size and requires no decision: there is no colour to choose, only two to blend.

What makes it a tell is not the gradient. It is that the same gradient is on everything, so it is doing no work: the eye cannot tell the button from the background it sits on, and the page has no foreground. The distinction that matters, and the one 14.7 makes testable: **a gradient is on the path when it appears only on the page's subject and the eye travels from it to the primary action; it is on the chrome when the same fill appears on the top bar, every button, the chart fills and the background.** Testable form: list every element carrying the gradient and ask, for each, whether it is the subject or on the way to the action. Two or more that are neither is a violation, whatever the gradient looks like.

Not a violation: a single gradient on a hero image's overlay, used to keep text legible; a gradient on one display headline; a mesh used as the subject of a page about gradients. The rule is about how many places carry it and whether any of them is on the way to the action, not about the technique.

### 8.2 The emoji where an icon belongs

A heading that reads "🚀 Fast" or a nav item that reads "📄 PDF tools". It appears because an emoji is one keystroke and an icon is a decision about weight, size and family. The tell is not childishness; it is that the emoji is a different drawing on every platform, at a different size, in a different colour, so the page's visual language is decided by the visitor's operating system.

Not a violation: an emoji inside body copy where the writer meant an emoji; an emoji in a list of emoji; a product's own logo that happens to be a character. The violation is the emoji standing in the icon slot: beside a heading, at the start of a nav item, as a bullet, as the only content of a feature card.

The fix is not "remove the emoji and leave a gap". It is one icon family, at one weight, at one size, drawn inline as SVG so it inherits the text colour, and then the same three icons used everywhere the page needs an icon. One family is the whole rule; a page with four icon styles has the same problem as a page with four accents.

### 8.3 The card row

Every generated page has the same row: three cards, equal width, a number or an emoji at the top, a bold line, two lines of grey text, and a link that says "Learn more". It appears because three is the number that fits a row at desktop width without a decision, and because a card row is the cheapest way to fill a viewport with something that looks like content.

What makes it a tell is repetition and symmetry: not one row of three, but five rows of three down the page, each with the same internal spacing, so the page has one rhythm and no hierarchy. Measured on our own homepage: every group is a section with exactly three children, five of them down the page. The content did not come in threes; the grid did.

Not a violation: a group of three because the content is three (three plans, three steps in a process, three tiers of a product). The rule asks the lane to say which three things forced it. A group of two, four, five, or a group of three followed by a group of two, is not a violation - and the variation is usually the fix.

### 8.4 The hero about the future

"Unlock your potential." "The future of work." "AI-powered everything." "Empowering teams to do their best work." These sentences share a grammar: an abstract noun as the object, no person in the sentence, and no task in it either. They appear because a hero has to be written before the product exists in a form anyone can describe, so the tool writes the sentence that fits any product.

The test is two questions asked of the first sentence the visitor reads: **who is it about** and **what is the job**. Our hero answers both: "Apps that run on your device", followed by "Shrink a photo, read a PDF, write an invoice, cut a clip. Everything you do here stays on your device." The person is the visitor, the job is a list of four tasks, and the second sentence names the thing that makes us different (it stays on the device). A hero that answers "the company" and "a feeling" fails even when it is beautifully written.

Not a violation: a short hero with no verb at all ("Warsha.") followed immediately by a task line. The rule is about the sentence the visitor reads, not about the first DOM node.

### 8.5 The tab that names the tool

The browser tab is the one piece of the page that is visible when the page is not: in a list of twenty tabs, in a bookmark, in a search result, in a shared link's preview. A default title ("Vite + React + TS", "my-app", "localhost:5173", "Landing Page v2") and a default favicon (the framework's logo, the white square, the generic globe) are the tell that survives every other fix, because nobody looks at the tab while they are working on the page.

Check it as three readers see it: the tab (`document.title`), the crawler (the `<title>` in the HTML bytes, not only after JavaScript), and the share (the `og:` tags, which 6.5 owns). Ours reads "Warsha — Small apps that run inside your browser." with `/favicon.svg`; both are ours, and both were checked in the bytes and in the tab.

Not a violation: a title with a separator and a tagline ("Warsha — Small apps..."), a title that changes per page ("Photo compressor — Warsha"), a favicon that is a letter mark rather than a drawing. The violation is a name that is not the business's.

## 9. The brief this rule produces for our own page

The measurement in section 7 is also the brief, and it is worth writing out in the rule's terms so the next lane does not re-derive it:

1. **A direction sentence, not a palette.** "Cool grey page, white cards, one blue, one type family" is a palette: it names ingredients and says nothing about where the light comes from or where the eye goes. The brief needs one sentence of the form "the direction is X, and the eye travels from Y to Z". That sentence is the thing 14.7's first question asks for, and it is the thing a lane must be able to write before it designs anything.
2. **An origin for the path.** The page has no image at all - 0 `<img>`, 0 CSS background images, 0 canvas, 0 video - so the path has no origin and the rule's image clause has nothing to bite on. The clause that covers us: **when there is no image, the path runs from the headline to the primary action.** The headline becomes the subject, and the primary action has to be visible from it.
3. **The accent reduced to the action and the state.** 246 carriers is the number to beat, and the target is not "fewer" but "every carrier is the primary action or a deliberate state". On this page that means the search button, the active language, and nothing else.
4. **The grid, kept.** The `h1`, all three paragraphs, the search field, the "All 26 in this group" control and every card share a left edge at 323px; cards at 323 / 640 / 957, 305 wide, 12px gutters. This is the one thing the page does well and it is measured rather than eyeballed. A redesign that breaks it has traded a real quality for a new one.
5. **The subject first.** The first visible thing is the wordmark and its dot, then four nav links, then the `h1`. The brief asks for the page's subject to be the first visible thing, which on a site with no image means the headline arrives before the brand.

That is the whole brief, and every line of it is a number or a quote from section 7 rather than an opinion. A redesign proposal that does not answer these five is not answering the rule.

## 10. Two languages, one accent

Warsha ships Arabic and English, and this rule has a language problem the reels do not cover. Three consequences, none of them measured yet:

- **The accent's carriers are not the same on both sides.** RTL mirrors the nav and moves the language pill to the other end, and the Arabic side may carry more link text in the body because Arabic sentences are shorter at the same font size. A carrier count taken in English does not transfer.
- **The type scale does not transfer.** WarshaArabic at the same pixel size reads smaller than the Latin face at the same size, so a hero that fills the measure in English can be tight in Arabic. The rule's hero check is a reading check, and it has to be run in both languages by someone who reads both.
- **The tab title does transfer, and it is the one thing that must.** The `<title>` is per page and per language; a page whose Arabic title still reads the English deploy name fails the tell in the language the visitor is in.

**Dark theme:** if the site ships one, the accent has to hold in both themes and the carrier count has to be run in both. A blue that reads as an accent on white can read as a link colour on charcoal for the same reason it did on white - it is the browser's default link blue - which is exactly the failure in section 7. Unmeasured; owed.

## 11. The objections a lane will raise

**"This is taste, and taste is the owner's."** The choice of accent is his - which colour, which typeface, which direction. What is not taste is the count: one accent, every carrier accounted for, no emoji in the icon slot, no five rows of three, a title that names the business. A lane that picks a palette has made a decision that belongs to the owner; a lane that reports a count has not.

**"Our page is a product, not a landing page."** Then 14.6's list is the wrong list and `guides/dashboard-audit.md` is the right one. The gradient tell is on both; the other four are not.

**"The three cards are the content."** Then the record says which three things forced it. The rule does not forbid three; it forbids three as a default rhythm repeated five times.

**"The accent is the brand colour and the brand colour goes on links."** That is the exact sentence the rule exists to answer. A brand colour on every link is a default that happens to match the brand. The brand is carried by the wordmark, the type, and the one action the page wants; the links can be the text colour with an underline.

**"We have no images, so the image clause does not apply."** It applies with the headline as the origin. A page with no image is the harder case, not the exempt one: the headline has to do the work the hero image would have done.

**"The screenshot looks fine to me."** Then run the counts. Four of the five tells are invisible in a thumbnail and obvious in a number.

**"The tool's default is fine, actually."** It is fine, and it is the same as every other site built that week, which is what the visitor reads as "nobody decided anything here". The rule is not an argument against defaults in general; it is an argument against shipping the one that identifies the tool.

## 12. Provenance

- **Reels:** `DgXgPrfBViI` (30 Nov 2026) and `DhD03Qekn0h` (17 Dec 2026), @misarahamed.webdeveloper, watched with audio transcription and six frames each by the harvest lane; the accent sharpening from `Dfc-Q-0yy0W` (23.2 s, Diego Aranda, 24 Dec 2026), frames only because the audio was unusable; the method from `DhNTztEheWb` (21 Dec 2026).
- **Transcript status:** machine transcripts, checked against the burned-in captions and on-screen text; the palettes were read from frames, not from audio, and the file says so.
- **What is mine:** the five checks as queries and counts, the pass/fail table, the "when it does not apply" list, and the sharpened accent count applied to our own page. The five tells and the three palettes are his.
- **Where the reel's claim was checked:** our own English homepage, 24 Dec 2026, screenshot kept, numbers in section 7; the crawler-access half of the same page in 6.1 and 6.2.
- **Owed:** the Arabic side's pass; the dark theme if one exists; the two citations for "the tool produces the same site every time" (Anthropic's post and the Tailwind author's joke) as URLs rather than as the harvest's record; and the three-card fix, which is a change to the site and belongs to whoever owns the layout, not to this file.
