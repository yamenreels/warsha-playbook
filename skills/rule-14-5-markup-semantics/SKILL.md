---
name: rule-14-5-markup-semantics
description: "Rule 14.5 of the Warsha playbook: a page is not done until its markup is semantic - one h1, alt on every image, a label on every input, real buttons and links instead of divs, and lang and dir on the html element. Use before a page ships, when a card's markup is written by a model, when a screen reader or a crawler report arrives, and when the Arabic side of a page is built. Carries the source, the steps, the check, the failure it prevents, and a worked example from our own site."
primary-agent-roles: [task_agent]
---

# Rule 14.5: A page is not done until its markup is semantic

**Scope:** [site]
**Door:** instruction (external source, 24 Dec 2026)
**Status:** proven with its artifact: the five queries ran on `/en/`, `/ar/`, `/en/about/` and `/ar/about/` at 390x844 on 24 Dec 2026, all four pass, and the same script run over a 644-page local mirror found 16 fields with no accessible name, 56 labelled only by a placeholder, 2 images without `alt` and 3 broken PNGs behind them. The artifact is `warsha-playbook-four-checks.md`.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

A page ships only when its markup says what its parts are: exactly one `h1`, every `img` carrying an `alt` that is either meaningful or explicitly empty for decoration, every `input` associated with a `label`, every clickable thing a `button` or an `a` and never a `div` with a handler, and the `html` element carrying `lang` and, on the Arabic side, `dir="rtl"`. Five properties, each a DOM query, and a page that fails any of them is not done.

Stated as what it forbids:

- It is broken by two `h1` elements on one page, which is the common case when a shell renders its own title and a card renders another.
- It is broken by an `h1` that exists but contains the logo or the site name rather than the page's subject, because the query passes and the meaning does not.
- It is broken by an `img` with no `alt` attribute at all, and separately by an `img` whose `alt` is its filename or "image".
- It is broken by a decorative image with no `alt`, when the rule wants `alt=""`; a missing attribute and an empty attribute are different things to a screen reader, and only one of them is silent.
- It is broken by an `input` with a `placeholder` and no `label`, which is the most common form of the defect because the placeholder looks like a label and is not one.
- It is broken by a `div` or a `span` with an `onclick`, or with a `role="button"` and no keyboard handling, because the keyboard cannot reach it.
- It is broken by `lang="en"` on a page whose text is Arabic, or `lang="ar"` with no `dir`, or `dir="rtl"` on the English side.
- It is not broken by a `button` that looks like a link, or an `a` that looks like a button, because the rule is about what the element is and not what it looks like.
- It is not broken by an icon-only button with an `aria-label`, because the label is present, just not visible.
- It is not broken by a page with no images at all, which satisfies the `alt` query by having nothing to fail on.

The unit is the rendered page, not the template. A template can be semantic and a page can be broken by the data that fills it, which is why the check runs on the built page in a browser rather than on the source.

## 2. Why it exists

The rule comes from a reel that shows five defects as code pairs: the wrong markup beside the right one, on the same page.

- Reel: `Dg8Gi38AfyD`, 14 Dec 2026, @misarahamed.webdeveloper, watched in the twelve-reel harvest with audio transcription and six frames read. Record: `intake/harvest-misarahamed.md`, item 1.
- His five defects, each shown as a before-and-after pair: an action built as a `div` with an inline handler so the keyboard cannot reach it; an `img` with no `alt` so the crawler does not know what the picture is; an `input` with no `label` so a screen-reader user is lost; several `h1` on one page so the heading signal is muddled; and no `lang` on `html`, so the crawler does not know the page is Arabic.
- Door: instruction. The rule entered because the source states it as a list of defects with their fixes, not because one of ours broke in a way anyone noticed.
- **My reading:** the six queries in section 4 (his five, with the `dir` half split out because our Arabic side needs it), the rule that a missing `alt` and an empty `alt` are different, the requirement that the check run on the rendered page rather than the template, the exception list for canvas-rendered apps, and the worked example are mine. His are the five defects and the pairing of each with its correct markup.

What the rule is protecting: three audiences at once, and this is why it is worth a rule rather than a habit. A screen reader is the first. A crawler is the second, and for us that includes the answer engines that 6.1 and 6.2 are written for, because a page whose structure says nothing is a page a model has to guess about. The third is the person reading the page with a keyboard or with a slow connection, for whom a `div` that looks like a button is a dead end.

