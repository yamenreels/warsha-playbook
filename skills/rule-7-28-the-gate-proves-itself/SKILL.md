---
name: rule-7-28-the-gate-proves-itself
description: "Rule 7.28 of the Warsha playbook: a gate is only evidence if it can be shown to fail on a broken input and pass on a good one, and where both directions cannot be shown the gate is unproven rather than green. Use when a gate is written, trusted, quoted in a ledger, patched, or used to call a card broken, and when a red or a green is about to be written down as a fact. Carries the four shapes of a gate that lies, the two runs that make one gate evidence, and the door lane's own numbers from 25 Dec 2026."
primary-agent-roles: [task_agent]
---

# Rule 7.28: the gate proves itself

**Scope:** [both]
**Door:** incident - the door lane, 25 Dec 2026: 101 gates repaired across 11 shapes, 15 gates measuring a property they did not have, one gate quarantined for never reaching a case, and one gate that reported on nothing at all. Confirmed by instruction the same hour: the gate tree was frozen at commit `3190b0e4`, a new gate defect goes into the lane record and waits unless it is a false red blocking a lane, and the general form was written into that record.
**Status:** **proven for one family, instruction for the rest.** The clipping family (15 gates) is proved both ways in one session: the old measure fires on a correctly drawn label, the range measure passes the same label, and both fire once a real clip is injected. The root, the parse and the slice carry their failure lines and their repairs, but not each a pass-after-injection pair, so the requirement in section 4 that every gate carry both directions is instruction until the lane's ledger shows it. Section 7 says which is which rather than averaging them into "proven". The serial rule for browser gates (section 10) is his instruction from the same day, with the lane's three contention cases behind it. **Grown again on 26 Dec 2026:** the seven ways a proof lies and the day's further taxonomy entries (section 17), the ink-bounds test in both axes with its ancestor half, the state-changed guard on the second direction, and the instrument-hash line with the kit's own self-test. Each carries its commit or its block time from the door's `.release-state.md` or the notes lane's `STATE.md`. The taxonomy is instruction until a lane runs a green through the full list and reports against it.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A gate is only evidence if it can be shown to fail on a broken input and pass on a good one.** Both runs, on the same bytes, in the same session, with the failure line and the pass line in the record. Where both directions cannot be shown, the gate is **unproven**, and unproven is a third status: it is neither a red nor a green, it may never be written down as green, and it may never be read as a defect in the thing it was pointed at.

The rule as a list of what it forbids:

- It is **broken** by a green with no red pair beside it. A gate that has only ever passed has not been shown to be able to fail, and a gate that cannot fail is a description of the code rather than a check on it.
- It is **broken** by a green that has only ever been seen on a good input, when the gate has never been run on the defect it names. The mirror failure is worse: a check that fires on correct output gets silenced by whoever is tired of it, and then it protects nothing.
- It is **broken** by a red written down as a card defect when the gate never reached its first case: a slice that timed out, a guard that threw, an instrument that was missing, a navigation that never settled. Those produce a verdict without judging anything, and the verdict is unproven, not a defect.
- It is **broken** by a tree found by counting directories up from a file's own location, because that count is right in one layout and wrong in the other, and it silently takes the tree from one directory and the card from another.
- It is **broken** by source read by counting brackets, because a count over text miscounts inside strings, template literals, comments and regex literals, and swallows whatever declaration follows the miscount.
- It is **broken** by a measure that is a number named for a property it does not have: `scrollWidth > clientWidth` is a measure of unshrunk content, not of clipping, and on a flex control it reports content that is drawn whole.
- It is **broken** by a gate whose bytes changed since its last green and whose rows stayed green. A gate is an instrument, and an instrument that has been edited has not been calibrated; the rows it earned before the edit belong to the bytes before the edit.
- It is **broken** by a suite that runs the gates which drive a browser alongside the walk or alongside each other, because the contention produces a failure that is indistinguishable from a card defect: the same bytes pass standalone minutes later, and the red has already been written down.
- It is **not broken** by an unproven gate that says so and names what would prove it, because that is the status the rule exists to make writable.
- It is **not broken** by a gate that is slow, narrow, or quarantined, provided the reason it cannot run is recorded and the quarantine is not used for a gate that found something.
- It is **not broken** by a red that is real and expensive to fix, because the rule governs the gate's credibility, not the card's quality.

The one-line form: **gate `<name>`, root `<by marker|by count>`, source `<parsed|counted>`, measure `<the property, named>`, red `<the failure line>`, green `<the pass line>`, bytes `<sha>`, status `<green|red|unproven|not-run>`**.

The unit is the gate and the run. A gate that has one green and no red is at zero evidence, not at half; a gate that has a red on a broken input and a green on the same input restored is at one.

## 2. Why it exists

A gate is the only thing in this repository that can call a card broken without a person looking at it, which means the gate's own credibility is the whole of its value. When the gate is wrong in the permissive direction the card ships; when it is wrong in the strict direction the card gets patched for a defect it does not have, and the next lane stops believing the red. Both are the same failure wearing different clothes: a verdict was produced, and nobody asked whether the instrument could produce the other verdict.

The door lane found all four shapes in one day, which is the argument for stating the rule rather than fixing the cases. Counting directories up produced 101 wrong gates across 11 shapes in a single afternoon, because a bundle written to run inside a lane was then run from `bin/` at the tree root: the root was three levels up in one place and two in the other, so the gates looked in the wrong directory and reported on whatever they found there. Counting brackets produced a checker that read "no root" over a clean climb, because a bracket inside a regex literal closed a block that was never open and swallowed the declaration after it. `scrollWidth` produced a clipping verdict on a label that was drawn whole, because the number measured unshrunk content on a flex control. And a slice that timed out before its first case produced a verdict that cost a slice and proved nothing about the card.

