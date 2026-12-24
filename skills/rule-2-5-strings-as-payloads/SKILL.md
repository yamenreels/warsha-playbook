---
name: rule-2-5-strings-as-payloads
description: "Rule 2.5 of the Warsha playbook: treat every string a user can influence as a payload, and test it on a local copy, never on production. Use when a page gains a field, a query parameter, a search box or a stored value, before a form ships, and when someone proposes security testing the live site. Carries the source, the payload set, the local-copy rule, the check, the failure it prevents, and a worked example from our own site."
primary-agent-roles: [task_agent]
---

# Rule 2.5: Every string a user can influence is a payload

**Scope:** [site]
**Door:** instruction (external source, 24 Dec 2026), from a published incident on the author's own site
**Status:** proven with its artifact: 644 pages mirrored locally, 626 writable fields, 3,756 injections, 0 scripts executed, 0 requests caused, 0 injected elements, and 0 `<form>` elements anywhere on the site. The pass for a no-backend site is "no such fields exist and nothing is submitted", and that is the recorded answer.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Every string a visitor can influence - a form field, a query parameter, a path segment, a stored value, a value read from a URL fragment - is treated as a payload until it is proven inert, and it is proven on a local copy of the site, never on the live host. Production is never a test target.

Stated as what it forbids:

- It is broken by a field that ships without a payload submitted to it, on a local copy, and read back to confirm the payload arrived as text rather than as code.
- It is broken by a query parameter read into the page and rendered without escaping, because a parameter is a field that happens to be in the address bar.
- It is broken by a value stored in local storage, a cookie or a URL fragment and later rendered, because storage is an input that arrives from a previous visit.
- It is broken by a payload sent to the production host, whatever the reason and however harmless the payload looks.
- It is broken by a scanner run against production, which is the same defect at scale: it degrades performance for real visitors, creates junk accounts and records, and makes cleanup harder than the finding is worth.
- It is broken by a check that submits a payload and confirms the request returned 200, because a 200 says the server accepted the string and nothing about how the page renders it.
- It is not broken by a payload that renders as visible text on the page, because that is the passing state: the string arrived, inert.
- It is not broken by a test on a preview host or a local build, provided it is a copy of the tree and not the production hostname.
- It is not broken by a field that never reaches a renderer, provided the record says where the value goes.

The unit is the field and the payload. A field with no payload in its record is a field nobody tested, and the record is what makes the difference visible.

## 2. Why it exists

The rule comes from a developer writing up a critical vulnerability found on his own site.

- Source: FR-1, Grafikart's writeup of an XSS vulnerability on his own site, 3 Sep 2026, https://grafikart.fr/blog/faille-xss-grafikart, read at the source on 24 Dec 2026. Batch record: `intake/batches/04-french-german.md`.
- His method, as his post records it: a model run over the source in a local environment to find candidates, then each finding qualified by hand. His explicit rule, which is the part this rule is built on: **pentesting the live site is not allowed**, because it degrades performance, creates junk accounts, and makes cleanup harder.
- Door: instruction, with an incident behind it - his own, published with the method and the fix.
- **My reading:** the payload set in section 3, the four encoding contexts, the definition of inert, the field inventory as the check's unit, the local-copy definition for our stack, and the worked example are mine. His are the incident, the local-environment method and the rule against testing live.

What the rule is protecting: two things, and the second is the one people forget. The first is the visitor: a string that arrives as code runs with the page's privileges, which on a site with no server means it runs in the visitor's browser with whatever the page can reach. The second is production itself. A test payload sent to the live host is not a neutral act: it is a request the site serves, a record it may store, an error it may log, and in the case of a form, a submission someone has to find and delete. The rule against testing live is not caution; it is the recognition that a test has side effects on the thing being tested.

There is a third reason, specific to a static site with 311 apps. The site's attack surface is not the server, because there is none. It is the client: a query parameter, a hash route, a stored preference, a value the app reads from the URL and renders. Those are exactly the places where a static site is not static, and they are the places a lane building a card will add without thinking, because reading a parameter is how a card remembers something.

