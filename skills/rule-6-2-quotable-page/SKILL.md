---
name: rule-6-2-quotable-page
description: "Rule 6.2 of the Warsha playbook: write the page so an answer engine can quote it. Use when writing or reviewing the copy of a page that should be found, when a lane reports that a page is 'optimised', and when someone proposes FAQ blocks or keyword pages. Carries the self-contained-sentence test, the quotable shapes, the delete-the-page test, and what our own copy already does right."
primary-agent-roles: [task_agent]
---

# Rule 6.2: write the page so an answer engine can quote it

**Scope:** [site]
**Door:** instruction, from reel `DhAqYb8DCu7` (16 Dec 2026, @misarahamed.webdeveloper), read 24 Dec 2026; the source-of-truth half of the same reel's three tests, written out as a rule about the writing rather than about the crawling.
**Status:** **proven for the source-of-truth half, owed for the quotability half.** The text is in the HTML: 644 pages fetched as raw HTML, 34.1 MB, the hero line and all 63 card links present in the bytes of `/en/`. Not proven: that a passage of ours has ever been quoted by an answer engine, which needs the ask-the-question test in section 4 and has not been run. Artifact: `intake/browser-checks-2026-12-24.md`.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**Every page carries, in its HTML, sentences that still make sense when lifted out of it.** Concretely: the page's subject is stated in one sentence that names the thing and the outcome; each claim carries its number with its unit and its date; each passage makes sense with the rest of the page deleted; and the words a person would search for are the words on the page, not synonyms invented for a crawler.

The rule as a list of what it forbids:

- It is **broken** by a page whose only statement of what it does is a slogan ("Do more, faster").
- It is **broken** by a pronoun whose referent is the previous paragraph ("It works on any device" - what does?), because the quoted sentence arrives without the paragraph.
- It is **broken** by a number without its unit or its date ("2.5", "fast", "up to 40%"), because a quote with a bare number is worse than no quote.
- It is **broken** by a page whose text is only in the JavaScript, so the HTML carries an empty root element.
- It is **broken** by keyword stuffing, synonym walls, and a generated FAQ whose questions nobody asked, because the answer engine summarises and the stuffed page contributes nothing to summarise.
- It is **not broken** by short sentences, plain words, or a page that repeats its subject in the first line of each section - repetition of the subject is what makes passages liftable.
- It is **not broken** by a page that is also beautiful. Quotability is a property of the sentences, not of the design; 14.6 and 14.7 own the look.

The one-line form: **subject sentence <quote>, numbers with units and dates <count>, passages that stand alone <yes|no>, text in HTML <yes|no>**.

## 2. Why it exists

An answer engine does not read a page the way a person does. It finds a passage, checks whether the passage answers the question, and quotes it or paraphrases it. If the passage needs the page around it to make sense, it is not quoted; if the passage says something a person would repeat, it is.

That changes what "good copy" means in one specific way: a sentence now has to survive being alone. Marketing copy is written to be read in order, with a setup and a payoff, and the payoff sentence usually depends on the setup. A quotable page inverts that: each section's first sentence is the whole claim, and the rest of the section is support.

- Reel: `DhAqYb8DCu7`, 16 Dec 2026, @misarahamed.webdeveloper. The reel's third test is that the first visible line says who you are, what you do and where; this rule takes the same demand and applies it to every passage on the page.
- Door: instruction. 6.1 was already a line in the index; the reel gave the writing half a check.
- **My reading:** the delete-the-page test, the quotable shapes in section 9, and the assessment of our own card copy are mine. The demand - visible text in the HTML, the page says what it is - is his.

Why it is a rule and not a style note: Warsha's 311 apps each answer a question someone types ("shrink a photo without uploading", "add blank pages to a PDF"). Each of those pages either carries the sentence that answers it or does not, and the difference is checkable in a minute.

## 3. The steps