What the rule protects is not the card. It is the ledger. A ledger row is a claim that a named instrument judged a named thing at a named commit, and the moment one row is green without a red pair, every other green in the file becomes a sentence someone wrote rather than a measurement someone ran. The lane's own accounting shows how fast that happens: patching a gate invalidates the rows that pin its bytes, and the row count went 25 to 14 to 19 in one evening as gates were edited and re-walked. A lane that edits a gate and keeps its rows is not saving work; it is spending the ledger.

- **Door:** incident, then instruction. The incident is the door lane's 101 gates on 25 Dec 2026. The instruction is the freeze at `3190b0e4` and the rule written into `.release-state.md` the same hour: a gate defect goes into the lane record and waits, unless it is a false red blocking a lane.
- **My reading:** the general form is his sentence, written into the lane record in these terms. What is mine in this file is the four shapes organised as one rule with four cases, the two-run requirement with its same-bytes condition, the status vocabulary of section 12, the three questions that sort a red in section 10, and the paste line. The numbers in section 7 are the lane's own measurements, quoted with the commits they came from.

What it protects, in one sentence: the difference between "we checked" and "we ran something".

## 3. The steps

1. **Name the instrument, and what it reads.** Before the gate is trusted, write down the four things it touches: the tree root it resolves, the files it parses, the measure it takes, and the input it considers broken. A gate whose inputs cannot be named cannot be checked for any of the four shapes, because all four are failures of an input the lane never looked at.
2. **Resolve the tree by marker, never by counting up.** The root is the nearest ancestor that holds the marker, not the third parent of the file. From a gate at `incoming/_<slug>/bin/gate-<slug>.mjs` and from the same gate copied to `bin/`, the marker gives the same root; the count gives two different ones. The candidate list is an ancestor climb, and `process.cwd()` is the last resort rather than the first:

   ```js
   // the marker is the file that only exists at the tree root
   const MARKER = 'bin/serve-site.mjs';
   let ROOT = null;
   for (let dir = path.dirname(fileURLToPath(import.meta.url)); ; dir = path.dirname(dir)) {
     if (fs.existsSync(path.join(dir, MARKER))) { ROOT = dir; break; }
     if (path.dirname(dir) === dir) break;          // filesystem root, no marker above it
   }
   if (!ROOT && fs.existsSync(path.join(process.cwd(), MARKER))) ROOT = process.cwd(); // last resort, and the record says so
   if (!ROOT) { console.error(`no root: ${MARKER} not found above ${import.meta.dirname} or in ${process.cwd()}`); process.exit(2); }
   ```

   The failure mode to print, not to swallow: `no root: bin/serve-site.mjs not found above <dir> or in <cwd>`. A gate that cannot find its root must exit non-zero with that line; a gate that falls back to `cwd` silently is a gate that will one day judge the wrong tree and call it a pass.
3. **Resolve the card by its own name, not by a relative count.** A gate that lives in the card folder reads the card's `app.json` beside it; the same gate in `bin/` would read the tree's. Derive the card folder from the gate's own filename (`gate-<slug>.mjs` gives `<slug>`, and the folder is `incoming/_<slug>/`), and look for the file there first, then in the tree, then fail with the path it tried. The tree and the card are two anchors, and a gate that uses one relative count for both gets one of them wrong in every layout but the one it was written in.
4. **Parse the source, never count delimiters.** If the gate needs to know what a source file declares, read it with a parser, or with a scan that understands the four places a bracket is not a bracket: string literals, template literals, comments, and regex literals. A count over raw text is not a cheap parser; it is a different instrument with a different failure, and its failure is silent because the count still returns a number.
   - The cheap version, when a full parser is unavailable: strip comments and string/template/regex bodies before counting, and then assert the count you expect against a file whose shape you know. A count that cannot be checked against a known file is a count nobody can trust.
   - The expensive version, which is the right one when the answer matters: use the language's own parser (`node --check` for syntax, `acorn` or the TypeScript compiler for declarations) and ask for the declaration rather than for the braces.