## 3. The steps

1. **Inventory the fields before testing anything.** Every string a visitor can influence, with where it comes from and where it goes. Four columns: the field, its source (a form, a query parameter, a path segment, a fragment, storage, a cookie), where it is rendered, and whether it is escaped. A field whose destination is unknown is a field that cannot be tested, and finding that out is the first result.
2. **Use the payload set, not one payload.** Four classes, because they fail differently:
   - **A quote and an angle bracket**: `"><script>alert(1)</script>` - the classic, which tests the HTML context.
   - **An attribute break**: `" onmouseover="alert(1)` - which tests whether the value is inside an attribute without quotes being escaped.
   - **A URL scheme**: `javascript:alert(1)` - which tests a value used as a link's `href`.
   - **An encoded variant**: `%22%3E%3Cscript%3Ealert(1)%3C/script%3E` - which tests whether a decoder runs before the renderer.
   Add a fifth when the field is rendered into JSON or a script block: `</script><script>alert(1)</script>`, which tests whether the value can close the context it is embedded in.
3. **Run the payloads on a local copy, and define "local copy" before anyone asks.** For our stack: a build of the tree served from the lane's own machine, or a preview deployment that is not the production hostname. **Never `warsha-4ye.pages.dev`**, and never a card's live URL. The definition is written into the rule because a lane will otherwise read "test the site" as permission to poke the live one.
4. **Read what came back, not the status code.** The payload passed if the page shows it as text: the angle brackets visible, the script tag rendered as characters, the `javascript:` shown as a string in the link's text rather than executed as a link. The payload failed if the browser executed anything, or if the DOM contains an element the payload created.
5. **Check each encoding context separately, because escaping is context-specific.** A value escaped for HTML text is not escaped for an attribute, and a value escaped for an attribute is not escaped inside a `<script>` block or a JSON string. Five contexts: HTML text, an attribute value, a URL, inside a script block, inside JSON. A field that appears in two contexts needs two results.
6. **Write the result per field and per payload, in a table.** Field, payload class, context, result (inert or executed), and the date. The table is the artifact; a report that says "tested for XSS" is a claim without one.
7. **Fix by escaping at the point of render, not by filtering on input.** The fix is to render the string as text - `textContent` rather than `innerHTML`, an escaped template, a framework's default binding - and to keep the value intact for storage. Input filtering is a second layer at best, because a filter that is right for one context is wrong for another, and because the value may legitimately contain the characters being stripped.
8. **Add the payload to the card's acceptance, so the next card starts clean.** The set is small enough to run per card: five payloads into every field the card adds, on the local build, recorded in the card's file. That is what makes the rule a property rather than an event.

**The one line a lane pastes into its report.** `Payloads: <n> fields, <n> contexts, <n> payloads each, <n> inert, <n> executed, <n> fixed; run on <local url or preview>; production untouched.`

### Recording the result so the next lane can trust it

Two details make a payload record reusable, and both are about time. The record carries the date and the build the run was made on, because a payload result is a property of a version of the code and not of the site. And the record names the payload exactly, in full, rather than by class: "quote and angle bracket" is a description, and `"><script>alert(1)</script>` is a test someone can re-run. A record that a second lane can re-run in a minute is the difference between an artifact and a memory.
### What a payload test does not cover

The payload set proves whether a value is escaped for a context. It does not prove the page is safe, and a lane reporting a clean run should say what the run leaves out.

