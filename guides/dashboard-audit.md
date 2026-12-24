---
name: guide-dashboard-audit
description: "Five passes over a product screen - a dashboard, a stats panel, an admin page - for the five signs that it was generated rather than designed, each with the fix and the check that proves the fix. Use when a card ships a screen with numbers on it, when a dashboard is reviewed before a release, and when someone says a page looks AI-made and the page is product UI rather than a marketing page."
primary-agent-roles: [task_agent]
---

# The dashboard audit

A guide enters before the work. This one is a procedure: five passes over one screen, in order, each with a check a lane can run and a fix that is a decision rather than a coat of paint.

It comes from reel `DgxaUq_oiJy` (24 Dec 2026, 84.3 s, Hamza Jilani / حمزة الجيلاني), which the owner sent with the words «هاد سكيل» - this one is a skill. Watched at 16 kHz mono, audio transcribed in Arabic, six frames read for the on-screen captions and the before-and-after dashboards.

## Why this is a guide and not a rule

The reel gives five signs and five fixes. Each one *can* fail a review, so a rule was possible; what makes it a guide is that the five are one pass over one screen, and a lane that applies three of them has made the screen worse in a way the fourth would have caught. A rule is a line a lane can be held to; this is an order of operations. The rule that already owns "a page must not look like the template it was built from" is **14.6**, and this guide is 14.6 applied to a surface 14.6 does not list: the product screen, where the content is numbers rather than persuasion.

The two lists overlap on one item and are otherwise different, which is worth knowing before someone "merges" them. 14.6's five tells are a marketing page's: a purple gradient, an emoji beside every heading, the same three-card row, hero copy about the future, the framework's default tab title. This guide's five are a dashboard's: a gradient, coloured icon boxes, four identical cards, a shadow on everything, filler copy with unaligned numbers. Only the gradient is on both.

## The five passes

### 1. The gradient

**The sign.** A purple-to-blue gradient in the top bar, on the upgrade button, and in the chart fill. His line: «تدرجات ما لها معنى» - gradients with no meaning. The frames show exactly that: the same gradient in three places on one screen, doing no work in any of them.

**Why it happens.** A gradient is the cheapest way to make a flat panel look designed, so a model reaches for it first, and it reaches for the same one every time.

**The fix.** One solid colour, and the accent used for one thing: the primary action, or the selected state. Not the bar, not the button and the chart at once.

**The check.** Count the gradients on the screen. `getComputedStyle(el).backgroundImage` containing `linear-gradient` or `radial-gradient`, on the bar, the buttons, the cards and the chart fill. One is a decision; three is the tell.

### 2. The coloured icon boxes

**The sign.** Every number sits in a card with a small coloured square: blue for revenue, green for users, orange for the rate, purple for the average. Four colours for four numbers, so the colour carries no meaning. His line: «هذه زخرفة مو معلومة» - this is decoration, not information.

**The fix.** Remove the boxes. The number is the hero: bigger, in the text colour, with the label above it in a muted tone. If a colour is used at all, it marks one thing - a state, a change, an alarm - and never a category.

**The check.** Every colour on the screen answers "what does this colour mean". A colour that only says "this is a different card" is the tell. In the DOM: the count of elements whose background is a saturated colour and whose content is an icon or a number.

### 3. The four identical cards

**The sign.** Four cards, same size, same weight, same green badge. His line: «نفس الحجم، نفس الوزن» - same size, same weight - and his verdict: a dashboard with no hierarchy is a spreadsheet with padding. The frame shows the four cards measured at 412 × 150 each.

**The fix.** One primary number, large, and three secondary numbers smaller. His fix line: «رقم أساسي. وثلاثة ثانوية» - a primary number, and three secondary. The eye then has a route: the big number, then the three that explain it.

**The check.** Sort the numbers by importance and confirm the sizes are not all equal. A screen where every number has the same size has no answer to "what is this page about".

### 4. The shadow on everything

**The sign.** A 16 px radius and a shadow on the cards, the fields, the badges and the chart. His line: if everything floats, nothing floats. The shadow stops being a signal and becomes a texture.

**The fix.** Thin borders instead of shadows, smaller radii for smaller elements, and a shadow only on what genuinely rises above the page - a menu, a modal, a tooltip.

