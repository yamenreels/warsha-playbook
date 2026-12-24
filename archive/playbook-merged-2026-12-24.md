---
name: warsha-playbook
description: "The rules we build and run by. How a page, a card, a language and a deploy are built and reviewed on Warsha; how a lane's work is planned, gated, closed and kept; and how the site gets found in AI answers. Merged 24 Dec 2026 from 27 reels by Abdullah Al-Sayed (@3bdullah.alsayeed), one reel on agents, and one reel on GEO. Open it before shipping to Warsha, before writing a brief or a guide for a lane, and when someone asks what we hold to."
---

# The Warsha playbook

One file. Three sources, plus the reels read since, merged 24 Dec 2026 so that a rule, the reel it came from, the check that proves it and the lane that is held to it all live in one place.

| Source | What it is | Reels |
| --- | --- | --- |
| A | site and shipping rules | 27 reels by Abdullah Al-Sayed (@3bdullah.alsayeed), 11 Nov - 24 Dec 2026 |
| B | how we run agents and lanes | 1 reel, `DhLjuNqPeIe`, 24 Dec 2026, sent with "طبق دي على ال agent يلي تستخدمهم" |
| C | getting the site into AI answers | 1 reel, `Dblli8diIuQ`, 3 Aug 2026, sent with no words |
| D | a paid guide for sale, no method | 1 reel, `DexhW0bid8A`, 24 Dec 2026, 36 s, sent with no words |
| E | a free audit tool, name withheld | 1 reel, `Df_gpmQDMZq`, 24 Dec 2026, 27.1 s, sent with no words |
| F | speed, five items | 1 reel, `Dg9t5OMBvCZ`, 24 Dec 2026, 35.3 s, by @a__gaoba |
| G | speed, five mistakes | 1 reel, `Dg0YG3UjKtf`, 24 Dec 2026, 38.8 s, by @misarahamed.webdeveloper |

## 0. How to use this file

**The stack these rules are written against** (24 Dec 2026): Warsha is a static site on Cloudflare Pages, 311 apps, Arabic-first (`/ar/`) with an English side (`/en/`), offline-capable, no server, no database, no accounts.

**Scope tags.** Every rule says where it applies, in the rule itself, so nothing is split into halves that never talk to each other.

- **[site]** the thing we ship: a page, a card, a language, a header, a deploy.
- **[agents]** how a lane works: the guide, the brief, the check, the close, the file.
- **[both]** the same rule read on both sides, stated once.
- **[server]** needs a backend, a database, accounts or payments. The trigger is named on the rule; until the trigger, it is held, not obeyed.
- **[paid]** needs an account that costs money. Money is his to approve, never a lane's and never Main's.

**Two doors into this file, and they are not the same door.** (Reel `DhLjuNqPeIe`, 24 Dec 2026.)

A **rule** enters because something broke. The incident is the evidence, the rule exists so it does not recur, and the section carries the failing line or the number that made it a fact.

A **guide** enters before the work. It is the procedure for a job we already know how to do, and its acceptance check is what keeps it from being a guess.

Neither door absorbs the other. A file of incidents with no procedures trains the next lane by punishment, and a file of procedures with no incidents has no reason to be believed. Every rule here says which door it came through: **Door: incident.** or **Door: instruction.**, and an instruction names its source and its date, because a rule from a defect and a rule from a person are not the same authority. Where both are true it says both: "Door: incident, confirmed by instruction (his, 24 Dec)."

**Every rule carries four things**: the reel (code and date), his Arabic line, a gloss in English, and a check. Where a rule is my reading of a reel rather than his sentence, it says **my reading**. Where it came from Main rather than a reel, it says **Main's reading**. Where it is here because he said to merge it and there is no artifact yet, it says **no artifact yet** and the next lane brings one back.

**How to cite a rule.** Quote its number (e.g. 7.1) in the brief, the review and the close, so the next person can find the reel behind it.

**Every reel he sends lands here the same way.** The routine is in section 12: get the media, watch it, read it against this file, and then add a rule, add a credit to an existing rule, or record why it is not a rule. Nothing arrives as a new appendix.

---

## 1. Language, before anything else [site]

This is the reel that lands hardest on Warsha, because Warsha already does most of it and gets several parts wrong. Reel `DhVJ4CBkXj4` (24 Dec 2026), caption "Multi language".

He opens: «الابليكيشن بتاعك نجح وقالك عميل من فرنسا بس كل الزراير مكتوب عربي» - your app succeeded and a client from France shows up, but every button is written in Arabic.

**1.1 - No user-facing string lives in code. [site] Door: incident.**
«اكبر غلطة انك تكتب الكلام جوه كود» - the biggest mistake is writing the words inside the code, "تسجيل الدخول" sitting on the button: every new language makes you go through the code again.
One file per language, a key on one side and the translation on the other; the code knows only the key.
*Check:* grep the built HTML and the source for Arabic and English sentences outside a strings file. Any hit is a defect. On Warsha: the `/ar/` homepage ships a description wrapped in literal quote marks - `"افتح ملف Word أو Excel أرسله لك أحد واقرأه هنا، ثم اطبعه PDF. ولا يُرفع أي شيء."` - a string pasted with its punctuation, exactly the class of defect this rule catches.

**1.2 - Resolve the language in a fixed order, and fall back to English. [site] Door: incident.**
«من اعدادات حسابه ولو ملوش اعدادات تخدها من لغة المتصفح ... ولو اللغة دي مش عندك ارجع على الانجليزي وده اسمه fallback» - the account setting first, then the browser's language from the request, then fall back to English.
Warsha has no accounts, so the order is: URL path, then `Accept-Language`, then English.
*Check:* ask for `/` with `Accept-Language: en` and with `ar`; the document served must carry the matching `<html lang>` and the matching content. **On Warsha today it does not** - see 8.1.

**1.3 - Names that come from data are not in the JSON file. [site / server] Door: incident.**
«اسم المنتج اللي جاي من الديتابيز ده مش هيتحط في ملف JSON بتعمله جدول translations في المنتج واللغة والاسم» - a product's name from the database does not go in the JSON; you make a translations table keyed by product and language.
Static version: an app's title and description live once per language next to the app, not duplicated inside two hand-edited pages.
*Check:* every app slug must have a title and a description in both languages from one source. On Warsha the two homepages list different apps, which is the same defect one layer up - see 8.2.

