# 5.3 - the speed budgets, added from the Arabic batch

**Status:** credit added to rule 5.3 (report p95, never the average). Rule 5.3 has no skill yet, so the material lives here until its skill is written.
**Scope:** [site]
**Batch:** Arabic, item AR-4.

## What was added

Two numbers, and one practice that was already half present.

- **LCP at or under 2.5 s, field p75.** The largest contentful paint is the number that decides whether the first second was spent well.
- **FCP at or under 1.8 s, field p75.** First contentful paint is the number that decides whether the page looked alive at all.
- **Name the LCP element before optimising anything.** A lane that optimises without naming the element is optimising the wrong image, which is exactly the failure 5.5's item 2 describes.

## Where it comes from

- Ali Alrohia, أكاديمية حسوب (Hsoub Academy). "مدخل إلى مؤشر أضخم محتوى مرئي LCP", 21 May 2022, read 24 Dec 2026.
- https://academy.hsoub.com/programming/general/%d9%85%d8%af%d8%ae%d9%84-%d8%a5%d9%84%d9%89-%d9%85%d8%a4%d8%b4%d8%b1-%d8%a3%d8%b6%d8%ae%d9%85-%d9%85%d8%ad%d8%aa%d9%88%d9%89-%d9%85%d8%b1%d8%a6%d9%8a-lcp-%d9%81%d9%8a-%d9%85%d9%88%d9%82%d8%b9-%d8%a7%d9%84%d9%88%d9%8a%d8%a8-%d9%88%d9%83%d9%8a%d9%81%d9%8a%d8%a9-%d8%aa%d8%ad%d8%b3%d9%8a%d9%86%d9%87-r1561/
- His line: «إن القيمة المثالية لمؤشر أضخم محتوى مرئي أقل من 2.5 ثانية (أما بالنسبة لمؤشر FCP يجب أن تكون أقل من 1.8 ثانية)» - the ideal value for LCP is under 2.5 seconds, and for FCP under 1.8.

## Why this is a credit and not a new rule

The batch flagged it as possibly overlapping 5.x, and the check settles it the way the playbook asks. Rule 5.3 already says a performance number is p95 with its sample size, and 5.8 already says a speed claim names the profile or the field source. Neither carried a budget, so "good" had no definition and a lane could report a number that met nothing.

So the numbers belong inside 5.3, where the measurement rule already lives, rather than in a sixth speed rule. Speed keeps one home. The two rules that now depend on them:

- **5.3** carries the budgets and the p75 field requirement.
- **5.5** judges its LCP image work against the 2.5 s budget in 5.3, which is why its check now names that number instead of a bare ratio.

## What the credit does not claim

The article is from 2022 and its thresholds are the ones the web vitals tooling has used since; they were not re-derived here, and a lane using them should read the current threshold from the vendor's own page when the numbers decide a release. That is 7.15 applied to a number: the practice is the budget, the number is an example that gets verified.
