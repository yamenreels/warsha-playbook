---
name: rule-5-5-images
description: "Rule 5.5 of the Warsha playbook: images are the first cost a page pays, so serve modern formats, size them to where they render, and never lazy-load the one the visitor sees first. Use when a card or a page ships a raster image, when a release touches assets or the shell, when a page's weight is being reviewed, or when a lane is asked why a page feels slow."
primary-agent-roles: [task_agent]
---

# Rule 5.5: images are the first cost

**Scope:** [site]
**Door:** instruction (his, 24 Dec 2026)
**Status:** not enforceable on this site today, and that is the measured verdict rather than a pass: on all four shell pages there are 0 `<img>`, 0 CSS background images, 0 canvas, video, iframe or picture, 0 image requests, and the LCP element is a paragraph of text. 36 of 644 pages do carry images, all inside apps; the rule binds them, and its first real finding is 8 tags on the two CyberChef pages pointing at three PNGs that all 404 live.

This file is the rule, not a summary of it. A lane should be able to execute it, prove it executed it, and know when it may set it aside, without opening anything else.

## 1. The rule, stated so it can be broken

Every raster image a page ships is served in a modern format, at no more than twice the width it is rendered at, with its box reserved before it loads, and the one image the visitor sees first is never deferred.

That is the usual case of a more general rule, which the third and fourth sources forced: **the rule is about the largest element in the first viewport, and it is not always an image.** A `<video>` or `<audio>` that is the largest thing the visitor sees obeys the same rule, and the native `loading` attribute now reaches both, so the mechanism is the same one item 3 already asks for.

That sentence is breakable in a diff, which is the test. A reviewer can look at a page or a patch and say "this breaks 5.5" without asking anyone. The rule is broken by any of the following, and by nothing else:

1. A raster image served as PNG or JPEG where a WebP or AVIF variant could be served instead. The exception is a PNG that is the product's own output (a file the visitor downloads), not a decoration.
2. An image whose intrinsic width is more than twice its rendered CSS width at the widest layout it appears in. A 1,600px photo rendered in a 360px column on a phone is the classic case, and it is the one the reel's own file listing shows.
3. `loading="lazy"` on the image the visitor sees first, or on any image inside the first viewport at 390px wide.
4. An `<img>` with no `width` and `height` attributes and no CSS `aspect-ratio`, which means the page reflows when the image arrives.
5. An icon or a logo shipped as a raster image when an SVG exists, or a raster image used where a font glyph or a CSS shape would do.
6. A `srcset` that offers only one width, or a `sizes` attribute that does not match the layout's breakpoints, so the browser downloads the largest variant for a phone.
7. An oversized image inside a card's own document that the shell's gate never reads, because the card is a separate page with its own head.
8. An image in the service worker's precache list that the visitor will not see until they open that card, which makes the install heavier than the first paint.
9. A JavaScript lazy-load library in the bundle where the native `loading` attribute does the same job for free.
10. A below-the-fold `<video>` or `<audio>` with no `loading="lazy"`, or one whose `preload` or `autoplay` makes the browser fetch it before the visitor is anywhere near it.

The rule is **not** broken by a decorative CSS background image that is a gradient, an inline SVG under 4 KB, a data URI under 2 KB, or a below-the-fold image that carries `loading="lazy"` and `decoding="async"`. Those are the correct implementation, not exceptions to it.

## 2. Why it exists

Two reels, sent on the same evening, teaching the same subject from two accounts. Neither is about images alone; both put images first because that is where the bytes are.

- Reel `Dg9t5OMBvCZ`, 24 Dec 2026, 35.3 s, 1080x1920, by Abdulrahman Gaoba (@a__gaoba, AI Engineer). Its first of five: «الصور خليها ويب بي أو أي في آي إف، واللي تحت حملها لما يوصل لها» - serve images as WebP or AVIF, and lazy-load the ones below the fold.
- Reel `Dg0YG3UjKtf`, 24 Dec 2026, 38.8 s, 1080x1920, by ميسرة حامد (@misarahamed.webdeveloper). Its first two: «صورة اللوجو لوحدها 500 كيلو، صغرها وخليها WebP» - the logo alone is 500 KB, shrink it and make it WebP; and «صورة الهيرو عليها Lazy Load، شيلها خليها تحمل الأول» - the hero image has lazy load on it, take it off so it loads first.
- Door: instruction. He sent both with no words and told the lane, earlier that evening, that every reel he sends is to be turned into rules in the same file. The rule enters by his instruction, not by an incident.

