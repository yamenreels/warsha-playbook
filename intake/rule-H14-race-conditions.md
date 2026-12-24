# H14 - The check and the write are one statement, or the row is locked

**Status:** new held rule, intake only. Its skill is not written and cannot be until the trigger.
**Scope:** [server]
**Trigger:** the first endpoint that writes a limited resource: a ticket, a stock count, a credit, a seat, a signup, a discount code.
**Door:** instruction (reel, 24 Dec 2026).
**Batch:** reel `DhTOFHIIDV8`, item 1 of a ten-part series.

## The rule

No request reads a value, decides in code, and then writes it back. The decision and the write are one statement the database performs atomically, or the row is locked for the duration. A check that happens in application code between two requests is a check that two requests can both pass.

## Where it comes from

- Reel `DhTOFHIIDV8`, 24 Dec 2026, 87.0 s, 1080x1920, Arabic (Gulf), by الحسن الشريف / تطبيقات وأتمتة متاجر (store apps and automation). Watched on 24 Dec 2026: audio transcribed at 16 kHz mono, four of seventeen frames read.
- His line: «لا تسوي الفحص في الكود، خل الداتابيس تفحص وتكتب بخطوة واحدة. خذ تذكرة واحدة بس إذا باقي واحدة» - do not do the check in code; let the database check and write in one step: take one ticket only if one remains. And the mechanism: «هذا ينجح لأن الداتابيس تقفل الصف وهي تكتب» - it works because the database locks the row while it writes, so «الطلب الثاني ينتظر وبعدها يشوف صفر» - the second request waits and then sees zero.
- The symptom he opens with: «توهم اشتروا نفس آخر تذكرة والاثنين وصلهم تأكيد وأنت ما عندك إلا تذكرة واحدة» - both think they bought the last ticket, both got a confirmation, and you had one.

## The check a lane runs

1. Every write to a limited resource is a single conditional statement (the `UPDATE ... WHERE remaining > 0` shape) or runs inside a row lock. A read-then-write pair in application code is the finding.
2. The test is two simultaneous requests, not a crowd: «ما تحتاج زحمة كبيرة، ضغطتين من واحد مستعجل تكفي» - you do not need a big crowd, two clicks from one impatient user is enough. Run them against a local copy, per 2.5, never against production.
3. The record shows the outcome for the losing request: a refusal with its own message, not a second confirmation.

## Why it is held rather than numbered

Warsha has no server, no database and no accounts: every card runs in the browser and nothing is written anywhere. A rule about transactional writes has no code to bind to, and writing it as an active rule would be the kind of rule nobody can execute that the held set exists to prevent. It becomes active on the day the first card takes a payment or holds a seat.

## The series, and what to expect from it

The reel is the first of ten, and it says so: «هذه 10 أشياء بتفضحها» - these are ten things that expose it - and closes by naming number two, «الصفحة اللي ترسل 501 استعلام عشان تعرض قائمة واحدة» - the page that sends 501 queries to display one list.

That second item is already H10 (one query, not one per row, from reel `Dg9t5OMBvCZ`). So the next reel in the series should arrive as a credit to H10 and not as a new rule, unless it carries something H10 does not: the number 501 is the shape of the problem, and H10 already says the fix. A lane reading this file before the next reel arrives should expect to write "credit" and not "new number", and should check the reel against H10 first.

## Relationship to the existing security rules

- 3.3 gives the agent that writes queries a read-only user. That is the opposite failure: an agent that cannot write cannot cause this one, and an agent that can write needs this rule.
- 7.20 (the lethal trifecta) is about data leaving. This is about data being written twice.
- Neither covers it, which is why it is a rule and not a footnote.