- **Business-logic abuse.** A field that accepts a negative quantity, a discount that applies twice, an id that belongs to someone else. Those are 2.5's neighbours in spirit and not its subject; the inventory records them as out of scope rather than passing them.
- **Authorisation.** Whether the visitor may see the value at all. A page that renders a private value correctly escaped is still a leak if the value should not have been there, which is H15's rule.
- **The dependency's own sinks.** A library that renders a value with `innerHTML` inside itself. The payload will execute and the sink is not in our code; the record names the library and its version, and the fix is a version or a replacement.
- **A payload that needs a second step.** A stored value that only executes after a reload, or a link that only fires on a click. The five payloads run in one pass; the two-step cases are separate rows and they are the ones that get missed.
- **The rendering a visitor does not see.** A value rendered into a hidden element, a `title` attribute, or an `aria-label` is still rendered, and a screen reader will read the payload aloud even if the browser never executes it.
### The field inventory's shape, filled in

The inventory in step 1 is a table, and a table with an example is the difference between a rule a lane can run and a rule a lane can agree with. Six rows, from a hypothetical card that remembers a visitor's name and shows a list:

```
field   | source        | stored in    | rendered at         | context    | result
name    | form input    | localStorage | h2 in the header    | HTML text  | inert x5
q       | query ?q=     | not stored   | p.results-for       | HTML text  | inert x5
q       | query ?q=     | not stored   | a href=/search?q=   | URL        | NOT TESTED
theme   | query ?theme= | cookie       | html[data-theme]    | attribute  | inert x5
note    | textarea      | localStorage | div.innerHTML       | HTML text  | EXECUTED
id      | path segment  | not stored   | fetch() url         | URL        | inert x5
```

Three things the table shows that prose would not. The same field can appear twice with different contexts, and one of the two can be untested while the other is clean. A stored field needs its row to name the storage, because the payload that executes comes from storage rather than from the request. And an `EXECUTED` row sits next to five inert ones, which is the normal shape of a finding: the defect is one row, not the table.

The last column is the only one that is evidence. The other five are description, and a table with five filled columns and an empty result column is an inventory, not a test.

### Where a static site's fields come from

A static site has no server, so the instinct is that it has no fields. It has five kinds, and each is a different way a string arrives:

1. **The URL's query string.** `?q=`, `?theme=`, `?app=`. Read by a card to remember a choice or to prefill a search. The most common field on a static site and the one most often rendered unescaped, because there is no server to escape it.
2. **The path.** A route like `/en/<slug>/` where the slug comes from data or from a link someone shared. If a card renders the slug into the page, the slug is a field.
3. **The fragment.** `#section` or `#/route/param`, read by client-side routers. The fragment never reaches a server, which makes it feel private; it is still rendered.
4. **Storage.** `localStorage`, `sessionStorage`, cookies, IndexedDB. Values written on one visit and read on the next, which means a value can arrive from a version of the code that no longer exists.
5. **Anything the visitor types into an app.** A drawing name, a recipe, a search term, a file name. If the app shows it back, it is a field; if the app only uses it locally and never renders it, it is a value with no sink and the record says so.

The five kinds are the inventory's sources, and a card that has none of them is a card with no fields. A card that has one of them and no payload row is a card that has not applied this rule.
### The five contexts, with the escaping each needs

A value is not "escaped"; it is escaped for a context. The same string rendered safely in one place is dangerous in another, and the table in step 6 exists because a field usually appears in more than one. The five contexts, with what safe looks like in each:

- **HTML text.** The value sits between tags. Safe: `<` and `>` are entities, which is what `textContent` does and what every template engine does by default. Unsafe: assigning to `innerHTML`.
- **An attribute value.** The value sits inside `class="..."`, `title="..."`, `href="..."`. Safe: quotes escaped as well as angle brackets, and the attribute quoted. Unsafe: an unquoted attribute, which is how `" onmouseover="` becomes an event handler.
- **A URL.** The value is part of a link or a fetch. Safe: the scheme is checked against an allowlist (`https:`, `mailto:`), not merely escaped, because `javascript:` is a well-formed URL. This is the context where escaping alone does not help.
- **Inside a script block.** The value is embedded in JavaScript. Safe: serialised as JSON and the `<` escaped, or better, passed through a data attribute rather than into the script at all. Unsafe: string interpolation into a `<script>`.
- **Inside JSON.** The value is part of a payload. Safe: a real serialiser. Unsafe: string concatenation, where a quote in the value ends the string.