What the rule protects: the first second of the visit, which is the only second the visitor is guaranteed to give. His own frame for why it matters is third-party and is quoted with its source rather than adopted as our number: a web.dev line that the BBC lost an additional 10% of users for every additional second their site took to load.

**My reading, and it is the load-bearing part of this file:** the two reels' image items look like the same item and are not. One says lazy-load below the fold; the other says take lazy load off the hero. A lane deduplicating on the word "images" would have written "lazy-load your images" and made the first paint worse, which is the exact failure 5.5 now forbids in item 3. The two are one rule read from both ends, and that is why this file credits both reels on one rule rather than carrying two.

Also mine, not his: the thresholds. "Twice the rendered width" is the DPR-2 ceiling; the 390px first-viewport line is the phone we design against; the format order AVIF then WebP is what the browsers we target accept. His reels give the direction and none of the numbers, and a rule with no numbers is a preference.

## 3. The steps

The steps assume the Warsha build: a static site, 311 apps, `/ar/` and `/en/`, one shell page per language plus one page per card, a service worker with a precache list, and a build that writes everything under `site/`. A lane on a different stack keeps the order and changes the commands.

**Step 1. Inventory every image reference in the built output.** Do not inventory the source: the source has images the build never ships and misses images the build injects. Grep the built tree for `<img`, for `srcset`, for `url(` inside CSS, and for `background-image` in inline styles.

```
rg -n --no-heading -e '<img' -e 'srcset=' -e "url\(" -e 'background-image' site/ > /tmp/image-inventory.txt
wc -l /tmp/image-inventory.txt
```

The output is the input to every later step. If the file is empty, the page ships no images and the rule has nothing to catch there: record that as the measurement, do not record it as a pass.

**Step 2. Classify each reference into exactly one class.** The class decides the loading policy, so this is the step that gets skipped and the one that matters.

- **LCP candidate**: the largest image in the first viewport at 390px. Normally one per page: the hero, the first card's screenshot, the first article image.
- **Below fold**: anything that first appears after one screen of scroll at 390px.
- **Icon**: a logo, a glyph, a 16 to 64px mark. SVG or inline; a raster icon is a defect by item 5.
- **App asset**: an image inside a card's own document or inside a WebAssembly app's data, which the shell gate does not read.
- **Product output**: a file the visitor downloads. Not subject to this rule; subject to being correct.

**Step 3. Measure bytes and intrinsic size for every reference in the inventory.** Intrinsic size comes from the file, not from the tag: a tag that says `width="360"` over a 2,400px file is the defect, not the fix.

```
for f in $(rg -o --no-filename '(?:src|href)="(/[^"]+\.(?:png|jpe?g|webp|avif|gif|svg))"' site/en/ | sort -u); do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{size_download}' "https://warsha-4ye.pages.dev$f")" "$f"
done | sort -rn > /tmp/image-bytes.txt
```

**Step 4. Measure the rendered width, not the declared one.** The rendered width at each breakpoint comes from the built CSS, and where the CSS is not decisive, from a real pass at 390, 768 and 1280 CSS pixels. The number to record is rendered width, intrinsic width, and the ratio between them.

**Step 5. Choose the format, in this order.** AVIF for photographs and gradients, WebP as the universal fallback, SVG for icons and logos, PNG only when the image is the product's own lossless output. The delivery shape is `<picture>` with an AVIF `<source>`, a WebP `<source>` and an `<img>` fallback, so a browser that accepts none of the modern formats still gets a correct image.

**Step 6. Size the variants.** Produce widths at 1x and 2x of the rendered box for each breakpoint the layout actually has: 390, 768, 1280 on this site. Write a `sizes` attribute that matches those breakpoints, not `100vw` by default. Never upscale: a 360px source rendered at 720 is a blurry image and a lie in the markup.