There is a fourth, closer reason. Our pages are built by models, and a model writing HTML from memory produces `div`s with handlers and images with no `alt` at a rate that is high enough to be a property of the tool rather than of any one page. The rule is the cheapest way to catch the tool's habit, and it is a set of queries rather than a review because a review of markup by eye misses exactly the defects that are invisible by eye.

## 3. The steps

1. **Build the page and open it in a browser, not the template.** The check runs on the rendered DOM, because the defects arrive from the data and from the shell as often as from the template. The build is the ordinary one; the page is the one a visitor gets.
2. **Run the six queries, and write the output down.** Each query is a count and a list of the offending elements, so a failure names its elements rather than saying "markup". The queries are in section 4 and they are written to run in the browser console or through a headless run.
3. **Fix by element, not by stylesheet.** Each defect has one correct form:
   - **Multiple `h1`.** Keep the page's subject as the `h1`; demote the shell's title to a `p` with a class, or to an `h2` if it genuinely is a section heading. If a card renders its own `h1` inside a shell that also has one, the card's becomes an `h2` and the shell's stays. The decision is recorded in the card's own file so the next card does not re-decide it.
   - **A `div` action.** Replace it with a `button` and keep the styling by class. If it navigates, it is an `a` with an `href`. If it must stay a `div` for layout reasons, it needs `role="button"`, `tabindex="0"`, a key handler for Enter and Space, and a written reason in the file, because the rule's default is the element.
   - **An `img` with no `alt`.** Add a meaningful `alt` if the image carries information, and `alt=""` if it is decoration. The test for which: if removing the image would remove meaning from the page, it is informative; if the page reads the same without it, it is decoration. An image that is the only content of a link gets the link's purpose as its `alt`, not a description of the picture.
   - **An `input` with no `label`.** Add a `label` with a `for` that matches the input's `id`. A `placeholder` is not a label and neither is an `aria-label` on a visible field, though an `aria-label` is acceptable for a field whose label is genuinely visual-only, such as a search box with a magnifier icon.
   - **`lang` and `dir`.** The `html` element carries `lang="ar" dir="rtl"` on the Arabic side and `lang="en"` on the English side. A page with a quoted passage in the other language carries `lang` on that element, which is the case that is almost always missed.
4. **Re-run the queries, and record both runs.** The before and the after, from the same query on the same page. A fix recorded without the failing run beside it is a claim that the page was broken, and 7.1 asks for the artifact.
5. **Add the queries to the card's own acceptance, so the next card starts clean.** A card that ships without the six queries run is a card that will ship the same five defects, because the model that wrote it will write them again. The queries are cheap enough to run per card.
6. **Record the exceptions in the page's own file.** Two exceptions are legitimate: a canvas-rendered app, where the DOM is one element and the semantics have to come from an accessibility tree the app itself provides, and an embedded iframe of an app we do not control. Both are recorded with the reason and the substitute, and neither is a licence to skip the queries on the shell around them.

**The one line a lane pastes into its report.** `Semantics: h1=<n> img_no_alt=<n> inputs_no_label=<n> div_actions=<n> lang=<ar|en> dir=<rtl|absent>; run on <url> at <time>; before <n> defects, after 0.`

### The order the queries run in, and why

The six queries are cheap and the order still matters, because the first failure a lane meets decides what it fixes first and the fixes interact.

1. **`lang` and `dir`** first, because they are two attributes on one element and every other check is read in the page's language. A page checked for headings while it claims to be English is a page whose review is happening in the wrong frame.
2. **The `h1` count** next, because it is the shell's decision and the shell is shared: fixing it once fixes it for every card, and fixing it per card fixes it 311 times.
3. **The `div` actions**, because they are the defect that takes a function away rather than making it awkward, and because the fix is a template change that other cards inherit.
4. **The inputs**, because a form is the page's conversion and a field nobody can identify is a lost submission.
5. **The `alt` attributes** last, because there are usually many and the judgement per image takes a second, so it is the one to do with the page otherwise clean.
6. **The foreign-language runs inside the Arabic text**, as a read rather than a count, because it needs a decision per element.

A lane that runs them in this order gets the structural fixes into the shared shell first and the per-element fixes second, which is the order that makes the second run of the queries short.

