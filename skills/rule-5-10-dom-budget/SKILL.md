---
name: rule-5-10-dom-budget
description: "Rule 5.10 of the Warsha playbook: the DOM has a budget - about 1,500 elements, depth 32, and no element with more than 60 children - and a page over it is a page that gets slower for reasons nobody can see. Use when a card renders a list, when a page is slow and the bytes look fine, before a release that adds rows, and when someone proposes showing everything on one page. Carries the source and its measured numbers, the steps, the check, the failure it prevents, and a worked example from our own site that is already over the budget."
primary-agent-roles: [task_agent]
---

# Rule 5.10: The DOM has a budget

**Scope:** [site]
**Door:** instruction (external source, 24 Dec 2026), with our own measurement on the same day
**Status:** proven with its artifact, and reproduced: 5,865 elements, depth 13 and a 625-child parent on both about pages, 1,565 elements on the homepage, identical on a second navigation at 390x844. Two definitions are pinned in section 7 because they change what the number means.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

A page's DOM stays within a budget: about 1,500 elements in total, no nesting deeper than 32 levels, and no single element with more than 60 direct children. A page over any of the three is a page that must paginate, virtualise, or restructure before it ships.

Stated as what it forbids:

- It is broken by a page with more than 1,500 elements, whatever the page does.
- It is broken by a page whose DOM nests deeper than 32 levels, which happens by accident when components wrap components and each wrapper adds a `div`.
- It is broken by a single element with more than 60 direct children, which is the shape a list takes when it renders every item into one container.
- It is broken by a list of 311 items rendered in full because "the user might want to scroll", which is the specific failure our own site has.
- It is broken by a page that is over the budget and is described as "fine on my machine", because the machine is not the phone the page will be read on.
- It is not broken by a page over the node budget that paginates the list and keeps the rest under, because the budget is per page and pagination is the intended fix.
- It is not broken by a virtualised list with thousands of rows, because only the visible rows are in the DOM, and the budget is about the DOM rather than about the data.
- It is not broken by a canvas-rendered app whose DOM is one element, because the pixels are not elements.
- It is not broken by a page at 1,400 elements with a 62-child container that has a written reason and a date, because the rule's numbers are a budget and a budget has a documented exception path.

The unit is the rendered page in a browser, counted after the content has loaded. Not the template, not the source, and not the server's HTML, because a card that renders its list in JavaScript has a small document and a large DOM.

## 2. Why it exists

The rule comes from a developer who measured his own home page, changed one thing, and measured again.

- Source: PT-1, Willian Justen, 29 May 2018, batch record `intake/batches/03-spanish-portuguese.md`'s neighbour in `intake/batch-ledger.md` (5.10). His measurement: his home page had 2,824 DOM nodes; he paginated the post list to 21 posts a page; the result was First Contentful Paint down 310 ms (about 22 per cent), Speed Index down 1,060 ms (about 49 per cent), and Estimated Input Latency down 33 ms (about 39 per cent).
- His numbers are the artifact 7.1 asks for: not "the DOM is slow" but a before-and-after on one page with one change, with three metrics moving together.
- Door: instruction, confirmed by our own measurement the same day. The rule entered because he states it as a budget with numbers, and it was confirmed because our own pages are over it.
- **My reading:** the three numbers as a budget (1,500 / 32 / 60), the measurement script, the "largest parent" as the first thing to look at, the fix order (paginate, then virtualise, then flatten), the exception path, and the worked example are mine. His are the method and the measurement; the thresholds are a common summary of the practice and are stated here as a budget rather than as his numbers, because he published a measurement rather than a limit.

What the rule is protecting: the frame budget, and the second half of it that nobody measures. A large DOM costs in three places. Style recalculation and layout walk the tree, so a page with 5,865 elements pays for all of them on every change. Memory grows with the node count, which matters most on the phones that can least afford it. And the cost that is invisible in a lab: every query the page runs - a `querySelectorAll`, a framework's reconciliation, a scroll handler that measures - is slower in proportion to the tree it walks, so a page that feels fine on load can feel broken when the visitor interacts.

There is a fourth cost, specific to our site. The shell renders a list of 311 apps. A list of 311 items in one container is a 311-child parent, which is five times the children limit before any app's own markup is counted. The rule's numbers make that visible in a way that "the page feels heavy" does not.

## 3. The steps