5. **Name the property, then find the measure, in that order.** Write the sentence the gate is testing ("the label is not clipped by its box"), then the property that sentence is about ("the label's text range falls inside the button's border box"), then the numbers that carry it (`range.left >= box.left && range.right <= box.right`, with `getClientRects()` or `Range.getBoundingClientRect()`). Only then look for a cheaper number. `scrollWidth > clientWidth` is cheaper and it is a different property: on a flex control it reports the content's unshrunk width, which is larger than the box even when the content is drawn whole.
   - *The ink-bounds test, both axes, since 26 Dec 2026.* The horizontal half is the ink box against the control's inner box - the label's text range inside the button's border box - with the tolerance the helper carries (the value lives in `bin/check-narrow.mjs`, merged at `c1a21323` from the image lane's `971e8439`, and is not restated here because the file is the artifact). The vertical half is `scrollHeight` against `clientHeight`: whether a control hides its own content. There is no font-metric comparison in it, and a file that carries one is a revision behind the instrument.
   - *And the ancestor half, which is where the question changes.* On each axis independently: `hidden` and `clip` may cut, `auto` and `scroll` make everything beyond them reachable and **end the question**, and `visible` does neither. A scroller is a terminator and not a pass-through - walk past one and the check reports the next hiding box above it, a box that hides content the person has already been given a way to reach. The notes lane found that on a real card: agenda redded with "the words are cut by main#app, 20px below" for a button inside `#warsha-app`, which scrolls vertically. The general shape underneath is worth stating before the rule: **a check can walk past the very thing that makes the content reachable and then report the box behind it.**
     - *Four versions, all of which looked right when written.* (1) `auto` and `scroll` counted as clipping - a false red on a shipped app for content merely scrolled out of view, "cut by div#warsha-app, 74px above"; (2) the axes tested together - the shell is `overflow-x: hidden` with `overflow-y: auto`, the joined string `"hiddenauto"` matched, and the false red survived a fix that looked correct; (3) per axis, `hidden`/`clip` only - correct as far as it went, cleared that red honestly, and still walked past scrollers; (4) per axis with a scroller as terminator - correct. Each wrong version asked the right question of the wrong property, or the right property on the wrong axis, which is the family this clause belongs to.
     - *The acceptance, and it is a shipped card rather than a fixture.* agenda, in the notes lane's tree, was RED on `e1fc0b56` with "en at 320: button#ag-download.ag-btn: the words are cut by main#app, 20px below" and GREEN on `ea977eb4`, 57 of 57, same 57 assertions, same card. The card's own sources were last written at 11:16 and 12:09, hours before the instrument changed at 13:39, so the only variable between the red and the green is the check. v1 and v2 produced false reds on shipped apps, v3 cleared one red honestly and left a second false red standing on a different card that nobody had run yet, and v4 cleared both. A rule whose naive versions each look obviously correct, and which needed a shipped page to tell them apart, is worth more in the repository than one that was right first time and has no failures to point at.
6. **Show it failing on a broken input.** Break the input in the way the gate names, run the gate, and record the failure line, the command, and the exit code. The break is the defect, not an invention: a clip injected with `max-width: 40px`, a budget overrun injected with 200 KB of junk, a missing file renamed away. A staged failure that the gate was written to catch is legitimate; a failure invented to satisfy the rule is fiction with a screenshot. Section 11 names the two kinds of break and the claim each one carries: breaking the card proves the gate catches the defect, and breaking the expectation proves only that it can fail.
7. **Show it passing on the same input restored.** Restore the bytes, run the same gate again, and record the pass line. Same session, same bytes, same instrument: the two runs are one experiment, and a red from Monday with a green from Friday is two experiments with a week of edits between them.
   - *And the restore is asserted, not assumed.* The second direction is only the second direction if the state actually changed between the runs. A before-step that no-ops leaves both runs measuring the same state, and the pair then reads as a red and a green of one input. The notes lane's recipe (26 Dec 2026, 13:20) puts a guard in the before hook that asserts the state moved - pdfstamp's form unhidden, tasks' list holding a row - and a guard that fails is a **setup failure**, not a verdict on the card.
8. **Write the third status where the third status is true.** A gate that cannot reach its first case in the conditions it runs in is `unproven`, with the reason and what would move it: "navigation timeout of 60 s twice inside a slice; two 60 s navigations do not fit in a 100 s slice; clean 9/9 standalone twice; comes off on two consecutive greens in the walk's own conditions". It is not `red`, it is not `green`, and it does not become `green` because a standalone run passed.
9. **Re-calibrate when the bytes change.** A gate is edited, so its rows are void: re-run the two directions and re-earn the rows. The lane that patches a gate mid-walk pays for it in rows, and the honest response is to batch gate edits so the walk is invalidated once rather than once per gate.
   - *What the hash covers, and it is more than the gate.* The instrument is the gate, the helper it imports, the lock that pins the helper, and the served stylesheet it loaded. The door settled the transcript chain on 26 Dec 2026: sweep sentence / helper sha256 / shell data-build / served stylesheet hash and bytes / control counts / reached N of N assertion sites / verdict. Recorded together, because "which lock" is the same question as "which helper" one level up, and a verdict is only datable if all of them are named. The 13:09 record is the shape of it: `check-narrow.mjs c1a213238d78e574 18,852 B`, `check-helper-lock.mjs 8284eae4f97498bc`, `helpers.lock.json 62d5845e7f0d3cab`, kit tarball `warsha-kit-r3.tgz 84ef430ccf7a01b9 613,070 B (self-test exit 0)`.
   - *And the same rule has a second half, which is not housekeeping.* The archive must pass its own lock: extract into an empty directory, run `check-helper-lock`, exit 0 or it does not ship. One test covers all three packaging defects found that night - `release.mjs` moved on after v3 was cut, `gate-epub.mjs` was never in the archive, and `align-in-gate.mjs` was in no bundle at all, so the audio lane wrote its own 1,818 B replacement that 66 gates import. r3 (`84ef430c`, 613,070 B) carries all 192 `bin/*.mjs` plus the lock and passes its own self-test. Split the halves and each looks like housekeeping; together they are one sentence: a green is datable only if the transcript names the build, the page and the instrument, and an archive is only shippable if it can reproduce its own lock.
   - *And a comment is part of the artifact.* The kit is hashed as files and the lock records each file's hash, so editing a gate's explanatory header is a release. That is worth publishing rather than discovering, because it cuts both ways: nobody should hide reasoning to avoid a release, and nobody should be surprised by one. The consequence: a gate's header carries the shortest sentence that stops the next person re-adding the defect, and the reasoning - the four versions, the false reds on a shipped app, why a scroller ends the question - lives in a doc file. The kit now ships `bin/check-narrow-NOTES.md` carrying that history, while the gate's header carries one sentence pointing at it. Otherwise every good explanation costs a release, and the next person learns to explain less.