**1.4 - Arabic reads right to left, and that is a layout rule, not a font. [site] Door: incident.**
«ما تنساش ان العربي بتقري من اليمين للشمال يعني لازم RTL» - don't forget Arabic reads right to left, so RTL is required.
*Check:* `dir="rtl"` on the Arabic document, and no page that renders Arabic with LTR alignment, reversed punctuation, or mirrored icons that carry meaning.

**1.5 - Dates, numbers and currency are per-language, not per-site. [site] Door: incident.**
«التاريخ والأرقام والعملة كل بلد بتكتبهم بطريقة مختلفة» - the date, the numbers and the currency are written differently in every country.
*Check:* pick one digit convention per language and hold it. Warsha's Arabic pages currently mix Latin digits (`10 كيلو`) with Arabic text; that may be the intended choice, but it must be a choice, applied everywhere, not per card.

---

## 2. What the browser receives [site]

Reel `DgAcYfPEvD0` (21 Nov 2026): «بتقول لـ Claude "أمّن الـ app"؟ هو مش عارف يعني إيه» - you tell Claude "secure the app" and it does not know what that means. He reads a 27-item prompt instead. The items that survive on a static site:

**2.1 - No secret in anything the browser receives. [site] Door: incident.**
«أي مفتاح في متصفح أي حد بيشوفه» - any key in a browser, anyone can see it.
*Check:* grep the built output for key-shaped strings (`sk-`, `AIza`, `ghp_`, bearer tokens); a hit is a red gate, not a review note.

**2.2 - Security headers are set, and tightened. [site] Door: incident.**
He lists «حط سكيورتي هدرس» (set security headers), «أمن كوكيز السشن» (session cookies) and CORS.
*Check:* Warsha already sends `content-security-policy`, `referrer-policy: strict-origin-when-cross-origin` and `base-uri 'self'`. But the CSP it sends today is `script-src 'self' 'unsafe-inline' 'unsafe-eval'` - the two words that make a CSP mostly decorative. Rule: `'unsafe-eval'` may not be in the served header unless a card needs it, and each card that needs it says so in its own record. The gate's own blind spot, found today: dropping a card from the exception list stays green because the header and the check read the same file, so the deploy step must be a canary on the live paths, not a header count.

**2.3 - Look for exposed files and secrets in git history, and rotate what you find. [site] Door: incident.**
«دور على ملفات مكشوفة، افحص تاريخ جيت عن مفاتيح مسربة، وبدّل أي مفتاح مسرب» - look for exposed files, scan git history for leaked keys, and replace any leaked key.
*Check:* `/\.env`, `/.git/config`, `/.DS_Store`, source maps that name private paths, and a `git log -S` pass for key shapes before a release.

**2.4 - Unused packages and stale dependencies are attack surface. [site] Door: incident.**
«حدّث الديبندنسي الضعيف، امسح الباكجز اللي مش مستخدمة» - update the weak dependency, delete the packages you do not use.
*Check:* the build lists every dependency it actually imports; anything else is removed in the same release.

*(The fifth item of this reel, "It is done is not a security result", is now rule 7.1, because it is the same rule as the artifact rule from the agents reel.)*

---

## 3. The database, and the one command that ends the company [server]

Reel `DgH9ceND0-W` (24 Nov 2026): «أمر واحد كلود كود بيكتبه في ثانية ممكن يمسحلك الداتابيز كلها في البرودكشن» - one command Claude Code writes in a second can wipe the whole production database. **Trigger for all four: the first table we own.** Until then they are held, not obeyed.

**3.1 - Deletion is blocked at the tool, not by asking nicely. [server] Door: incident.**
«منع الحذف: تقفل الـ DROP والـ TRUNCATE بهوك» - block DROP and TRUNCATE with a hook, so the command stops instead of running.

**3.2 - Every migration runs in a transaction. [server] Door: incident.**
«الترانزاكشن الإجباري: كل ميجريشن يبدأ بـ BEGIN وينتهي بـ COMMIT» - so a mistake is undone in a second without dropping a table.

**3.3 - The agent that writes queries gets a read-only user. [server] Door: incident.**
«يوزر Read Only يقرأ السكيمة بس» - it reads the schema, writes the right query and fixes indexes without touching one production row.

**3.4 - Anything that runs on production is measured with EXPLAIN ANALYZE first. [server] Door: incident.**
«القاعدة الرابعة: يكبر ويشغل EXPLAIN ANALYZE ويكشف البطء قبل ما يعتمد الكود» - because a missing index is the other way one command takes the site down.

---

## 4. Shipping without an outage [site]

Two reels, read together: `DgfkidthWph` (3 Dec 2026, Blue-Green and Rolling Update, 247 likes - his most-liked engineering reel) and `DgkkP3Khis_` (5 Dec 2026, Canary).

His three rules for a zero-downtime deploy: a health check that a server does not receive traffic until it passes; migrations that are compatible with the old version; graceful shutdown that finishes in-flight requests before the process leaves.

**4.1 - A deploy is only zero-downtime if the old thing still works while the new thing starts. [site] Door: incident.**
Canary in his words: «النسخة الجديدة بتروح لـ 5% بس من اليوزرز ... ولو حاجة باظت ترجع الخمسة في المية دول بس» - the new version goes to 5% of users, and if something breaks you roll back only those 5%.
**My reading, static form:** on Pages, the equivalent is that an old cached page must keep working against the new deploy. Nothing a shipped page references may be deleted in the same release, and retired slugs keep redirecting. Warsha already has a retired-slug gate; this rule is why it exists, and it should be quoted there.
*Check:* delete nothing from `site/` that a page published in the last N days still links to; the retired-path gate is the enforcement.

**4.2 - Backward-compatible before you cut over. [site] Door: incident.**
«الميجريشن بتاعت الداتابيز تبقى متوافقة، متمسحش شكل قديم لسه نسخة قديمة بتستخدمه» - the migration must be compatible; do not delete an old shape the old version still uses.
*Check:* the map-versus-disk gate answers half of this; the other half is that a renamed path keeps an alias for at least one release.

---

## 5. Speed, and knowing before the user does [both]

