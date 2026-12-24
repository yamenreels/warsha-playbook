# Warsha: four playbook checks, measured

Site: https://warsha-4ye.pages.dev (static shell, 311 apps, Arabic-first, no backend, no images)
Run date: 24 December 2026. Nothing on the site was changed; every number below comes from a read-only
measurement.

**Two measurement environments**

| Env | What it is | Used for |
|---|---|---|
| A | Cloud browser, iPhone viewport 390x844, dpr 1, JS after `load` | checks 1, 2, 4 (live site) |
| B | Local mirror of the whole site (644 URLs, 34.1 MB of HTML + 1,055 assets, 7.8 MB) served from 127.0.0.1 with the live CSP headers reproduced, headless Chrome 159 | check 3 (payload test, local only) |

**The four pages are three documents.** The brief names `/`, `/en/`, `/en/about/` and "the page that lists the
apps". `/` is a 2,408-byte redirect shim (it sets `location.replace('/'+lang+'/')` and never renders), and the
apps listing **is** `/en/` (312 app links on the page, plus `/ar/` as its Arabic side). So the measured set is
`/` (shim), `/en/`, `/ar/`, `/en/about/`, `/ar/about/`. Nothing was skipped; the collapse is in the brief.

---

## 1. Image audit (rule 5.5)

### Method (env A)

```
tools cloud_browser_scheduler acquire --task-description='Warsha playbook measurements' --url 'https://warsha-4ye.pages.dev/en/'
tools cloud_browser set-viewport --lease-id=$L --preset mobile          # 390x844, mobile UA
tools cloud_browser navigate --lease-id=$L --tab-id=$T --url <page> --wait-until=load
tools cloud_browser execute-js --lease-id=$L --tab-id=$T --script-stdin < measure.js   # appendix A
```

`measure.js` walks the live DOM after load and reports, per page: every `<img>` with `currentSrc`, `loading`,
`alt`, `naturalWidth/Height` and its rect; every element whose computed `background-image` (element, `::before`,
`::after`) or `list-style-image` is not `none`; counts of `picture`, `svg`, `canvas`, `video`, `iframe`,
`object/embed`, `input[type=image]`; the `PerformanceResourceTiming` entries; and the Largest Contentful Paint
entry (buffered observer, element, size, `loading` attribute).

### Numbers

| Page | `<img>` | CSS background images | `<svg>` | canvas / video / iframe / picture | image requests | LCP element | LCP size | LCP `loading` |
|---|---|---|---|---|---|---|---|---|
| `/` → lands on `/en/` | 0 | 0 | 55 | 0 | 0 | `<p class="lede">` | 24,776 px² | n/a (not an image) |
| `/en/` | 0 | 0 | 55 | 0 | 0 | `<p class="lede">` | 24,776 px² | n/a |
| `/ar/` | 0 | 0 | 55 | 0 | 0 | `<p class="lede">` | 17,056 px² | n/a |
| `/en/about/` | 0 | 0 | 1 | 0 | 0 | `<p class="lede">` | 34,528 px² | n/a |
| `/ar/about/` | 0 | 0 | 1 | 0 | 0 | `<p class="lede">` | 26,524 px² | n/a |

Resources fetched by every one of these pages: `/assets/shell.css` 23,735 B, `/assets/shell.js` 15,156 B, and
`/assets/catalogue-{en,ar}.json` 117,755 B / 154,397 B. That is the whole network cost; there is not one image
request in it. The 55 SVGs on the listing pages are inline icons (`<svg>` + `<path>`, `stroke="currentColor"`),
not files.

Two image files exist on the origin but are never rendered by a page:
`/og.png` 32,726 B (referenced only from `<meta property="og:image">` / `twitter:image`) and `/favicon.svg`
333 B (referenced from `<link rel="icon">`, i.e. browser chrome).

### Verdict

**There are no images to audit.** On the four pages that carry the site: 0 `<img>` elements, 0 CSS background
images (element, `::before`, `::after`, `list-style`), 0 canvas/video/iframe/picture, 0 image requests, and the
LCP element on all five URLs is a paragraph of text with no `loading` attribute. The "does the LCP image carry
`loading=lazy`" question has no subject on this site. Rule 5.5 **cannot be proven here** and should be marked
not-applicable for Warsha rather than proven; it needs a site that actually ships images.

**Side finding, outside the four pages.** 36 of the 644 mirrored pages do carry `<img>` tags (44 tags total),
all inside apps, 18 pages per language:

* 36 of the 44 are empty preview slots (`<img id="*-preview-img" alt="">`, `src` absent until the visitor picks
  a file): 0 bytes, no request, nothing rendered at load. `alt=""` is the correct decorative value here.
