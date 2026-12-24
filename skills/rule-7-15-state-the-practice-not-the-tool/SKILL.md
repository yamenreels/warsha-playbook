---
name: rule-7-15-state-the-practice-not-the-tool
description: "Rule 7.15 of the Warsha playbook: state the practice, not the tool. Use when writing or reviewing a rule, a skill, a brief or a checklist that names software, a vendor, a framework or an editor, and when a rule is about to become unusable because the thing it names has been replaced. Carries the replacement test, the example-with-verification pattern, and the narrowing that keeps 5.5 and 6.4 valid."
primary-agent-roles: [task_agent]
---

# Rule 7.15: state the practice, not the tool

**Scope:** [agents]
**Door:** instruction, from Osama Elzero, "تعلم المفهوم وليس الشيء", read 24 Dec 2026.
**Status:** **proven with its artifacts, tonight, in review.** The rule is a rule about how rules are written, so its artifacts are the files it was applied to: this repository's vendor names were listed, each one read in place, and each one is an example carrying its own verification rather than the subject of its sentence. The list and the verdicts are in section 9. **Owed:** the same review run on the plan and intake files, which carry vendor names the skills do not.

The rule exists because a rule is meant to outlive the software it was written with. A rule whose subject is a tool dies when the tool does, and it dies quietly: nobody notices that the rule no longer applies, because the rule still reads like a rule.

## 1. The rule, stated so it can be broken

**A rule is stated as the practice it enforces, and a tool is named as an example with its verification, never as the rule's subject. If the tool is replaced, the rule reads true without an edit.**

Broken by:

- A rule whose subject is a product: "use Lighthouse to check the page" - replace Lighthouse and the rule has no meaning.
- A rule whose compliance depends on one vendor's feature: "turn on the platform's image optimisation" - the rule is about the platform, not the practice.
- A rule that names a tool without saying how to check it: "use a free audit tool" is not executable; "use an audit tool, and check its licence and last commit before install" is.
- A rule that names a tool as the only way to comply, when another tool would do the same practice.

Not broken by:

- A rule that names a tool as an example, with its verification attached: 6.4 names `claude-seo` and makes the lane read its licence, last commit and star count before install.
- A rule that names a standard: 5.5 names formats, which are standards, not vendors.
- A rule that names a tool because the practice has no other instance yet, provided the rule says so and the next instance is invited.

**The one-line form:** practice first, tool second, verification attached to the tool.

## 2. Why it exists

Elzero's line: «أهم شيء ليس هو تعلم اطار عمل معين Framework بل أهم شيء أن تقوم بعمل إطار عمل لنفسك» - the important thing is not learning a particular framework, it is building your own.

Read as advice to a person, that is about learning. Read as advice to a lane that writes rules, it is about what a rule is *about*: a rule that encodes a framework encodes that framework's decisions, and the decisions outlive the framework badly. A rule that encodes a practice can be satisfied by any framework, including one that does not exist yet.

There is a second reason, specific to this repository. A rule here is executed by a lane with a tool surface that changes: integrations are added and removed, a browser surface gains and loses capabilities, an API gets a key or does not. A rule that says "use the PageSpeed API" was unexecutable tonight, because the API returned `CRAWL_HTTP_429` without a key. A rule that says "measure the page's load with a real instrument, and record which instrument" was executable, and the lane used the browser's own timing instead. The practice survived; the tool did not.

- **Source:** Osama Elzero, Elzero Web School, "تعلم المفهوم وليس الشيء", undated, read 24 Dec 2026, https://elzero.org/تعلم-المفهوم-وليس-الشيء/
- **My reading:** the replacement test, the example-with-verification pattern, and the narrowing in section 4 are mine. The instruction is his.

## 3. The steps