**5.1 - A backup on the same machine is not a backup. 3-2-1. [site for the repo, server for data] Door: incident.**
Reel `DgnAGkZh4tG` (6 Dec 2026): «الباك اب على نفس السيرفر = مفيش باك اب» - a backup on the same server means no backup. Six steps; the last is the strong one: «النسخة بتطلع بره السيرفر خالص ... ولو الرفع فشل السكريبت يفشل بصوت عالي» - the copy leaves the server entirely, and if the upload fails the script fails loudly.
And: «باك اب عمرك ما رجعته يبقى مش باك اب» - a backup you never restored is not a backup. Restore it monthly.
*Check:* the release record names where the offsite copy went and the date of the last restore that succeeded.

**5.2 - Alerts that wake someone, not a dashboard nobody opens. [both] Door: incident.**
Reel `Dfo7qWThqTr` (12 Nov 2026, 957 likes): «السيرفر وقع الساعة 3 الفجر وما عرفت منين؟ من الـ users» - the server fell at 3am and you found out from the users. Five steps: the app emits its own numbers; Prometheus pulls them; Grafana shows them; secrets are masked and short-lived; and the last one is the one that wakes you: «لو الأبلكيشن وقع مش هيغرأك بميت ألرت» - if the app is down, a hundred alerts will not save you; the alert has to arrive.
*Check:* for us the "alert" is the external per-file pass and the uptime check; the rule is that a green build is not evidence the site is up, and only the outside instrument can say that. The same rule on the agents side: a lane reporting green is not evidence, an instrument outside the lane is.

**5.3 - Report p95, never the average. [both] Door: incident.**
Reel `Dfm6XR2hgY0` (11 Nov 2026): «الافرج بيقولك ميتين مللي ثانية تمام، لكن البي نايتي فايف بيقولك إن خمسة في المية من اليوزرز مستنيين تلات ثواني» - the average says 200ms and everything is fine; p95 says 5% of users waited three seconds. And: break it with k6 yourself before users do, with a threshold that fails the test.
*Check:* any performance number we publish is p95 (or p99) with the sample size. An average is not a measurement we report, and the same holds for a lane's own numbers: "48 of 48 runs" without the distribution is an average in disguise.

**5.4 - Break it before a user does. [site for weight, server for load] Door: incident.**
Same reel: «حلّها إنك تكسر السستم بإيدك قبل ما اليوزرز يكسرونه» - break the system with your own hands before the users break it. k6 scripted users, 100 rising to 10,000, with a threshold that stops the deploy.

**What the page costs, from two reels that teach the same subject from two accounts.**
Reels `Dg9t5OMBvCZ` (35.3 s, @a__gaoba, AI Engineer) and `Dg0YG3UjKtf` (38.8 s, @misarahamed.webdeveloper, "شغل حقيقي" - real work). Both are five items long and they are not the same five: the first is about what the site ships and how you measure it, the second is the five mistakes most AI-built sites have. Read together they cover the subject, and their image items turn out to be complements rather than duplicates, which is why 5.5 carries both.
Both end in comment bait - «اكتب 31 في التعليقات» and «اكتب «سرعة» وهبعتلك الكود» - write a number in the comments and the file or the code comes by DM. The items are checkable and the bait is not, which is why the five become rules and the DM does not.

**5.5 - Images are the first cost: modern format, sized to where they render, and never lazy-load the one the visitor sees first. [site] Door: instruction (his, 24 Dec).**
`Dg9t5OMBvCZ`: «الصور خليها ويب بي أو أي في آي إف، واللي تحت حملها لما يوصل لها» - serve images as WebP or AVIF, and lazy-load the ones below the fold. `Dg0YG3UjKtf` says the same from the other side: «صورة الهيرو عليها Lazy Load، شيلها خليها تحمل الأول» - the hero image has lazy load on it; take it off so it loads first. And its own file listing shows why the format alone is not the rule: a 544 KB `logo.png` beside a 404 KB `service_1.webp`, both wrong.
The two reels say one rule, so this is one rule with both credited: format **and** bytes **and** the loading attribute, on the image that is the first thing seen.
*Check:* the first image's format and byte count; `loading="lazy"` absent on the LCP image and present on images below the fold; a before and after byte count in the same record.

**5.6 - Ship only the JavaScript the page uses, and never let it block the first paint. [site] Door: instruction (his, 24 Dec).**
`Dg9t5OMBvCZ`: «شيل المكتبات اللي ما تستخدمها وقسم الجافا سكريبت على الصفحات» - remove the libraries you do not use and split the JavaScript per page; its frame names what was being removed (react, icons, forms). `Dg0YG3UjKtf`: «السكريبتات بتوقف الصفحة، حط عليها Defer» - scripts stop the page; put defer on them, with the before and after side by side in `index.html`.
*Check:* the page's total script bytes; no blocking script in the head (`defer` or `type="module"`); the unused-library count is zero, which is 2.4 read as weight rather than as attack surface.

**5.7 - Fonts swap, and a third-party embed loads when the visitor reaches it, not before. [site] Door: instruction (his, 24 Dec).**
`Dg0YG3UjKtf`: «الخطوط، ضيف Font Display Swap» - add font-display swap, so text is readable before the font arrives. And the map: «خريطة جوجل بتحمل 400 كيلو حتى لو محدش نزل لتحت، حملها لما الزائر يوصلها» - Google Maps loads 400 KB even if nobody scrolled down; load it when the visitor gets there. Its frame puts the measured cost on screen: 85 KB + 99 KB + 73 KB = 417 KB before anyone scrolls, replaced with `data-src` plus an IntersectionObserver.
*Check:* the computed `font-display` is `swap`; every third-party iframe or embed is deferred (`data-src`, `loading="lazy"`, or an observer); the transfer before first scroll is measured, not estimated.

**5.8 - Measure the visitor's device, not yours. [both] Door: instruction (his, 24 Dec).**
`Dg9t5OMBvCZ`, fifth item and «أغلب الناس ينسونها» - most people forget it: «قيس سرعة المستخدمين الحقيقيين، لأن جهازك السريع يكذب عليك» - measure the real users' speed, because your fast machine lies to you.
This is 5.3 seen from the other end: p95 says which users waited, this says whose device the number came from. On our side the lab instrument is the weight gate on the shaped 3G profile, and a run on an unshaped connection is not evidence of anything.
The figure he puts on screen for why it matters is third-party and quoted with its source rather than adopted: web.dev, «the BBC found they lost an additional 10% of users for every additional second their site took to load».
*Check:* every speed claim we publish names the profile or the field source beside the number. "It loads fast here" is not a measurement.

---

## 6. Getting found in AI answers [site]