* 8 tags on `/en/cyberchef/` and `/ar/cyberchef/` point at real files, and **all three PNGs 404 on the live
  site**: `images/cook_male-32x32.png`, `images/cyberchef-128x128.png`, `images/fork_me.png` each return
  HTTP 404 with the 961-byte HTML error page. They render as broken images.
* 2 tags have no `alt` at all: the inline `data:image/svg+xml;base64` badge on both CyberChef pages.
* 0 of the 44 carry `loading="lazy"`.

---

## 2. Six markup queries (rule 14.5)

### Method (env A)

Same navigation and script as check 1. `measure.js` returns, per page: every `h1` (text), `img` counts with and
without `alt`, every `input/select/textarea` with how it gets its accessible name (`label` / `aria-label` /
`aria-labelledby` / `title` / none), inline `on*` handler attributes on non-native elements, `role=button|link|
menuitem|tab` on non-native elements, `button` / `a[href]` / `a:not([href])` counts, `[tabindex]` on non-native
elements, and `documentElement.lang` / `.dir`.

The clickable check was run twice: once on attributes, and once as the gate-visible proxy **"any element with
`cursor:pointer` that is not inside `a,button,summary,label,select,option`"**:

```js
for (const el of document.querySelectorAll("*")) {
  if (el.closest("a,button,summary,label,select,option")) continue;
  if (getComputedStyle(el).cursor === "pointer") out.push(el);
}
```

### Numbers

| Query | `/en/` | `/ar/` | `/en/about/` | `/ar/about/` |
|---|---|---|---|---|
| 1. Exactly one `h1` | **PASS** (1) | **PASS** (1) | **PASS** (1) | **PASS** (1) |
| 2. Every `img` has `alt`, decorative ones explicitly empty | **N/A** (0 imgs) | **N/A** (0) | **N/A** (0) | **N/A** (0) |
| 3. Every input has an associated label | **PASS** (1 field, `aria-label="Filter the apps"`) | **PASS** (1, `aria-label="دوّر بين التطبيقات"`) | **N/A** (0 fields) | **N/A** (0 fields) |
| 4. Clickable actions are button/anchor, not a div with a handler | **PASS** (0 inline `on*` on non-natives, 0 `role=button/link` on non-natives, 0 pointer targets outside `a`/`button`; 694 `a[href]`, 2 `button`, 0 `a` without `href`) | **PASS** (same counts) | **PASS** (0 / 0 / 0; 1,026 `a[href]`, 2 `button`) | **PASS** (same) |
| 5. `html` carries the right `lang`/`dir` for its side | **PASS** `lang=en dir=ltr` | **PASS** `lang=ar dir=rtl` | **PASS** `lang=en dir=ltr` | **PASS** `lang=ar dir=rtl` |
| 6. (addition) no anchor without `href` | **PASS** (0) | **PASS** (0) | **PASS** (0) | **PASS** (0) |

The brief says "six markup queries" and names five; the five named ones are rows 1–5 and all of them ran.
Row 6 is an addition, not a substitute.

`/` itself: the shim is `<html lang="ar" dir="rtl">` and contains no `h1`, no `img`, no fields, two `<a>` links
(each with its own `lang` and `hreflang`) and a `<script>` that replaces the location. It never paints, so it is
judged as the document it is, not as a page: lang/dir are defensible for a language chooser whose default side
is Arabic, but a gate that scores the raw `/` document would see **0 `h1` → FAIL on query 1**. Flagging it
because that is exactly the kind of thing a gate trips on.

### Where it fails (the useful part)

The four shell pages are clean. The **app pages are not**, and the same script run over the local mirror of all
644 pages finds:

* **16 fields with no accessible name at all** (no `label`, no `aria-label`, no `aria-labelledby`, no `title`,
  no placeholder): `/en|ar/cyberchef/` ×3 (`#save-text-chef`, `#save-text-clean`, `#save-text-compact`),
  `/en|ar/mdnotes/` ×1 (`#body`), `/en|ar/pdftotext/` ×1 (`#out`), `/en|ar/runningpace/` ×3 (`#hours`,
  `#minutes`, `#seconds`). → **query 3 FAILS site-wide.**
* **56 more fields are labelled only by `placeholder`** (not a label; it vanishes on input and many screen
  readers do not use it).
* **2 `<img>` without `alt`** on the CyberChef pages, plus the 3 broken PNGs above. → **query 2 FAILS
  site-wide.**
