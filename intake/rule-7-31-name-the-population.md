# 7.31 - Every check names the population it counted over, and the command enumerates the same set

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [both]
**Door:** incident (26 Dec 2026), confirmed by instruction the same day.
**Sources:** the door lane's `.release-state.md` (26 Dec 2026, head `ea34e5bc`), the notes lane's `STATE.md` (26 Dec 2026, 13:27 and the parent's own account), and this repository's change log of 24 Dec 2026.

## The rule

A check that reports a number names the set it counted over, and the command that produced the number enumerates that same set. A number whose set is unnamed is a number about whatever the tool happened to see, and a green computed over an empty or partial set is not weak evidence: it is no evidence wearing a result's clothes.

**A population can be a state, not only a set.** vsharpen's gate asserted 23 things about the opening state, all green, while the defect it could not see needed a file attached and a 320px width - `video#vid` 320 wide inside a 268 stage, 38px past the card's right edge. The population the sentence implied was "the card"; the population the gate enumerated was "the card as it opens". A check that names its state - which state, with which fixture - cannot make that mistake quietly, which is why 7.28's fixture-in-before and this rule are read together.

Stated as what it forbids:

- It is broken by "0 uncalled", "all pages", "nothing missing", "78/78 wired" with no statement of what was searched.
- It is broken by a count taken from a derived artifact - a build, a bundle, a call list, a cache - when the sentence is about the tree the artifact came from.
- It is broken by a set that cannot be enumerated being reported as a pass, rather than as an unknown population with the reason.
- It is not broken by a named subset: "the 26 pure-node gates of 263, on the tree at `3190b0e4`" is a population and a position, and a small honest set beats a large unnamed one.

## The evidence, and it is three kinds

1. **The drift check, twice in one day.** It took its population from the built site rather than from the tree, and reported "0 uncalled" while two gates sat unwired. It did the same thing twice, which is why it needs a rule and not a fix.
2. **Our own site, 24 Dec 2026.** 5.10's status line said "on every page" and the artifact behind it was one page: the population was defined by one of its members. The change log records the correction and no rule came of it.
3. **The six instances of "a check that scores an absence as a pass"** (7.28, section 17). Every one of them is a population that was never enumerated: a selector that matched nothing, a scanner that dropped what it could not parse, a lock that counted an absent file as drift, an audit that scored a missing folder as a match.

## The check a lane runs

1. The sentence names the set: which tree, which build, which list, at which commit.
2. The command that produced the number enumerates that set, and its output is in the record: the count of members it walked, not only the count that passed.
3. A set that cannot be enumerated is written as an unknown population with the reason, and never as a pass.
4. The set excludes runs that produced no verdict. The mechanical test is the case line: a gate that fails on an assertion prints `cases: N/N`, and a gate that throws prints no case line at all, so "non-zero exit with no cases line" is a no-verdict without anyone reading the message. Count it apart from a FAIL: 58 of 67 with one no-verdict, never 59 of 67 with a failure among them. A summary that adds a crash to the failures is arithmetic over a set that includes things which are not verdicts, and it reads as diligence rather than as the instrument breaking.

Runnable as: the sentence, the command, and the two counts - members walked and members that failed. A record with one number and no set has not applied the rule.

## What it is not

- **7.1** (a claim carries its artifact) requires the artifact to exist. It does not require the artifact to be about the set the sentence claims: a report can carry a real command over the wrong population and pass 7.1.
- **7.28** (a gate proves itself) requires both directions on the same bytes. Both directions can be shown over a set nobody named, which is why the drift check went green twice.