**Step 7. Reserve the box.** Every `<img>` carries `width` and `height`, or its container carries `aspect-ratio`. This is the half of the rule that is not about bytes: an image that arrives into an unreserved box moves the text under the reader's thumb, which is worse than a slower load.

**Step 8. Set the loading policy by class.** The LCP image: no `loading` attribute at all (eager is the default), `fetchpriority="high"`, and a `<link rel="preload">` only if the image is part of the shell and appears on every page. Below fold: `loading="lazy"` and `decoding="async"`. App assets: whatever the app needs, and never `loading="lazy"` on the first frame of a canvas app. Icons: inline.
**The same policy, for media.** A `<video>` or `<audio>` below the fold carries `loading="lazy"` and usually `preload="none"`, and it is never the element the visitor sees first: a video used as the LCP element must not be lazy, and a poster image on a lazy video is not fetched until the element nears the viewport, which is the behaviour to rely on rather than a `<video preload="metadata">` that fetches on load. A lazy video also does not autoplay until it approaches the viewport, so a card that autoplays on open is not made lazy by accident. And no JavaScript library does this job: the attribute is native now, and a library for it is bytes that buy nothing.

**Step 9. Do the same pass inside the card documents.** The shell's head is not the card's head. A card that ships its own document has its own `<img>` tags and its own weight, and the shell gate never sees them. Each card's document is inventoried separately and its images are in the same inventory file with the card's slug beside them.

**Step 10. Put the variants in the build, not in a hand edit.** The build encodes the variants from one source file per image and writes a manifest that maps source to variants and to the widths offered. A hand-encoded variant is a file that will drift the first time the source changes.

**Step 11. Add the gate.** `bin/gate-images.mjs`, reading the built output, failing on each of the eight violations in section 1 by name, printing the offending tag with its file and line. It carries two pins, and both are load-bearing:

- a **site pin**: how many image references it inspected. A gate that inspects nothing is green and proves nothing.
- a **run pin**: how many times it inspected them, measured on a real run, per the readtime lesson (a check inside a loop is one site however many times it runs, so the site pin cannot fall when a case inside a loop is deleted).

**Step 12. Prove the gate red, four ways, before trusting it.** Inject one violation at a time into a scratch copy of the build and watch the gate fail with the right message: a `loading="lazy"` on the LCP image, a PNG where an AVIF exists, a 3x oversized source, a missing `width`/`height`. A gate that has never failed is a gate that might be measuring nothing.

**Step 13. Record the before and after.** The release record carries the byte count before, the byte count after, the number of references inspected, and the four red runs. A claim that images got smaller with no numbers is exactly the claim 7.1 forbids.


**A note on the Arabic side, which is where the first instance will come from.** Direction does not change an image's bytes, but it changes how an image can be written: a hero with Arabic text burned into the pixels cannot be reused on the English page, so the same picture becomes two files, and the second one is usually produced by screenshotting the first. That is a new case of item 2 (a screenshot is always the wrong size) and it belongs in the inventory as two references, one per language. Measured today, neither the `/ar/` nor the `/en/` shell page carries an image at all, so the Arabic side is 100 KB heavier in HTML and not in pictures: 482,387 bytes against 384,251 on the app list. The moment a card ships a hero, the Arabic file is the one to measure first, because it is the one nobody remembers to size.

### What the card's record carries, and the reviewer's pass

A card that ships an image adds five fields to its own record, in the same commit: the number of image references in its document, the largest intrinsic width, the rendered width at 390px, the format list per image, and the gate's site pin and run pin for that card. The record is what a reviewer reads instead of re-running the measurement, and it is what makes a later regression provable: a card whose ratio was 2.0 and is now 4.0 has a diff to blame.

The reviewer's pass is six moves, and each one is a thing to look at rather than a thing to think about.

1. Open the card's document in the built output and read every `<img>` tag. Not the source, not the component: the built file.
2. For each tag, read the ratio between the intrinsic width and the rendered width in the card's record. A ratio over 2.0 fails item 2.
3. Find the first image in the first viewport at 390px. It must have no `loading` attribute and must carry `fetchpriority="high"`. Everything else in that viewport must not be lazy.
4. Count the `<img>` tags without `width`/`height` and without an `aspect-ratio` container. The count must be zero.
5. Read the gate's two pins against the card's record. A site pin lower than the reference count in the record means the gate is not reading the card.
6. Read the four red runs in the release record. If they are not there, the gate's green is unproven and the review stops there.