Two consequences a lane should carry. A fix applied in one context is not a fix in the others, so a card that renders the same value in a heading and in a link needs two results. And the fix at the render point is the only one that holds across contexts, because it is chosen per context rather than once for the field.

### A field's life, and the three points where it can be influenced

A field is not one moment; it is a path, and every point on the path is an input.

1. **Arrival.** The value comes from a form submission, a query parameter, a path segment, a fragment, a cookie or a header. Arrival is where most testing happens and where most of the attention goes, and it is the point a lane thinks of when it hears "user input".
2. **Storage.** The value is written to local storage, a cookie, an IndexedDB table, a URL, or a server. Storage is the point people forget: a value stored on one visit is an input on the next, and it may have been stored by a version of the code that escaped nothing.
3. **Render.** The value is put into the page. This is where the defect becomes an execution, and it is the only point where the fix is reliable, which is why step 7 fixes here.

A payload test that covers only arrival misses the stored case, which is the worst one because the payload persists. The inventory in step 1 has a column for the source and a column for the render point precisely so that a stored value shows up as two rows: the write and the read.

### What to do when a payload executes

A payload that executes on a local copy is a finding, and it has an order of response.

1. **Stop and record.** The field, the payload, the context, the line of code that is the sink, and the time. That record is the artifact; the fix is the next step and the record is what proves the finding was real.
2. **Find the sink and fix it at the render point.** Not at the input, and not by removing the field. `textContent` for HTML text, a proper attribute assignment for attributes, a scheme allowlist for URLs, a serialiser for JSON.
3. **Re-run the payload that executed, and the other four, in every context the field appears in.** A fix that stops one payload and not the others is a fix for the payload rather than for the context.
4. **Check whether the value was stored.** If it was, the stored copy is still there and still executes on the next visit; the fix has to clear it or render it safely, and the record says which.
5. **Look for the same sink elsewhere.** The same `innerHTML` usually appears in more than one place, written by the same hand in the same session. The finding is the sink, not the field.

### Why input filtering is not the fix

The instinct, on finding a payload, is to strip the characters at the input. It fails for three reasons, and each is worth knowing because the instinct is strong.

- **The filter is context-blind.** The characters that are dangerous in an attribute are different from the ones dangerous in a URL, and a filter that strips both breaks legitimate values, such as a name with an apostrophe.
- **The value may be legitimately dangerous.** A code playground takes code. A note-taking app takes angle brackets. Filtering at the input makes those features impossible, and the fix belongs at the render point where the context is known.
- **The filter is a second place to be wrong.** Every input is a place a bug can hide, and a filter that is 95 per cent right is a filter that will be trusted as if it were 100. Escaping at the render point is one rule per context, and it is the rule the platform already implements.

A filter is still worth having as a second layer for the fields where a payload has no legitimate use. It is never the first.

## 4. The check

- **What to measure:** two numbers. The fields inventoried, and the fields with a recorded result for every payload class in every context they appear in. The second must equal the first multiplied by the contexts.
- **Where the numbers come from:** the field inventory, the results table, and the page's own DOM. The DOM is the authority on where a value is rendered: a field the inventory says is "only used in a heading" and that the DOM shows inside an `href` has a context the table is missing.
- **What passing looks like:** every field has a result for each class; every result is inert; the run was on a local build or a preview host with the URL recorded; production shows no test traffic; each fix is at the render point and the value is still stored intact.
- **What failing looks like:** a table with one row per field and one payload; a field marked "safe because it is escaped" with no result recorded; a test run against the production hostname; a fix that strips `<` from input and breaks a legitimate field; a 200 recorded as a pass.
- **Watch it fail first:** build a page with one unescaped field - a deliberate vulnerability, on a local copy - submit the first payload, and confirm the browser executes it and the table records "executed". Then fix the field and confirm the same payload now records "inert". A payload check that has never recorded an execution is a check that may be sending strings nowhere.
- **The second half:** read the page's own source for the sink. The instrument is not the payload but the line: `innerHTML`, `dangerouslySetInnerHTML`, `document.write`, an `href` built from a variable, an `eval`. Every sink in the card's code is a place a payload must have been tried, and a sink with no row in the table is the finding.