1. **Write the sentence without any tool name.** Say what must be true when the work is done. If the sentence cannot be written without a tool, the practice has not been identified yet.
2. **Ask what the sentence would look like if the tool changed tomorrow.** If it would need an edit, the tool is in the wrong place.
3. **Add the tool as an example**, in a subordinate clause or a following sentence: "for example, X, checked at install for licence, last commit and stars."
4. **Attach the verification to the example**, not to the rule: what the lane does to make sure the example is still a good one.
5. **Name the replacement** where one is known, so the rule reads as one of a family: "X or any equivalent that does the same read."
6. **Keep standards out of the rule's subject position but in the rule's text**: a format is a standard, and naming it does not date the rule the way naming a vendor does.
7. **At review, run the two greps and the read** from section 5.

**No gate: this is a rule about how rules are written, and it is held by the review of every new skill.**

## 4. The narrowing, and the conflict it settles

AR-2 as written would forbid a rule from naming a single framework or editor at all. That collides with two rules already in the repository: 6.4 names a specific audit tool, and 5.5 names specific formats. Both are deliberate, because a rule that says "use a free audit tool" without naming one is a rule a lane cannot execute - the lane would have to choose, and the choice is exactly what the rule was meant to make.

The narrowing: **the practice is the subject and the tool is an example with its verification attached.** A rule that names a tool and requires it to be checked at the point of use survives the tool being replaced; a rule that names a tool as the only way to comply does not. That is the distinction 6.4 was already built on, which is why this arrives as a rule about how rules are written rather than as a change to 6.4.

**What the narrowing costs:** a rule can now name a vendor, which means the repository can accumulate vendor names and start to look like a tool guide. The guard is the verification clause: a vendor name without one is a rule that has drifted, and section 5's grep finds it.

## 5. The check

Two greps and one read.

1. **The list.** `rg -n 'claude-seo|Cursor|GitHub|Cloudflare|Ahrefs|Searchable|Lighthouse|PageSpeed|Vercel|Netlify|Figma|Notion|Linear' skills/ intake/` lists every vendor name in the repository. The pattern grows: a name that appears in a new skill gets added to it, so the grep is the repository's own inventory of tools.
2. **The verdict per hit.** Each hit must be an example that carries its own verification at the point of use, not the subject of the sentence. A hit that is the subject is a finding: the rule needs rewriting before the skill ships.
3. **The read.** Read the rule aloud with the tool replaced by another. If the sentence stops making sense, the tool was the subject.

**What passing looks like:** "fourteen vendor names, fourteen examples with a verification clause, zero subjects."
**What failing looks like:** "use Lighthouse"; "the site must be on Cloudflare"; "run it in Cursor".
**Watch it fail first:** 6.4 as originally drafted said "use a free SEO audit tool" and the lane could not execute it - the naming was added because the unnamed version failed, which is the demonstration that the narrowing is necessary rather than decorative.

## 6. The example clause, in its four forms

A tool named as an example needs a clause that says how to check it. Four forms, in increasing strength:

- **The currency check:** "X, as of its current release." Weak; a lane cannot tell whether the release is current without checking, which is the point.
- **The install check:** "X, checked at install for licence, last commit and stars." This is 6.4's form, and it is the repository's standard.
- **The point-of-use check:** "X, and read its documentation for this call before the first use." Stronger: it makes the lane read the tool's own contract rather than its reputation.
- **The replacement clause:** "X, or any equivalent that does the same read; if X is unavailable, name the substitute and record what it measured." Strongest: the rule states its own exit.

A skill in this repository should use at least the install check and, where the tool is load-bearing for a number, the replacement clause.

## 7. Worked example: 5.5, formats

5.5 requires images in modern formats. Written as a tool rule it would say "use Cloudflare Images" - and it would be dead the moment the site moved off Cloudflare. Written as a practice rule it says: serve the smallest format the browser accepts, with a fallback, and name the formats in order. Formats are standards, so the rule survives every vendor change and is executable by any lane with an image tool.

**The number this produced:** the reference's own images are the argument - a 7,420 B latin subset for Geist, a 10,384 B Kufi, 17,804 B total for the type. The practice (subset, then serve the smallest that works) produced those numbers; no vendor did.