A reviewer who does these six in order cannot be talked past by a lane's summary, because every one of them is a number in a file rather than a claim in a message. That is the whole point of 7.1, applied to this rule.

### The eight violations, one at a time

A lane that has the list of violations still has to recognise each one in the built output. This is what each looks like, what the fix is, and what the gate should say.

**Item 1, wrong format.** Looks like `<img src="/assets/hero.png">` where the source is a photograph. The fix is not to re-encode the PNG; it is to produce AVIF and WebP from the original and deliver them through `<picture>`, keeping the PNG only if a browser in the matrix accepts neither. Gate line: `<path>:<line> raster image served as png/jpeg where a modern variant exists: /assets/hero.png`. The case that is not a violation: a card whose output is a PNG the visitor downloads.

**Item 2, oversized.** Looks like `width="360"` on a 2,400px file, or a 1,600px file in a column that is 320px wide at 390px of viewport. The fix is a `srcset` at 1x and 2x of the rendered box, and a `sizes` attribute that names the real breakpoints. Gate line: `intrinsic 2400px rendered 320px ratio 7.5`. The ratio, not the byte count, is what makes this item checkable without a network: the markup knows both numbers.

**Item 3, lazy on the first viewport.** Looks like `loading="lazy"` on the hero, or on the first card's screenshot, which is the mistake `Dg0YG3UjKtf` opens with. The fix is to remove the attribute entirely from the LCP image and add `fetchpriority="high"`. Gate line: `LCP image carries loading="lazy"`. The case that is not a violation: an image that is below the fold at 390px and lazy, even if it is above the fold on a desktop at 1280px, because the phone is the constraint the rule names.

**Item 4, unreserved box.** Looks like `<img src="...">` with no `width`, no `height`, and a container with no `aspect-ratio`. The fix is the intrinsic ratio in attributes, which every browser uses to reserve the box before the bytes arrive. Gate line: `img without width/height and without an aspect-ratio container`. This is the item that a lane fixing "speed" tends to skip, and it is the one the visitor feels: the text moves under the thumb.

**Item 5, raster where vector belongs.** Looks like a logo shipped as `logo.png`, which is the 544 KB case in the reel. The fix is the SVG the brand almost certainly has, inlined if it is under 4 KB. Gate line: `icon-sized raster image, an svg exists`. When no SVG exists, the fix is to trace or redraw it once, not to compress the PNG forever.

**Item 6, a `srcset` that offers nothing.** Looks like `srcset="/assets/hero.webp 1x"`, or a `sizes="100vw"` on an image that renders in a 360px column. The fix is the real widths and the real breakpoints. Gate line: `srcset offers one width` or `sizes=100vw on an image that renders below 50vw`. This is the item that looks done and is not: the markup has the attribute the reviewer asked for, and the browser still downloads the largest file.

**Item 7, the card's own document.** Looks like a clean shell and a card that ships a 900 KB image in its own `<head>` or body. The fix is to add the card's document to the inventory in the same commit. Gate line: the card's path, with the same items 1 to 6 applied. This is the item most likely to be missed, because every check a lane runs against the shell passes.

**Item 8, precache bloat.** Looks like an image listed in the service worker's precache array for a card the visitor has not opened. The fix is to keep the precache to the shell and the icons, and let card assets enter the cache when the card is opened. Gate line: `precached image not used by the shell: <path>`. The case that is not a violation: an icon the shell draws on every page.

Each of these is a line in the gate's output, which is the only way the list stays eight items and not a paragraph of advice. If a ninth case appears, it gets a ninth line and a reason in this file, not a quiet exception in the code.

## 4. The check

The check is a set of numbers, and each one has a place it comes from.