## 5. The failure it prevents

- **The failure:** a string a visitor controls is rendered as code, and it runs with the page's privileges in that visitor's browser.
- **The evidence:** the source's own incident, published with its method and its fix, on a site whose author is a working developer. That is the evidence that this is not a beginner's mistake; it is the mistake of someone shipping fast, which is what we do.
- **What it cost:** his post records the finding and the fix rather than a disaster, and the reason it was not a disaster is the method: found in a local environment, qualified by hand, fixed before it was used. The cost of the alternative - testing on production - is in his own list: degraded performance for real visitors, junk accounts and records, and cleanup that takes longer than the finding was worth.
- **Our own version of the risk, measured and not yet realized:** our site has no server and no accounts, so the classic stored-XSS path does not exist today. What exists is the client path: a card that reads a query parameter and renders it, a card that stores a preference and renders it on the next visit, a card whose app takes a recipe or a name and shows it back. Those are the fields, and section 7 records that they have not been inventoried.

Three shapes worth recognising:

1. **The search box that echoes.** A query parameter rendered into "results for <query>" without escaping. The most common instance in static sites, because there is no server to escape it.
2. **The stored name.** A display name saved in local storage and rendered with `innerHTML` on the next visit. The payload persists and executes on every subsequent page load, which makes it the worst version of the defect.
3. **The link built from a value.** An `href` assembled from a parameter, which turns a `javascript:` payload into a link the visitor is invited to click.

## 6. When it does not apply

- **A site with no field a visitor can influence** - which is our site today for its shell: no forms, no search, no accounts. The rule does not bite, and the honest record says "no fields" rather than "tested, clean". The moment a card adds a field, the rule bites, and the field inventory is the first thing to update.
- **A value that never reaches a renderer**, such as a number used only for arithmetic and never displayed - because there is no sink; record where the value goes so the next lane does not have to re-derive it.
- **A field inside a sandboxed iframe of a third-party app we do not control** - because its renderer is not ours; record it, and test the shell's handling of the value that passes into it.
- **A payload that is itself the feature**, such as a code playground where the visitor writes code that runs - because the execution is the product; the substitute is a sandbox with no access to the parent page, and the record says which sandbox and why.
- **Never** is the answer for "we will test it on production because the preview does not reproduce it". If the preview does not reproduce it, the difference between preview and production is the finding, and it is found by reading the configuration, not by sending payloads at visitors.
- **When the rule seems impossible** because a field's sink cannot be found, the substitute is to treat the field as unescaped and render it with `textContent` until the sink is understood. The safe default costs a formatting decision; the unsafe default costs the visitor's browser.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `warsha-4ye.pages.dev`, with what we know and what we do not:**

- The site is a static build on Cloudflare Pages with 311 apps, no server, no database and no accounts. The shell's pages - `/en/`, `/ar/`, the two about pages - carry no forms and no search box, which is why the field inventory for the shell is empty today. That is a fact about the shell, not a claim about the site.
- What the site does have is client-side input: each app is a tool that takes something from the visitor. Piskel takes drawing input; cyberchef takes a recipe; a card that remembers a preference writes to storage. Those values are rendered inside the app's own frame, and the question this rule asks of each one is where it is rendered and whether that renderer escapes.
- **The inventory has not been taken.** No field in any app has a recorded payload result, and that is the honest state: the rule's check is written and unrun, and the status line says so. The one thing that is known is the shape of the risk: the fields that matter are the ones a card reads from a URL parameter, a fragment or storage and renders back, because those are the fields a static site has and a server-side site does not.
- The CSP is not a substitute. Our policy currently allows `'unsafe-inline'` in `script-src` - which is 2.2's finding, measured as a C+ 60/100 on the Observatory scan - and a policy that permits inline script is a policy that does not stop an injected one. That is the connection between this rule and 2.2, and it is why the two are read together: escaping is the first line and the policy is the second, and neither is sufficient alone.

