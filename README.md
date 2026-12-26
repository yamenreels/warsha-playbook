# warsha-playbook

The rules we build and run by, one skill per rule.

This repository is the shared copy. A lane reads `index/SKILL.md`, finds the rule it needs, and opens that rule's own skill. The index is short on purpose: it is the map, and the rule files carry the detail.

```
index/SKILL.md                  the map: every rule, one line, and where its skill lives
skills/rule-<n>-<n>-<slug>/     one directory per rule, each a real skill with a SKILL.md
guides/                         procedures that enter before the work, with an acceptance check
template/SKILL.md               the shape every rule skill is written to
intake/                         rules that have arrived and are not yet skills, and the decision record
archive/                        the merged playbook as it stood before the split
verification/                   measurements of our own site, kept as the artifacts rules cite
```

## Why it is split this way

One file holding 51 rules is readable once and unusable as an instruction. A lane told "follow 5.5" has to find the paragraph, guess what "sized to where they render" means for this card, and invent its own check. A rule that carries its own steps, its own check and its own failure is one a lane can execute without re-deriving it, and one a reviewer can hold it to.

So: the merged playbook became the index, and each rule became a skill.

## How a lane uses this

1. Open `index/SKILL.md`. Every rule is one line, with its scope (`[site]`, `[agents]`, `[both]`, `[server]`, `[paid]`), its number, and the directory that holds its skill.
2. Open the rule's `SKILL.md`. Do not work from the index line: the index says what the rule is, the skill says how to do it and what proves it.
3. Quote the rule number in the brief, the review and the close. If the rule has a check, report against that check and not a new one.
4. A rule whose directory does not exist yet is listed in the index as **not written**. Do not invent its content: write the skill, or say the rule is unproven and work without it.

## How a rule skill is written

Read `template/SKILL.md` before writing one. The short version:

- The rule is stated so that it can be broken. "Images should be fast" cannot be broken; "no image the visitor sees first may carry `loading="lazy"`" can.
- Eight sections, in order: the rule, why it exists, the steps, the check, the failure it prevents, when it does not apply, a worked example from our own site, and provenance.
- The worked example is measured, not imagined. Numbers from `warsha-4ye.pages.dev`, or from a lane's report with its date, never a plausible example.
- Five thousand words is the floor, not the target. A rule that reaches the floor by repeating itself has failed the rule it is documenting: 7.1 says a claim carries its artifact, and a padded paragraph is a claim with no artifact. If a rule cannot honestly carry the length, the skill says so in its own first section, and the index records that.

## Intake, and why it is not a second playbook

A rule can arrive before its skill exists: from a reel, or from the research pass that produced 36 items across 17 languages on 24 Dec 2026. Those rules need a home that is not a 5,000-word skill written in a hurry and not a paragraph lost in a message.

- `intake/batch-ledger.md` is the decision record: every item that arrived, what it became (a new number, a credit to an existing rule, a collapse into another rule, or a recorded reason for carrying nothing), and where the rule now lives.
- `intake/batches/` holds each batch verbatim, with its links, its Arabic and other-language lines, and its coverage caveats.
- A new rule that needs its own file before its skill exists gets one under `intake/`. When the skill is written it absorbs the entry and the intake file is deleted, and the change log says so.

The ledger is not a second source of truth. It is the record of how the map got its rows, and a lane that wants to know why a rule exists reads the rule's skill first and the ledger second.

## How a new reel lands

The pipeline is in `index/SKILL.md`, section 12 of the playbook: get the media, watch it (audio and frames), read it against the rules by claim rather than by topic, then take one of three outcomes.

- A **new rule** gets a new number, an index line, and a skill directory.
- A **duplicate** adds the new reel's code to an existing rule's provenance and changes nothing else. Two reels saying one thing is one rule with two sources.
- A **correction** is recorded inside the rule it touches, the way the Perplexity line sits in 6.3. A rule that sends a lane to something that does not do the thing is worse than no rule.

A reel that teaches nothing does not get a skill, a summary or a paraphrase. It gets one line in the playbook's section 10 and the repository does not grow.

## Guides are not rules

`guides/` holds the procedures that enter before the work rather than after something breaks. A guide has no single failing check, so it does not gate a release; it fires when the job it describes comes up, and its acceptance check is what keeps it from being a guess. Three exist: `guides/security-checklist.md`, the twelve pieces for the day a card gets a login; `guides/two-builders.md`, eight differences between a build that held and one that collapsed, written as a sequence a lane follows; and `guides/dashboard-audit.md`, five passes over a product screen for the five signs it was generated rather than designed, each with its fix and its check.

## Status

**Fifty rule skills are written in full.** `ls -d skills/*/ | wc -l` returns 50 at this commit, and every one carries a `SKILL.md` of at least 5,000 words in the eight-section shape: the three that proved the shape (5.5, 7.1, 6.4), the ten batches that followed, and the rules that arrived one at a time since (14.8, H17, and 7.28 on 25 Dec 2026, the newest). The rest of the map is not written, and the index says which is which: of its 91 entries, 50 point at a written skill, 12 are rules that arrived before their skill and live in `intake/` (7.29, 7.30, 7.31 and 7.32 arrived on 26 Dec 2026), 6 are owed with their artifact and producer named in `intake/owed-rules.md`, 21 are **not written**, and 2 are held with their trigger named and are not owed a skill until the stack changes (H12, H13).

Three guides are written (`security-checklist.md`, `two-builders.md`, `dashboard-audit.md`); they are procedures, not rule skills, and the 5,000-word floor does not apply to them.

Every number in that paragraph is derived rather than remembered: the directory count, the word count of each skill, and the five categories counted from the index's two tables. A skill written or a rule added changes them, and this paragraph is part of the change.

Nothing in this repository is a plan. Every file in `skills/` is either written and checked against its own template, or listed as not written.