10. **Serialize the gates that drive a browser, and batch the ones that do not.** A browser gate is expensive and it contends: two of them at once, or one alongside the walk, produce navigation timeouts and detached frames that read exactly like a card defect. Run the chrome gates one at a time, batch the pure-node gates, and treat a red that reproduces green standalone minutes later as contention until proven otherwise. Section 10 has the three cases and the condition the lane uses to retire such a red.

**The gate this rule would build, if the lane had one file for it:** a runner that takes each gate, hashes it, records the two runs with their input hashes, and refuses a row whose gate hash does not match the hash at the time of the run. No gate in this tree has that runner yet, and section 4's check is what a lane does by hand until it does.

## 4. The check

- **What to measure:** for each gate quoted as evidence, the two runs (broken input, good input) with their failure and pass lines, the gate's hash at both runs, and the three instrument facts: how the root was resolved, whether the source was parsed or counted, and what property the measure is about.
- **Where the number comes from:** the gate's own output, the command that produced it, the commit, and the input that was broken. For a page gate, the injected CSS and the screenshot before and after; for a budget gate, the bytes added and removed; for a source gate, the file and the line the parse returned.
- **What passing looks like:** `gate=<name> bytes=<sha> red="<line>" green="<line>" same_session=yes root=by-marker source=parsed measure=<property> status=green`. Two lines, one hash, one session. A gate that passes this and a gate that passes its own assertions are different claims, and this one is the one that makes the other worth reading.
- **What failing looks like:** a green with no red pair; a red whose failure line reads "could not set up the case" or "navigation timeout" or "the action threw" without a second run to separate the instrument from the card; a root resolved with `'..','../..','../../..'` and no marker; a declaration read by counting `{`; `scrollWidth > clientWidth` offered as a clipping test; a row that stayed green after its gate was patched; a `0 not-run` counted as a pass because the run finished.
- **The taxonomy pass:** the gate is read against section 17's list before its green is written down, and the record names the shape where one applies. A green that has not been through the list is a green with no reason to believe it is not one of the seven.
- **Watch it fail first:** the clipping family, 25 Dec 2026. As served, the old measure (`scrollWidth > clientWidth`) said the shell's menu button was clipped while the range measure said it was not, and the screenshot at 320 showed the pill drawn whole: icon and القائمة, nothing cut. With `max-width: 40px` injected, both measures said clipped. That is the pair the rule asks for, and it is the reason the family was fixed rather than silenced: the old test could only ever produce one verdict.

**The report line a lane pastes:**

```
7.28: gate <name> bytes <sha>; root <by-marker|by-count>; source <parsed|counted>; measure <property>;
red "<line>" / green "<line>" (same session <yes|no>); status <green|red|unproven|not-run>; if unproven: <reason + what moves it>
```

## 5. The failure it prevents

- **The failure:** a ledger of greens that cannot fail, quoted as proof that the cards work, with the cards' real defects behind it.
- **The evidence, four shapes in one day:**
  - **The root.** 11 gates computed the tree root three levels up, which is right inside a lane and wrong in `bin/`; 101 gates in total carried a root found by a count. The gates looked in the wrong directory and reported on what they found there.
  - **The parse.** The checker that judged those gates counted brackets inside a regex literal and swallowed the declaration after it: `gate-chunks` read "no root" over a clean climb at line 114.
  - **The measure.** `scrollWidth > clientWidth` as a clipping test: the shell's menu button reads 214 against an 81px box in Arabic and 223 against 85px in English, while the label's text range is 29px and sits inside the box at 320, 360 and 390 in both languages. 15 gates carried the line, all 14 calc gates plus `hijri`, and all 15 were green before, because their element scope was the card's own controls rather than the shell's menu button. The defect was latent until the scope widened.
  - **The verdict without a case.** `gate-absolutevalue` failed twice with "could not set up the case - Navigation timeout of 60000 ms exceeded" and stalled the walk for two slices without ever producing a verdict; standalone, from the tree and from `/tmp`, it is clean 9/9 in 15 seconds. `gate-days` and `gate-division` threw "Attempted to use detached Frame" under load and passed standalone. `gate-sites` failed with "250 gate basenames are in two places, so no gate was checked", which is a verdict that judged nothing at all.
- **What it cost:** one afternoon and 101 gate repairs for the root; a walk stalled behind one gate for two slices; 15 gates that would have gone red on a correct label the day their scope widened; and a ledger whose rows had to be re-earned three times in one evening because the gates kept changing. The counter-example is the one red that was real: `gate-face-source`, "10 app(s) carry their own copy of the shell's face", a finding about those cards and not about the gate. The rule keeps the two apart instead of choosing which to believe.

## 6. When it does not apply

