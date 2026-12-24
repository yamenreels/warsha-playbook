# 7.18 - The diff is read before it is accepted, and the reader can explain it

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external sources, 24 Dec 2026).
**Batch:** Arabic item AR-7 and English item EN-1, collapsed into one rule because they are the same practice read from two ends: Anqoudi says read the differences before accepting and commit often; Osmani says AI-written code is a draft and the reading is the part you never outsource.

## The rule

No change is accepted until someone other than the author has read its diff and can say why it works. Commits are small and frequent enough that the read is possible, and a merge with no read behind it is not accepted.

## Where it comes from

- Faisal Al Anqoudi, "دليل Cursor AI العملي", updated 4 Oct 2026, read 24 Dec 2026. https://anqoudi.com/ar/guides/cursor-ai-guide
  - His line: «اقرأ الفروقات قبل القبول، فأنت ما زلت المهندس» - read the differences before accepting; you are still the engineer. And «نفّذ commit كثيراً لتتمكن من الرجوع دائماً» - commit often so you can always go back.
- Addy Osmani, "Treat AI-Generated Code as a Draft", 25 Nov 2025. https://addyosmani.com/blog/treat-ai-generated-code-as-a-draft/
  - His line: "Treat AI-generated code as a draft. It can write the first version, but never outsource the reading."

## The check a lane runs

1. The change carries a named reader who is not its author.
2. The reader's note traces at least one behaviour back to the intent it serves: "this loop deletes the card's cache key because the card is rebuilt on every deploy" is a read; "looks fine" is not.
3. The commit list is granular enough that the diff read is possible: a single commit touching twenty files is a finding, because nobody read it.

Runnable as: the commit range, the reviewer's name, and one note per commit. A merge with no reviewer fails the check regardless of the tests passing, which is the part that makes this rule different from 7.1: 7.1 asks the claim to carry its artifact, this asks the change to carry a reader.

## Where it sits against 7.1

7.1 is about what a report claims. This is about what a change may become. A lane can report perfectly on a change nobody read, and the two rules catch different failures, so both stay.

## The adaptation

The sources say "human". In this repository most work is a lane under a delegating agent, and the reader is that agent. As with 7.16, the reader is the owner of the task: a person on work a person asked for, the delegating agent on delegated work. The check does not change, because the point is a second reader, not a species.