1. **Count the page in a browser, after load.** The count is `document.querySelectorAll('*').length`, plus the deepest depth, plus the largest child count. One script, run on the built page:
   ```js
   const els = [...document.querySelectorAll('*')];
   let depth = 0;
   for (const el of els) { let d = 0, p = el; while (p.parentElement) { d++; p = p.parentElement; } if (d > depth) depth = d; }
   const parents = els.map(el => [el, el.children.length]).sort((a, b) => b[1] - a[1]).slice(0, 5)
     .map(([el, n]) => `${el.tagName.toLowerCase()}${el.className ? '.' + String(el.className).split(' ')[0] : ''} ${n}`);
   console.log({ nodes: els.length, depth, largestParents: parents });
   ```
   The three numbers are the rule's three, and the largest parents are the finding: a page is almost never over because of many small things, it is over because one container holds everything.
2. **Write the numbers down with the URL, the date and the build stamp.** A count without a build is a count that cannot be compared to the next one, and the comparison is the whole instrument.
3. **Fix the largest parent first, and the fix is pagination or virtualisation, not CSS.** Three options, in order of cost:
   - **Paginate.** Show 20 to 30 items and a control for the rest. This is what the source did, and it is the cheapest fix that changes the number: 311 items become 21, and the parent drops from 625 children to 21.
   - **Virtualise.** Render only the visible window and recycle the elements. More code, and the right answer when the list must feel continuous: a search result, a log, a feed.
   - **Group.** Split the list into sections whose headers are collapsed by default, so the DOM holds the headers and only the open section's items. A middle path that keeps everything reachable and nothing rendered.
4. **Flatten the nesting second, because depth is the cheap half.** A page 13 levels deep is inside the budget, but the depth is usually a stack of wrappers each added by a different component. The fix is to render one wrapper where three were rendered, which is a template change and not a redesign. Measure depth before and after, because a flattening that removes elements but adds a level has not helped.
5. **Re-count, and record both runs.** The before and the after, on the same page, from the same script. A page that moved from 5,865 to 1,400 nodes is a page that will be faster in ways the visitor feels and the lab may not show.
6. **Add the count to the card's acceptance, so the next card starts clean.** A card that renders a list is a card that can break the budget by itself, and the count is one line in the card's own record.
7. **Write the exception when the number cannot be met.** A page that must show a long document, a print view, a canvas app with a large DOM for its controls: the exception names the number, the reason, and the date it is reviewed. The exception path exists so that the budget does not get quietly abandoned the first time it is inconvenient.

**The one line a lane pastes into its report.** `DOM: <n> nodes / 1500, depth <n> / 32, largest parent <n> / 60 (<element>); measured on <url> at <time>, build <stamp>.`

### Why these three numbers, and what each one costs

The three limits are not arbitrary and they fail for different reasons, which is why a lane should know which one it is over.

- **1,500 elements** is about the point where the cost of style recalculation and layout becomes visible on a mid-range phone. Below it, a page can be re-styled on an interaction without the visitor noticing; above it, every change to a class on a wrapper walks a tree large enough that a scroll handler or a theme switch starts to stutter. The number is a proxy, not a law: a page at 1,800 elements with no dynamic styling is fine, and a page at 1,200 elements that re-renders on every keystroke is not. It is a budget because a proxy that everyone can measure beats a principle that nobody can.
- **Depth 32** is about the cost of a single element's own layout. A deep tree makes every ancestor's layout depend on the leaf, so a change at the bottom invalidates a chain up to the root. It is also the number that catches the wrapper stack: a component library that wraps each component in three divs turns a page of 200 elements into a page of 600, and the depth is where that shows up before the count does.
- **60 children** is about the cost of a single parent's children. A container with 625 children is a list, and a list of 625 is a page that pays for all 625 on every insert, removal or measurement. It is the number that catches the failure this repository actually has, and it is the one worth checking first because it is the cheapest to fix: pagination changes the parent's child count without touching anything else.

The order to check them, when a page is slow and nobody knows why: the largest parent first, because a list is the commonest cause; the node count second, because it is the total; the depth last, because it is the rarest and the most tedious to fix.

### The list on our own site: 311 apps and the four ways to fix it

The 625-child container on our pages is the app list, and the fix has four shapes. Each has a cost, and the choice is a decision rather than a rule.

