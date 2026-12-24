# 7.16 - A plan is read before the first file is touched

**Status:** new rule, intake only. Its skill is not written. Adapted on intake for a lane, and the adaptation is named below.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** Arabic, item AR-5.

## The rule

A lane writes its plan before the first edit, and the plan is read and corrected by whoever owns the task before that edit. A plan nobody read is a plan that was not approved, and the correction is the evidence that it was read.

## Where it comes from

- Faisal Al Anqoudi (فيصل العنقودي), Oman, AI developer and security researcher. "دليل Cursor AI العملي", updated 4 Oct 2026, read 24 Dec 2026.
- https://anqoudi.com/ar/guides/cursor-ai-guide
- His line: «اطلب من الذكاء الاصطناعي كتابة خطة أولاً، ثم اقرأها وصحّحها قبل أي تعديل» - ask the AI to write a plan first, then read it and correct it before any change.

## The check a lane runs

Three things, all readable at close:

1. The plan file exists, and its timestamp is earlier than the first commit of the session.
2. The plan carries at least one correction from the owner of the task, marked as a correction rather than silently edited in. A plan that arrives already perfect is a plan that was written after the work.
3. The close names the correction and what it changed.

Runnable as: `stat -c %Y plan.md` against `git log --format=%ct --reverse | head -1`, plus a count of correction entries in the plan.

## The adaptation, and why it is not a dilution

AR-5 says a human reads the plan. In this repository most work is a lane under a delegating agent, and the reader is that agent, not a person. The rule's purpose is not the species of the reader; it is that a plan is reviewed by someone who did not write it before the work starts. On a task with no delegating agent, the reader is the person who asked for the work, and that is the case the rule was written for.

So the rule as adopted says: the plan is read and corrected by whoever owns the task. The word "human" is replaced by the owner, and the check stays the same, which is that a correction exists.

## Relationship to 7.13

7.13 already requires a plan file before the first edit and the acceptance check watched failing. This rule adds the reader and the correction, which is the part 7.13 leaves out. Neither replaces the other: 7.13 is about order, 7.16 is about review.