Reel `Dblli8diIuQ` (3 Aug 2026, 73.2 s, Egyptian Arabic, by Mohamed Shaban @marketingwithshaban), caption «ازاي تخلي موقعك يظهر في نتايج البحث في منصات الGEO؟». He sent it with no words; the rules below are what survived my own check of them, which is why one of his eight items is a correction rather than a rule. **Door: instruction** (his instruction was to merge it), **no artifact yet** for the whole section: the reel measures nothing, cites nothing, and names no site that moved.

**6.1 - GEO is the same job as SEO with a different reader, and the reader is a model. [site] Door: instruction, no artifact yet.**
His framing, three lines that belong together: «الـ GEO أو الـ Generative Engine Optimization باختصار هو ده الأبديت الجديد بتاع الـ SEO» - GEO is the new update of SEO; «زمان العميل كان بيروح لجوجل يسأله قبل ما يشتري أي حاجة، دلوقتي بقى في عملاء كتير بيروحوا لمنصات الـ AI» - the buyer used to ask Google before buying, now many buyers ask an AI; «فلو مش موجود في إجابته اتأكد إنك مش هتكون موجود في السوق خالص» - if you are not in its answer you are not in the market at all.
**My reading:** the claim is a pitch and the reel gives no evidence for it, but the operational half is checkable and cheap: ask an AI the question a buyer would ask, and see whether warsha is in the answer. That is a measurement we can take without buying anything, and it is the only part of this section that is [now] at zero cost.
*Check:* one question per card category, asked of one AI platform, with the answer kept verbatim and the date. "Not cited" is a result, not a failure.

**6.2 - Write the page so an answer engine can quote it. [site] Door: instruction, no artifact yet.**
«علشان شركتك تظهر في إجابات المنصات اللي زي Claude وChatGPT لازم تغير طريقة كتابة المحتوى على الويبسايت بتاعك» - to appear in those answers you have to change how the site's content is written. He states it and never teaches it, so the method below is **my reading**, held to the same rules as everything else in this file.
What it means for a card: the first paragraph answers the question the card exists for, in the language of the page, in one or two sentences, with no preamble; the facts an answer would need (unit, formula, limit, refusal) sit in text, not only in a control; and the page says who it is for. This is compatible with 1.1 - the paragraph is a string in the strings file like every other string.
*Check:* take one card, read its first paragraph aloud as an answer to "how do I do X", and see whether it stands alone. If it needs the widget to make sense, it fails.

**6.3 - Track before you rewrite, and do not buy a tracker until the free check says you need one. [site] [paid] Door: instruction, no artifact yet.**
His method is a tool, not a technique: «عندك كذا تول هتربط موقعك بيهم» - there are tools you connect your site to. He names three. What each one is, checked on 24 Dec 2026:
- **Searchable** (searchable.com): AI-visibility tracking, prompt sets, citations, sentiment. Real, and priced at 125 USD/month on Pro and 400 on Scale, from its own pricing file. That is 1,500 a year at the bottom.
- **Ahrefs Brand Radar**: real, and it tracks 500M+ prompts across seven platforms including AI Overviews, ChatGPT, Gemini, Perplexity and Claude (ahrefs.com/brand-radar). His claim that it is «أرخص تول في التلاتة» - the cheapest of the three - depends on which Ahrefs plan carries Brand Radar, which I did not establish.
- **Perplexity**: does not survive. He says it will give «Insights عن متوسط البحث عن الكلمة اللي ليها علاقة بمجالك» - search-volume insight for your field's keywords. Perplexity is an answer engine, not a keyword-insight product; the visibility tracking of Perplexity is sold by third parties (get3rd, Peec, Sona and others). **A rule that sends a lane to a product that does not do the thing is worse than no rule, so this one is recorded as a correction, not a recommendation.**
*Check:* before any subscription, 6.1's free check has to show a gap worth paying to close. Money is his to approve; a lane brings him the price and the recommendation, never a started trial. 6.4 is how that free check gets run.

**6.4 - Audit with a free, open-source tool before you buy a tracker or rewrite a page. [site] Door: instruction (his, 24 Dec), no artifact yet for the reel; the tool is checkable at install.**
Reel `Df_gpmQDMZq` (24 Dec 2026, 27.1 s, Gulf Arabic): «جربنا أداة مجانية على جيت هاب عليها أكثر من 30 ألف نجمة، تفحص موقعك بشكل كامل وتعطيك تقرير مفصل وخطة كاملة شنو تصلح أول عشان يتحسن ظهورك على جوجل» - a free tool on GitHub with 30k+ stars that audits the site completely and gives a detailed report and a full plan of what to fix first; «تشتغل داخل كلاود كود وتثبتها بثلاث أوامر بس» - it runs inside Claude Code and installs in three commands. Then the catch: «حط أي إيموجي بالتعليقات وتوصلك على الخاص» - drop any emoji in the comments and it reaches you by DM, so **the reel never names the tool.**
The name is in the reel's own frame: a Claude Code terminal listing eight background agents (seo-technical, seo-content, seo-schema, seo-performance, seo-visual, seo-geo, seo-agentic, seo-sxo). That list matches claude-seo (github.com/AgriciDaniel/claude-seo), which a third-party index listed at 35,936 stars on 16 Dec 2026. **My reading, not his sentence, and not carried forward as fact:** the star count, the licence and the repo are checked at the moment of install per 7.11, and the run records them.
The rule: the first pass on any search or AI-visibility question is a free audit that runs read-only and prints a prioritized list; a subscription is considered only after that list exists (6.3). The audit reads the live site and writes a report; it does not modify the tree.
*Check:* the report is kept with its date; the top three fixes are quoted in the order the tool gave them; one of them is applied and re-measured; and the repo's star count and licence are recorded beside the run. If the audit covers GEO and agent readiness as well as technical SEO, that is the same free instrument 6.1 needs.

---

## 7. How the work gets made [both]

This section is where the site rules and the agent rules meet, and most of it is one rule read on two sides rather than two rules that happen to sound alike.

**Where these come from.** Every rule in this section that does not name another reel comes from the agents reel `DhLjuNqPeIe` (24 Dec 2026), the one he sent with «طبق دي على ال agent يلي تستخدمهم» - apply this to the agents you use. Rules 7.10 to 7.13 name their own reels from the site set. 7.9 is Main's reading, not his sentence, and says so.