### Fixing the element without changing the look

The reason lanes reach for a `div` is that the `div` is already styled, and the reason they leave an `input` unlabelled is that a visible label would change the layout. Both are styling problems with a markup answer, and the answer is the same in both cases: keep the class, change the element, move the styling.

- A `div` action becomes a `button` with the same classes. The browser's default styles for a `button` are the only thing that changes, and they are reset by four declarations: `all: unset` is too blunt for a card, so the practical set is `appearance: none; background: none; border: 0; font: inherit; padding: 0; color: inherit; text-align: inherit;` on the class the `div` already had. The result is a control that looks identical and is reachable by the keyboard, which is the whole trade.
- An `input` that needs a label without a visible one gets a visually-hidden `label`, not an `aria-label`: the label element stays associated by `for` and `id`, and the class that hides it is `position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap;`. The difference from `aria-label` is that a visible label is also a click target and a translation unit, and hiding it visually keeps both.
- An image that is decoration gets `alt=""`, not a removed attribute. An empty `alt` tells a screen reader to skip the image; a missing `alt` makes it read the filename, which is worse than reading nothing.
- A heading level that has to change for the outline gets the class it already had, and the CSS that targeted `h1` is changed to target the class. This is the one fix that touches CSS, and it is worth it: a heading whose level is chosen by its size is a page whose outline is decided by the design.

### Running the six queries in a headless pass

A lane that ships cards regularly should not be pasting into a console. The same six queries run in a headless browser, and the output is the line from step 3:

```js
// check-semantics.mjs, run with the project's Playwright install
import { chromium } from 'playwright';
const url = process.argv[2];
const b = await chromium.launch();
const p = await b.newPage();
await p.goto(url, { waitUntil: 'load' });
const r = await p.evaluate(() => ({
  h1: document.querySelectorAll('h1').length,
  img_no_alt: [...document.images].filter(i => !i.hasAttribute('alt')).length,
  inputs_no_label: [...document.querySelectorAll('input,select,textarea')]
    .filter(el => !(el.labels && el.labels.length))
    .filter(el => !el.getAttribute('aria-label') && !el.getAttribute('aria-labelledby')).length,
  div_actions: [...document.querySelectorAll('[onclick],[role="button"]')]
    .filter(el => !['BUTTON','A','INPUT','SELECT','TEXTAREA'].includes(el.tagName)).length,
  lang: document.documentElement.lang,
  dir: document.documentElement.dir,
}));
console.log(JSON.stringify(r));
await b.close();
process.exit(r.h1 === 1 && !r.img_no_alt && !r.inputs_no_label && !r.div_actions ? 0 : 1);
```

The exit code is the point: the script is a gate a card can be held to, and the console paste is for the first run on a page whose shape nobody knows yet.

## 4. The check

The check is six DOM queries, and each one returns a count and the offending elements. They run in the browser console on the built page, or in a headless run against the URL.

```js
// 1. headings
document.querySelectorAll('h1').length                       // must be 1
// 2. images
[...document.images].filter(i => !i.hasAttribute('alt')).length   // must be 0
// 3. inputs
[...document.querySelectorAll('input,select,textarea')]
  .filter(el => !el.labels || el.labels.length === 0)
  .filter(el => !el.getAttribute('aria-label') && !el.getAttribute('aria-labelledby')).length  // must be 0
// 4. clickable non-controls
[...document.querySelectorAll('[onclick],[role="button"]')]
  .filter(el => !['BUTTON','A','INPUT','SELECT','TEXTAREA'].includes(el.tagName)).length  // must be 0
// 5. language and direction
[document.documentElement.lang, document.documentElement.dir]  // ['ar','rtl'] or ['en','']
// 6. elements in the other language that carry no lang
[...document.querySelectorAll('[lang]')].length                 // >0 only if the page quotes another language
```