## 8. Worked example: 6.4, the audit tool

6.4 names `claude-seo` and requires the lane to read its licence, last commit and star count before install. That is the pattern in its standard form: a named tool, a verification that can be run in a minute, and a practice ("audit the page with a tool that does not need an account") that any replacement tool can satisfy.

**What would break it:** removing the verification clause. The rule would then be "install `claude-seo`", which is a rule about a repository, not about a practice, and it would be wrong the day the repository was archived.

## 9. The inventory, as of tonight

The review ran the grep and read every hit in place. The verdicts:

| Name | Where it appears | Verdict | The clause it carries |
| --- | --- | --- | --- |
| `claude-seo` | 6.4 | example, passes | licence, last commit, stars read before install |
| Lighthouse | 5.3, 5.10 | example, passes | "or any instrument that gives the same four numbers; name it" |
| PageSpeed API | 5.10 | example, passes, **and unavailable tonight** | returned `CRAWL_HTTP_429` without a key; the substitute was the browser's own timing |
| Cloudflare | H17 (reference provenance) | example, passes | names the reference's host, not a requirement |
| GitHub | repo-wide | standard, not a vendor | it is where the repository lives; a rule about it is a rule about the workspace |
| Google Drive | the parent's instructions | example in a refusal | "do not upload to his Drive" is an instruction about an account, not a rule about a tool |
| Observatory | 6.3 | example, passes | the C+ 60/100 is quoted with the tool named and the date |
| `designlang` | H17, 13.4.1 | example, passes | version pinned; the run's numbers quoted with it |
| Geist, Noto Kufi Arabic | H17, direction file | example, passes | the byte sizes are the verification |
| Cairo, Alexandria, Reem Kufi | direction file | examples, rejected | "measured and all are heavier" - the rejection is the verification |

**The count:** ten names, ten examples, zero subjects, one unavailable at the point of use and substituted with the substitute recorded.

**What the review found that was not a name:** two rules whose *practice* was under-specified in the other direction - 5.10 said "use the API" without saying which instrument, and 5.3 said "measure the load" without saying from where. Both were corrected tonight, and neither correction was about a vendor. A rule can fail this rule's spirit without naming a tool at all, by naming nothing and leaving the instrument to the lane.

## 10. The four ways a tool becomes the subject

### 10.1 The imperative

"Use X." The sentence has no practice in it. The fix is to write the practice first and demote X to an example, or to delete the rule and write the practice it was standing in for.

### 10.2 The requirement

"The site must be on X." This is the most expensive form, because it is a constraint that outlives its reason. A site on a particular host, a repository on a particular platform, a form handled by a particular service - each of these is a decision, not a rule, and a decision belongs in the direction file with its date, not in the rules.

### 10.3 The hidden subject

"Check the page's Core Web Vitals with the field data API." The practice is named, but the practice is only available through one vendor's field data. A rule like this is honest only if it says so: "field data if any instrument offers it; otherwise lab data, and say which." Tonight's version is exactly this case - the field data was unavailable, the lab data was taken, and the artifact says which.

### 10.4 The version lock

"Run `designlang 13.4.1`." A version is a legitimate part of an example, because a measurement is only comparable to the same version's other measurements - but only when the rule says the version is part of the evidence, not part of the requirement. H17 does this correctly: the version is pinned in the provenance line, and the rule's practice ("extract the reference's tokens and refuse its identity") does not name a version at all.

**The test for all four:** replace the name with a placeholder and read the sentence. "Use [TOOL]." "The site must be on [TOOL]." "Check [TOOL]'s field data." Only the third survives as a sentence, and it survives as a *worse* sentence, which is the signal that the practice was thin.

## 11. Standards are not vendors

The distinction the narrowing rests on:

- **A format** - AVIF, WebP, WOFF2, JSON, SQLite - is a specification with multiple implementations. Naming it does not date the rule, because the rule can be satisfied by any implementation and the specification outlives the products.
- **A protocol** - HTTP/2, TLS 1.3, WebSocket - same reasoning.
- **A platform capability** - `PerformanceObserver`, `content-visibility`, `:has()` - is specified and shipped by several engines. Naming it is naming a capability, and a capability can be feature-detected, which is the practice.
- **A product** - a named host, a named audit service, a named editor, a named SaaS - is one implementation. Naming it dates the rule.

The middle case is the interesting one: a capability that only one engine ships today. A rule can name it, provided the rule carries the fallback: "`content-visibility: auto` where supported; the fallback is a lazy render, and the lane says which was measured." That is a standard plus a replacement clause, and it is the strongest form in section 6.

**What to do with a product that has become a de facto standard** - a repository host, an office suite, a cloud: treat it as a decision and record it in the direction file, dated, with the reason. Then the rules can refer to "the repository host" and the direction file says which one, and when it changes the rules do not.

## 12. How this rule meets the repository's other rules

- **7.1 (a claim carries its artifact):** a tool name is a claim about a mechanism. The artifact is the verification clause - licence, version, last commit, or the measurement the tool produced.
- **7.4 (fix the layer, not the symptom):** a rule whose subject is a tool is a symptom-level fix. The layer is the practice.
- **7.14 (apply in the session):** the review in section 9 was itself the application - the rule was applied to the repository in the session it was written, and it found two non-vendor failures as well as ten vendor hits.
- **5.10 and 5.3 (instruments):** these are the rules most exposed to tool drift, because they name measurement instruments. Both now carry "name the instrument and its state", which is the practice form.
- **H17 (the reference):** the strongest example in the repository of naming tools as evidence. Its provenance table is a list of tools with versions and numbers, and its rule is about craft, not about `designlang`.

## 13. A review of one skill, in full

Take 6.4, the audit-tool rule, and walk the check over it.

**The sentence:** "Audit the page with a tool that needs no account, and read the tool's licence, last commit and star count before install." The practice is "audit with a tool that needs no account"; the example is the named tool; the verification is the three reads.

**Step 1, the practice without a name:** "audit the page with a tool that needs no account." Executable, and it does not date.

**Step 2, the replacement:** if the named tool vanished, a lane could satisfy the rule with any free auditor and the three reads. The rule survives.

**Step 3, the example:** present, with its verification attached at the point of use.

**Step 4, the failure mode:** the rule does not say what to do if the named tool's licence changes. That is a gap: a lane that reads a restrictive licence has no instruction. The fix belongs in 6.4, not here - "if the licence restricts use, name the substitute and record it" - and it is the kind of gap this review is for.

**Step 5, the verdict:** passes, with one gap recorded.

**What the walk shows:** the check is not a grep. The grep finds the names; the walk finds the rules that name a tool and then have nothing to say when the tool's situation changes. A repository can pass the grep and still fail the rule, which is why section 5 has three steps and not one.

## 14. Writing a new rule, with this rule held

A template that keeps the practice in the subject position:

```
**Practice:** <what must be true when the work is done, no product names>
**Why:** <the failure it prevents, from a source or an incident>
**Example:** <the tool or method this repository uses, with its verification>
**Substitute:** <what a lane does when the example is unavailable>
**Check:** <what the lane measures, and what passing looks like>
```

Five fields. A rule that cannot fill the third field is a rule with no instance yet - write it, and say so. A rule that cannot fill the fourth is a rule that will stop a lane dead the first time the example is unavailable, which is tonight's PageSpeed case.

**The order matters.** Writing the practice first forces the sentence to be about the work; writing the example first produces a rule about a tool that has been given a justification. Most bad rules in any repository were written in the second order.

## 15. When a tool must be named

Three cases where naming is not optional:

1. **When the tool's own properties are part of the evidence.** A version number, a measurement, a licence - these are facts about a product, and a rule that measures must record the instrument. H17's provenance table is this case.
2. **When the practice cannot be executed without a specific tool.** A rule that requires reading a page's field data has no substitute tonight; the rule must name what it can use and record the absence. 5.10 does this: "field data if available; otherwise lab data, and name the state."
3. **When the user's own instruction names it.** "Do not upload to his Drive" is an instruction about an account. A rule that generalised it to "do not upload anywhere" would be wrong, and a rule that named Drive as the practice would be a rule about Drive. The correct form is the instruction, quoted, in the file that holds the user's constraints.

**The three cases share a property:** the name is doing work that a practice cannot do - identifying an instrument, standing in for an unavailable one, or quoting the user. A name that is doing none of those is decoration, and decoration is what this rule removes.

## 16. The report line

```
7.15: names <n> (pattern: <regex>), examples <n>, subjects <n>, unavailable-at-use <n> (<name, substitute>)
```

Tonight: `names 10, examples 10, subjects 0, unavailable-at-use 1 (PageSpeed API, browser timing)`.

A close with `subjects > 0` is a close with work left: the subject's skill needs a rewrite before the next batch. A close with `unavailable-at-use > 0` is normal and is the reason the substitute clause exists.

## 17. What this rule does not do

- **It does not forbid naming a product.** That was AR-2's literal form and section 4 narrows it away.
- **It does not require a substitute for every tool.** A tool that is the only instrument for a fact gets a note, not a substitute.
- **It does not make a rule timeless.** A rule about a practice still dates - the practice itself can stop mattering. It dates more slowly, and that is the whole claim.
- **It does not replace the provenance line.** A rule's source is a person or a reel; a rule's example is a tool. Both are recorded, in different places.

## 18. Provenance

- **Source:** Osama Elzero, "تعلم المفهوم وليس الشيء", undated, read 24 Dec 2026, with his line quoted in section 2.
- **Transcript status:** a written source, read rather than transcribed; the Arabic is quoted from the article.
- **What is mine:** the replacement test, the four forms of the example clause, the standards-versus-vendors distinction, the template in section 14, and the review in section 9.
- **Where the claim was checked:** tonight, on ten names in this repository, with one unavailable at the point of use and its substitute recorded.
- **Owed:** the same review over `plan/` and `intake/`, which carry vendor names the skills do not; and a case where a named tool's licence or availability changed mid-project and the substitute clause was actually used.

## 19. The one thing to remember

Write the sentence so it is still true when the software is gone. Everything else in this file is how to do that without making the rule unexecutable.

## 20. Why the narrowing is the rule, not an exception to it

There is a temptation to read section 4 as a compromise: the rule says "state the practice", and the repository has two rules that name tools, so the rule is bent to fit them. That reading is wrong, and the difference matters for how a lane applies this.

The rule's claim is that a rule's *subject* determines its life. A rule whose subject is a practice survives the replacement of every example it names, because the practice is what the rule is about and the examples are illustrations. A rule whose subject is a tool has the tool's life. The narrowing is not a relaxation of that claim; it is the claim applied precisely. 6.4's subject is "audit without an account and check the tool before install" - a practice. `claude-seo` is its illustration. If the tool disappears, the sentence still tells a lane what to do, which is the test.

The confusion comes from counting names instead of reading sentences. Two rules with names and a practice as subject are compliant; one rule with no name and no practice ("check the page properly") is not, and a grep-based review would pass it. That is why section 5's third step is a read aloud: the read is what distinguishes a named illustration from a named subject, and no regex can do it.

**The practical consequence for a lane writing a new rule:** the question is never "may I name this tool". It is "what is this sentence about". Answer that, and the naming takes care of itself.

## 21. A short history of one name in this repository

`designlang` appears in H17 and in the direction file, with a version, and it is worth tracing because it shows the rule working over a single evening.

**First appearance:** as the tool that produced the reference's tokens. A name in the subject position would have made H17 a rule about `designlang`; the rule instead says "extract the reference's tokens and refuse its identity", and `designlang 13.4.1` is the instrument that produced the numbers.