1. **Paginate to 21 to 30 per page.** The cheapest, and the one the source measured: 311 becomes 21, the parent drops from 625 to 21, and the page from 5,865 to roughly 1,400. The cost is a click for the visitor who wanted the last app, and a control that has to be designed.
2. **Virtualise the list.** Render the visible window and recycle elements as the visitor scrolls. The cost is code - a virtual list is a small library or a hundred lines - and the benefit is that the visitor never meets a page control. The right answer when the list must feel continuous, which an app directory arguably should.
3. **Group with collapsed sections.** Render the group headers and only the open group's items. The cost is a taxonomy decision (by category, by language, by popularity), and the benefit is that the DOM holds the shape of the catalogue rather than the catalogue.
4. **Render the first screen and load the rest on demand.** A "show all" that fetches and appends. The cost is the same as virtualisation with less polish, and it is the smallest change to what exists.

What is not an option is leaving it, and the reason is arithmetic: 311 apps today, each one a row, and the list grows with every app added. A page that is 3.9 times over the budget today is a page that will be 5 times over after the next hundred apps, and the growth is invisible in every individual review.

### Measuring the cost, not only the count

The count is a proxy, and a lane that wants the real number measures the interaction. Three measurements, all of them cheap in a browser:

1. **Frame time while scrolling the list.** Open the page, scroll the app list for five seconds, and read the frame rate in the performance panel. A list of 625 children in one container produces dropped frames on a mid-range phone and often on a laptop.
2. **The time from a class change to the next paint.** Toggle a theme or open a menu, and read the time to the next frame. This is where a large DOM shows up most reliably, because a class change on an ancestor invalidates the subtree.
3. **The time to run a query.** `performance.now()` around a `querySelectorAll` on the page, before and after the fix. A query that takes 12 ms on the list is a query that takes 12 ms out of a 16 ms frame, and the numbers move in proportion to the node count.

The measurement that is owed on our site is the first and the second on `/en/` and `/en/about/`, and it is one session in a browser. Until it exists, the honest claim is that the DOM is over budget and the cost is unmeasured, which is what the status line says.
## 4. The check

- **What to measure:** three numbers per page, and the largest parent's identity.
- **Where the numbers come from:** the script in step 1, run in a browser on the built page, with the URL and the build stamp recorded.
- **What passing looks like:** `nodes <= 1500, depth <= 32, largest parent <= 60`, all three, with the numbers written down.
- **What failing looks like:** a page at 5,865 nodes with a 625-child parent, which is our own about page; a card that renders 311 rows; a page whose depth is 40 because six components each wrapped the content in a `div`; a count taken on the server's HTML and reported as the DOM.
- **Watch it fail first:** run the script on our own `/en/about/` before trusting it. It must print 5,865 nodes and a 625-child `div.shell-sheet`, because those are the numbers measured on 24 Dec 2026. A script that prints 1,200 on that page is counting something else, which is the failure mode of a DOM query written against the wrong document.
- **The second half:** after the fix, check the interaction cost rather than only the count. Scroll the list and measure a frame; open a menu and measure the time to paint. A page that went from 5,865 to 1,400 nodes and still stutters on scroll has a different problem, and the rule has done its job by making the DOM stop being the suspect.

### The one page we should measure first

If a lane has one session in a browser and wants the most information for it, the page to measure is the one with the largest parent, not the slowest page. On our site that is any page, because the shell is the same everywhere, and the about page is the cheapest to test because its own content is small: whatever cost shows up there is the shell's.

Three readings in one session, in this order:

1. **The count**, with the script in step 1: nodes, depth, largest parent. One minute.
2. **The frame time while scrolling the app list**, read from the performance panel. A list of 625 children that scrolls at 60 fps on a laptop is a list that will drop frames on a phone; the phone is the device to test if the lane has one.
3. **The time from a class change to the next paint**, by toggling a theme or opening a menu. This is the reading that most directly reflects the DOM's size, because a class change on an ancestor invalidates the subtree beneath it.

The three numbers together answer the question the count cannot: whether the over-budget DOM is costing the visitor anything. If it is not, the budget is still owed, because the next hundred apps will make it cost. If it is, the fix has a number attached to it before and after, which is what makes it a change rather than a preference.

### The number a lane reports

Three numbers and one identity, in one line: `nodes / 1500, depth / 32, largest parent / 60 (element)`. The identity matters as much as the counts, because the fix follows from it: a 625-child `div.shell-sheet` is a list to paginate, while 5,800 nodes spread across a page with no large parent is a page to simplify. A report that gives the three counts without the largest parent's name has given a diagnosis with no subject.
### Two ways a lane gets the count wrong

- **Counting the server's HTML.** A page that renders its list in JavaScript has a small document and a large DOM. `curl | grep -c '<'` is not a node count, and a lane reporting it is reporting the wrong document.
- **Counting before the content loads.** A count taken at `DOMContentLoaded` on a page whose list arrives after a fetch reports the shell and calls the page small. The count is taken after the content is in the DOM, which in practice means after the list is visible.