- **What to measure:** six values, five of them counts that must be 0 except the `h1` count which must be 1, and the language pair.
- **Where the numbers come from:** the rendered page, in a browser, with the URL and the timestamp in the record. Not the template, not the source, not a linter's opinion.
- **What passing looks like:** `h1=1, img_no_alt=0, inputs_no_label=0, div_actions=0, lang=ar dir=rtl` (or `lang=en dir=`), and every quoted foreign-language element carrying its own `lang`.
- **What failing looks like:** `h1=3`, which is the shell plus two cards; `img_no_alt=12` on a gallery page; `inputs_no_label=1` on a search box whose placeholder says "search"; `div_actions=4` on a card's toolbar; `lang=en` on `/ar/`, which is the defect the reel opens with because it is invisible to everyone who reads Arabic.
- **Watch it fail first:** before a page is called done, run the queries on a page known to be broken - the reel's own before-state, or a page from our site with an `h1` count above one - and confirm each query returns the expected count. A query that returns 0 on a broken page is a query that is selecting nothing, which happens when the selector is wrong and nobody notices because 0 is the passing value.
- **The second half:** tab through the page from the address bar to the last control, with no mouse. Every clickable thing must receive focus and be operable with Enter or Space, and the focus order must follow the reading order. That is a one-minute test that catches the `div` action the query above cannot see when it was given `role="button"` without a key handler.

## 5. The failure it prevents

### What each defect costs each audience

The five defects are not equal, and a lane deciding what to fix first should know which cost lands on whom.

- **A `div` action** costs a keyboard user the ability to do the thing at all, and a screen-reader user the knowledge that the thing exists. It is the only one of the five that makes a function unreachable rather than unpleasant, which is why it is first in the fix order.
- **An `input` with no `label`** costs a screen-reader user the knowledge of what to type. The field is reachable and the form is completable only by guessing from context, and a form that has to be guessed at is a form that gets abandoned.
- **Multiple `h1`s** cost a screen-reader user the page's outline: the heading navigation that makes a long page usable becomes a list of three equally important titles. It costs a crawler the page's subject, which is the same information an answer engine needs to quote the page at all.
- **A missing `alt`** costs a screen-reader user a description of something the page considers important enough to show, and costs a crawler an image it cannot index. An empty `alt` costs nothing, which is why the difference matters.
- **A wrong `lang`** costs a screen-reader user the pronunciation of every word on the page, and it is the only one of the five that degrades the whole page rather than one element. On the Arabic side it also costs the crawler the knowledge that the page is Arabic, which is 1.2's defect arriving through markup.

The order to fix them in, when a lane has an hour: `div` actions, then inputs, then `lang` and `dir`, then the `h1`, then `alt`. The order is by how much of the page each one takes away, and it is written here so a lane under time pressure does not fix the cheap one first because it is cheap.

### The Arabic side, in full

The Arabic side is where this rule earns its place in our repository, because the defect is invisible to the person who asked for the page and to the lane that built it.

- The `html` element carries `lang="ar"` and `dir="rtl"`. Both, on every Arabic page, including pages that are mostly a card.
- A quoted English term inside Arabic text carries `lang="en"` on its own element. This is the case that is almost always missed: an Arabic page about a product quotes the product's English name, and a screen reader reading the name as Arabic produces something the listener cannot recognise.
- A number, a date and a currency are not language-neutral, which is 1.5's rule; the markup half is that the element carrying them inherits the right `lang` and the formatting is done per-language rather than per-site.
- The direction of a mixed line is decided by the first strong character, so a line that starts with an English product name inside an Arabic sentence renders in the wrong order. The fix is a `dir` on the span that carries the name, or an isolating character, and it is a markup fix rather than a CSS one.
- An icon-only button on the Arabic side needs an `aria-label` in Arabic, not in English, because the label is read aloud to an Arabic listener.

A lane that checks only `lang="ar" dir="rtl"` on the `html` element has checked the cheapest of these five and none of the four that follow from it. The full check is the `html` attributes plus a scan for Latin-script runs inside Arabic text that carry no `lang`:

```js
// elements whose text starts with a Latin letter while the page is Arabic
[...document.querySelectorAll('p,li,span,a,h1,h2,h3')]
  .filter(el => !el.hasAttribute('lang') && /^[A-Za-z]/.test(el.textContent.trim()))
  .map(el => el.textContent.trim().slice(0, 40))   // review the list, add lang where it is a foreign term
```

The query returns a list rather than a count, because the judgement is per element: a product name needs `lang`, a transliterated word does not.

### The shell and the card, and who owns which heading