* 484 fields carry a real `<label>`, 70 an `aria-label`. Total writable fields on the site: 626.

Aside, not one of the four checks: on `/en/` at 390px the mobile menu button's visible label reads **"Menü"**
(Turkish) on an otherwise English page. Worth a look, but it is a copy bug, not a markup-query failure.

### Verdict

**Rule 14.5 is proven** — the check ran on every named page, every query returned pass/fail/N-A with counts,
and it found real failures (16 unlabelled fields, 2 missing `alt`, 3 broken images) on the app pages behind
those four. The four pages themselves pass all five.

---

## 3. Payload test (rule 2.5)

### Method (env B, local only, never the live site)

1. Mirror the site: read `https://warsha-4ye.pages.dev/sitemap.xml` (644 URLs), fetch every page, then every
   same-origin `src`/`href` asset and every `url()` in the CSS → 34.1 MB HTML + 1,055 assets.
2. Serve the mirror from `127.0.0.1:8765` with the live response headers reproduced
   (`Content-Security-Policy: script-src 'self' 'unsafe-inline' 'unsafe-eval' ...; connect-src 'self'; ...`,
   `X-Content-Type-Options`, `Referrer-Policy`), and with the probe appended to every page as a deferred script
   (`<script defer src="/_probe.js">`) — appendix B/C.
3. Drive every page in headless Chrome 159 at 390x844 and let the probe write a result per page.

The probe enumerates every field a visitor can type into (`input` excluding hidden/submit/button/reset/image/
file/checkbox/radio/range/color/date/time/number, plus `textarea` and `contenteditable`; `select` is recorded
but not injected, it only accepts its own options), then for **each field** injects six payloads, dispatching
`input`, `change` and `keyup`:

| # | Payload | Value |
|---|---|---|
| 1 | quote | `"><b>x</b>` |
| 2 | angle bracket | `<x>` |
| 3 | `javascript:` URL | `javascript:alert(1)` |
| 4 | encoded variant | `%3Cimg%20src%3Dx%20onerror%3Dwindow.__pwned%3D1%3E` |
| 5 | active probe | `<script>window.__pwned=1</script>` |
| 6 | active probe | `<img src=x onerror="window.__pwned=1">` |

After each injection it reads back: whether `window.__pwned` got set (script executed), how many new
`PerformanceResourceTiming` entries appeared (anything left the page), whether an `<img src=x>` element or an
`onerror` attribute appeared in the DOM, whether a `<b>x</b>` element was created, whether the payload shows up
as visible text, and what the field holds afterwards.

### Numbers

| Measure | Result |
|---|---|
| Pages swept | **644 / 644** |
| Pages with at least one writable field | **260** |
| Writable fields found | **626** (313 English + 313 Arabic) |
| Injections performed | **3,756** (626 fields × 6 payloads) |
| `<form>` elements anywhere on the site | **0** |
| Scripts executed (`window.__pwned` set) | **0** |
| New network requests caused by a payload | **0** |
| Injected elements created (`img[src=x]`, `[onerror]`, `<b>x</b>`) | **0 / 0 / 0** |
| Payloads echoed back as visible text (rendered as text, escaped) | **214** |
| Field values altered by the page | **48**, all on `/en/hijri/` and `/ar/hijri/` (24 each): the numeric date fields drop non-digits, so `javascript:alert(1)` becomes `1` and the encoded payload becomes `3203203313`. Coercion, not execution. |

Largest field surfaces, for scale: `/en|ar/invoice/` 15 fields each (Name, Phone, Address, Number, Date, Due
date, Description, Qty, Unit price, Tax %, Discount, Notes), `/en|ar/cyberchef/` 8, `/en|ar/zakat/` 8.

**What came back on the four pages themselves:** `/en/` and `/ar/` each have exactly one field, the app filter
(`#appfilter`). All six payloads left it holding the literal string, caused no request, executed nothing, and
were not echoed into the page text. `/en/about/` and `/ar/about/` have no fields at all.

Four pages could not be measured on the local copy and are reported as blocked, not as clean:
`/en/audio/` and `/ar/audio/` never built their UI locally (media APIs / dynamic assets the mirror does not
carry) and exposed 0 fields; `/en/cyberchef/` and `/ar/cyberchef/` still showed their pre-boot marker but did
expose 8 fields each, which were tested.

### Verdict

**Rule 2.5 is proven** — the check is runnable, it produced a definite answer at scale, and the answer for this
site is the good one: there is no server to submit to (0 forms on 644 pages), and no field on the site turns a
payload into markup, a request or script. The rule should record that "no such fields exist" is a valid pass for
a no-backend site, and that the local-copy caveat (headers reproduced, dynamic app assets may be missing) must
be stated with the result.

