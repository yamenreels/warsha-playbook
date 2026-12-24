# warsha-playbook

The rules we build and run by, one skill per rule.

This repository is the shared copy. A lane reads `index/SKILL.md`, finds the rule it needs, and opens that rule's own skill. The index is short on purpose: it is the map, and the rule files carry the detail.

```
index/SKILL.md                  the map: every rule, one line, and where its skill lives
skills/rule-<n>-<n>-<slug>/     one directory per rule, each a real skill with a SKILL.md
template/SKILL.md               the shape every rule skill is written to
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

## How a new reel lands

The pipeline is in `index/SKILL.md`, section 12 of the playbook: get the media, watch it (audio and frames), read it against the rules by claim rather than by topic, then take one of three outcomes.

- A **new rule** gets a new number, an index line, and a skill directory.
- A **duplicate** adds the new reel's code to an existing rule's provenance and changes nothing else. Two reels saying one thing is one rule with two sources.
- A **correction** is recorded inside the rule it touches, the way the Perplexity line sits in 6.3. A rule that sends a lane to something that does not do the thing is worse than no rule.

A reel that teaches nothing does not get a skill, a summary or a paraphrase. It gets one line in the playbook's section 10 and the repository does not grow.

## Status

Three rule skills are written in full, chosen to prove the shape across the range: 5.5 (mechanical, site), 7.1 (behaviour, agents), 6.4 (judgment, with a price boundary). The other rules are indexed and not yet written.

Nothing in this repository is a plan. Every file in `skills/` is either written and checked against its own template, or listed as not written.