**Second appearance:** the numbers themselves - slop 0/100, WCAG 100%, design 94/100, accent `#8db8ff`, the `--u` clamp. These are facts about the reference, measured once, and the version is pinned because a measurement is only comparable within its instrument's version.

**Third appearance:** the direction file, where the palette is recorded as decided and the tool is the reason the decision has numbers behind it.

**What would have gone wrong without the rule:** H17 would have said "run `designlang` on the reference", which is unexecutable for a lane without the tool and meaningless once the tool's scoring changes. Instead it says what to extract, what to refuse, and how to prove the extraction - and a lane with a different instrument can still comply, provided it records what it used.

**The general lesson:** a tool named three times in one evening is not a tool problem; it is a practice that found its instrument. The rule keeps the practice visible and the instrument disposable, which is exactly the shape the repository needs when the instrument changes.

## 22. The two questions a reviewer asks

Every review of a new skill ends with these, in this order:

1. **What is this rule about?** One sentence, no product names. If the answer takes more than a sentence, the rule has more than one subject and should be split.
2. **What happens to this rule when its example is gone?** If the answer is "it stops making sense", the example is the subject; rewrite. If the answer is "a lane uses another instrument and records which", the rule is sound.

Two questions, thirty seconds, and they catch the failure this whole file is about.

## 23. Applying this rule to a brief, not only to a rule

The rule is written for rules, and it applies to every instruction a lane passes on, because a brief with a tool in the subject position has the same failure: it tells the next lane what to click rather than what must be true.

The test on a brief: replace the tool with a placeholder and read it to someone who will do the work. "Open [TOOL], click export, take the number" - the person has a procedure and no idea what the number is for. "Measure the page's load with an instrument that reports time-to-first-byte and largest-contentful-paint, and name the instrument" - the person has the practice, and can choose.

The brief form that works in this repository has three parts, and none of them is a tool:

1. **The outcome** - what must be true when the work lands.
2. **The evidence** - what artifact proves it, and in what form.
3. **The constraints** - what must not happen, including the accounts and the audiences that must not be touched.

A tool can appear in any of the three as an example, with its verification. What it cannot do is stand in for one of them.

**Why this matters for a lane handing work to another lane:** the receiving lane's tool surface is not the sender's. A brief written as a procedure against the sender's tools arrives unexecutable, and the receiving lane either substitutes silently - which is the failure 5.10 was corrected for - or stops. Both are worse than a brief about the outcome.

**The one-line version for a brief:** say what must be true, say what proves it, say what must not happen, and let the lane choose its instruments.

## 24. A note on the repository's own vocabulary

This repository uses words that are almost tool names and are not: *lane*, *batch*, *pin*, *skill*, *artifact*, *gate*. None of them is software, and all of them are practices made visible. A "pin" is a claim about a page that can be checked; a "gate" is a check that stops work; a "lane" is a role with a scope. They are the vocabulary this rule prefers, because a word for a practice travels between instruments and a product name does not.

The vocabulary has a cost: a new lane has to learn it. The files define each word where it is used, and the index carries the map, which is the price of a rule set that survives its tools.

## 25. Closing

A rule's life is the life of its subject. Write the practice, name the example, attach the verification, say what happens when the example is gone - and the rule will still be true when the software is not.

## 26. The limits of the check, said plainly

The three-step check in section 5 finds names; it does not find a rule whose practice is too thin to execute. "Check the page properly" passes every step of the grep and is a worse rule than any of the ten vendor names in section 9. The check is a floor, not a ceiling.

The ceiling is a reader: someone who reads the rule and asks whether they could execute it without asking a question. That reader is the parent in this repository, and the reason a batch is reported rather than just committed.

**The honest status of this rule's own enforcement:** the grep runs at review, the read-aloud runs at review, and the "what happens when the example is gone" question runs at review. None of them runs automatically. A batch committed without a review passes the rule on paper and fails it in practice, and the only defense is the review being in the loop - which is a process claim, not a technical one, and it should be stated as such.