**7.1 - A claim carries its artifact, not only the incident. [both] Door: incident, confirmed by instruction (his, 24 Dec).**
His line: «شو الخطوات، شو الأمثلة، وكيف بنعرف إن النتيجة صح» - the steps, the examples, and how we know the result is right. From the security reel `DgAcYfPEvD0` (21 Nov 2026): «كلود بيحب يقول خلصة من غير ما يجرب ... اعمل ريفيو كامل، اختبر كل حاجة، وطلعلي تقرير» - Claude likes to say it is done without trying it; do a full review, test everything, give me a report. From the design reel `DfuKE6jgpy3` (14 Nov 2026): «كلود بيقول لك خلص وهو عمره ما شاف الموقع» - Claude says done without ever having seen the site.
One rule, three applications: a **rule** in this file carries the failing line or the number beside the incident; a **security claim** carries the command and its output in the same record; a **visual result** is inspected as pixels before it is reported, never as a coordinate or a DOM state.
*Check:* every close names the artifact that proves it - the failing line, the number, the fetched page, the screenshot. A claim with no artifact is unproven, whatever was reported about it.

**7.2 - The acceptance check is written before the lane runs. [agents] Door: incident, confirmed by instruction (his, 24 Dec).**
His line: «وكيف بنعرف إن النتيجة صح» - and how we know the result is right.
Every brief ends with the check that says the job is done right: a number, a read-back from the source, a sample page fetched. If the check cannot be written before the work starts, the task is not ready for a lane.
Worked example: the direction rule was given as a check before the card was cut - "the output field's computed direction is ltr, and the first character of the first line sits at the field's left edge" - and the lane reported against it with the measured number ("the first character of the output sits 254px from the left edge of a 362px field") rather than describing the fix. The same brief asked for the check to be watched failing, which is the only reason the number means anything.
*Check:* the check is in the brief with the task; the lane reports against that check, not a new one; if it changes mid-run, the change and its reason come before the report.

**7.3 - Write the guide before you build the agent, and do not let the agent stand in for it. [agents] Door: instruction (his, 24 Dec).**
«لا تبني الـ Agent قبل ما تكتب الـ Playbook» - don't build the agent before you write the playbook, and «بس انتبه، الـ Agent مش بديل عن الدليل» - the agent is not a substitute for the guide.
The analogy: «تخيل موظف جديد جاي يشتغل بشركتك» - imagine a new employee coming to work at your company; the first thing you hand them is a clear guide for the task.
Worked example, from our own lanes: four standing lanes ran with no guide file at all - reels (12 episodes), سوالف المكتب (24), IG engagement, site - with the procedure living in a cron prompt and in the lane's memory of yesterday. That is a guide spoken once and lost when the run ends.
*Check:* a delegation that names repeated work names a guide file too. If there is no guide, the first run writes one.

**7.4 - A guide has three parts: steps, examples, acceptance. [agents] Door: instruction (his, 24 Dec).**
«دليل واضح للمهمة، شو الخطوات، شو الأمثلة، وكيف بنعرف إن النتيجة صح» - a clear guide for the task: the steps, the examples, and how we know the result is right.
Acceptance is 7.2. The part we keep skipping is examples: a worked case with the real numbers, so the next lane does not have to invent one.
*Check:* a guide with no worked example is a draft (see 7.8), not a guide.

**7.5 - A skill is the same guide, loaded on demand. [agents] Door: instruction (his, 24 Dec).**
«الـ Skill نفس فكرة الدليل بس بطريقة أذكى» - the skill is the same idea of a guide, but smarter: metadata always visible for discovery, instructions loaded when relevant, references and scripts only if needed. «يعني مش مضطر تحمل كل التفاصيل من البداية» - so you don't have to load all the details from the start.
*Check:* a guide that a lane can only reach because Main named it in the delegation is not a skill yet; this file exists so that stops being true.

**7.6 - The ladder is guide, then skill, then agent. [agents] Door: instruction (his, 24 Dec).**
«إذا صرت تستخدمه بشكل متكرر حوله لـ Skill، وإذا المهمة بدها قرارات وأدوات وخطوات متعددة ضيف Agent فوقه» - if you start using it repeatedly turn it into a skill; if the task needs decisions, tools and several steps, add an agent on top. Closing slide: «الدليل أولاً» - the guide first.
Worked example: 24 episodes in, the episodes lane still starts from a cron prompt. No lane has graduated, because nobody wrote the rung below it.
*Check:* when a lane has run the same job three times, the next run opens the guide by name instead of restating the procedure in the prompt.

**7.7 - The agent is the executor, and refusing is part of the job. [agents] Door: instruction (his, 24 Dec).**
«الـ Agent فهو المنفذ نفسه، بياخذ المهمة، بيخطط، بيقرر الخطوة اللي بعدها، وبيستخدم الأدوات» - the agent is the executor: it takes the task, plans, decides the next step, uses the tools.
**My reading, from our own evidence:** our lanes do something his model has no slot for - they refuse and escalate. The site lane stopped at the commit with "I have no Warsha source tree" instead of producing something plausible. That refusal is the behaviour worth protecting, not a failure to be smoothed over.
The same practice, in the words of the ad reel `DexhW0bid8A` (24 Dec 2026), which sells a file for Claude Code or ChatGPT that «يفحص الكود خطوة بخطوة وما يعدل شيء إلا بعد إذنك» - checks the code step by step and changes nothing without your permission. That is this rule plus the approval rule, which is why the reel is credited here and adds no rule of its own.
*Check:* a lane that cannot do the job says so with what it checked, and does not substitute a plausible-looking result.

**7.8 - A guide in one lane's box is a draft until it reaches the copy the other lanes pull. [agents] Door: incident.**
His line: «بتحطه ضمن ملفات وتعليمات الـ Project عشان يضل مرجع له بمحادثات المشروع» - put it among the project's files and instructions so it stays a reference for it in the project's conversations.
A guide only one lane can open changes nothing for the others.
Worked example, as it stands today: the site rules from 27 reels were written to one lane's box and reported delivered twice, while the shared skills directory is read-only in the lanes' boxes, so no other lane could open them. This merged file is the repair; until it is in the copy the lanes pull, it is itself a draft, and its report has to say so in the same sentence.
*Check:* the report that says a guide is done says where it lives and which lanes can open it; if no other lane can, it calls it a draft.

