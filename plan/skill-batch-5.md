# Skill batch 5: the plan, written before the files

**Batch:** 5 of the port from index line to skill. Five rules, in the order Main approved.
**Order:** 5.6, 5.7, 5.8, 5.9, 6.3.
**Why this five:** 5.6, 5.7 and 5.8 are the rest of the speed section and they are the three that decide what a visitor's first second costs after the images (5.5) and the main thread (5.11) are accounted for. 5.9 is the one rule in the section with numbers small enough to gate a build, and it is the rule a lane is most likely to break while trying to follow the others. 6.3 closes section 6's sequence: 6.1 says who reads the page, 6.2 says what it must say, 6.3 says how we find out whether any of it worked before spending money on the answer.

| Rule | Source material in the repo | Status it will ship with |
| --- | --- | --- |
| 5.6 ship only the JS the page uses | `intake/batch-ledger.md` (HI-1's three items), reel `DhLjSnjm7A2` (20 Dec 2026, the zero-JS scroll effect) | **owed**, artifact named: a script inventory for `/en/` and `/ar/` - every script, its bytes, whether it blocks, and the feature it serves - produced by whoever runs the next build. |
| 5.7 fonts swap, embeds load late | `intake/batch-ledger.md` (PL-1: self-host CSS and fonts, drop third-party font loaders, count render-blocking resources in the head) | **owed**, artifact named: the count of render-blocking resources in the head of both language sides, with the font files and their sizes. |
| 5.8 measure the visitor's device | `intake/batch-ledger.md` (ES-1: Lighthouse is lab, the verdict is field p75; RU-2: a named list of key pages under field monitoring, split by device, with a threshold and a period comparison), reel `Dg-rRy4gYxH` (15 Dec 2026: 81 / 86 / 97 across three generated pages, with the harvest's caveat that the numbers were read off a screen and are not ours) | **owed**, artifact named: a field p75 per device for a named list of pages, with the date and the source URL. |
| 5.9 the deciding script is inline, tiny, measured | `intake/batch-ledger.md` (EN-8, Harry Roberts on Obs.js, 27 Aug 2025: inline in the head, under 1.5 KB gzipped, under 5 ms on a low-end device, and those are his measurements of his own library) | **owed**, artifact named: the gzipped byte count and the head position of the script, plus its time on a throttled device. |
| 6.3 track before you rewrite | the index line, and 6.4's sources (the free-check-first rule this one depends on) | **owed**, artifact named: the free check's output and, if a tracker is bought, the question it answers that the free check could not. |

**The discipline that carries over from batch 4:** no rule claims to be in force without its artifact. Four of these five will ship owed, and that is the correct state rather than a failure - what would be a failure is shipping them as "proven" because the sources are good. The sources are good and they are not our numbers.

**One finding that will shape 5.6 and 5.7:** the warm-load trace of 24 Dec 2026 measured `/en/` at 11 KB of transferred document, LCP 328 to 376 ms with the LCP element being a paragraph, and zero long tasks. That is a page whose cost is not in its images and not in its scripts at first load. So these rules are not written to fix a measured problem; they are written to keep the property the page already has, and the files say so instead of inventing a defect.