- **What to measure:** (a) total image bytes per page, (b) the ratio of intrinsic to rendered width for every image, (c) the number of image references inspected, (d) the loading attribute on the LCP image, (e) the four injected violations failing.
- **Where the numbers come from:** `curl -s -o /dev/null -w '%{size_download}'` per URL for bytes; the built CSS plus a 390/768/1280 pass for rendered width; the gate's own printed count for references inspected; `rg 'loading=' site/` for the attribute; the four red runs for the last.
- **What passing looks like:** every image at or under 2x its rendered width; zero PNG or JPEG where a modern variant is served; the LCP image with no `loading` attribute and with `fetchpriority="high"`; every `<img>` with `width` and `height` or an `aspect-ratio` container; the gate printing its site pin and its run pin, both matching the recorded numbers; four red runs in the record.
- **What failing looks like:** a single line of the gate's output, of the shape `site/en/apps/piskel.html:118 <img src="/assets/piskel-hero.png" width="720" height="1280"> intrinsic 1440px rendered 360px ratio 4.0`, or `site/ar/index.html:44 LCP image carries loading="lazy"`.
- **Watch it fail first:** the four injections in step 12 are the proof. They go in the release record with the gate's exact output, not a description of it.

A lane reports against this check and no other. If the check changes mid-run, the change and its reason come before the report, per 7.2.

### The four red runs, with the output each must produce

A gate proved only by its own passing run is a gate that has never been seen to fail. The four injections are made on a scratch copy of the build, one at a time, and each one's output goes in the record exactly as printed.

| Injection | What the gate must print | What it proves |
| --- | --- | --- |
| `loading="lazy"` added to the LCP image | `LCP image carries loading="lazy"` | Item 3 is read from the markup, not assumed |
| the hero's AVIF variant deleted, PNG left | `raster image served as png/jpeg where a modern variant exists` | Item 1 reads the shipped bytes, not the source |
| the hero's `srcset` widths all set to the largest | `intrinsic 2400px rendered 320px ratio 7.5` | Item 2 measures the ratio, not the file size |
| `width`/`height` removed from a below-fold image | `img without width/height and without an aspect-ratio container` | Item 4 is not covered by the loading policy |

If an injection does not produce its line, the gate is not measuring that item, whatever it prints on the clean build. The four runs are cheap: one scratch copy, four edits, four invocations, and the output pasted into the record. The reason they are mandatory is the incident this repository already carries: a notes lane's gate printed "40 of 40" after a case had been deleted, because its site pin counted call sites and not runs. A gate can be green and blind at the same time, and the only way to tell is to make it look at something it should refuse.

## 5. The failure it prevents

**The failure:** a page whose first screen is one photograph, shipped at print resolution in the wrong format, so the visitor waits on bytes they cannot see and the text moves under their thumb when it lands.

**The evidence, measured today:** the two reels put their own numbers on screen rather than describing the problem. `Dg0YG3UjKtf` shows a file listing with `logo.png` at 544 KB, and beside it `service_1.webp` at 404 KB and `intro_1.webp` at 232 KB, every one of them marked wrong. That listing is the argument for items 1 and 2 in one frame: the format alone does not fix a file that is four times the size it needs to be.

**What it cost, in the same reel:** its author reports taking a client site from 77 to 99 on PageSpeed with these five fixes. That number is his, measured by him on his client's site, and no rule here rests on it. It is recorded because a lane will ask why the rule matters, and a reported before-and-after is a better answer than an adjective.

**On our own site the failure has not happened yet, and that is the point of writing the rule now.** Measured today, the shell pages ship no raster images at all (section 7). The first card that ships a photograph will do it without a rule, in the wrong format, at the wrong size, because nothing in the build stops it. The rule exists before the failure, which is the second door into this repository and the reason 5.5 is an instruction and not an incident.

## 6. When it does not apply