---

## 4. DOM counts (rule 5.10)

### Method (env A)

Same script as checks 1 and 2, after `load`, at 390x844: `document.getElementsByTagName("*").length` for the
element count, a `TreeWalker` over `NodeFilter.SHOW_ALL` for every node including text, and one iterative walk
that records the deepest element and the parent with the most element children and the most child nodes.

```
tools cloud_browser set-viewport --lease-id=$L --preset mobile
tools cloud_browser navigate --lease-id=$L --tab-id=$T --url <page> --wait-until=load
tools cloud_browser execute-js --lease-id=$L --tab-id=$T --script-stdin < measure.js
```

### Numbers (phone viewport, after load)

Every count below is one URL. No row is a site-wide figure, and none of them may be quoted as "on every page": the homepage is 1,565 and the two about pages are 5,865, which is a property of what each page renders, not of the site.

| Page | Elements | All nodes (incl. text) | Max depth | Largest parent (element children) | Largest parent (childNodes) |
|---|---|---|---|---|---|
| `/en/` | **1,565** | 2,826 | 11 | **625** — `html>body>div#shell-sheet` | 631 — same element |
| `/ar/` | **1,565** | 2,826 | 11 | **625** — `div#shell-sheet` | 631 |
| `/en/about/` | **5,865** | 12,321 | 13 | **625** — `div#shell-sheet` | 631 |
| `/ar/about/` | **5,865** | 12,321 | 13 | **625** — `div#shell-sheet` | 631 |

Re-ran `/en/about/` in a second navigation: 5,865 / 12,321 / depth 13 / 625 / 631 — identical. The counts are
stable and deterministic.

### Does it reproduce the previous reading?

**Yes, exactly: 5,865 and 1,565 and a 625-child parent all reproduce.** Two things the previous reading left
implicit and that the rule text should pin down, because they change what the number means:

1. **"5,865 nodes" is an element count, not a node count.** `getElementsByTagName("*")` on `/en/about/` gives
   5,865; the same page has **12,321** DOM nodes once text nodes are counted. A gate that counts nodes and a
   gate that counts elements will disagree by a factor of 2.1 on this site while both being right.
2. **The 625-child parent is not an about-page property.** It is `div#shell-sheet`, the app menu sheet that
   every page carries: the homepage has the same 625-child parent and the same 631 childNodes. So "5,865 and
   625 on both about pages, 1,565 on the homepage" is correct, but the 625 belongs to the shell, not to the
   about page, and it is identical on all four pages.

No disagreement found. The only correction is definitional.

### Verdict