**The check.** Count the elements with a `box-shadow` and ask which of them float above the page. Any card, field or badge in that list is the tell. In the DOM: elements with a non-`none` `box-shadow` that are not positioned above the page.

### 5. The filler copy and the unformatted numbers

**The sign.** «أهلاً من جديد يوسف» - welcome back, Youssef - then a greeting, a count of days, and "up 12% on last month" as the page's opening line. His verdict: «هذا كلام حشو» - this is filler talk. And the numbers have no shape: no period stated, no column, no alignment, every change shouted in the same green badge.

**The fix.** Write the period the numbers cover ("revenue, 31 August 2026"), drop the greeting, put the numbers in a fixed-width column so they line up, and let a change be a small figure beside the number rather than a badge. The final frame shows the after: the period on the line, `$48,250` as the primary, `$6,350` and `$41,900` beneath it, and the deltas as small figures in their own column.

**The check.** Read the first line of the screen aloud. If it greets someone instead of stating what the screen shows, it is filler. Then check the numbers: does the page say what period they cover, and do the digits line up down the column.

**A pass that has nothing to bite on is recorded as not applicable, never as a pass.** A page with no numbers on it - a marketing homepage, a landing page, an about page - cannot fail this pass and does not pass it either. Write `n/a (no numbers on the page)` in the record. The distinction matters because the audit is applied to pages that are not dashboards (our own homepage among them), and a column of five ticks where one of them was vacuous is a review that claims more than it checked. The four passes that do bite on a page without numbers are the gradient, the coloured icon boxes, the equal-card row and the shadow, and they are the four to run there.

## The order, and why

1 and 2 first, because they are removals and they make the screen quieter before anything is added. 3 next, because hierarchy is a decision about what the page is for, and it changes the layout. 4 after 3, because the shadow decision depends on which elements are now primary. 5 last, because the copy and the number formatting are the parts that survive a layout change.

## The acceptance check

A screen is through the audit when all five answer yes, each with the observation that proves it, and a pass with nothing to bite on is recorded as `n/a` with the reason rather than as a yes:

1. At most one gradient, and it does work (or none).
2. Every colour on the screen has a meaning that can be stated in one sentence.
3. The numbers are not all the same size, and the largest one is the page's subject.
4. Shadows appear only on things that float above the page.
5. The first line states the screen and its period, and the numbers line up.

On a page with no numbers - our homepage, an about page, a landing page - passes 3 and 5 are `n/a`, and the record says so in those words. A tick beside a pass that had nothing to check is the one way this audit can lie, which is why the record has three states rather than two: yes, no, and not applicable with its reason.

Two of the five are worth running on the screens we already ship, because they are the ones a static app can fail: the shadow count (4) and the equal-size check (3). Both are DOM queries and both take a minute.

## What the reel does not settle

- **Whether the fixes hold for a dense table.** A table of a hundred rows needs its own hierarchy rules, and the reel is about a screen of summary numbers.
- **Whether dark mode changes the answer.** The reel's screens are dark; the gradient tell and the shadow tell both read differently on a light background, and the fix (one accent, shadows only for things that float) is the same in both.
- **Whether the design system already decides some of this.** If the card already carries the site's radius and shadow scale, the audit's job is to check the scale is being used rather than to invent one.

## Provenance

- **Reel:** `DgxaUq_oiJy`, 24 Dec 2026, 84.3 s, 720 × 1280, Hamza Jilani / حمزة الجيلاني. Audio transcribed at 16 kHz mono with faster-whisper `small` in Arabic; six frames read for the captions and the before-and-after dashboards (frames 2, 7 and 13 carry the first, third and fifth marks with their fix lines visible).
- **Transcript status:** machine Arabic, checked against the on-screen captions. The quoted lines in this file are the captions' words where the audio and the caption agreed; the numbers ($48,250, 2,340, 1.2%, 3.8%, the 412 × 150 card size) are read from the frames, not from the audio.
- **What is mine:** the five passes as a procedure with an order, the checks, the acceptance list, the "why a guide and not a rule" reasoning, and the overlap analysis with 14.6.
- **What is his:** the five signs, the five fixes, and the framing that these are what makes a screen read as generated.
- **The owner's instruction:** «هاد سكيل» - he labelled this one a skill, which is why it is a procedure under `guides/` rather than a new rule number.