Both mistakes produce a passing number on a failing page, and both are the same class of error as 7.1's wrong-instrument failure: a true statement about something other than the thing being measured.
### The exception, written properly

A budget without an exception path is a budget that gets abandoned the first time it is inconvenient, so the exception is part of the rule rather than a concession to it. Four fields, and a fifth that is the reason the other four exist.

```
page      | number        | reason                          | expires
/en/about/| 5,865 nodes   | the shell's app list, fix pending | 2027-01-15
```

- **The page**, as a route pattern rather than a URL, so a versioned or localized copy is covered.
- **The number**, as measured rather than as "over budget", so a later reader can see whether it got worse.
- **The reason**, in one sentence that names the cause rather than the page. "It is a big page" is not a reason; "the shell's app list renders 311 rows" is.
- **The expiry**, which is the field that makes the exception a plan. An exception with no expiry is a budget that has been lowered to the current weight with extra words.
- **What is being done about it**, which may be "nothing until the next release" - an honest answer, and different from silence.

The exception is read by the same gate that reads the budget, so it prints `ok (exception, expires <date>)` rather than a bare pass. That is the difference between an exception and a waiver: an exception is visible in every run until it expires, and an expired one fails the build.

### What to say when the page passes

A passing report names the three numbers, the page, the date and the build: `DOM: 1,412 / 1500, depth 11 / 32, largest parent 21 / 60 (ul.app-grid); /en/ at 19:40, build 32404c4`. That line is the artifact. A report that says "DOM is within budget" is a claim with nothing behind it, and 7.1 would ask for the numbers.

### What to say when the page passes the count and still feels slow

Then the count is not the finding, and the honest report says so: the three numbers pass, the scroll still drops frames, so the cost is elsewhere - in the stylesheet, in the images, or in a handler. Naming the next instrument is what keeps the rule from becoming the only thing anyone measures.
### What the count does not catch

The three numbers are a proxy, and a lane should know what they miss so that a passing page is not mistaken for a fast one.

- **The work inside a node.** A page with 900 elements where one of them is a 4,000-row table in a canvas-free `<table>` is a page under budget with a slow layout. The count measures the tree, not the content.
- **The event listeners.** Ten thousand listeners on a thousand nodes is a page under budget with a memory leak. The count does not see them; the heap snapshot does.
- **The stylesheet's size.** A page with 400 elements and 40,000 CSS rules has a cheap tree and an expensive cascade. That is 5.7's territory and it is measured there.
- **The layout thrash.** A page under budget that reads `offsetHeight` inside a loop is slow for a reason no node count can show. That is 5.11's long-task budget.
- **The images inside the nodes.** A page with 300 elements and twelve 4 MB images is under budget and slow. That is 5.5's rule.

So the count answers one question well - is the tree the right size - and the answer "yes" is a floor rather than a verdict. A lane reporting a passing DOM budget says which of the other four it also measured, and if it measured none, it says that instead.
## 5. The failure it prevents

- **The failure:** a page that loads acceptably and is slow everywhere else, because its DOM is large enough that every style recalculation, every query and every interaction walks a tree that is ten times the size it needs to be.
- **The evidence:** the source's own measurement, 2,824 nodes on a home page and three metrics moving when the list was paginated: FCP -310 ms (22 per cent), Speed Index -1,060 ms (49 per cent), Estimated Input Latency -33 ms (39 per cent). Ours: `/en/about/` at 5,865 nodes and a 625-child parent, measured 24 Dec 2026.
- **What it cost:** in his case, a home page that was 22 to 49 per cent slower than it needed to be on three metrics, fixed by pagination. In ours, nothing measured yet beyond the count, and the honest statement is that we do not know what the 625-child container costs because we have not measured the interaction. That is the next measurement, and it is cheap.
- **The specific cost that is ours:** the app list. 311 apps in one container is a page that will get slower with every app added, and the growth is invisible in any single app's review because no app adds the 311.

Three shapes worth recognising:

1. **The list that renders everything.** 311 apps, 500 search results, 200 log lines. The parent grows linearly with the data and nobody notices until the data grows.
2. **The wrapper stack.** Each component adds a `div` for layout, and a page ends up 40 levels deep with 3,000 nodes for content that is a heading and a paragraph.
3. **The hidden panels.** Every tab's content rendered and hidden with CSS, so the DOM holds five screens and the visitor sees one. The fix is to render the open panel and lazy-load the rest.