- **A one-off read taken to answer a question**, such as a count of routes or the size of a file, because the read is not quoted as evidence about anything and its number is checked by the person reading it.
- **A gate whose input cannot be broken**, such as "the site responds 200" on a site that is up: the honest form is to point it at a URL that must 404 and confirm it says so, which is the broken input; where even that is impossible, the gate is a monitor and not a gate, and it is not quoted in a ledger.
- **An instrument that is missing in the conditions the gate runs in.** Two 60 s navigations in a 100 s slice is not a defect and not a pass; it is `unproven`, quarantined by name with the reason and the condition that brings it back. The quarantine is for a gate that cannot run, never for a gate that found something.
- **A gate outside our control**, such as a vendor's audit or a browser's own check, because the two directions are the vendor's to prove. What is ours is to record which of the two directions the vendor has published, and to say `unproven` for the other rather than borrowing the vendor's green.
- **Never** is the answer for "we know it works, we do not need to break it". That sentence is the rule's exact target, and the substitute is one injected defect and one restored run, which costs ten minutes.
- **When the rule seems impossible** because the defect cannot be injected without touching production, the substitute is a local copy, a recorded revert, or a fixture whose only job is to be broken. A gate that cannot be broken anywhere is a gate that has never been calibrated, and the report says so.

## 7. Worked example, from the door lane, 25 Dec 2026

**Measured on the day, in the lane's own record `.release-state.md` at commit `3190b0e4` and in its reports to the parent:**

| Shape | The instrument as written | What it reported | The repair | Proved both ways |
| --- | --- | --- | --- | --- |
| The root | `ROOT = resolve(HERE, '..', '..', '..')`, 11 gates, 101 gates behind them | gates running against the wrong tree, and card files read from the tree root | climb to the directory that holds `bin/serve-site.mjs`; derive the card folder from the gate's filename | not recorded as a pair; the two layouts are the evidence |
| The parse | bracket count over raw source | `gate-chunks`: "no root" over a clean climb at line 114, the declaration after a regex literal swallowed | parse, and ask for the declaration rather than for the braces | not recorded as a pair |
| The measure | `scrollWidth > clientWidth` | the shell menu button "clipped" at 320/360/390 in both languages while the label was drawn whole; 15 gates carried the line | the text range against the box: `range.left >= box.left && range.right <= box.right` | **yes**: as served, old says clipped and range says not; `max-width: 40px` injected, both say clipped |
| The verdict | a slice with a 100 s ceiling, rc=137 | `gate-absolutevalue`: "could not set up the case - Navigation timeout of 60000 ms exceeded", twice, two slices, no verdict | quarantined by name in `bin/gate-quarantine.json` at `d3135802`; comes off on two consecutive greens in the walk's conditions | **yes**: clean 9/9 standalone twice, from the tree and from `/tmp`, and the quarantine records the condition that brings it back |

**What the numbers say about the size of the problem.** The sweep for the clipping line found 14 gates in the calc lane carrying it - `amortization`, `apy`, `breakeven`, `cagr`, `depreciation`, `dough`, `duration`, `fence`, `fueleconomy`, `inflation`, `interest`, `ovenscale`, `shoesize`, `tank` - plus `hijri`, where it fired. All 15 were green before the repair, because their element scope was the card's own controls and not the shell's menu button; the defect was latent in fourteen of them and live in one. After the change, `amortization`, `apy` and `dough` ran clean, and the proof that the new measure still catches a real clip was the injected `max-width: 40px` run on a calc page, not on `hijri`, so the proof did not depend on the page that found the defect.

**What a lane should have done differently.** The 101 gates should never have been written with a counted root, because the marker was already in the tree and the count was cheaper by one line. The 15 clipping gates should have named the property before choosing the number, because `scrollWidth` was cheaper and wrong. And the two slices that `gate-absolutevalue` spent should have been one quarantine, because a failure line that says "could not set up the case" is the instrument talking about itself.

**What the queue looked like at the freeze**, and it is the shape this rule makes readable: 26 of 263 gates walked, all 26 pure-node, 23 green, 3 red, 0 not-run. The three reds were `gate-face-source` (a real finding about 10 apps), `gate-sites` (250 gate basenames in two places, so no gate was checked), and `gate-hijri` before the sweep. One red, one unproven, one real defect: three verdicts, and only one of them was about a card.

## 8. Provenance

- **Source:** the door lane's record `.release-state.md`, section "The rule the door keeps rediscovering (2026-12-25)", at commit `3190b0e4` in the shell/apps repo; the lane's reports to the parent of the same day, quoted with their commits (`d3135802` for the quarantine, `713b630a` and `9a57fd54` for the earlier lane rules).
- **Transcript status:** no reel and no audio for this rule. The sentences are the owner's and the lane's, written in the lane record in the same words used here, and the numbers are the lane's own measurements rather than a reconstruction.
- **What is his:** the general form ("a gate is only evidence if it can be shown to fail on a broken input and pass on a good one"), the four shapes, the freeze at `3190b0e4`, and the sentence that unproven must never be written down as green. The lane's own serial rule for browser gates, written into the lane record at `713b630a` and carried here in section 10, is his too: chrome gates serial, pure-node gates batched. The lane's two remaining scheduling rules - a red closes only on two consecutive greens in the walk's own conditions, and a mostly-red lane stops with its first quoted red - stay in the lane record, because they govern that walk's order rather than any gate's credibility.
- **What is mine:** the organisation of the four shapes into one rule, the two-run requirement with its same-bytes and same-session conditions, the marker-then-cwd resolution order, the property-then-measure order, the status vocabulary, the three questions in section 10, and the paste line.
- **Sources added 26 Dec 2026:** the door lane's `.release-state.md` (58,849 B, 767 lines, head `ea34e5bc`) for the seven ways, the further taxonomy entries, the instrument hashes and the kit's self-test; the notes lane's `STATE.md` (202,131 B, sha256 `25f067407ab65dd52d634b6af8531ad573b6c2c87e378b0b83707908679e6115`) for the state-changed guard (13:20) and the pdfpages echo case (13:27); and the parent's account of the ancestor half's three attempts, which the door had implemented that afternoon and not yet written into either file. **What is mine in this addition:** the organisation of the seven and the day's further entries into one section, the decision to carry the shapes and not a count, the two-axis framing of the ink-bounds test with the ancestor half as its third clause, and the paragraph that reads the echo case as the same shape inverted. **What I could not find:** the door's caution mentions a clip that was a coordinate error among the day's corrections; neither file carries that correction in those words, so it is not written here rather than paraphrased into one. The nearest recorded correction is the pdfpages 320 red, where a two-line design was measured as a clip; the rule that came out of it, in the parent's words, is that a rule should measure overflow and not shape.
- **Where the claim was checked:** the clipping pair was re-read from the lane's own proof run of 25 Dec 2026 (`max-width: 40px` injected, both measures clipped; as served, old clipped and range not). The root and parse cases are quoted from the lane's report and its commit messages, which name the gates and the line numbers. The queue position is the parent's message of 13:08 on 25 Dec 2026.
- **What this file does not have:** a recorded pass-after-injection pair for the root and the parse repairs, and a runner that hashes each gate and refuses a stale row. Both are named in section 3 and section 4 as the artifacts that would turn the instruction half of the status line into proof.

