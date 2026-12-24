# 7.14 - Apply a technique in the session you read it

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026). First rule in the repository from a creator outside the reels.
**Batch:** Arabic, item AR-1.

## The rule

A technique a lane reads, is told, or finds during a session is applied in that same session, and a lesson with no diff behind it counts as not learned.

## Where it comes from

- Osama Elzero (أسامة الزيرو), Elzero Web School, Egypt. Article "نصائح مهمة جدا لك في مرحلة التعلم", undated, read 24 Dec 2026.
- https://elzero.org/%d9%86%d8%b5%d8%a7%d8%a6%d8%ad-%d9%85%d9%87%d9%85%d8%a9-%d8%ac%d8%af%d8%a7-%d9%84%d9%83-%d9%81%d9%8a-%d9%85%d8%b1%d8%ad%d9%84%d8%a9-%d8%a7%d9%84%d8%aa%d8%b9%d9%84%d9%85/
- His line: «وكل ما تعلم معلومة جديدة قم بتطبيقها مباشرة فإن التطبيق هو أكثر شيء يزيد مستواك، وإذا لم تقم بالتطبيق العملي سوف تنسى كل ما تعلمته» - every time you learn something new, apply it immediately; applying is what raises your level, and without practice you forget everything you learned.

## The check a lane runs at close

The session's own commit window is the artifact: `git log --since=<session start>` must show at least one commit for every technique the session introduced, and the close lists them as a pair, technique then commit. A technique with no commit is reported as "read, not applied", which is a finding and not a failure.

## Why it is not already covered

7.1 asks a claim to carry its artifact and 7.13 asks for a plan before an edit, but neither says a technique must be used in the session it arrives in. A lane can plan, claim correctly and still finish a session having applied nothing it learned, and that is the case this rule names.

## Open question for the skill

Where the technique is a read with no code consequence (a naming convention, a review habit), the commit test does not fit. The skill has to give that case a second check rather than declaring the rule unenforceable: a review note in the same session is the candidate.
