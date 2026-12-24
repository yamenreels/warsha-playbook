# Playbook extraction - Russian, Turkish, Hindi/Urdu, Indonesian batch (1/1)

Creators surveyed: Russian - Kirill Radygin (OK/VK), Sasha Andreeva (iSpring), Vladilen Minin, Dmitry Lavrik. Turkish - Adem Ilter, Tayfun Erbilen (Prototürk), Fatih Kadir Akın. Hindi/Urdu - Akshay Saini, Hitesh Choudhary, CodeWithHarry, Love Babbar, Thapa Technical. Indonesian - Dicoding, Sandhika Galih (WPU), Eko Kurniawan (Programmer Zaman Now).

Items carried: 5 (2 Russian, 0 Turkish, 1 Hindi, 2 Indonesian).

---

## RU-1 | scope: site | NEW

**Rule:** Optimize for INP, not FID; an interaction that paints late fails the page even when the load was fast.

**Source:** Kirill Radygin (head of frontend, Odnoklassniki/OK), "Как правильно пофиксить INP и весь Performance: опыт команды ОК", Habr, 28 April 2025, https://habr.com/ru/companies/vk/articles/905196/

**Numbers he gives:** FID was replaced by INP on 12 March 2024; by Google's estimate 93% of sites had been optimized for FID but only 65% for INP.

**Check:** field INP p75 at or under 200 ms; interaction traces recorded for the slowest interactions, not just page-load traces.

---

## RU-2 | scope: site | NEW

**Rule:** Lighthouse on one device is not monitoring; watch the key pages in field data per device type, with an alert, and compare periods.

**Source:** Sasha Andreeva (web developer, iSpring), "Чек-лист по оптимизации, с которым мы вышли в зелёную зону", Habr, 2 June 2025, https://habr.com/ru/companies/ispring/articles/914820/

**Line:** "Lighthouse выполняет тестирование на одном устройстве и с одной конфигурацией, что даёт точные, но не всегда отражающие реальное поведение пользователя данные."

**Check:** a named list of key pages under field monitoring, split by device type, with at least one alert threshold and a before/after period comparison.

---

## TR-0 | nothing carried, and the reason matters

Turkish has a large, healthy scene, but it is a teaching scene. Adem Ilter is the most respected practitioner and his output is video series (his own Medium post is a channel announcement: "Sıfırdan Türkçe CSS Eğitim Serisi", "Frontend İpuçları"); Prototürk (Tayfun Erbilen) is a Q&A community and course platform; Fatih Kadir Akın publishes code, not practice writeups. I found no Turkish-language piece that states a practice with a number or a check that the English items do not already carry better. Carrying a name for the count would be exactly the padding we agreed to avoid.

---

## HI-1 | scope: site | CREDIT to 5.5-5.8, adds three items we did not have

**Rule:** A page ships only when the full load checklist passes: modern image formats with srcset and offscreen lazy, minimal and split JS, caching headers, few requests, critical CSS inline, HTTP/2 or 3, WOFF2 fonts limited and subset with `font-display: swap`, no redirect chains.

**Source:** Akshay Saini (founder, NamasteDev; ex-Uber engineer), LinkedIn post "Building fast-loading web apps is very easy!", 14 November 2024, https://www.linkedin.com/posts/akshaymarch7_building-fast-loading-web-apps-is-very-easy-activity-7262727028557193216-DQp1

**What is new against 5.5-5.8:** limiting HTTP requests, using HTTP/2 or 3, and removing redirect chains. The image, JS and font items are already covered and should credit this post rather than duplicate.

**Check:** each of the eight items is either ticked with evidence or explicitly waived in the record.

---

## ID-1 | scope: site | NEW

**Rule:** Break long tasks on the main thread: nothing over 50 ms in an event handler, heavy work to a worker, non-urgent renders deferred.

**Source:** Dicoding Indonesia, "Core Web Vitals 2025: Cara Turunkan INP di React", 30 October 2025, https://www.dicoding.com/blog/core-web-vitals-2025-cara-turunkan-inp-di-react/

**Numbers and methods it gives:** INP good at or under 200 ms, needs improvement 200-500 ms, poor above 500 ms; long tasks are anything over 50 ms; the fixes shown are `startTransition` for low-priority updates, `requestIdleCallback` for non-critical work, moving computation to a web worker, chunking a synchronous loop in blocks of 50, and alerting on p75 per page or cohort.

**Check:** no long task over 50 ms in the interaction trace of the changed flow; INP p75 at or under 200 ms on the page.

---

## ID-2 | scope: site | NEW (the tail-latency rule)

**Rule:** Report p95 and p99, not the average; an average hides the users who waited three seconds.

**Source:** Dicoding Indonesia, "Latency Optimization Untuk Developer Agar Aplikasi Responsif", 9 February 2026, https://www.dicoding.com/blog/latency-optimization-untuk-developer-agar-aplikasi-responsif/

**Numbers it gives:** 100-200 ms reads as instant, around 1 s reads as a pause, 3 s and above drives bounces; monitor p50, p95 and p99 alongside error rate and throughput.

**Check:** the performance dashboard shows p95 and p99; a report that quotes only an average fails.

---

## Not carried

- **Vladilen Minin** (310k-subscriber Russian channel): his recent Habr piece is about the profession under AI and his own business use of it ("MVP за 2-3 дня"). Interesting, but a claim about his workflow, not a rule with a check.
- **Dmitry Lavrik**: his Core Web Vitals page restates the thresholds already in EN-9 and his best-practices page is a service-layer discussion with no testable practice.
- **Hitesh Choudhary, CodeWithHarry, Love Babbar, Thapa Technical**: very large Hindi teaching channels; curriculum and motivation, no practice with a number.
- **Sandhika Galih (WPU), Eko Kurniawan (PZN)**: the two Indonesian teachers with real depth, but the output is course video; the written Indonesian practice lives on Dicoding's blog, which is where the two items above come from.
- **Urdu**: no separate practitioner layer found; Urdu web-dev content is largely Hindi-channel reposts and beginner tutorials.

## Coverage note

Russian has a genuine practitioner layer, but it writes in company engineering blogs on Habr rather than in personal blogs, so the names are teams more than individuals - that is worth knowing before we credit "a creator". Hindi and Indonesian have very large teaching scenes and a small written-practice scene; both items I carried come from an educator with industry background (Saini) and a platform blog (Dicoding), not from a solo creator. Turkish is the clearest case of a big scene with no written practice layer.
