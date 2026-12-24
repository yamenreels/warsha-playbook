# Playbook extraction - Arabic batch (1/1)

Sources surveyed: 7 Arabic accounts (Elzero Web School, Hsoub Academy, Faisal Al Anqoudi, Misara Hamed, Abdulrahman Gaoba, Abdelrahman Gamal, Codezilla) plus Ihsan Alapsi and Abu Ammar.

Items carried: 7 (6 new, 1 credit). Shape follows the reel extraction: rule, scope, source + link + date, the Arabic line it rests on, check, status.

---

## AR-1 | scope: agents | NEW

**Rule:** A technique read in a session must be applied in that same session; a lesson with no diff behind it counts as not learned.

**Source:** Osama Elzero / أسامة الزيرو, Elzero Web School (1.98M subscribers, Egypt), "نصائح مهمة جدا لك في مرحلة التعلم", https://elzero.org/%d9%86%d8%b5%d8%a7%d8%a6%d8%ad-%d9%85%d9%87%d9%85%d8%a9-%d8%ac%d8%af%d8%a7-%d9%84%d9%83-%d9%81%d9%8a-%d9%85%d8%b1%d8%ad%d9%84%d8%a9-%d8%a7%d9%84%d8%aa%d8%b9%d9%84%d9%85/ (undated article, read 2026-12-24)

**Arabic line:** "وكل ما تعلم معلومة جديدة قم بتطبيقها مباشرة فإن التطبيق هو أكثر شيء يزيد مستواك، وإذا لم تقم بالتطبيق العملي سوف تنسى كل ما تعلمته"

**Check:** at the end of a work session, every technique introduced has a commit or a test behind it; the session log shows the diff, not just the reading.

---

## AR-2 | scope: agents | NEW

**Rule:** State a rule as a concept, not as a tool, so it survives the tool being replaced.

**Source:** Elzero, "تعلم المفهوم وليس الشيء", https://elzero.org/%d8%aa%d8%b9%d9%84%d9%85-%d8%a7%d9%84%d9%85%d9%81%d9%87%d9%88%d9%85-%d9%88%d9%84%d9%8a%d8%b3-%d8%a7%d9%84%d8%b4%d9%8a%d8%a1/ (undated, read 2026-12-24)

**Arabic line:** "أهم شيء ليس هو تعلم اطار عمل معين Framework بل أهم شيء أن تقوم بعمل إطار عمل لنفسك"

**Check:** the rule text names no single framework or editor; if the site migrates stack, the rule still reads true without an edit.

---

## AR-3 | scope: agents | NEW

**Rule:** One specialty per lane; a skill carries one scope tag, never two.

**Source:** Elzero, "نصائح مهمة جدا لك في مرحلة التعلم" item 6, and "اتخصص في حاجة واحدة", https://elzero.org/%d8%a7%d8%aa%d8%ae%d8%b5%d8%b5-%d9%81%d9%8a-%d8%ad%d8%a7%d8%ac%d8%a9-%d9%88%d8%a7%d8%ad%d8%af%d8%a9/

**Arabic line:** "الاحتراف ليس بالكمية الاحتراف بالتخصص"

**Check:** every skill in the repo declares exactly one scope tag in its frontmatter; a skill tagged both site and agents fails review.

---

## AR-4 | scope: site | NEW threshold rule (check against the 5.x speed rules for overlap)

**Rule:** LCP under 2.5 s and FCP under 1.8 s, and name the LCP element before optimizing anything.

**Source:** Ali Alrohia, أكاديمية حسوب (Hsoub Academy), "مدخل إلى مؤشر أضخم محتوى مرئي LCP", 21 May 2022, https://academy.hsoub.com/programming/general/%d9%85%d8%af%d8%ae%d9%84-%d8%a5%d9%84%d9%89-%d9%85%d8%a4%d8%b4%d8%b1-%d8%a3%d8%b6%d8%ae%d9%85-%d9%85%d8%ad%d8%aa%d9%88%d9%89-%d9%85%d8%b1%d8%a6%d9%8a-lcp-%d9%81%d9%8a-%d9%85%d9%88%d9%82%d8%b9-%d8%a7%d9%84%d9%88%d9%8a%d8%a8-%d9%88%d9%83%d9%8a%d9%81%d9%8a%d8%a9-%d8%aa%d8%ad%d8%b3%d9%8a%d9%86%d9%87-r1561/

**Arabic line:** "إن القيمة المثالية لمؤشر أضخم محتوى مرئي أقل من 2.5 ثانية (أما بالنسبة لمؤشر FCP يجب أن تكون أقل من 1.8 ثانية)"

**Check:** field p75 LCP at or under 2.5 s; the LCP element is named in the record and is the element that was changed.

---

## AR-5 | scope: agents | NEW

**Rule:** The agent writes a plan first, and a human reads and corrects the plan before the first file is touched.

**Source:** Faisal Al Anqoudi / فيصل العنقودي (AI developer and security researcher, Oman), "دليل Cursor AI العملي", updated 2026-10-04, https://anqoudi.com/ar/guides/cursor-ai-guide

**Arabic line:** "اطلب من الذكاء الاصطناعي كتابة خطة أولاً، ثم اقرأها وصحّحها قبل أي تعديل"

**Check:** the session log holds a plan timestamped earlier than the first file diff, and the plan shows at least one human correction.

---

## AR-6 | scope: agents | NEW (conflicts with EN-4; both stand, disagreement named)

**Rule:** Every tool or MCP server gets the least permission the task needs; a wide-scope tool is a wide-scope accident.

**Source:** same guide, https://anqoudi.com/ar/guides/cursor-ai-guide (2026-10-04)

**Arabic line:** "امنح كل واحد أقل صلاحية يحتاجها، لأن وكيلاً بصلاحيات واسعة قد يسبب ضرراً واسعاً"

**Check:** a list of connected tools with their scopes exists, and no write or delete scope is granted that no task uses.

---

## AR-7 | scope: agents | CREDIT to 7.1 (artifact/evidence rule); adds the commit granularity

**Rule:** Read the diff before accepting it and commit after every step; the human stays the engineer.

**Source:** same guide, https://anqoudi.com/ar/guides/cursor-ai-guide (2026-10-04)

**Arabic line:** "اقرأ الفروقات قبل القبول، فأنت ما زلت المهندس" and "نفّذ commit كثيراً لتتمكن من الرجوع دائماً"

**Check:** at least one commit per accepted step, and a recorded diff read before the merge.

---

## Not carried, with the reason

- **Ihsan Alapsi**: the web-dev content resolves to promotion for a paid book; nothing with a check.
- **Abu Ammar**: one tool (the open-source SEO audit), already rule 6.4; nothing new beyond it.
- **Codezilla**: a curriculum, not rules; "study in order" is advice no check can prove.
- **Abdelrahman Gamal**: large Arabic frontend channel, but the posts are lesson series and career advice; no practice with a number.
- **Hsoub's other performance articles** (2017, 2022) translate English practice and carry no check the English sources do not carry better.
- **Misara Hamed and Abdulrahman Gaoba**: already fully mined by the reel pass (rules 5.5-5.8); no new post since.

## Coverage note

Arabic has a deep beginner-curriculum layer (Elzero, Codezilla, Hsoub) and a thin practitioner layer. Working Arabic practitioners publish in short-form video (Misara, Gaoba) and rarely in writing; Anqoudi is the one Arabic-language source with a written method for agentic coding. Arabic technical articles are largely translations of English posts, so most Arabic items will be credits to English sources rather than independent practice.