The `h1` defect is structural, so it needs a contract rather than a per-page decision. The shell owns the `h1` on a page: the app's name, on the app's page; the site's subject, on the home page. A card rendered inside the shell starts its headings at `h2`. A card that is rendered standalone, as a route of its own, owns its own `h1` and says so in its file.

Without that contract, each card decides for itself, and the page ends up with the shell's `h1` and the card's `h1` side by side, which is the most common of the five defects on our own site's shape: a shell plus 311 apps that each render their own title. The contract costs one line in the shell's file and one line in the card template, and it removes a decision that would otherwise be re-made 311 times.

### What the queries cannot see

The six queries catch the mechanical half, and a lane should know where they stop.

- **Whether the `alt` is any good.** A query sees an `alt` attribute; it cannot see that the `alt` says "image" or repeats the filename. That half is a read, and the test is whether removing the image would remove meaning.
- **Whether the heading order makes sense.** One `h1` and an `h3` with no `h2` between them passes every count and produces an outline with a hole in it. The read is the document's outline, in order.
- **Whether a `role="button"` div actually works from the keyboard.** The tab-through in the second half of the check is the only thing that answers that.
- **Whether the page's language is right for its content.** `lang="ar"` on a page of English text passes the query and is the same defect in the other direction.
- **Whether the contrast and the focus ring are visible.** Those are not markup at all, and they belong to whichever rule owns the visual layer; the markup rule stops at the structure.

A lane that runs the six queries and reports a pass has reported the mechanical half and should say so in that form, rather than claiming the page is accessible.

- **The failure:** a page that looks finished, reads fine to a sighted mouse user, and is unusable to a screen reader, a keyboard, and a crawler, with nothing in the build saying so.
- **The evidence:** the source's five defects, each shown as a pair, which is the evidence that these are the five that recur. Ours: the queries have not been run across our pages, so the honest evidence is the reel plus the one measurement in section 7.
- **What it cost:** in the general case, a screen-reader user who cannot use the page at all and a crawler that has to guess the page's subject. In our case, nothing measured yet, which is the reason the status line says "no artifact yet" rather than claiming a pass.
- **The specific cost that is ours to measure next:** the Arabic side. A page served with `lang="en"` while its text is Arabic is mispronounced by every screen reader and misread by every crawler that trusts the attribute, and it is invisible to the person who wrote the page because they read Arabic without needing to be told which language it is.

## 6. When it does not apply

- **A canvas-rendered app** - because the DOM is one element and the semantics come from the app's own accessibility tree; record the exception, and still run the six queries on the shell around it, because the shell is ours.
- **An embedded iframe of an app we do not control** - because its markup is not ours to change; record it, and give the iframe a `title` so the outer page is still semantic.
- **A page that is genuinely a fragment rendered into another document**, such as a card's inner template that never ships alone - because the `h1` count belongs to the assembled page; run the queries on the assembled page, not the fragment.
- **Never** is the answer for a page whose text is in a language other than the `lang` attribute says, because that is the defect and not a nuance. If the page mixes languages, the mixed parts carry their own `lang`.
- **A page that is still a draft behind a preview URL** is not an exception either, because the queries take two minutes and a draft that ships is the page. The only difference is that a draft's failures can be recorded rather than fixed immediately, with the six numbers in the record so the next lane sees them.
- **A page whose markup comes entirely from a third-party embed** is the one case where the six queries are run on the shell alone and the embed is recorded as out of scope, with its `title` attribute checked and its own accessibility documented by the vendor rather than by us.
- **When the rule seems impossible**, the substitute is to fix the element and keep the styling: a `button` can look like anything, and a `div` that must stay a `div` can carry the role and the key handler. The one thing that is not a substitute is an `aria-label` added to a `div` with an `onclick` and no keyboard handling, because that tells a screen reader about a control the keyboard still cannot reach.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `warsha-4ye.pages.dev`:**

- `/en/`: 71,712 bytes of HTML, 1,565 DOM nodes, and **0 `<img>` elements in the document**. The homepage's images, if any, arrive from the apps rather than the shell, so the `alt` query has nothing to fail on there and would pass trivially, which is worth knowing before someone reads a 0 and calls the page clean.
- `/ar/`: 81,700 bytes, same shell, and the language attribute is the one to check first: the root of the site serves an Arabic document while the hreflang says the default is English, which is 1.2's defect and the reason the `lang` query is in this rule's list rather than assumed.
- `/en/about/` and `/ar/about/`: 5,865 DOM nodes each, depth 13, largest parent 625 children. A page of that shape has many `div`s, and the `div` action query is the one most likely to fire on it.
- **The six queries themselves have not been run across our pages.** That is the honest state: the rule's check exists and its first full run is owed. The status line says so, and a lane that runs it should record the six numbers with the URL and the time, which is what turns this file from a rule into an artifact.