**7.9 - Closeout writes the steps back. [agents] Door: instruction (Main's reading of the agents reel, adopted 24 Dec).**
When a lane finishes a job it has done before, the procedure it actually followed goes back into that job's guide at closeout, with every place it diverged from the last run named. A guide stays true only if the runs keep correcting it, and the divergence is the part worth writing: the steps nobody had to change are already right.
Worked example: ep12 diverged twice - one line re-recorded because a single word did not survive the transcript read-back, one plate re-cut because the wording changed. Both belong in the guide. The four lines and four plates that were untouched do not.
*Check:* at closeout, name the divergences; write each one into the guide as a step or a correction; a divergence that repeats twice becomes a rule here, with its incident.

**7.10 - Hold the direction in a file, not in a prompt. [both] Door: incident.**
Reel `DfuKE6jgpy3` (14 Nov 2026): «مهما تكتب له "صمم تصميم احترافي" هيطلع لك نفس الشكل» - however much you write "make it look professional" you get the same shape, because the model writes the most probable thing, which is the average of every site it saw. Five tools instead of a design team: a front-end design direction, a design-guidelines reviewer, a design system in one file every page references, an image-to-code pass, and a real browser that clicks and looks before saying done.
Reels `Df7CAGNDyOA` (19 Nov 2026, six animation styles) and `DfzUaJ1j38v` (16 Nov 2026, five skills): «البرومبت ثابت وانت بتغيّر الكلم بس» - the prompt stays fixed, you change only the words. Pick the direction first (fonts, colours, layout), then hold it.
One rule on both sides: a card's look and a lane's procedure are both a file that is held and referenced, not a paragraph rewritten per run.
*Check:* a card points at the design file rather than restating it; a lane points at its guide rather than restating the steps.

**7.11 - Read a plugin's repo before you install it. [both] Door: incident.**
Reel `Dfw1xdTjGBB` (15 Nov 2026): «قبل ما تطبها افتح الريبو واقرا هي مسموح لها تعمل إيه» - before you install it, open the repo and read what it is allowed to do, because some of them can run commands on your machine.
*Check:* the release record names the plugin and what its repo says it may do; an unread plugin is not installed.

**7.12 - Five steps from one line to a video. [site] Door: incident.**
Reel `Df9mzFGjS-b` (20 Nov 2026): a skill folder, a one-line brief, then hook, voice, per-scene burn-in and a caption that follows the words, weak scenes cut before you see them.
*Check:* the five steps exist as files in the job's guide, not as a sequence remembered by the lane.

**7.13 - Plan first, test first. [both] Door: incident.**
Reel `DfzUaJ1j38v` (16 Nov 2026): a writing-plans skill before a line of code, a test-first skill after it - «الإختبار الأول وبعدين الكود فبيمسك الغلط بدري» - the test first, then the code, so the mistake is caught early.
*Check:* the plan is a file before the first edit; the check from 7.2 is watched failing before the fix.

---

## 8. Warsha today: the four changes [site]

The four changes with the best ratio of effect to work. Each one is a page or a gate we already have, and each one is a defect that could be seen from outside without a browser.

**Status, 24 Dec 18:32, from the site lane's own report and not re-measured here:** 8.1 and the first half of 8.4 are built and proven on a local build (stamp `32404c484c977b85`, 4,344 files) and **not deployed**; live is still stamp `7459297`, built 12:15Z. 8.2 and 8.3 are untouched.

**8.1. The root serves an Arabic document to everyone, and the hreflang says the default is English. [rule 1.2]**
Measured 24 Dec 2026: `https://warsha-4ye.pages.dev/` returns 200 with `<html lang="ar" dir="rtl">` and the Arabic title, while `/en/` returns `<html lang="en" dir="ltr">`, and `/ar/` declares `hreflang="x-default" href=".../en/"`. So the document a search engine or an English browser gets at `/` is tagged Arabic and disagrees with our own x-default.
*Fix:* decide what `/` is - a redirect to `/en/` or to `/ar/` chosen by `Accept-Language`, or an English document - and make the tag, the title and the hreflang agree. Touches the root document, `_redirects` and `sw.js` (the offline cache must not pin the wrong language at the root).
*Cost:* small, one route. *Effect:* the first thing a non-Arabic visitor and every crawler sees.

**8.2. The two homepages list different apps. [rule 1.3]**
`/` (English) lists, under "Files you were sent": Blank pages, PDF to images, a file's fingerprint, file splitter, zip, booklet. `/ar/` lists, under «ملفات وصلك»: ضاغط الصور, قارئ PDF, قارئ Word و Excel. Different sets, different order, different categories. A visitor who switches language sees a different site.
*Fix:* one list per language generated from the same app records, and a gate that compares the set of app slugs each homepage links and fails when they differ. Touches the two homepage templates and the build; reuses the machinery the retired-path gate already has.
*Cost:* one gate plus one data source. *Effect:* it makes every future card's two languages provably in step, which is the whole of section 1.

**8.3. Strings are shipped with their punctuation, and the key sets are unchecked. [rule 1.1]**
The Arabic homepage ships a description wrapped in literal double quotes. That is a string pasted with its quotation marks, and it means nobody is diffing the string files.
*Fix:* a gate that fails when the `ar` and `en` key sets differ, when a value is empty, or when a value begins and ends with a quote character. Touches every card's strings plus the shell page; cheap, and it catches the class rather than the instance.
*Cost:* one gate. *Effect:* the same class of defect the map-versus-disk gate closed, one layer up.

**8.4. The CSP we serve is mostly decorative. [rule 2.2]**
`script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' blob:`. Two of those words mean the policy cannot stop an injected script.
*Fix:* a gate that fails if the served header contains `'unsafe-eval'` while no card's record claims it, and a second pass that removes `'unsafe-inline'` by moving handlers out of the HTML. Touches `_headers` (site-wide) and any card that truly needs eval.
*Cost:* medium - the first attempt will find cards that need the exception. *Effect:* it is the only one of the 27 checks that is a served-header change with site-wide reach.
The step after it, named so it is not a surprise: 212 of the 251 remaining inline blocks are piskel alone, so dropping `'unsafe-inline'` is a decision about one app, not a chore across eleven. Three shapes, each to be costed before it becomes his question: refactor the inline out of a vendored app, path-except it like the six eval apps, or quarantine it.

Not in the four, but next: p95 in any perf number we publish (5.3), and an offsite restore date in the release record (5.1).

---

## 9. Held for the day the stack changes [server]

Each of these is real engineering from a reel, and none of it is something a static site can do today. The trigger is the day we put a backend behind any card - a database, accounts, or a payment.

**H1. Circuit breaker.** `DhQASYhHUlB` (22 Dec 2026): «الأسنسير عطلان» - the lift is broken, and every new person presses the button and waits anyway. A circuit breaker notices repeated failure and stops sending requests, then tries one request, then closes again if it succeeds. Trigger: the first server-to-server call.

**H2. Domain-driven design.** `DhNbdCjDXjb` (21 Dec 2026): the domain is the work itself - accounts, transfers, balances - not the database and not the screens. «المهم الدومين ده ما يعرفش أي حاجة عن الداتابيز ولا الفريمورك ولا الـ API» - the domain knows nothing about the database, the framework or the API. Entities have identity; value objects are their values, immutable, and validate themselves: «لا يوجد فلوس بالسالب ولا يوجد إيميل من غير علامة» - no negative money, no email without an @.
*Partly usable now:* a card's core computation should be a pure function that does not import the DOM, so it can be recomputed in a test. That is **my reading** of his reel applied to a static card, not his sentence.

**H3. Biometric login.** `Dg-FiFcj-IO` (15 Dec 2026): the server never sees your fingerprint; it sends a challenge, the phone signs it with a private key in the secure enclave, the server verifies with the public key. And the anti-rule, which matters more: «تخزن الباسورد على الموبايل والبصمة تبقى مجرد true or false - ده مش أمان، ده ديكور» - storing the password on the phone and making the fingerprint a true/false is not security, it is decoration. On the web: passkeys, not a boolean.

**H4. Apple Pay and card data.** `DgplGdbBWqO` (7 Dec 2026): «رقم الكارت بتاعك عمره ما بيروح للماكينة» - your card number never reaches the terminal. A token per device in a secure element, a one-time cryptogram per transaction; a stolen shop database has no card number in it.

**H5. The six systems behind a Pay button.** `DgUx9BmDIu4` (29 Nov 2026): the card never touches your server (an isolated vault on AWS); idempotency keys so a dropped Wi-Fi does not charge twice; fraud scoring; a double-entry ledger where «ال twenty خرجين وال twenty دخلين لازم يساووا» - the twenty out and the twenty in must balance; webhooks signed with your secret, retried; and a database that resharded while running. Trigger: the first dirham we take.

**H6. Feature flags, and the one flag that never closes.** `DgFViufFTa7` (23 Nov 2026): a key per feature in the database, one line above the endpoint, the cache cleared, the front end hides the button, old links go home. And the strongest step: «أفلت الدفع ... اللي دفع دفعه بيكمبل» - switch off payments, but whoever already paid completes, and every flip is logged with who and when.

**H7. Docker.** `Dg4_6amhUf3` (13 Dec 2026): the cake you baked works in your oven and fails in your friend's, because the oven and the tray are different. Docker ships the cake with a small kitchen in the box: the container is the box, the image is the recipe.

**H8. Scaling, fifteen ways.** `Dg7g0FoAYW_` (14 Dec 2026, no caption): load balancer, CDN, caching, rate limiting, horizontal scaling, indexes, replication, sharding, consistent hashing, eventual consistency, queues, idempotency, microservices, circuit breakers, observability. Trigger: the first endpoint that more than one server serves.

**H9. Uber's dispatch.** `Df14YiNme8c` (17 Nov 2026): the last location of every driver in memory, an H3 hex grid instead of a square grid «المربع اللي في الركن أبعد من اللي جنبه» - the square at the corner is farther than its neighbour, one driver per car, a 15-second timeout then the next nearest.

**H10. One query, not one per row.** `Dg9t5OMBvCZ` (24 Dec 2026): «صلح الـ إن بلس وان، استعلام واحد بدل استعلام لكل سطر» - fix the N+1, one query instead of a query per row. Trigger: the first endpoint that reads a list from a database.

**H11. Cache the read that is asked for most.** `Dg9t5OMBvCZ` (24 Dec 2026): «اللي ينطلب كثير خزنه في ريديس» - what gets requested a lot, keep in Redis. Trigger: the first endpoint that measurably repeats the same read, with the hit rate in the release record so the cache is not assumed to be working.

---

## 10. Reels that did not become rules, and why

- `DfrlPEUDy0Z` (13 Nov 2026) - your first 100 users from your competitor's bad reviews. Growth, not site quality. His method: collect the ten most repeated complaints, make each one a short video using their exact words as the hook, then show the app solving it.
- `DgNE5uvDJR0` (26 Nov 2026) - using Claude wrong for animation; the fix is prompt libraries (Prompt Motion) rather than a rule about the site.
- `DgSm1E7BxvK` (28 Nov 2026) - 34 free AI providers behind one key. Tooling, and the security note in it is already covered by 2.1: «جهاز واحد متفتحوش على النت ... وقفل الـ CORS» - keep it on one machine, not open to the internet, and close CORS.

These are three of the 27 site reels. Everything else in sections 1 to 9 is traced to one of the other 24, or to the agents reel, or to the GEO reel.

**And one reel that teaches nothing: `DexhW0bid8A` (24 Dec 2026, 36 s, 1080x1920).** He sent it with no words, and it is an advertisement: «الناس بطلت تبحث مثل زمان، صارت تسأل تشات جي بي تي وجوجل إيه آي» - people stopped searching and started asking ChatGPT and Google AI - then a paid offer, «كتاب عربي ب 129 صفحة، 18 فصل و664 معلومة مفحوصة» (a 129-page Arabic book, 18 chapters, 664 checked facts) with a file for Claude Code or ChatGPT, and a call to action: «الرابط كامل مثبت عندي بالبايو» - the link is in my bio.
It is here rather than in a section because there is no method in it. Its premise is 6.1's premise, and its one practice is 7.7's, credited there. **No rule added.** What it does prove is worth writing down: an offer that looks like teaching, with numbers attached (129 pages, 664 facts), can still carry nothing a lane can act on, and the check is whether a rule can be written from it with a check of its own. If not, it goes here in one line and the file does not grow.

---

## 11. Where two sources conflicted, and how this file settled it

**11.1 The door.** The agents file only admits a rule after a run breaks, with the incident attached; the same reel says «الدليل أولاً» - the guide first, before the agent exists. Both cannot be the single door into one file.
*Settled by keeping both doors, as the reel's own structure already had it:* a **guide** enters before the work, a **rule** enters after an incident. A procedure that arrives with no incident is a guide, not a rule, and it lives in the job's guide file. That is why section 7's agent rules all say "Door: instruction" - they came from his sentence, not from a failure - and why 7.8, which did come from a failure, says "Door: incident".

**11.2 The artifact.** Every rule in this file is required to carry a failing line or a number, and the GEO reel has no artifact for any of its rules: no before and after, no site that moved, nothing cited. It cannot honestly enter by the same door as the rest.
*Settled by keeping the artifact rule and marking the gap:* section 6 carries **no artifact yet** on every rule, and the one item that failed its own check (Perplexity) is recorded as a correction rather than a recommendation. The alternative - dropping section 6 because it has no proof - would have thrown away the only free check in it, 6.1, which needs no subscription and can be run today.

**11.3 The trigger.** The site rules hold anything needing an account or a backend as [server], to be obeyed only when the stack changes. The GEO reel's whole method is "connect your site to these tools" now, and two of the three are paid subscriptions. The two sources disagree about whether an account is a trigger to wait for.
*Settled by splitting on money rather than on architecture:* GEO needs no backend, only an account, so its free half (6.1, and the writing rule 6.2) is [now]; its paid half is [paid], which in this file means his approval, not a trigger to wait for. A lane may run the free check and bring him a price; it may not start a subscription.

---

## 12. Adding a new reel [both]

The standing routine, by his instruction of 24 Dec 2026: every reel he sends gets downloaded, watched and turned into rules in this same file. Nobody re-decides the shape per reel, and nothing arrives as a new document.

**1. Get the media.** `yt-dlp` first. If Instagram answers 429, use the logged-in browser session: open the post, take the media id from the shortcode, read `/api/v1/media/<id>/info/` with the app id header, and download `video_versions[0].url` with the post as referer. Keep the mp4 and a 16 kHz mono wav.

**2. Watch it, do not only read it.** Transcribe the audio in Arabic. Sample frames about one every three seconds and read them for on-screen text, because the burned-in caption is often the only clean version of the line. The transcript is a draft: quote a line only when the audio and the caption or frame agree, and say in the rule when they do not.

**3. Read it against this file before writing anything.** Search the file for the claim, not the topic: a check, a p95, a language fallback, a read-only first pass. Then take one of three outcomes.
- **New rule**: a numbered rule in the matching section, with the four things (reel code and date, his Arabic line, gloss, check), its door, and its scope tag.
- **Duplicate**: add the new reel code to the existing rule's credit line and change nothing else. Two reels saying one thing is one rule with two sources, never two rules.
- **Correction**: a claim that fails a check is recorded as a correction inside the rule it touches, the way the Perplexity line sits in 6.3. A rule that sends a lane to something that does not do the thing is worse than no rule.

**4. If it teaches nothing, say so and stop.** An advertisement, a pitch, or a reel whose only content is a product goes to section 10 in one line with the reason. The test is whether a rule can be written from it that carries a check of its own; if not, it does not get a section, a summary or a paraphrase, and the file does not grow.

**5. Where it goes.** Into the numbered section that already owns the subject. A new section is a last resort, and a second file is never the answer.

**6. Close the loop.** Add a line to the change log at the end of section 13: date, reel code, and what happened (rules added, credits added, or rejected and why). The counts in a report are only worth something if the next person can see how they moved.

---

## 13. Provenance

**The 27 site reels** were downloaded with `yt-dlp` (public, no login), audio transcribed in Arabic with faster-whisper `small` (int8, CPU), the first frame of each OCR'd with tesseract `ara+eng` for the on-screen titles, captions taken from each post's description. Transcripts, captions and frame OCR are kept at `/workspace/ig/` (transcripts as JSON per reel code). The transcript is machine Arabic from Egyptian dialect and garbles technical loanwords; the quotes above were checked against the on-screen text and the caption before being used, and where the transcript was unclear the rule rests on the caption or the frame instead.

**The agents reel** (`DhLjuNqPeIe`, 24 Dec 2026, 67.5 s, 1080x1920): transcript from the audio track, captions cross-checked against sampled frames so the quoted lines are his own on-screen text where they exist. One ASR gap, recorded because it changes a quote: the first line loses its opening word, and the on-screen caption reads «لا تبني الـ Agent قبل» then «ما تكتب الـ Playbook», so the spoken line is «لا تبني الـ Agent قبل ما تكتب الـ Playbook».

**The GEO reel** (`Dblli8diIuQ`, 3 Aug 2026, 73.2 s, 720x1280, 1,116 likes and 33 comments at capture): `yt-dlp` was rate-limited (HTTP 429 on three attempts), so the media was pulled through the logged-in browser session - mp4 13,349,234 bytes - and the audio transcribed at 16 kHz mono. Machine transcript, no human correction: treat the Arabic as a good draft. Its three product claims were checked against the vendors' own pages on 24 Dec 2026 (searchable.com/llms.txt for the price, ahrefs.com/brand-radar and help.ahrefs.com for the prompt coverage), and the Perplexity claim was checked against what Perplexity is and who sells its tracking.

**This merge**, 24 Dec 2026, by his instruction: one skill, not a standalone one, merged with the skills already built from the reels. Both older files are kept until he has seen this one: the 27-reel rules at `/workspace/site-improvement/SKILL.md` and the agents block at `/workspace/builders-revised-block.md`. When this file is the copy the lanes pull, they are the archive, not the source.

**Change log.**
- 24 Dec 2026 - merge of A (27 site reels, 34 items), B (agents reel, 11 items) and C (GEO reel, 8 items) into this file: 44 rule entries, seven collapse sites, three conflicts settled in section 11.
- 24 Dec 2026 - `DexhW0bid8A` read and rejected as an advertisement: 0 rules added, its one practice credited to 7.7, recorded in section 10.
- 24 Dec 2026 - `Df_gpmQDMZq` read: one new rule (6.4, a free audit before a paid tracker), a pointer added in 6.3, and the tool identified from the reel's own terminal frame rather than from its words, because the reel withholds the name behind a comment-to-DM call to action.
- 24 Dec 2026 - `Dg9t5OMBvCZ` and `Dg0YG3UjKtf` read, both on speed: four new rules (5.5 to 5.8) and two held (H10, H11). The two reels' image items were complements, not duplicates, so 5.5 carries both; section 5 renamed to own speed, and both reels' comment bait recorded in the lead-in rather than as rules.
- 24 Dec 2026 - section 12 added as the standing routine for the next reel.
