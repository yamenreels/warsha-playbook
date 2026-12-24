# Playbook extraction - Chinese, Japanese, Korean batch (1/1)

Creators surveyed: Chinese - Zhang Xinxu (张鑫旭), Ruan Yifeng (阮一峰), Liao Xuefeng (廖雪峰), Evan You (尤雨溪). Japanese - azukiazusa, uhyo, mizchi, Shimabu, ICS MEDIA. Korean - ZeroCho, Lee Woong-mo (이웅모), 생활코딩 (Coding Everybody), Nomad Coders, Dream Coding.

Items carried: 3 (1 Chinese, 1 Japanese, 1 Korean). All new.

---

## ZH-1 | scope: site | NEW (extends 5.5 to video and audio)

**Rule:** `loading="lazy"` now works on `<video>` and `<audio>`, not just `<img>`; use it on everything below the fold and never on the element that is the LCP.

**Source:** Zhang Xinxu (张鑫旭), "Loading Lazy懒加载终于可以用在音视频上啦", 8 December 2026, https://www.zhangxinxu.com/wordpress/2026/12/loading-lazy-video-audio/

**What the post establishes, tested:** with `loading="lazy"` the `poster` image is not fetched until the element nears the viewport; `loading="lazy"` overrides `preload` (including `preload="metadata"`); and it also overrides `autoplay` until the element approaches the viewport. He states plainly that a video used as the LCP element should not be lazy.

**Check:** below-the-fold `<video>` and `<audio>` carry `loading="lazy"` (and usually `preload="none"`); the LCP video does not; the poster is absent from the network log until scroll.

---

## JA-1 | scope: agents | NEW (gives our visual-proof rule a mechanism)

**Rule:** A frontend agent needs a visual feedback loop it can run itself - screenshot, annotate, re-check - and a human still has to perform the real gesture, because a programmatic click is not a thumb.

**Source:** azukiazusa, "Giving AI Agents Visual Feedback with Playwright CLI", 2 May 2026, https://azukiazusa.dev/en/blog/playwright-cli-ai-agent-visual-feedback

**What the post argues:** agents improve code from tests and linting but have no way to see how CSS actually applied; Playwright CLI's annotations let an agent select an element and leave a comment on the rendered page; and "not all visual feedback can be automated... the way humans interact with an application using a mouse or swipe gestures differs from the way an AI directly selects and clicks."

**Check:** every visual change has a screenshot in the record from the agent's own run; a human has performed at least one real pointer or touch interaction on the changed flow.

---

## KO-1 | scope: site | NEW

**Rule:** An installable web app needs HTTPS, a manifest with correctly sized icons, a service worker, and a passing installability audit; the audit also fails on slow load, so speed is part of installability.

**Source:** ZeroCho, "PWA 시작하기 - manifest.json과 serviceworker", 8 July 2019, https://www.zerocho.com/category/HTML&DOM/post/5a9a638033c01a001bfa6912

**What he records:** his own blog was sometimes installable and sometimes not, and the cause was the Lighthouse condition that the page load quickly even on 3G - a condition he calls subjective but enforced.

**Check:** HTTPS only; `manifest.json` with 192 and 512 px icons; a registered service worker; the installability audit passes on a throttled connection.

---

## Not carried

- **Ruan Yifeng, Liao Xuefeng**: the two most-read Chinese technical explainers, but their work is explanation and weekly link digests, not practice. Nothing with a check.
- **Evan You**: his authority is the framework, and his public writing is release notes and design rationale, not site practice.
- **uhyo, mizchi, Shimabu, ICS MEDIA**: strong Japanese practitioner layer, but the pieces I could verify are explanations of a technology (native ESM, a library comparison) rather than a practice with a number. Worth a second pass if the playbook wants Japanese depth.
- **Lee Woong-mo, 생활코딩, Nomad Coders, Dream Coding**: Korean teaching layer, very large, no practice claims to test.

## Coverage note

Chinese and Japanese both have a real practitioner layer, and it is the strongest of the non-English group after Spanish and Portuguese: Zhang Xinxu tests browser behaviour himself and publishes the result, and the Japanese write on Zenn with the same habit. Korean is the weakest of the three for written practice - the scene is dominated by teaching channels - and ZeroCho's blog is the one long-running technical record I could verify.
