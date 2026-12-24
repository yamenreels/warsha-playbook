# Creators-to-rules: index of the seven language batches (supersedes the 31-item version)

Built for the playbook lane. Each batch file is self-contained: rule, scope, who said it, link and date, the line it rests on, the check, and new-or-credit. This file is only the map and the open questions.

Totals: 36 items across 17 languages. 34 marked new, 2 credits (AR-7 to 7.1, HI-1 to 5.5-5.8). Every item carries a check; there is none without one.

| File | Languages | Items | New | Credit |
|---|---|---|---|---|
| 01-arabic.md | Arabic | 7 | 6 | 1 |
| 02-english.md | English | 9 | 9 | 0 |
| 03-spanish-portuguese.md | Spanish, Portuguese | 4 | 4 | 0 |
| 04-french-german.md | French, German | 3 | 3 | 0 |
| 05-russian-turkish-hindi-indonesian.md | Russian, Turkish, Hindi/Urdu, Indonesian | 5 | 4 | 1 |
| 06-chinese-japanese-korean.md | Chinese, Japanese, Korean | 3 | 3 | 0 |
| 07-japanese-italian-polish-vietnamese-ukrainian.md | Japanese, Italian, Polish, Vietnamese, Ukrainian | 5 | 5 | 0 |

## What is genuinely new to us, in one line each

- **AR-1 to AR-3 (Elzero):** apply what you read in the same session; state rules as concepts not tools; one specialty per skill.
- **AR-4 (Hsoub):** LCP 2.5 s and FCP 1.8 s as stated thresholds.
- **AR-5, AR-6 (Anqoudi):** plan before the first edit; least privilege per tool or MCP server.
- **EN-1, EN-2 (Osmani):** AI code is a draft until a human reads it; the 70/30 estimate.
- **EN-3 (Willison):** the lethal trifecta.
- **EN-4, EN-5 (Ronacher):** isolate instead of prompting permissions; tools fail fast, log, never hang.
- **EN-6 (Dodds):** mostly integration tests.
- **EN-7 (Comeau):** rem for type, px for borders.
- **EN-8 (Roberts):** the deciding script is inline and under 1.5 KB gzip.
- **EN-9 (Walton):** the field p75 pass line.
- **ES-1, ES-2 (midu):** field data is the verdict; native `loading`, no lazy library.
- **ES-3 (Azaustre):** no `max-width` queries if it is really mobile-first.
- **PT-1 (Justen):** DOM under 1,500 nodes, depth 32, 60 children, with his own before/after numbers.
- **FR-1 (Grafikart):** test payloads on a local copy, never on production.
- **DE-1, DE-2 (Baumgartner, Wieruch):** unions over enums; compose with children.
- **RU-1, RU-2 (OK, iSpring):** INP is the metric; field monitoring with alerts per device.
- **HI-1 (Saini):** request count, HTTP/2-3, no redirect chains - what 5.5-5.8 lacked.
- **ID-1, ID-2 (Dicoding):** no long task over 50 ms; report p95 and p99, never the average.
- **ZH-1 (Zhang Xinxu):** lazy now applies to video and audio and beats `preload` and `autoplay`.
- **JA-1 (azukiazusa):** the agent's own screenshot loop plus a human gesture pass.
- **JA-2, JA-3 (mizchi):** reference implementation then one file at a time; 60% coverage floor before a refactor.
- **KO-1 (ZeroCho):** installability includes speed.
- **IT-1 (Calò):** `scheduler.yield()`, not `setTimeout(0)`.
- **PL-1 (webdevinsider):** self-host CSS and fonts, no third-party font loader, count the blocking resources.
- **UA-1 (Boyko):** a budget is a number that fails the build. Marco Marzaduri states the same rule in Italian independently.

## Open questions for the playbook lane

1. **Dedupe.** I worked from the reel notes and the rule numbers I was given (5.5-5.8, 6.4, 7.1), not from the 51-row index, so a few "new" items may be duplicates of rules I could not see. AR-4, ES-1, ES-2, HI-1, ID-1 and PL-1 are the likeliest overlaps with the 5.x speed rules.
2. **DE-2's number.** The "two boundaries" figure is mine, not Wieruch's, and the file says so. Either keep it flagged or drop the number.
3. **The autonomy disagreement.** EN-4 against AR-5, AR-6 and EN-1 is not resolved on purpose. The playbook needs a line saying which applies when, or every lane will pick its own.
4. **Japanese depth is now closed.** The second pass found two rules better than the first pass. No further Japanese work is needed.

## Coverage, all languages, one paragraph

English is the source layer. Spanish, Portuguese, Chinese, Japanese, Italian and Ukrainian have real practitioner layers that publish their own measurements in their own language. Arabic, Hindi, Indonesian, Korean and Turkish have very large teaching layers and thin written-practice layers - the Arabic and Hindi items come from educators with industry background, the Indonesian from a platform blog, and Turkish contributed nothing. Russian practice lives in company engineering blogs rather than personal ones, so its "creators" are teams. Polish is a teaching-and-agency scene with a few workshop writeups. Vietnamese is the clearest teaching-and-translation scene in the set: Viblo republishes English advice, so nothing was carried. German is thinner than the German scene because its best writers publish in English.