## 6. When it does not apply

- **A canvas or WebGL app** - because its content is pixels and its DOM is the controls; the rule applies to the controls, not to the drawing.
- **A print stylesheet or a print view** - because the DOM is rendered once, off-screen, and the interaction cost does not exist; record the exception and keep the screen view inside the budget.
- **A page whose purpose is a long document** - because the content is the page; record the exception with the number and the reason, and apply the budget to the shell around it.
- **A virtualised list** - because the DOM holds the window rather than the data; the rule is satisfied by the mechanism and the record says which mechanism.
- **Never** is the answer for "it is only 6,000 nodes on a fast machine". The machine is not the phone, and the phone is where the list is read.
- **When the rule seems impossible** because the design requires everything visible, the substitute is grouping with collapsed sections: the content is all there, the DOM is not. A page that must show 311 items at once is a page that has not decided what it is for.

## 7. Worked example, from our own site

**Measured 24 Dec 2026, in the browser, counting every element:**

- `/en/about/`: **5,865 nodes**, depth 13, largest parent **625 children** (`div.shell-sheet`).
- `/ar/about/`: identical at 5,865 nodes, same largest parent.
- `/en/`: 1,565 nodes, largest parent 625 children.

Against the budget: the about page is **3.9 times over** the node limit and its largest parent is **10.4 times over** the children limit. The homepage is over the node budget before anything else loads, and over the children limit by the same 625.

**What the numbers say that the page does not.** The depth is fine, at 13 against a limit of 32, so this is not a wrapper stack. The problem is one container holding 625 children on a page whose subject is a paragraph of text about the site. That container is the shell's sheet, and it holds the app list, which is 311 apps rendered in full plus the shell's own chrome. The about page's content is small; the DOM is the shell's, and the shell is the same on every page.

**What a lane should have done differently.** The app list should have been paginated or virtualised when the 311 apps arrived, and the count should have been part of the card's acceptance from the beginning. Neither happened, and the result is a site whose every page carries the whole list.

**What to do the next time a page is built.** Count it, write the three numbers down, and if the largest parent is the app list, fix the list rather than the page. Pagination to 21 items would take the parent from 625 to 21 and the page from 5,865 to roughly 1,400, which is the source's fix applied to our number, and it is the same change he measured at 22 to 49 per cent on three metrics.

**The measurement that is still owed.** What the 625-child container costs in interaction: a frame time while scrolling it, and the time to open a menu on the page. That number is the one that would turn this rule from a count into a cost, and it is one script away. The status line at the top says the rule is proven by the count and not by the cost, which is the honest limit of what we have measured.

### Why the budget is per page and not per site

A site-wide average hides the page that matters. Our homepage and our about page differ by 4,300 nodes, and an average over 313 pages would report a number that describes none of them. The budget is per page because the visitor loads one page at a time, and the page they load is the one that is slow.

The consequence for reporting is that a lane reports the worst page and its number, not an average: "the worst page is `/en/about/` at 5,865 nodes" is actionable; "the site averages 1,900 nodes" is a statistic.
### When two lanes measure the same page and disagree

The site lane's numbers for our pages are the same as the ones in this file - 1,565 nodes on `/en/`, 5,865 on `/en/about/`, and 625 children under `div.shell-sheet` - and they were taken at a stated viewport and load state: 390 by 844, after `networkidle2`, on the built site. That last clause is the one to carry, because a node count is only comparable to another count taken the same way.

- **The viewport changes the count.** A responsive layout that renders a mobile menu as a separate element, or collapses a grid into a list, produces a different tree at 390 px than at 1440 px. Two lanes measuring at different widths are measuring two different pages, and neither is wrong.
- **The load state changes the count.** `domcontentloaded` catches the shell; `networkidle2` catches the list after its data arrives. Our 5,865 is a post-load number, and a count taken earlier would report a smaller page that passes a budget it does not meet.
- **The comparison to make when two numbers differ** is therefore the method, not the number: viewport, load state, whether the page was the built site or a preview, and which browser. If the four match and the numbers differ, that is a finding. If they do not match, the numbers are two measurements of two things.

So the number a lane reports carries its method in the same line: `5,865 nodes at 390x844 after networkidle2 on the built site`. A count without its method is a number that cannot be compared, which is the same failure 5.12 names for byte budgets.

### Two definitions that change what the number means