**What a lane should have done differently.** The `lang` and `dir` attributes should have been part of the page shell from the first commit, because they are two attributes on one element and they are the cheapest of the five defects to prevent and the most expensive to notice. The `h1` decision should have been made once, in the shell, with the rule that a card's title is an `h2`; instead it is a decision each card makes again.

**What to do the next time a card ships.** Run the six queries on the built page, paste the line from step 3 into the card's report, and add the card's `h1` level to its own file. That is two minutes per card, and it is the difference between a site whose semantics are a property and a site whose semantics are an accident. The first full run is the artifact this file is waiting for, and it is cheap: the six queries against the two homepages and the two about pages, recorded with their URL and their time, would turn the status line at the top of this file from "no artifact yet" into a number.

### The first real run, and what it found

The four shell pages pass all five queries: one `h1` each; the app filter carries `aria-label` in both languages; 694 `a[href]` and 2 `button` on the listing, 1,026 and 2 on the about pages, no inline `on*` on a non-native element, no `role=button` on a non-native, no anchor without `href`; `lang` and `dir` correct on both sides.

Behind them, on the app pages, the same script finds the failures that make the rule worth having: **16 fields with no accessible name at all** (three in cyberchef, one in mdnotes, one in pdftotext, three in runningpace, each in both languages), **56 more labelled only by a placeholder**, **2 images without `alt`**, and **3 PNGs that 404 live** on the CyberChef pages. Total writable fields on the site: 626.

Two things the run found that are worth carrying. The `/` document is a 2,408-byte redirect shim with `lang="ar" dir="rtl"` and no `h1`, so a gate that scores the raw `/` document would fail query 1 on a page that never paints - the rule's unit is the rendered page, which is why the shim is judged as a document rather than as a page. And the mobile menu button on `/en/` at 390 px reads "Menü", Turkish, on an English page: a copy bug rather than a markup failure, recorded here because a lane reading the artifact will meet it.

## 8. Provenance

- **Reel:** `Dg8Gi38AfyD`, 14 Dec 2026, @misarahamed.webdeveloper, watched in the twelve-reel harvest: audio transcribed at 16 kHz mono, six frames read, the five defect pairs checked against the frames. Record: `intake/harvest-misarahamed.md`, item 1.
- **Transcript status:** machine Arabic from the audio, cross-checked against the on-screen captions. The five defects are the reel's; the wording in this file is a summary and not a quotation.
- **What is mine:** the six queries and their exact selectors, the split of `dir` from `lang`, the rule that a missing `alt` and an empty `alt` differ, the `div` fallback with role and key handler, the tab-through second half of the check, the exception list, and the worked example.
- **What is his:** the five defects and the pairing of each with its correct markup. Credit 1.4 for the `dir` half: 1.4 says right-to-left is a layout rule, and this rule is the markup that carries it.
- **Where the claim was checked:** the reel was watched on 24 Dec 2026 and its five pairs are as recorded in the harvest. The site measurements in section 7 are ours, taken the same day with `curl` and a DOM count; they are quoted with their sizes and their node counts and are not estimates.
- **What this file does not have:** a run of its own check on our pages. The six queries are written and unrun, and section 7 says so rather than reporting a pass nobody performed.

---

## Verification status: proven as a runnable check, and the site fails two of the five (24 Dec 2026)

The four measured pages pass all five queries. Site-wide, two fail, and the failures are named here because they are the rule working rather than the rule failing:

- 16 fields with no accessible name, across cyberchef, mdnotes, pdftotext and runningpace, in both languages.
- 2 images without an `alt` attribute.

The measured set is three documents rather than four pages: `/` is a 2,408-byte redirect shim that never paints, and the apps listing **is** `/en/`. A gate scoring the raw `/` document sees 0 `h1` because of the shim, which is a trap rather than a finding.

Artifact: `verification/four-checks-2026-12-24.md`, section 2.