## 9. The instrument's three questions, asked in this order

Every one of the four shapes is an answer to one of three questions, and the order matters because the earlier a question is asked the cheaper the repair:

1. **Is it looking at the right tree?** A gate that resolves the wrong root produces a verdict about a directory rather than about a card. Ask for the marker, the resolved path, and the file it read. This is the question that cost 101 gates and one afternoon.
2. **Is it reading the source, or counting characters?** A gate that counts produces a number that is always plausible. Ask what it parsed and what it expected to find. This is the question that produced "no root" over a clean climb.
3. **Is the number the property?** A gate can look at the right tree and read the right file and still measure something else. Ask for the sentence the gate is testing, then for the property that sentence is about, then for the number. This is the question that put a clipping verdict on a label drawn whole.

**A gate that passes all three has earned the right to be broken on purpose**, which is step 6, and a gate that fails any of them will pass the break for the wrong reason.

## 10. What a red may be, and the three questions that sort it

A red is not one thing. The door lane's three reds at the freeze were a real card defect, a gate that judged nothing, and a measure that fired on correct output. Three questions, asked in this order, sort any red before it is written down:

1. **Did the gate reach its first case?** If the failure line is about setting up - a navigation timeout, a detached frame, a missing file, a guard that threw - the gate did not judge the card, and the row is `unproven`. Run it standalone, same bytes, twice, and record both.
2. **Does the gate measure the property?** If the failure names a number whose meaning is the measure rather than the thing, check the property by a second route: the text range for clipping, the parsed declaration for source, the resolved path for a tree. If the second route disagrees, the gate is wrong and the card is not.
3. **Is the finding about the card, and is it the card's to fix?** `gate-face-source` found 10 apps carrying their own copy of the shell's face: that is a finding about those cards, and the gate was right. A red that survives the first two questions is a defect, and it belongs in the lane's record as one, with the quoted line.

**The rule that keeps the three apart in the ledger:** a red is written as `defect` or `unproven`, never as `red` alone, because `red` reads as a defect to whoever reads the ledger next.

**The one red that is neither the card nor the gate: contention.** Three gates in the door lane failed only inside the walk. `gate-absolutevalue` failed twice with "could not set up the case - Navigation timeout of 60000 ms exceeded"; `gate-days` and `gate-division` threw "Attempted to use detached Frame" under load. Standalone, on the same bytes, each passed: `absolutevalue` clean 9/9 twice in 15 seconds, from the tree and from `/tmp`; `division` twice in a row and three times back to back in 15 to 25 seconds each. What the failing runs shared was a box carrying leftover browsers from gates killed mid-slice, 41 live chrome processes measured. The rule the lane wrote for itself the same day (commit `713b630a`) is this: chrome gates serial, never alongside the walk or each other; pure-node gates may be batched; and a red of this kind is retired on two consecutive greens in the walk's own conditions, not on a standalone pass. The distinction it protects is the one this section exists for: a red that cannot be reproduced in the conditions it claims is not evidence about the card, and writing it as one sends a lane to patch a card that renders correctly.

## 11. Two plants, two claims

A gate is proved by a plant: something broken on purpose, then the gate run against it. There are two kinds, and they prove two different sentences. The lane's plant files already ask for the failure line the gate printed; this section names which claim that line can carry.

**A plant that breaks the card.** The defect the gate names is put into the thing the gate judges: a clip injected with `max-width: 40px`, 200 KB of junk added to a route, a marker file renamed away from the root the gate resolves. The gate fails, on the line that names the defect. What that proves is **the gate catches the defect**: the instrument, the card and the assertion were all exercised, and the failure came from the card.

**A plant that breaks the expectation.** One character is changed in what the gate asserts, or a case is deleted from the gate, so the gate fails while the card is right. What that proves is only that **the gate can fail**: that it can print `FAIL`, exit non-zero, and that the harness reaches it. It says nothing about the card, because the card was never broken.

Both are useful. Only the first is evidence about the card, and a gate whose only plant is the second has been proved to fail, not to catch.

**The two labels, in these words, are the vocabulary a report must use:**
- **"proved it can fail"** - the plant broke the expectation; the card was correct; the gate printed `FAIL`. The record names the expectation that was broken and says the card was not.
- **"proved it catches the defect"** - the plant broke the card; the gate printed `FAIL` on the line that names the defect; and the same bytes passed once the plant was removed.