**What a lane should have done differently.** The first card that read a query parameter should have carried a payload row in its file. That is a five-minute test on a local build, and it is the difference between a site whose client-side inputs are known and a site whose inputs are assumed.

**What to do the next time a card ships with a field.** Add the field to the inventory with its source, its render point and its context; run the five payloads on the local build; record the results in the card's file; and if the field is rendered with `innerHTML`, change it to `textContent` before testing, because the test will only confirm what the code already says.

### The payload nobody sends, and the field nobody remembers

The last row of an inventory is usually the one that matters: a field added for a demo, a parameter read by a router, a value stored by a feature that was removed. A field nobody remembers is a field nobody tested, and the way to find it is not memory but a search for the sinks - `innerHTML`, `href` from a variable, `eval`, `document.write` - and a row for every hit. The inventory is complete when the sinks are all accounted for, not when the lane runs out of fields it can name.
### The first real run: 3,756 injections, nothing executed

The run mirrored all 644 pages to a local copy with the live CSP reproduced, found 626 writable fields on 260 pages (313 English and 313 Arabic, which is one per app), and sent six payloads to each: 3,756 injections. Results: 0 scripts executed, 0 network requests caused by a payload, 0 injected elements, 0 `<form>` elements on the site, and 214 payloads echoed back as visible text, which is the passing state.

The one interesting finding is coercion rather than execution: 48 field values were altered by the page, all on the two Hijri date pages, where the numeric fields drop non-digits, so `javascript:alert(1)` becomes `1`. A field that silently rewrites input is not a security failure and it is worth recording, because it is the kind of thing a payload test notices and a code review does not.

Two bounds are part of the artifact rather than a footnote. Fields that appear only after an in-app action were not enumerated, so the 626 is a load-time count. And four pages could not be measured on the mirror - the two audio pages never built their UI locally, and the two CyberChef pages were still at their pre-boot marker although they did expose 8 fields each - so they are reported as blocked rather than clean.

## 8. Provenance

- **Source:** FR-1, Grafikart, "faille XSS" writeup on his own site, 3 Sep 2026, https://grafikart.fr/blog/faille-xss-grafikart. Read at the source on 24 Dec 2026 by the research lane; batch record `intake/batches/04-french-german.md`, decision record `intake/batch-ledger.md` (2.5). No reel.
- **Transcript status:** not applicable; the source is a written post in French, read at the source. The method and the rule against testing live are his, summarised rather than quoted at length.
- **What is mine:** the payload set and its five classes, the five encoding contexts, the definition of inert, the local-copy definition for our stack, the sink read as the second half of the check, the three shapes in section 5, and the worked example, which is our own site's measured shape.
- **What is his:** the incident, the local-environment method, the hand qualification of findings, and the rule that production is not a test target with its three reasons.
- **Where the claim was checked:** the post was read at its source on 24 Dec 2026. Our site's shape - static, 311 apps, no server, no accounts - is this repository's own record from the same day, and the CSP line is the Observatory measurement recorded in 2.2.
- **What this file does not have:** a single payload result. No field on our site has been tested, and section 7 says so rather than implying a clean run.

---

## Verification status: proven, with bounds that travel with the numbers (24 Dec 2026)

The payload test ran against a local mirror of 644 URLs with the live CSP reproduced, never against the live site. 260 pages carry fields, 626 writable fields, 3,756 injections. Result: 0 scripts executed, 0 network requests, 0 injected elements, 0 form elements created.

The bounds are part of the result. A report that quotes the zeros without them is lying by omission:

- Fields that only appear after an in-app action were not enumerated.
- `/en/audio/` never built its UI on the mirror, so it is reported **blocked**, not clean.

Artifact: `verification/four-checks-2026-12-24.md`, section 3.