- **The image is the product's output.** A card that turns a PDF page into a picture must produce a correct picture; lossless and full size is the feature. Because the visitor is downloading a file, not viewing a decoration; the byte budget belongs to the download and the card says so on its face.
- **The image is a fallback for a failed fetch.** A placeholder that appears only when a network request failed is not on the critical path. Because it loads after the failure, not before the paint; the rule's byte and format items do not bind it, but item 4 still does.
- **The app draws into a canvas from user-supplied bytes.** A photo editor's canvas has no `<img>` to fix. Because the bytes are the visitor's own file; the rule applies to the app's own chrome and its first frame, not to the data it processes.
- **The browser matrix excludes AVIF.** The `<picture>` element handles it: the WebP source is the fallback. Because the format order in step 5 is a preference inside a correct shape, not a hard requirement on one codec.
- **An inline SVG under 4 KB, or a data URI under 2 KB.** Because the request costs more than the bytes; inlining is the correct implementation, and item 5 asks for exactly this for icons.

When the rule seems impossible, a lane does not improvise a fifth exception. It reports the case with the measurement and lets the rule grow an exception with a reason, which is how the list above was written.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 against `https://warsha-4ye.pages.dev`, by fetching the pages and counting:**

| Page | HTML bytes | gzipped | `<img>` tags | `<picture>` | `<script>` | stylesheet |
| --- | --- | --- | --- | --- | --- | --- |
| `/en/` | 71,712 | - | 0 | 0 | 1 (`/assets/shell.js`, 15,156 B, `defer`) | `/assets/shell.css`, 23,735 B |
| `/ar/` | 81,700 | - | 0 | 0 | 1 | 1 |
| `/en/about/` (the 311-app list) | 384,251 | 79,836 | 0 | 0 | 1 | 1 |
| `/ar/about/` | 482,387 | - | 0 | 0 | 1 | 1 |

The finding is the one a lane would not predict: **there is not a single `<img>` tag on the four pages that carry the site.** The icons are inline SVG, the shell ships one deferred script and one stylesheet, and the weight of the app list is the document itself, 384 KB of HTML in English and 482 KB in Arabic, 79.8 KB of it after gzip in English.

Three things follow, and they are why this example is worth more than a tidy one.

1. **The rule's mechanical half has no target on the shell today, and the gate must say so.** A gate built on step 11 would inspect zero image references on these four pages and print a green site pin of zero, which is the shape of a pass and the substance of nothing. That is why the site pin is not optional: a zero site pin is a finding, and the lane's report says "no images on the shell pages, gate has nothing to catch there" rather than "images pass".
2. **The weight that is there is the document, and it belongs to a different rule.** 384 KB of HTML for a list of apps is a weight finding, not an image finding. It goes to 5.6 (ship only what the page uses) and to the weight gate the site lane already runs, which measured 311 of 311 app pages on a shaped 3G profile. Naming the right rule is half of not fixing the wrong thing.
3. **The first card with a raster image is the one that has to add itself to the gate's input.** Not the shell, not a later release: the card's own document goes into the inventory in the same commit that adds the image, or the gate will be green over the one page that needed it. That is item 7 of the rule, and it is the item most likely to be missed because the shell looks clean.

**What a lane should have done differently:** nothing yet, because nothing has shipped an image. **What it should do the next time:** before the first raster image lands, run steps 1 to 4 on the card's own document, put the numbers in the card's record, and add the card to the gate's list. The measurement above is the baseline that makes "nothing changed" provable later.

**A second worked case, from the reels rather than our site:** the 544 KB `logo.png` in `Dg0YG3UjKtf`. What the rule does with it, in order: item 5 asks whether an SVG logo exists (a logo almost always does, and this one is a logo), so the PNG is deleted rather than converted. If the source were a photograph, item 1 gives WebP, item 2 caps it at twice its rendered width, and the 404 KB `.webp` beside it would fail item 2 as well. One file, three items, and the answer for a logo is not "compress it", it is "stop shipping it as a raster image".

### The first real run: there was nothing to audit

The audit ran on `/en/`, `/ar/`, `/en/about/` and `/ar/about/` at 390x844 on 24 Dec 2026, and the honest answer is in the numbers: zero `<img>` elements, zero CSS background images (element, `::before`, `::after`, `list-style-image`), zero `picture`, canvas, video, iframe or `object`, and zero image requests on all four pages. The only network cost is `shell.css` 23,735 bytes, `shell.js` 15,156 bytes and the catalogue JSON at 117,755 and 154,397 bytes. The 55 SVGs on the listing pages are inline icons, not files. The LCP element is `<p class="lede">` on every page, so the rule's central question - does the first image the visitor sees carry `loading="lazy"` - has no subject.