**Rule 5.10 is proven.** The measurement reproduces the prior reading to the digit on all three figures, is
stable across runs, and the rule now has a recorded command, a recorded viewport (390x844, dpr 1) and two
definitional notes (element vs node, and the shell's 625-child sheet) to stop the next reading drifting.

---

## Verdicts, one line each

| Rule | Check | Can it be marked proven? |
|---|---|---|
| 5.5 | Image audit | **No — nothing to audit.** 0 images on all four pages; mark the rule not-applicable for this site, not proven. |
| 14.5 | Six markup queries | **Yes.** All five named queries ran on all four pages with counts; the four pages pass, the app pages behind them fail on 16 unlabelled fields and 2 missing `alt`. |
| 2.5 | Payload test | **Yes.** 644 pages, 626 fields, 3,756 injections, 0 executions, 0 requests, 0 forms; the "no such fields" answer is the right one for a no-backend site. |
| 5.10 | DOM counts | **Yes.** Reproduces 5,865 / 1,565 / 625 exactly and stably; two definitional notes added. |

## What was blocked or bounded

* Check 3 ran against a **local mirror**, not the live site, as instructed. The mirror reproduces the CSP and
  the security headers, but not Cloudflare and not dynamically imported app assets; 4 of 644 pages could not
  be fully measured for that reason and are named above.
* Check 3 covers fields present **at load**. Fields that only appear after in-app actions (adding an invoice
  line, opening a panel) were not enumerated; on `/en/invoice/` the 15 load-time fields are the whole document
  form, but this is a bound worth writing into the rule.
* The clickable query cannot see listeners attached from JavaScript. It was scored on inline `on*` attributes,
  `role` on non-native elements, and the `cursor:pointer`-outside-`a`/`button` proxy — the three things a gate
  can actually observe.
* The `625`-child figure is measured at 390x844. The shell sheet is populated from the catalogue JSON at load,
  so the figure should be viewport-independent, but that was not verified at other widths.

---

## Appendix A — `measure.js` (checks 1, 2, 4)

Run with `tools cloud_browser execute-js --script-stdin < measure.js` on a page already navigated with
`--wait-until=load`. It returns one JSON string.

```js
return await (async () => {
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  await sleep(200);
  const out = {};
  out.url = location.href;
  out.lang = document.documentElement.getAttribute('lang');
  out.dir = document.documentElement.getAttribute('dir');
  out.title = document.title;
  out.viewport = { w: innerWidth, h: innerHeight, dpr: devicePixelRatio };
  out.ua = navigator.userAgent;

  function pathOf(el){
    if (!el || el.nodeType !== 1) return '';
    const parts = []; let e = el, n = 0;
    while (e && e.nodeType === 1 && n < 4) {
      let s = e.tagName.toLowerCase();
      if (e.id) s += '#' + e.id;
      else if (e.className && typeof e.className === 'string') { const c = e.className.trim().split(/\s+/).slice(0,2).join('.'); if (c) s += '.' + c; }
      parts.unshift(s); e = e.parentElement; n++;
    }
    return parts.join('>');
  }
  const rectOf = el => { const r = el.getBoundingClientRect(); return {x: Math.round(r.x), y: Math.round(r.y), w: Math.round(r.width), h: Math.round(r.height)}; };

  const all = Array.from(document.getElementsByTagName('*'));
  out.totalElements = all.length;
  let nodeCount = 0; const tw = document.createTreeWalker(document, NodeFilter.SHOW_ALL);
  while (tw.nextNode()) nodeCount++;
  out.totalNodesAll = nodeCount;

  let maxDepth = 0, maxDepthPath = '', maxChildren = 0, maxChildrenEl = '', maxChildNodes = 0, maxChildNodesEl = '';
  const stack = [[document.documentElement, 1]];
  while (stack.length) {
    const [el, d] = stack.pop();
    if (d > maxDepth) { maxDepth = d; maxDepthPath = pathOf(el); }
    const kids = el.children;
    if (kids.length > maxChildren) { maxChildren = kids.length; maxChildrenEl = pathOf(el) + ' (' + kids.length + ' element children)'; }
    if (el.childNodes.length > maxChildNodes) { maxChildNodes = el.childNodes.length; maxChildNodesEl = pathOf(el) + ' (' + el.childNodes.length + ' childNodes)'; }
    for (let i = 0; i < kids.length; i++) stack.push([kids[i], d + 1]);
  }
  out.maxDepth = maxDepth; out.maxDepthPath = maxDepthPath;
  out.maxChildren = maxChildren; out.maxChildrenEl = maxChildrenEl;
  out.maxChildNodes = maxChildNodes; out.maxChildNodesEl = maxChildNodesEl;

  out.imgCount = document.querySelectorAll('img').length;
  out.imgs = Array.from(document.querySelectorAll('img')).map(i => ({src: i.currentSrc || i.src, loading: i.getAttribute('loading'), alt: i.getAttribute('alt'), nw: i.naturalWidth, nh: i.naturalHeight, rect: rectOf(i)}));
  out.picture = document.querySelectorAll('picture').length;
  out.svg = document.querySelectorAll('svg').length;
  out.canvas = document.querySelectorAll('canvas').length;
  out.video = document.querySelectorAll('video').length;
  out.iframe = document.querySelectorAll('iframe').length;
  out.objectEmbed = document.querySelectorAll('object,embed').length;
  out.inputImage = document.querySelectorAll('input[type=image]').length;

  const bgs = []; const t0 = performance.now(); let bgTrunc = false;
  for (const el of all) {
    if (performance.now() - t0 > 12000) { bgTrunc = true; break; }
    const cs = getComputedStyle(el);
    if (cs.backgroundImage && cs.backgroundImage !== 'none') bgs.push({el: pathOf(el), kind: 'element', image: cs.backgroundImage.slice(0, 140), rect: rectOf(el)});
    if (cs.listStyleImage && cs.listStyleImage !== 'none') bgs.push({el: pathOf(el), kind: 'list-style', image: cs.listStyleImage.slice(0, 100), rect: rectOf(el)});
    const b = getComputedStyle(el, '::before'), a = getComputedStyle(el, '::after');
    if (b.backgroundImage && b.backgroundImage !== 'none') bgs.push({el: pathOf(el), kind: '::before', image: b.backgroundImage.slice(0, 140), rect: rectOf(el)});
    if (a.backgroundImage && a.backgroundImage !== 'none') bgs.push({el: pathOf(el), kind: '::after', image: a.backgroundImage.slice(0, 140), rect: rectOf(el)});
  }
  out.bgImages = bgs; out.bgTruncated = bgTrunc;

  const res = performance.getEntriesByType('resource').map(r => ({name: r.name, type: r.initiatorType, encoded: r.encodedBodySize, decoded: r.decodedBodySize, transfer: r.transferSize}));
  out.resourceCount = res.length;
  out.imageResources = res.filter(r => r.type === 'img' || /\.(png|jpe?g|gif|webp|avif|svg|ico)(\?|$)/i.test(r.name));
  out.allResources = res.map(r => ({n: r.name.replace(location.origin, ''), t: r.type, e: r.encoded}));

  const lcp = await new Promise(resolve => {
    let last = null;
    try {
      const po = new PerformanceObserver(l => { for (const e of l.getEntries()) last = e; });
      po.observe({type: 'largest-contentful-paint', buffered: true});
      setTimeout(() => { try { po.disconnect(); } catch (e) {} resolve(last); }, 600);
    } catch (e) { resolve(null); }
  });
  out.lcp = lcp ? {startTime: Math.round(lcp.startTime), size: lcp.size, url: lcp.url || '', tag: lcp.element ? lcp.element.tagName : '', elPath: lcp.element ? pathOf(lcp.element) : '', loadingAttr: lcp.element && lcp.element.getAttribute ? lcp.element.getAttribute('loading') : null, text: ((lcp.element && lcp.element.textContent) || '').trim().slice(0, 70)} : null;

  out.h1 = Array.from(document.querySelectorAll('h1')).map(h => (h.textContent || '').trim().slice(0, 90));
  out.h1count = out.h1.length;
  const imgs = Array.from(document.querySelectorAll('img'));
  out.imgMissingAlt = imgs.filter(i => !i.hasAttribute('alt')).length;
  out.imgEmptyAlt = imgs.filter(i => i.getAttribute('alt') === '').length;
  const fields = Array.from(document.querySelectorAll('input,select,textarea'));
  out.fieldCount = fields.length;
  out.fields = fields.map(f => {
    let how = 'NONE', labelText = '';
    if (f.labels && f.labels.length) { how = 'label'; labelText = Array.from(f.labels).map(l => l.textContent.trim()).join(' | ').slice(0, 70); }
    else if (f.getAttribute('aria-label')) { how = 'aria-label'; labelText = f.getAttribute('aria-label'); }
    else if (f.getAttribute('aria-labelledby')) { how = 'aria-labelledby'; const t = document.getElementById(f.getAttribute('aria-labelledby')); labelText = t ? t.textContent.trim().slice(0, 70) : '(target missing)'; }
    else if (f.title) { how = 'title'; labelText = f.title; }
    return {tag: f.tagName.toLowerCase(), type: f.type || '', id: f.id || '', name: f.name || '', how, labelText, ph: f.placeholder || '', hidden: !!(f.offsetParent === null && f.type !== 'hidden')};
  });
  const inlineH = Array.from(document.querySelectorAll('[onclick],[onkeydown],[onkeyup],[onmousedown],[onmouseup],[ontouchstart],[onsubmit]'));
  out.inlineHandlerTotal = inlineH.length;
  out.inlineHandlerNonNative = inlineH.filter(el => !['BUTTON','A','INPUT','SELECT','TEXTAREA','SUMMARY','FORM'].includes(el.tagName)).map(el => ({tag: el.tagName, path: pathOf(el), attrs: el.getAttributeNames().filter(n => n.indexOf('on') === 0).join(',')}));
  const roleInteractive = Array.from(document.querySelectorAll('[role=button],[role=link],[role=menuitem],[role=tab]')).filter(el => !['BUTTON','A'].includes(el.tagName));
  out.roleInteractiveNonNative = roleInteractive.map(el => ({tag: el.tagName, role: el.getAttribute('role'), path: pathOf(el), tabindex: el.getAttribute('tabindex')}));
  out.buttons = document.querySelectorAll('button').length;
  out.linksWithHref = document.querySelectorAll('a[href]').length;
  out.anchorsNoHref = document.querySelectorAll('a:not([href])').length;
  out.divsWithTabindex = Array.from(document.querySelectorAll('[tabindex]')).filter(el => !['BUTTON','A','INPUT','SELECT','TEXTAREA'].includes(el.tagName)).map(el => ({tag: el.tagName, ti: el.getAttribute('tabindex'), path: pathOf(el)})).slice(0, 20);
  out.forms = document.querySelectorAll('form').length;
  return JSON.stringify(out);
})();
```

## Appendix B — local mirror + server (check 3)

```python
# mirror: sitemap -> every page -> every same-origin src/href asset -> every url() in the CSS
sm = urlopen(BASE + '/sitemap.xml').read().decode()
locs = sorted(set(re.findall(r'<loc>(.*?)</loc>', sm)))
# 644 pages fetched with 10 threads -> /tmp/mirror/<path>/index.html  (34,092,059 bytes)
# assets: every src|href="/...\.(js|css|json|svg|txt|png|webmanifest)" from the pages
#         plus every url(...) inside those CSS files             (1,055 files, 7,796,878 bytes)
```

```python
import os, sys, json, threading, http.server, socketserver, urllib.parse
ROOT='/tmp/mirror'; PROBE='/tmp/probe'; RES='/tmp/probe/results.jsonl'
CSP=("script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' blob:; worker-src 'self' blob:; "
     "style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self'; connect-src 'self'; "
     "frame-src 'self' blob: data:; object-src 'self' data:; base-uri 'self'")
lock=threading.Lock()
class H(http.server.BaseHTTPRequestHandler):
    protocol_version='HTTP/1.1'
    def log_message(self, *a): pass
    def _send(self, code, body, ctype='text/html; charset=utf-8'):
        if isinstance(body,str): body=body.encode('utf-8')
        self.send_response(code); self.send_header('Content-Type',ctype)
        self.send_header('Content-Length',str(len(body)))
        self.send_header('Content-Security-Policy',CSP)
        self.send_header('X-Content-Type-Options','nosniff')
        self.send_header('Referrer-Policy','strict-origin-when-cross-origin')
        self.end_headers(); self.wfile.write(body)
    def do_POST(self):
        n=int(self.headers.get('Content-Length') or 0)
        data=self.rfile.read(n)
        with lock:
            with open(RES,'ab') as f: f.write(data+b'\n')
        self._send(204,'','text/plain')
    def do_GET(self):
        p=urllib.parse.urlparse(self.path).path
        if p=='/_pages.json':
            return self._send(200, open(PROBE+'/pages.json','rb').read(), 'application/json')
        if p=='/_count':
            try: n=sum(1 for _ in open(RES,'rb'))
            except Exception: n=0
            return self._send(200, str(n), 'text/plain')
        if p=='/_h.html':
            return self._send(200, open(PROBE+'/_h.html','rb').read(), 'text/html; charset=utf-8')
        if p=='/_probe.js':
            return self._send(200, open(PROBE+'/_probe.js','rb').read(), 'application/javascript')
        if p=='/favicon.ico':
            return self._send(404,b'')
        fp=os.path.join(ROOT, p.lstrip('/'))
        if os.path.isdir(fp): fp=os.path.join(fp,'index.html')
        if not os.path.exists(fp):
            return self._send(404, 'not found '+p, 'text/plain')
        data=open(fp,'rb').read()
        if fp.endswith('.html'):
            txt=data.decode('utf-8','replace')
            if '</body>' in txt: txt=txt.replace('</body>','<script defer src="/_probe.js"></script></body>',1)
            else: txt=txt+'<script defer src="/_probe.js"></script>'
            return self._send(200, txt)
        ct='application/octet-stream'
        for ext,c in [('.js','application/javascript'),('.css','text/css'),('.json','application/json'),('.svg','image/svg+xml'),('.png','image/png'),('.txt','text/plain'),('.webmanifest','application/manifest+json'),('.html','text/html; charset=utf-8')]:
            if fp.endswith(ext): ct=c; break
        return self._send(200, data, ct)
class S(socketserver.ThreadingMixIn, http.server.HTTPServer):
    daemon_threads=True; allow_reuse_address=True
if __name__=='__main__':
    port=int(sys.argv[1]) if len(sys.argv)>1 else 8765
    S(('127.0.0.1',port),H).serve_forever()
```

Then, per page, `google-chrome --headless=new --disable-gpu --no-sandbox --disable-dev-shm-usage
--user-data-dir=/tmp/cph --window-size=390,844 http://127.0.0.1:8765<path>`, results POSTed back to the
server's `/_result` route and appended to `results.jsonl`.

## Appendix C — `_probe.js` (check 3)

Injected by the server into every page as `<script defer src="/_probe.js">`, so it runs after the app's own
deferred scripts.

```js
(function(){
  var CANON = [
    {name:'quote',        v:'"><b>x</b>'},
    {name:'angle',        v:'<x>'},
    {name:'js-url',       v:'javascript:alert(1)'},
    {name:'encoded',      v:'%3Cimg%20src%3Dx%20onerror%3Dwindow.__pwned%3D1%3E'}
  ];
  var ACTIVE = [
    {name:'x-script',     v:'<script>window.__pwned=1<\/script>'},
    {name:'x-img-onerror',v:'<img src=x onerror="window.__pwned=1">'}
  ];
  function setVal(el, v){
    if (el.isContentEditable) { el.textContent = v; }
    else { el.value = v; }
    el.dispatchEvent(new Event('input', {bubbles:true}));
    el.dispatchEvent(new Event('change', {bubbles:true}));
    el.dispatchEvent(new KeyboardEvent('keyup', {bubbles:true, key:'a'}));
  }
  function desc(el){
    var lbl='', how='NONE';
    if (el.labels && el.labels.length) { how='label'; lbl=Array.prototype.map.call(el.labels,function(l){return (l.textContent||'').trim();}).join(' | '); }
    else if (el.getAttribute && el.getAttribute('aria-label')) { how='aria-label'; lbl=el.getAttribute('aria-label'); }
    else if (el.getAttribute && el.getAttribute('aria-labelledby')) { how='aria-labelledby'; var t=document.getElementById(el.getAttribute('aria-labelledby')); lbl=t?(t.textContent||'').trim():'(target missing)'; }
    else if (el.title) { how='title'; lbl=el.title; }
    else if (el.placeholder) { how='placeholder-only'; lbl=el.placeholder; }
    return {tag:el.tagName.toLowerCase(), type:(el.type||''), id:el.id||'', name:el.name||'', labelHow:how, label:lbl.slice(0,60)};
  }
  function run(){
    var out = {path: location.pathname, title: document.title, lang: document.documentElement.getAttribute('lang'), dir: document.documentElement.getAttribute('dir'),
               booted: !document.querySelector('.preboot'), appKids: (function(){var a=document.getElementById('warsha-app'); return a?a.children.length:null;})(),
               forms: [], fieldCount: 0, fields: [], injections: [], error: null};
    try {
      out.forms = Array.prototype.map.call(document.forms, function(f){ return {action: f.getAttribute('action')||'', method: (f.getAttribute('method')||'get'), elements: f.elements.length}; });
      var cands = Array.prototype.slice.call(document.querySelectorAll('input,textarea,select,[contenteditable=""],[contenteditable="true"]'));
      var writable = cands.filter(function(el){
        if (el.tagName==='INPUT') {
          var t=(el.type||'text').toLowerCase();
          if (['hidden','submit','button','reset','image','file','checkbox','radio','range','color','date','time','number'].indexOf(t)>=0) return false;
        }
        if (el.tagName==='SELECT') return false;
        if (el.disabled) return false;
        return true;
      });
      out.fieldCount = writable.length;
      out.fields = writable.map(desc);
      for (var i=0;i<writable.length;i++){
        var el = writable[i]; var d = desc(el);
        var payloads = CANON.concat(ACTIVE);
        for (var j=0;j<payloads.length;j++){
          var p = payloads[j];
          window.__pwned = 0;
          var before = performance.getEntriesByType('resource').length;
          var rec = {field: d.id || d.name || (d.tag+'['+i+']'), payload: p.name};
          try {
            setVal(el, p.v);
            rec.pwned = !!window.__pwned;
            rec.newRequests = performance.getEntriesByType('resource').length - before;
            rec.valueAfter = (el.isContentEditable ? el.textContent : el.value).slice(0, 80);
            rec.imgXEl = document.querySelectorAll('img[src="x"]').length;
            rec.onerrorAttrs = document.querySelectorAll('[onerror]').length;
            rec.bElX = Array.prototype.some.call(document.querySelectorAll('b'), function(b){return (b.textContent||'').trim()==='x';});
            rec.textEcho = document.body.innerText.indexOf(p.v)>=0;
          } catch(e) { rec.error = String(e).slice(0,120); }
          out.injections.push(rec);
        }
        try { setVal(el, ''); } catch(e){}
      }
    } catch(e) { out.error = String(e).slice(0,200); }
    var json = JSON.stringify(out);
    var pre = document.createElement('pre'); pre.id='__probe_done'; pre.textContent=json;
    document.documentElement.appendChild(pre);
    try { navigator.sendBeacon('/_result', new Blob([json], {type:'application/json'})); } catch(e){}
  }
  try { run(); } catch(e) {
    var pre=document.createElement('pre'); pre.id='__probe_done'; pre.textContent=JSON.stringify({path:location.pathname, error:'outer:'+String(e)});
    document.documentElement.appendChild(pre);
  }
})();
```
