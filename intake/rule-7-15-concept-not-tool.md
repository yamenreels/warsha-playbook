# 7.15 - State the practice, not the tool

**Status:** new rule, intake only. Its skill is not written. Narrowed on intake; the narrowing is recorded below.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** Arabic, item AR-2.

## The rule

A rule is stated as the practice it enforces, and a tool is named as an example with its verification, never as the rule's subject. If the tool is replaced, the rule reads true without an edit.

## Where it comes from

- Osama Elzero, "تعلم المفهوم وليس الشيء", undated, read 24 Dec 2026.
- https://elzero.org/%d8%aa%d8%b9%d9%84%d9%85-%d8%a7%d9%84%d9%85%d9%81%d9%87%d9%88%d9%85-%d9%88%d9%84%d9%8a%d8%b3-%d8%a7%d9%84%d8%b4%d9%8a%d8%a1/
- His line: «أهم شيء ليس هو تعلم اطار عمل معين Framework بل أهم شيء أن تقوم بعمل إطار عمل لنفسك» - the important thing is not learning a particular framework, it is building your own.

## The check a lane runs

Two greps and one read.

1. `rg -n 'claude-seo|Cursor|GitHub|Cloudflare|Ahrefs|Searchable' skills/ intake/` lists every vendor name in the repository.
2. Each hit must be an example that carries its own verification at the point of use, not the subject of the sentence. The repository's current instances pass: 6.4 names `claude-seo` and makes the lane read its licence, last commit and star count at install; 5.5 names formats, which are standards and not vendors.
3. Read the rule aloud with the tool replaced by another. If the sentence stops making sense, the tool was the subject.

## The narrowing, and the conflict it settles

AR-2 as written would forbid a rule from naming a single framework or editor at all. That collides with two rules already in the repository: 6.4 names a specific audit tool and 5.5 names specific formats, both deliberately, because a rule that says "use a free audit tool" without naming one is a rule a lane cannot execute.

The narrowing: the practice is the subject and the tool is an example with its verification attached. A rule that names a tool and requires it to be checked at the point of use survives the tool being replaced; a rule that names a tool as the only way to comply does not. That is the distinction 6.4 was already built on, which is why this arrives as a rule about how rules are written rather than as a change to 6.4.