**Where a card can only carry the weaker plant, the report says so.** Some cards have no injectable defect within reach: a failure that needs a real device, a gate whose input is a remote service, a card that cannot be broken without touching production. Then the record carries "proved it can fail" with the reason the stronger plant is unavailable, and the stronger sentence is not written. Rounding up from the weaker plant to the stronger is the move this rule exists to stop, and it is how a suite ends up green on a card that was never broken on purpose.

**The same shape without a plant, from the same day.** The bracket counter failed because it miscounted a regex literal: the card was right and the expectation was wrong, so its failure proved that the checker could print a failure and nothing about the card. That is why the repair was to the checker. Reading that failure as a card defect is how 101 gates were reported as broken cards before the root was fixed.

**One plant is not the other, and the two are not additive.** A gate with both plants is stronger than a gate with the card plant alone only in that the second tells you the harness runs at all; the evidence about the card comes from the first. A report that lists "two plants, both fail" without saying which one broke the card has listed two runs and one claim.

## 12. The status vocabulary

Four words, and the ledger uses them rather than adjectives:

- **green**: both directions shown, same bytes, same session; the gate's hash and the two lines are in the record.
- **red**: the gate reached its case, on the input it names, and the card failed it. The failure line is quoted and the finding is about the card.
- **unproven**: the gate could not show both directions, for a named reason, with what would move it. A slice that timed out, a guard that threw, a missing instrument, a gate that was patched and not re-run, a gate that has only ever passed.
- **not-run**: the gate was not attempted in this pass. `not-run` is not a pass and not a gap in the ledger; it is a row that says the walk did not reach it.

**The one prohibition:** unproven is never written as green. Not "green, with a caveat", not "passing in practice", not "should pass". A ledger that needs a caveat on a green has an unproven row wearing the wrong word, and the next lane reads only the word.

## 13. Two objections a lane will raise

**"The gate passed every time we ran it, so it works."** That is one direction, and it is the direction a broken gate also produces. The `scrollWidth` line passed on 15 gates; `gate-chunks` passed on the layout it was written in. The second direction costs one injected defect and one restored run, and it is the only thing that separates a gate from a description.

**"Breaking it on purpose is testing the test, and we do not have time."** It took ten minutes on the clipping family and it is the ten minutes that stopped 15 gates from going red on a good label the week the scope widened. The alternative is not less work; it is the same work done later, by whoever is tired of the false red, usually by deleting the assertion.

## 14. How this rule meets the repository's other rules

- **7.2 (the acceptance is written before the lane runs)** owns the check's shape: what is measured, with what instrument, what passing and failing look like. 7.28 owns whether the instrument can produce both answers. 7.2's "watch it fail first" is this rule's first direction, and it now names the second.
- **7.13 (plan first, test first)** owns the order: red before green. 7.28 adds that the green has to be on the input restored, not on a different one.
- **5.12 (the budget is a number the build fails on)** is the one gate in this repository whose check already asked for both runs - add 200 KB, confirm exit 1, restore, confirm exit 0. Its paragraph now points here for the general form.
- **2.2 (security headers)** found the same class from the other side: a check that reads the same source as the thing it checks cannot detect that source's error, which is why it has a canary on the live path. That is a fifth shape of the same failure, and it stays in 2.2 because the canary is the repair specific to headers.
- **7.1 (a claim carries its artifact)** is the parent rule: a green is a claim, and its artifact is the two runs. A green with no red pair is a claim whose artifact is a sentence.
- **7.21 (fail fast, log to a file)** is why an unproven gate must print its reason rather than hang: a slice that times out silently costs a slice and teaches nothing.
- **7.24 (three attempts is a stop)** applies to a gate that keeps failing in a different way each run: after three, the finding is about the instrument and the lane reports it rather than patching a fourth time.

## 15. The one thing a parent should do with this rule

When a lane reports a green, ask for the red pair. One question, two lines of output, and it sorts every green in the report into a measurement or a sentence. When a lane reports a red, ask whether the gate reached its first case, and if the answer is a timeout or a thrown guard, ask for the standalone run before the card gets patched.

**And when a lane reports a defect in a gate**, the answer is not to patch it quietly in the middle of a walk: the patch invalidates every row that pins the gate's bytes, and the row count is the thing the walk is earning. Batch the gate edits, re-run the two directions, and re-earn the rows in one pass. The lane's own evening is the argument: 25 rows became 14 became 19 as gates were edited and re-walked, and the walk spent the evening re-earning what the patching had spent.

## 17. The taxonomy: every way a proof lies, as the door wrote it

The door kept a numbered list all day and the list grew while the day went on. This file carries the shapes and not a count, because the count moved: seven were numbered first, the entries after them were added as the day produced them, and the door's own numbering reached "taxonomy entry twelve" by its 12:49 run. What is stable is the shapes, and each one carries the instance that put it there.

**The seven ways a proof lies** (`.release-state.md`, 26 Dec 2026, 07:46 to 09:35). Every one of them produces a green, or a red that is silent about its failure:

1. **The fixture cannot test the claim.** atrimends' first fixture began with the tone instead of the silence, so the leading-trim case could not fail and the gate went green.
2. **The plant cannot change the output.** slideshow's first plant changed a number in the status line rather than the drawing loop; the gate stayed quiet and proved nothing. A plant is checked by whether the output moved, not by whether the gate stayed quiet.
3. **The gate cannot go red on this tree.** gate-card reported clean over an empty set - there are no quiz-card specs in the tree, so the record claimed coverage that did not exist. That is not weak coverage; it is none.
4. **The measure cannot distinguish the two things it compares.** vsharpen's first edge measure averaged R, G and B, so a blurred copy and a sharp one came out identical and the blurred copy scored higher. Luma separates them.
5. **A threshold typed in as a constant rather than computed from the fixture.** Any bound not derived from the fixture's own bytes and dimensions is a number nobody can re-derive when the fixture changes.
6. **The instrument cannot tell a failure from a crash.** The door's own no-op runner counted three crashes as proofs: aduck, alimit and arate came back PROVEN on the line "FAILED (could not set up the case - Failed to launch the browser)". A gate that dies without asserting has made no claim about the card; PROVEN went 12 to 9 when the runner was fixed (`c5e98f55`). NOT RUN holds three different things and they are counted apart: killed at a bound, died on the box, and the plain run failing in this tree - only the last is a statement about the tree.
7. **The failure is recorded after the verdict is spoken.** dayplan declared its pins, printed them, and then pushed into `fails` after the verdict line, so deleting a case produced "PASS / assertions: 59 of 60" and exit 1 with no failure line at all. The rule: the verdict is printed last, after every push, and a count that disagrees with its pin is itself a failure with a sentence.

**The entries added to the same list during the day**, in the door's own words:

- **A gate asserting an instrument the shipped shell does not carry.** 20 slugs assert `window.__warshaCopyCalls`, which the shell installs nowhere, while the copy itself works - `bin/probe-copy-path.mjs` reads the card's own result line back off the clipboard. The register's word for these is **unasserted**, with the reason attached, and the replacement computes the expected string in the gate from the inputs rather than lifting it from the card. The count in that list was corrected during the day - 34 slugs at 12:50, 20 by the end of the run - and the difference is a list nobody re-derived.
- **A case count that exceeds its own total:** reverselines 50 of 49, shuffle 60 of 59, unmark 54 of 53, unwrap 52 of 51.
- **A selector that matches nothing is a setup failure, not a layout red.**
- **A control hidden at load, and a before-step that silently no-ops:** both measure a state nobody reaches and report it as a verdict on the card.
- **A resource artefact - four browsers at once - that reads as a card defect.** That is contention, and section 10 already owns it.
- **A scanner that silently drops what it cannot parse.** `bin/check-helper-lock.mjs` could not see `check-narrow.mjs`, because it matched only static `from` imports while 59 gates pull the helper in through `path.join(ROOT, 'bin', ...)`: the one helper the lock existed to guard was the one it could not see. Its second defect is a shape of its own - **absence printed as drift**: eighteen "no importer" lines buried the one real finding, and a definition that describes the object beats one inferred from an absence.
- **A hash quoted from memory rather than read.** One hash, one size, from one stat, every time.
- **A count that double-counts one condition.** The instrument can red twice for one defect - once from the walk and once from the `scrollHeight` test - so a lane reports FAIL 2 where the honest number is FAIL 1. That does not misdescribe the card; it makes runs incomparable by count, and an instrument whose output cannot be compared across runs is producing a verdict that is not evidence, which is this file's subject one level down. It is the first instance of the species "a verdict that cannot be compared to the last one", and the repair is to report the number of distinct conditions and not the number of lines that fired.

**The species with one name, and it is the commonest of them: a check that scores an absence as a pass.** The door named it after five instances on 26 Dec, and the notes lane produced the sixth the same evening:

1. a selector that matched nothing, swept nothing, and reported green;
2. a before-step that no-oped, so the assertion measured the initial state and called it a verdict;
3. a scanner that silently dropped an import it could not parse, and reported clean about an incomplete set;
4. a lock that called an absent file drift rather than missing;
5. an audit branch that scored a card folder with no `bin` counterpart as "wired and identical", which is how "78/78 wired" was true of the call list and false of the tree;
6. the drift check that took its population from the built site rather than the tree and reported "0 uncalled" while two gates sat unwired - twice in one day, which is why it needs a rule and not a fix (7.31).

**The same shape, inverted, from the notes lane the same evening: a check that asserts the echo.** pdfpages' gate pinned the h1 against a literal. In the defective state - the card's title table carrying the wrong English title - the h1 check PASSED and the table check redded, because the shell prints the h1 from `app.json`, which was the source that fed it. The repair compared the card's title table with `app.json` per language and kept the h1 comparison as the witness rather than as the check: **a rendered element is evidence about the card only when the card is what rendered it.** The pin went 56 to 60 from a real run, raised and not lowered. Section 14 parks the same family in 2.2; that sentence now points here for the shape and keeps the canary as the repair specific to headers.

**How a lane uses the list.** Before a green is written down, read the gate against it; before a red is written down, ask whether it is one of these instead. A shape that recurs is a shape this file carries; a shape that is new is added here with its instance, and the count stays out because it moved twice in one day.

## 16. Closing

A gate is a promise that something was judged. The four shapes in this file are the four ways that promise gets made without being kept: the wrong tree, the counted source, the number that is not the property, and the verdict that arrived before the first case. The rule is one sentence, and the work is two runs: break it, watch it fail, restore it, watch it pass. Where the two runs cannot be made, the honest word is `unproven`, and the ledger is worth more with that word in it than with a green that cannot fail.

**The line this rule puts in every brief that asks for a gate:** "A green counts only with its red pair beside it, on the same bytes; if the gate cannot be broken, it is not a gate, and it is recorded as unproven with what would move it."