The reproduction was exact - 5,865, 1,565 and 625 all came back the same on a second run - and it also showed two things the first reading left implicit, both of which the rule now fixes.

1. **An element count is not a node count.** `getElementsByTagName('*')` gives 5,865 on `/en/about/`; the same page has **12,321 DOM nodes** once text nodes are counted, a factor of 2.1. A gate that counts nodes and a gate that counts elements disagree by that factor on this site while both being right, so the budget's 1,500 is an **element** budget and any gate that counts nodes must scale it or say which it measures.
2. **The 625-child parent belongs to the shell, not to the page.** It is `div#shell-sheet`, the app menu every page carries: the homepage has the same 625 children and 631 child nodes. So the correct statement is "the shell's sheet has 625 children on every page", not "the about page has 625" - which changes the fix from a page change to a shell change, and it is the difference between paginating one page and paginating the app list once.

A third bound: the figure was measured at 390x844 and the sheet is populated from the catalogue at load, so it should be viewport-independent, but that was not verified at other widths.

## 8. Provenance

- **Source:** PT-1, Willian Justen, 29 May 2018, read at the source on 24 Dec 2026 by the research lane. Batch record `intake/batches/03-spanish-portuguese.md`'s neighbour, decision record `intake/batch-ledger.md` (5.10). His measurement: 2,824 nodes, paginated to 21 posts, FCP -310 ms (about 22 per cent), Speed Index -1,060 ms (about 49 per cent), Estimated Input Latency -33 ms (about 39 per cent).
- **Transcript status:** not applicable; the source is a written post, read at the source. His numbers are quoted as his and have not been re-measured by us.
- **What is mine:** the three-number budget as a rule (1,500 / 32 / 60), the measurement script, the largest-parent-first method, the fix order, the exception path, the three shapes in section 5, and the worked example, which is our own measurement.
- **What is his:** the method - measure your own page, change one thing, measure again - and the numbers that show the change was worth making.
- **Where the claim was checked:** his post was read at its source on 24 Dec 2026. Our counts were taken in the browser on 24 Dec 2026 with the script in step 1 and are recorded with their URL and their largest parent's identity; they are measurements, not estimates.
- **What this file does not have:** the interaction cost of our own over-budget page. The count is measured; the cost is not, and section 7 says which is which.

## The budget line, with its method

Measured live on 24 Dec 2026 with `document.querySelectorAll('*').length`, one URL each, after load, in the browser:

| Page | Elements | Depth | Largest parent | Against the 1,500 budget |
| --- | --- | --- | --- | --- |
| `/en/` | 1,565 | 11 | 625 (`div#shell-sheet`) | **65 over** |
| `/ar/` | 1,565 | 11 | 625 | **65 over** |
| `/en/about/` | 5,865 | 13 | 625 | **3,900 over (3.9x)** |
| `/ar/about/` | 5,865 | 13 | 625 | **3,900 over (3.9x)** |

**Two findings from one budget, and they are different problems.** The homepage is 65 elements over, which is a trim; the about pages are 3.9 times the budget, and the whole of the overage sits in one container - the shell's 625-child sheet holding the app list. So the homepage needs 65 elements removed and the about pages need the app list paginated once, in the shell, which would move both pages and every other page that carries the list.

**The method sentence that must travel with any of these numbers:** `querySelectorAll('*').length`, one URL, the live document, after load. A count taken on the server's HTML, or summed across pages, is a different measurement and must not be compared with these - The generalisation this file corrects was in this rule's own status line, which read "5,865 elements ... on every page" and took one page's count for the population; the underlying artifact, `intake/browser-checks-2026-12-24.md`, already names the page beside every count. A population defined by one of its members is not a measurement of the population.


---

## Verification status: proven, and it reproduces (24 Dec 2026)

Re-run on 24 Dec 2026, on a phone viewport after `load`: 5,865 elements and depth 13 on both about pages, a 625-child parent on each, 1,565 on the homepage, identical on a second run.

Two definitions travel with those numbers or they will be quoted wrongly:

- **Element count, not node count.** 5,865 counts elements; the same pages carry 12,321 DOM nodes once text nodes are counted, a 2.1x gap. A lane reporting against this rule says which of the two it counted.
- **The 625-child parent is `div#shell-sheet`, the app menu every page carries.** It is a property of the shell, not of the about page, so removing the about page's table does not move it.

The measured set is three documents rather than four pages: `/` is a 2,408-byte redirect shim that never paints, and the apps listing **is** `/en/`.

Artifact: `verification/four-checks-2026-12-24.md`, section 4.