The rule therefore records **not-applicable** for the shell, not proven, because a rule that reports a pass on a page with nothing to check is the vacuous tick the dashboard guide warns about. What it does find is on the pages behind the shell: 36 of 644 pages carry images, 44 tags in all, all inside apps; 36 are empty preview slots with `alt=""`, which is correct; the 8 tags on the two CyberChef pages point at `cook_male-32x32`, `cyberchef-128x128` and `fork_me`, which all return 404 live; an inline data-URI badge has no `alt`; and 0 of the 44 carry `loading="lazy"`. That is the rule's first real finding, and it is on a card rather than on the shell.

## 8. Provenance

- **Reels:** `Dg9t5OMBvCZ` (24 Dec 2026, 35.3 s, 1080x1920, @a__gaoba) and `Dg0YG3UjKtf` (24 Dec 2026, 38.8 s, 1080x1920, @misarahamed.webdeveloper). Both watched on 24 Dec 2026: audio transcribed at 16 kHz mono, four frames read per reel.
- **Creators, added 24 Dec 2026:** ES-2, Miguel Ángel Durán (midu), "Lazy Loading de imágenes en HTML sin escribir JavaScript", 25 Jul 2021, https://midu.dev/lazy-loading-imagenes-html/ - the native attribute, no library. ZH-1, Zhang Xinxu, "Loading Lazy懒加载终于可以用在音视频上啦", 8 Dec 2026, https://www.zhangxinxu.com/wordpress/2026/12/loading-lazy-video-audio/ - lazy on video and audio, its behaviour against `preload` and `autoplay`, and never on the LCP element. Both read at the source by the researching lane; the batch record is `intake/batches/03-spanish-portuguese.md` and `06-chinese-japanese-korean.md`.
- **Transcript status:** machine transcription of the audio track, both Gulf Arabic. The quoted lines above were checked against the burned-in captions in the frames before being used. The two lines this file rests on appear in both the audio and the on-screen text, so the quote does not depend on the transcription being right.
- **What is mine:** the eight enumerated violations, the thresholds (2x, 390px, the 4 KB and 2 KB inline limits), the thirteen steps, the gate design and its two pins, the four red injections, the check, the table of measurements, and the reading that the two reels' image items are complements rather than duplicates. None of that is his sentence.
- **What is his:** the direction, in the three lines quoted in section 2, and the 77-to-99 report which is his measurement of his client's site and not ours.
- **Where the reel's claim was checked:** the 10% figure was read off the reel's own frame, which shows the web.dev page quoting the BBC, and is attributed there rather than adopted as ours. The 544 KB and 404 KB figures were read off `Dg0YG3UjKtf`'s frame showing the file listing. The site measurements in section 7 were taken by this lane on 24 Dec 2026 with `curl` against the live site, and the numbers in the table are the bytes returned that day.
- **What this file does not have:** no artifact yet, in the sense of a card that shipped an oversized image and was fixed. The first such card becomes the artifact, and it belongs in section 5 when it happens.

---

## Verification status: not applicable on this site (24 Dec 2026)

Measured on the five documents that carry the site: 0 `<img>` elements, 0 CSS background images (element, `::before`, `::after`, `list-style`), 0 `<canvas>`, `<video>`, `<iframe>` or `<picture>`, and 0 image requests. The largest contentful paint on every one of them is a paragraph of text.

So the check in this file has no subject here. That is not a pass and must not be recorded as one: a rule about the largest image's format and its `loading` attribute only means something on a page with a hero image, and this site has none. Two image files exist on the origin and no page renders either: `/og.png`, referenced only from `og:image`, and `/favicon.svg`, which is browser chrome.

One correction to the page list, because this rule is measured per page: the four pages in the brief are three documents. `/` is a 2,408-byte redirect shim that sets `location.replace` and never paints, and the apps listing **is** `/en/`. The measured set is `/` (shim), `/en/`, `/ar/`, `/en/about/`, `/ar/about/`.

Artifact: `verification/four-checks-2026-12-24.md`, section 1.