1. **Write the subject sentence first.** One sentence, of the form "X does Y, so Z", naming the thing and the outcome: "The photo compressor shrinks a JPEG at the size it already has, so the file fits where you are sending it." No pronouns whose referent is outside the sentence.
2. **Put the number in the sentence, with its unit and its date.** "Runs in the browser, nothing uploaded" is a fact; "2.5 s" needs "largest contentful paint, field p75, 24 Dec 2026". A number without a unit is a fragment; a number without a date is a claim about an unknown time.
3. **Run the delete-the-page test on every passage.** Read the first sentence of each section on its own. If it does not say what the section says, rewrite the first sentence so it does, and let the rest support it.
4. **Keep the searched words on the page.** If a person would type "shrink a photo", the page says "shrink a photo". A page that says "optimise your imagery" and hopes the crawler infers the rest is a page written for a thesaurus.
5. **Check the bytes.** Fetch the page with no JavaScript and confirm the sentences are there (6.1's step 3). This is the only mechanical part and it is not optional.
6. **Use the shapes that quote well, in this order of value:** a definitional first sentence; a list of steps with numbers; a table with a header row; a short Q&A where the question is one a person actually asked. Avoid a FAQ that was generated to fill a section - if the questions were not asked, the answers are not quoted.
7. **Ask the question.** Put the question a person would ask into an assistant that can search and see whether the answer quotes our page, paraphrases it, or cites someone else. Record the question, the answer's source and the date. This is the only test of the outcome.
8. **Record the answers**, per page, in the lane's report.

**No gate: this rule is held by the check in section 4 and by review.** A build can check that the text is in the HTML (step 5); it cannot check that a sentence stands alone. The nearest thing to an automated gate is a word-count and a pronoun check, and it would pass a page that says nothing.

## 4. The check

- **What to measure:** the subject sentence, the numbers with units and dates, whether each passage survives deletion of the page, whether the text is in the bytes, and - the outcome test - whether an answer engine quotes the page when asked the question it is meant to answer.
- **Where the number comes from:** a plain HTTP fetch of the page for the bytes; a person or a model for the delete-the-page test; an assistant that can search for the outcome test.
- **What passing looks like:** the first sentence of each section states the section's claim; every number has a unit and a date; the page's own words are in the HTML; the question asked in an assistant returns an answer that uses our sentence.
- **What failing looks like:** a first sentence that begins "In today's fast-paced world"; a section whose first sentence is "Here's how"; a number with no unit; a body that is one root element in the raw HTML; a question that returns an answer citing a competitor for something our page does better.
- **Watch it fail first:** the outcome test has not been run, so this rule is owed on its most important half. What has been run is the bytes test, which passes, and the reading of our own card copy, which mostly passes - and section 7 records the one place the copy does not, so the check has produced a finding rather than a clean sheet.

**The report line a lane pastes:**

```
6.2: subject sentence <quote>; numbers with units+dates <n>; delete-the-page <pass|n failures>;
text in HTML <yes|no>; asked "<question>" -> <cited us|paraphrased|someone else|not run>, <date>
```

## 5. The failure it prevents

- **The failure:** the page is found and not used. A crawler indexes it, an answer engine reads it, finds nothing quotable, and answers from a page that says the same thing less well.
- **The evidence:** our own card copy is the positive case - 63 cards on `/en/`, each a single sentence of the form "verb + object + outcome" ("Add empty pages to a PDF, at the end or before any page you name") - and it is in the bytes. The negative case is the hero's second line, a list of four tasks with no subject, which is quotable only as a list of features.
- **What it cost:** nothing measured, because the outcome test has not been run. What it would cost is the whole point of 311 tools: each one is a question with an answer, and a tool whose page does not answer its question is a tool nobody finds.

## 6. When it does not apply

- **An error page, a 404, a redirect stub** - because nobody asks a question of it; it needs one plain sentence and a link home.
- **A tool surface behind an interaction** - the editor itself - because the page around it carries the sentences; the canvas does not need to be quotable.
- **A legal page** - because the sentences are fixed by law and quoting them out of context would be wrong; the page still needs a one-line summary at the top saying what it is.
- **A page whose subject is a single image** - because the alt text and the caption carry the sentence; 5.5 owns the alt, this rule owns the caption.
- **Never** is the answer for a marketing page or an app page we want found. If a lane cannot write the subject sentence, it does not yet know what the page is for, and that is the finding.

## 7. Worked example, from our own site

**Read on 24 Dec 2026 from `https://warsha-4ye.pages.dev/en/`**, both as served HTML and as the rendered page.

**What our copy already does right, and it is most of it:** every card is one self-contained sentence with a verb, an object and an outcome.

- "Add empty pages to a PDF, at the end or before any page you name."
- "Work out a file's SHA-256, and check it against the one you were given."
- "Cut a big file into parts that fit, and put them back together byte for byte."

Those three survive deletion of the page. A person could repeat any of them, and a model quoting one would be right. Across the 63 cards the shape holds, which is a real quality and worth naming: the card copy is written for a reader, not for a keyword tool.

**Where it fails:** the hero's second line, "Shrink a photo, read a PDF, write an invoice, cut a clip. Everything you do here stays on your device." The first sentence is four imperatives with no subject and no object of the action's result; the second is the sentence that actually distinguishes us and it arrives after the list. Reordered, the same content becomes quotable: "Warsha's tools run in your browser, so your files stay on your device. Shrink a photo, read a PDF, write an invoice or cut a clip." That is the same page, one sentence moved, and it answers "where do my files go" in the first clause.

**The numbers, as they stand:** the page carries "311 apps" in the copy and "All 26 in this group" / "All 40 in this group" / "All 7 in this group" as group counts, each with its unit and its context. What it does not carry is any date anywhere, and a page with no date gives an answer engine no way to judge freshness. That is the cheapest missing thing on the page: one "as of" line, updated when the app count changes.

**Text in the HTML: pass.** 644 pages were fetched with no JavaScript, 34.1 MB of HTML, and the hero line and the 63 card links are in the bytes.

## 9. The shapes that quote, and the shapes that do not

Five shapes carry almost all the value, and each is a decision about the first sentence of a block rather than about the whole page.

**The definitional sentence.** "A SHA-256 fingerprint is a fixed-length code computed from a file's bytes; two files with the same fingerprint are almost certainly the same file." One sentence, no pronouns, complete on its own. It is the highest-value sentence on any tool page because it answers "what is this" without the reader knowing anything.

**The step list with numbers.** "1. Choose the file. 2. Set the size. 3. Download the result." A list of steps is quoted as a list, and the numbers keep the order. A paragraph that describes the same three steps is quoted as a fragment, if at all.

**The table with a header row.** Comparisons, limits, formats, sizes. A table survives extraction better than any other shape because the header row travels with the cells; a comparison written as prose arrives as a run-on sentence with the columns gone.

**The short Q&A where the question was asked.** "Does the file leave my device? No: the compression runs in the browser and the file is never uploaded." The value is that the question is the one a person typed. A generated FAQ - "What are the benefits of using a photo compressor?" - answers a question nobody asked and is quoted by nobody.

**The number with its unit, its source and its date.** "LCP 2.9 s at the 75th percentile, field data, 24 Dec 2026." This is the shape that makes a page citable for a fact rather than for a claim, and it is the one our pages are missing entirely: there is no date anywhere on the homepage.

The shapes that do not quote, and why:

- **The slogan.** "Do more with less." No subject, no object, nothing to check.
- **The pronoun chain.** "It does it in one click, and it stays on your device." Three sentences later the reader knows what "it" is; the quote does not.
- **The hedge.** "Our tool can help you potentially reduce file sizes by up to around 40%." A model quoting this produces a sentence that commits to nothing, so it quotes the competitor who committed.
- **The feature list without verbs.** "Fast. Secure. Free. Private." Four adjectives, no claims.
- **The wall.** Two hundred words in one paragraph with five claims in it. The extraction takes a sentence from the middle and it arrives without its subject.

## 10. The anti-patterns that are sold as GEO

Three things are recommended to sites in the name of being quoted by models, and all three make a page worse:

**The generated FAQ block.** Twenty questions with 40-word answers, written by a tool, appended to every page. It adds pages of text that answer questions nobody asked, dilutes the page's own subject, and gives an answer engine twenty mediocre passages to choose from instead of one good one. The rule's alternative is one Q&A, where the question came from a real search or a real message.

**The keyword page.** A page per phrasing - "shrink photo", "compress image", "reduce jpeg size" - each with 300 words. Four near-identical pages compete with each other, the answer engine picks one, and the site has spent four times the effort for the same single result.

**The structured-data carpet.** Markup for every schema type the tool offers, applied whether or not the page has the content the schema describes. Structured data is a claim about the page; a claim the page does not support is worse than silence, because it is a machine-readable statement that is false. The rule for it: add structured data only for what the page visibly contains, and add it after the sentences, never instead of them.

**What to do instead, in one line:** write the three sentences a person would want quoted, put them in the first paragraph of the page, and check they are in the bytes.

## 11. The objections a lane will raise

**"Our copy is marketing copy, it is not meant to be quoted."** Then it is not meant to be found. The two are the same job now: the sentence a person would repeat is the sentence an answer engine quotes, and a page that has none is a page that gets summarised from somewhere else.

**"We already have a meta description."** A meta description is a suggestion to a search result; the quotable sentence is in the body. A page whose body says nothing and whose description says everything is a page that is quoted only by its own snippet.

**"The design has no room for a paragraph."** Then the paragraph goes in the page and the design is the thing that changes, or the paragraph goes in the HTML and is visually hidden for a reader who does not need it - but hiding text for a crawler is cloaking when the hidden text is not the page's own content, so the honest answer is that the design has to carry one sentence. Our own page has room: the hero paragraph is there and it is one reordering away from being quotable.

**"Numbers with dates go stale."** Then the date is the point: a page with a dated number can be trusted for its date, and a page with an undated number cannot be trusted at all. The maintenance cost is one line per quarter.

**"This is the same as 6.1."** 6.1 asks whether the page can be read at all; this rule asks whether what it says survives being lifted. A page can pass 6.1 and fail this one, and ours does in exactly one place: the hero's first sentence.

**"A model will paraphrase anyway."** Sometimes. A paraphrase of a clear sentence is clear; a paraphrase of a slogan is a guess, and the guess is usually the competitor's clearer claim.

## 12. The two languages, written separately

Warsha ships Arabic and English, and quotability does not translate mechanically. Three rules for a lane writing both:

- **Write the Arabic sentence, do not translate the English one.** A sentence translated word for word keeps the English clause order and reads as a translation; the Arabic sentence that says the same thing has its own order, and the quotable version is the one a person would repeat in Arabic.
- **Keep the number and the unit in both.** "2.5 ثانية" and "2.5 s" are the same claim; a page that drops the unit in one language drops the claim.
- **The Arabic page's first sentence has not been read by this rule.** The measurement in section 7 is English only, and the Arabic hero may or may not carry the same claim in the same place. It is owed, and a lane reporting against 6.2 names which side it read.

The test is the same in both: delete the page around the sentence and read it aloud. If it needs the page, it is not quotable, in either language.

## 13. The app page, in the shape this rule asks for

Our 311 app pages are the pages that matter, and the shape is the same for every one of them. A lane writing or fixing an app page produces, in this order:

1. **One sentence** saying what the tool does and what the result is, with no pronouns pointing outside it.
2. **One sentence** saying where it runs and therefore what happens to the file - the sentence that answers the question people actually have about a browser tool.
3. **The steps**, numbered, three to six of them.
4. **One table or list** of the limits that matter: formats accepted, maximum size, what the output is.
5. **One Q&A** whose question came from a real search or a real message, with a two-sentence answer.
6. **One date**, on whatever number the page states, so the page can be trusted for its freshness.

Six blocks, maybe 200 words, and the page becomes quotable for everything it actually does. Nothing on that list requires new design, and all of it is in the HTML.

**What the page must not gain:** a generated FAQ, a keyword paragraph, a "why choose us" section, or a schema block for a feature it does not have. Each of those is on the list in section 10, and each is the thing a lane adds when it is trying to look optimised rather than be quotable.

## 14. The outcome test, run properly

The only test of this rule's real claim is an answer that quotes us, and it has a protocol so that two runs can be compared:

1. **Pick five questions** that our apps answer: one per group, phrased as a person would type them, in the language of the page being tested.
2. **Ask each one** of an assistant that can search, in a fresh conversation, and record the exact question, the date, and the sources the answer used.
3. **Classify the result:** cited us (a link and a sentence that matches ours), paraphrased us (our claim without the link), cited someone else, or no source.
4. **Report the five results as five lines**, not as a score. A score hides which question failed and why.
5. **Repeat after the copy changes**, with the same five questions, and compare line by line. The comparison is the artifact.

**What the test cannot prove:** that a change caused a citation, because the answer engine's index and behaviour change independently of us. That is why the report is five lines and not a percentage, and why the date is part of every line.

## 15. The hero, rewritten as a worked example

The rule's one finding on our own site is the hero, so it is worth showing the whole rewrite rather than describing it.

**As it stands**, in the order a reader meets it:

> Warsha — Small apps that run inside your browser.
> Apps that run on your device
> Shrink a photo, read a PDF, write an invoice, cut a clip. Everything you do here stays on your device.
> Install any app and it keeps working offline, with one tap.
> Each app here started as an open-source project. We took it, changed it and improved it.

**What each line does, and what it does not:**

- The wordmark names us and says nothing. That is its job, and it is the reason the first visible line fails 6.1's third test - not because the wordmark is wrong, but because it is first.
- The `h1` names the category ("small apps") and the place ("on your device"). It is the best sentence on the page and it is third.
- The first paragraph is four imperatives and then the sentence that matters. "Everything you do here stays on your device" is the claim a person would repeat, and it is the fifth clause of the block.
- The second paragraph is a benefit with a condition ("keeps working offline") that is stronger than the hero and buried.
- The third paragraph is provenance, which is a trust signal for a specific kind of visitor and belongs lower on the page.

**The rewrite, same content, ordered so each line survives alone:**

> Apps that run on your device
> Warsha's tools run in your browser, so your files never leave your device. Shrink a photo, read a PDF, write an invoice or cut a clip.
> Install any app and it keeps working offline, with one tap.
> Each app started as an open-source project. We took it, changed it and improved it.

Three changes, none of them cosmetic:

1. **The claim comes first**, in a sentence with a subject, a verb and an outcome. It answers "where do my files go" in the first eight words.
2. **The four tasks become one sentence** with "or" instead of a full stop, so the list is one clause rather than four fragments.
3. **The provenance line changes from "Each app here started" to "Each app started"**, which removes a pronoun that pointed at the page rather than at the thing.

**Why this is worth doing even though the page passes 6.1:** 6.1 asks whether a reader can find out what we do; the answer is yes, by the third line. This rule asks whether a model can lift the answer. Today it can lift "Apps that run on your device", which is a category, and it has to reconstruct the claim from a clause in the middle of a paragraph. After the rewrite it lifts a sentence that says what we do, where it runs, and what that means for the file.

**The honest limit of this example:** nobody has asked an assistant about Warsha before and after, so the claim that the rewrite improves citations is untested. What is tested is the shape: the sentence is self-contained, it is in the bytes, and it names the thing. The outcome test in section 14 is what would settle the rest.

## 16. The review checklist a lane runs before saying done

Eight lines, each a yes or a no, and a no is a finding rather than a failure of the lane:

1. Does the first paragraph contain a sentence that says what the page does, with no pronoun pointing outside it?
2. Does that sentence name the outcome rather than the mechanism ("fits where you are sending it", not "uses a quantisation table")?
3. Does every number on the page carry its unit?
4. Does at least one number carry a date, and is the date within the last quarter?
5. Does each section's first sentence state the section's claim?
6. Is the text in the HTML, checked with no JavaScript?
7. Is there any block on the page that exists only to be crawled - a generated FAQ, a keyword paragraph, a schema for a feature that is not there?
8. Has the question this page answers been asked of an assistant, with the result and the date recorded?

Lines 1 to 7 are a lane's own work and take twenty minutes. Line 8 needs the assistant and is the one that measures the outcome; a lane that runs only lines 1 to 7 has done the writing and not the test, and says so in its report rather than implying the page is now cited.

## 17. Provenance

- **Reel:** `DhAqYb8DCu7`, 16 Dec 2026, @misarahamed.webdeveloper, watched by the harvest lane with audio transcription and frames; the source-of-truth test (visible text in the HTML) is its item 4.
- **Transcript status:** machine transcript checked against on-screen text; the three tests were read off the reel's list.
- **What is mine:** the delete-the-page test, the quotable shapes, the number-with-unit-and-date rule, the check and the report line, and the reading of our own hero and card copy on 24 Dec 2026. The demand is his.
- **Where the claim was checked:** the 644-page raw-HTML mirror in `intake/browser-checks-2026-12-24.md`, and the served page read on the same day.
- **Owed:** the outcome test - one question, one assistant, one date - for the apps whose pages are the point; the Arabic copy's own delete-the-page pass; and the "as of" date line, which is a change to the site and belongs to whoever owns the copy.

**One more line for the report, because it is the one that keeps this rule honest:** if the page has never been asked the question it answers, the report says "outcome test not run" rather than leaving a reader to assume the writing was enough. The writing is the precondition; the test is the evidence.

**And the line that makes the whole rule worth its length:** the sentences a model quotes are the sentences a person repeats, so writing for the model is not a second kind of writing - it is the plain kind, done carefully, with the claim in the first clause and the number carrying its unit and its date. Everything else in this file is that sentence applied to one page at a time, and the 311 app pages are the 311 places it has to be applied.

A lane that applies it to one page and records the eight lines has done the work this rule asks for, and the record is the only thing that tells the next lane the page was reviewed rather than assumed.

The floor for this file is length, and the reason is in the template: a rule that stops at the statement of the rule can be agreed with and not executed.

That sentence is the reason the file is long: the rule is one line, and executing it is the rest.
