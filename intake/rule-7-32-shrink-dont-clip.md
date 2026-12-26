# 7.32 - Content longer than its box shrinks and wraps; it never clips, overflows or pushes a neighbour out

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [site]
**Door:** incident - the notes and door lanes, 26 Dec 2026: eight separate 320 defects across two lanes, at a normal width on a normal phone, with no zoom involved.
**Source:** the notes lane's `STATE.md` (26 Dec 2026, 12:56 to 13:27) and the door lane's `.release-state.md` (26 Dec 2026, the narrow sweep).

## The rule

Every container that can hold longer content than its design assumed gives its children an explicit zero minimum and lets the content break, so the content shrinks and wraps rather than clipping, overflowing, or pushing a neighbour out of place. Concretely: `min-width: 0` on the flex item, `minmax(0, 1fr)` on the grid track, and `overflow-wrap: anywhere` on content that has no break opportunity of its own - a URL, a long word, an Arabic line with no space in it.

A flex or grid child defaults to a minimum of its content's width, which is why the repair is an explicit zero rather than a smaller number: the default is the defect.

## The defects it comes from

Eight in one day, and each one is the same shape at 320: a two-column option grid, a three-column hours row, a bottom bar with `flex: 1 1 auto`, five stacked page tiles, and three more of the same family across the two lanes. None of them involved zoom, a large font or an unusual device; the content was simply longer than the box on the phone the card was built for.

And one of them was invisible until a file was attached: vsharpen's preview kept the clip's intrinsic width instead of scaling to its container, so `video#vid` sat 320 wide inside a 268 stage, 38px past the card's right edge at 320. **The repair was a selector and not a declaration:** `max-width: 100%` was already in the card CSS, written as `#app .wframe video` since the card landed, and the markup has no `.wframe` wrapper, so the rule had never matched anything (7.28 section 17, the tenth species). At 390 the stage plus the shell's padding still fits, and on an empty card there is nothing to overflow, so the check has to run with a fixture attached at 320 - the same lesson as 7.28's fixture-in-before, arriving from the layout side.

## The check a lane runs

The overflow half of the ink-bounds test, which reds when ink leaves its control and when a control hides its own content (`scrollHeight > clientHeight`). Run it at 320, 360 and 390, in both languages, on a fresh page.

- **Watch it fail first:** inject one long unbreakable string into the widest control on the page, confirm the check reds on the control that holds it, restore the content, confirm the same check passes on the same bytes.
- **What failing looks like:** a green whose numbers do not move when a long token is injected, which is the same-numbers suspect 7.28 section 17 names.

## The correction this rule has to keep

pdfpages' page tiles were flagged by the 320 sweep as clipped at 320, 360 and 390 in both languages. They were not clipped: the card is `display:flex; flex-direction:column` with two child spans, so two line boxes are the design. **A rule should measure overflow, not shape** - the parent's words, and the reason the check above measures ink leaving the control rather than counting lines. A check that counts lines calls a two-line control broken, and the repair for that is to make the control one line, which is the card getting worse to satisfy the instrument.

## Why it is not 14.2

14.2 finds clipped text at 200% zoom, under a rule about units, and it names a card with `overflow: hidden` and a fixed height as the usual culprit. This is clipping at 100% with long content, which is the commoner case on a phone. The two do not overlap: 14.2 keeps the zoom test, this rule owns the layout repair, and 14.2 should point here for it when its skill is next edited.
