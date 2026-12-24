---
name: rule-14-4-installable-app
description: "Rule 14.4 of the Warsha playbook: an installable web app needs HTTPS, a manifest with the right icons, a service worker, and a passing installability audit - including a fast load on a slow connection. Use when a page claims an app can be installed, when a PWA is being built, and when the copy on a page promises offline use. Carries the four requirements, the audit, and the claim our own homepage already makes."
primary-agent-roles: [task_agent]
---

# Rule 14.4: an installable app needs HTTPS, a manifest, a service worker and a passing audit

**Scope:** [site]
**Door:** instruction, from KO-1 (ZeroCho, 8 Jul 2019), and load-bearing on a claim our own homepage already makes: "Install any app and it keeps working offline, with one tap."
**Status:** **owed, and the claim is live.** The homepage copy promises installation and offline use on every app page. Checked from outside on 24 Dec 2026 at 22:25: **the offline half is real** - `/sw.js` is 200, 7,173 bytes, precaching the shell, caching apps as used, with a `SAVED` cache a deploy does not delete and a per-app offline page in the reader's language - and **the install half is absent**: no manifest at any of the three usual paths, no `<link rel="manifest">`, only `/favicon.svg` as an icon. So the promise fails on one word, and it fails next to a mechanism that delivers the harder half of it. That makes this rule unusual in this section: the other rules are about a page being good, and this one is about a page keeping a promise it has already made. Section 7 carries both facts side by side and the two options; section 8 names the artifacts.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**A page that says its apps can be installed must be installable: HTTPS only, a manifest with 192 and 512 pixel icons, a registered service worker that serves the app offline, and a passing installability audit on a throttled connection.** Concretely: the manifest exists and is linked, its icons are the two sizes the install prompt requires, the service worker registers and caches what the app needs to run offline, and the audit passes with the network throttled - because the audit's own criteria include a fast load, and a slow page fails it even when the other three are in place.

The rule as a list of what it forbids:

- It is **broken** by a page whose copy says "install" and which has no manifest, because the promise has no mechanism.
- It is **broken** by a manifest without a 192px and a 512px icon, because the install prompt requires both and will not offer the app without them.
- It is **broken** by a service worker that registers but caches nothing the app needs, because the app installs and then fails offline - which is worse than not installing.
- It is **broken** by passing the audit on a fast connection and failing it on a slow one, because the audit's criteria include the load and the visitor's connection is not the lane's.
- It is **broken** by an install claim on a page whose app needs the network to do its work, because offline is part of what was promised.
- It is **not broken** by an app that is not installable and does not say it is, because the rule is about the promise.
- It is **not broken** by a manifest that carries more than two icons, or a service worker that caches more than the minimum.

The one-line form: **https <yes>, manifest <path>, icons 192+512 <yes|no>, service worker <registered|caching>, audit on throttled <pass|fail>, claim on page <yes|no>**.

## 2. Why it exists

Installability is a promise with four conditions, and a page that makes the promise without meeting them has told the visitor something untrue. That is the whole rule, and it is why it belongs in the same section as the design rules rather than in a technical appendix: the promise is in the copy, so the mechanism has to exist.

The source's own experience is the useful part. ZeroCho records his own blog being installable only sometimes, and the reason is the one lanes miss: the audit's criteria include a fast load on a slow connection, so a page can have the manifest, the icons and the service worker and still not offer installation, because it takes too long to arrive on 3G. The mechanism is not the promise; the audit is.

For us the stakes are higher than for a blog. The homepage says every app keeps working offline with one tap, and the apps are the product. A visitor who installs the photo compressor and finds it needs the network has been told something false by the page that sold it.

- **Source:** KO-1, ZeroCho, 8 Jul 2019, https://www.zerocho.com/category/HTML&DOM/post/5a9a638033c01a001bfa6912 - read 24 Dec 2026 by the batch lane: HTTPS, a manifest with 192 and 512 px icons, a registered service worker, and an audit that also requires a fast load on 3G.
- **The claim on our own site:** "Install any app and it keeps working offline, with one tap." Read from `/en/` on 24 Dec 2026, in the second paragraph of the homepage.
- **My reading:** the "the claim makes the rule load-bearing" framing, the offline check, the throttled audit, and the report line are mine. The four requirements are the source's.

## 3. The steps

1. **Find the claim, if there is one.** Grep the copy for "install", "offline", "on your device", "add to home screen". A claim makes the rule mandatory; no claim makes it optional. Our homepage has one.
2. **Check HTTPS.** The site is served over HTTPS if the install prompt is to exist at all; a mixed-content page fails it even when the top-level document is secure.
3. **Check the manifest.** Linked from the document, `name`, `short_name`, `start_url`, `display: standalone`, `background_color`, `theme_color`, and icons at **192x192** and **512x512** - both, in PNG, with `purpose: any` and ideally a `maskable` variant.
4. **Check the service worker.** Registered from the page, scope covering the app, and caching what the app needs to run offline: the document, its CSS, its script, its font, and any data it fetches. Then test it: load the app, go offline, reload, and use it.
5. **Run the installability audit with the network throttled.** Chrome's Application panel reports installability and lists what is missing; Lighthouse's PWA audit gives a pass or a list. Throttle to Slow 4G first, because the audit's load criterion is the one that fails on a fast connection.
6. **Test the install itself once**, on a real device: install, open from the home screen, use it offline, then uninstall. That is the only test of the promise as the visitor experiences it.
7. **Record the four answers plus the audit result**, with the date and the device.
8. **If the claim cannot be met, change the claim.** A page that says "runs in your browser" is true and needs no manifest; a page that says "install" is making a promise with four conditions. The copy is a decision the owner makes, and the rule's job is to make the mismatch visible.

**No gate: the audit is the gate, and it is run by a person or a CI step.** A build could fail on a missing manifest or a missing icon; it is not written here.

## 4. The check

- **What to measure:** HTTPS, the manifest and its two icon sizes, the service worker's registration and its offline behaviour, and the audit result on a throttled connection.
- **Where the number comes from:** the browser's Application panel, the manifest file itself, an offline reload, and Lighthouse's PWA audit with throttling on.
- **What passing looks like:** HTTPS, a manifest with 192 and 512 icons, a service worker that serves the app offline after a first visit, and a passing audit on Slow 4G.
- **What failing looks like:** an install prompt that never appears; a manifest with only a 512 icon; a service worker that registers and caches the shell but not the app's script; an audit that passes unthrottled and fails at 4x CPU.
- **Watch it fail first:** the source's own case is the demonstration - a blog that was installable only sometimes because the load was slow on 3G. That is a failure that no amount of manifest checking would catch, and it is why the audit is in the check rather than in the appendix.

**The report line a lane pastes:**

```
14.4: claim on page <yes|no, quote>; https <yes>; manifest <path> icons 192+512 <yes|no>;
service worker <registered|caches app|offline reload works>; audit <pass|fail> on <Slow 4G, 4x CPU>;
installed on <device> and used offline <yes|no>; <date>
```

## 5. The failure it prevents

- **The failure:** a page promises installation and offline use, the mechanism is missing or partial, and the visitor who believed it gets an app that needs the network - which is worse than a page that never offered.
- **The evidence:** the claim is on our own homepage, in the copy, today: "Install any app and it keeps working offline, with one tap." The repository records no manifest, no service worker and no audit. So the promise is currently unbacked by any artifact, and the rule's status is owed rather than not-applicable.
- **What it cost:** nothing measured, and the cost is the promise itself. A visitor who installs and finds it needs the network does not report a bug; they conclude the site was not what it said.

## 6. When it does not apply

- **A page that makes no install claim** - because there is no promise to keep; the rule is optional and the copy is honest.
- **A page that is a document rather than an app** - an article, a legal page - because installation is not offered and offline is not promised.
- **An app that genuinely needs the network** - a tool that calls a model or a server - because offline is not part of what it does; the copy then says so, and the rule's promise half does not apply.
- **Never** is the answer for a page whose copy says "install" or "works offline". Those two words are the trigger, and they are in our own homepage today.

## 7. Worked example, from our own site

**The claim, quoted from `/en/`, read 24 Dec 2026:** "Install any app and it keeps working offline, with one tap." It is the second paragraph of the homepage, above the search field, and it is the strongest promise on the page.

**What the parent's check of the live site found, from outside, 24 Dec 2026 22:25.** Two facts, and they do not point the same way:

| Half | What exists | Verdict |
| --- | --- | --- |
| **Offline** | `/sw.js` returns **200, 7,173 bytes**, and it is careful work: the shell is precached in full, apps are cached as they are used, there is a separate `SAVED` cache that a deploy does not delete because a deliberate save must not become a save in a cache nobody reads, and each app has an offline page in the person's own language rather than the browser's error | **real, and engineered** |
| **Install** | `/manifest.json`, `/manifest.webmanifest` and `/site.webmanifest` all **404**; there is no `<link rel="manifest">` in the HTML; the only icon is `/favicon.svg` | **absent** |

**So the promise fails on one word.** No manifest and no icons means no install prompt, no home-screen icon and no "one tap" - and the offline half, which is the harder half and the one a lane would expect to be missing, is the half that exists. The word *install* is doing work the platform cannot back, while the mechanism behind the word *offline* is better than most sites have.

**The general rule this teaches, and it belongs in every capability claim:** *a claim is proven by the mechanism that delivers it, not by an adjacent mechanism that delivers something similar.* The site has an offline mechanism and makes an install claim; both are true statements about different things, and the closeness of the two is what makes the gap invisible. A lane that checked for a service worker, found one, and reported the promise kept would have been right about the offline half and wrong about the page.

**The two options, and neither is written as the outcome yet** (the owner has the choice; the front-door lane has been given it with the proof attached, and this file records the options rather than a decision that has not been made):

- **Add the mechanism.** A manifest with `name`, `short_name`, `start_url`, `display: standalone` and icons at 192 and 512, linked from the head, plus a maskable 512 for the launcher. The service worker is already there and already caches the shell; the manifest is the missing half of an install, and it is hours rather than days.
- **Change the word.** "Install any app and it keeps working offline" becomes "Every app runs in your browser and keeps working offline after the first visit" - true today, backed by the worker that exists, and asking nothing of the build.

**What is not acceptable is the state as found:** a promise the platform cannot deliver, next to a mechanism that delivers the harder half of it. When the owner chooses, this section gets the decision, the date, and the artifact that proves the chosen option - and until then the rule's status stays owed.

## 14. The manifest, field by field

A manifest is small and every field is read by something, so it is worth writing out what each one does:

```json
{
  "name": "Warsha",
  "short_name": "Warsha",
  "start_url": "/en/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#000000",
  "theme_color": "#000000",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

**What each field decides:**

- **`name` and `short_name`** are what the home screen and the install prompt show. A `short_name` longer than about twelve characters is truncated, and the truncation is what the visitor sees.
- **`start_url`** is what opens when the app is launched from the home screen. It has to be in the service worker's cache, or the installed app opens to a network error.
- **`scope`** decides which pages count as part of the app. A narrow scope means a link from the app to another page opens a browser, which is usually wrong for a catalogue.
- **`display`** of `standalone` is the minimum for an installed feel; `minimal-ui` and `browser` are the fallbacks and they look like a bookmark.
- **`background_color`** is the splash screen's ground, and it is the first thing a visitor sees when they launch the app. A white splash on a black site is a flash, and it is the same class of defect as the theme flash in 5.9.
- **`theme_color`** is the browser UI's colour in some contexts; on a black site it should be black, or the top bar is a stripe of the wrong colour.
- **`purpose: maskable`** matters on Android, where the launcher crops the icon to a shape. Without a maskable icon the icon is shrunk inside a white circle, which looks broken and is the most common visual defect of an installed app.

**The check for the manifest:** open DevTools, Application, Manifest, and read the panel. It lists the parsed fields, the icons it found with their sizes, and any errors - a 404 icon, a missing `start_url`, a size that does not match the declared one. That panel is the manifest's check, and it takes a minute.

## 15. The service worker, and the cache list

A service worker is a script that sits between the page and the network. For an installable app it has one job: serve the app's own files when the network is not there.

```js
const CACHE = 'warsha-v1';
const ASSETS = ['/en/', '/site.css', '/shell.js', '/fonts/warsha-arabic.woff2', '/icon-192.png'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE).then(c => c.addAll(ASSETS)));
});

self.addEventListener('fetch', e => {
  e.respondWith(caches.match(e.request).then(r => r || fetch(e.request)));
});
```

**What to notice in those twelve lines:**

- **The cache list is the app's needs, written down.** If the app's script is not in it, the installed app opens and does nothing - the partial failure this rule names.
- **The version in the cache name is how a new deploy replaces the old cache.** Without it, visitors keep the old files forever, which is the failure mode of a service worker done carelessly.
- **The fetch handler serves from the cache first**, which is right for static files and wrong for anything that must be fresh; an app that reads data needs a different strategy for that data.
- **There is no `skipWaiting` here on purpose.** An immediate takeover can leave a page running half old code and half new, which is worse than a reload on the next visit.

**What the worker must not do:** cache the whole site on first visit, because that is a large download the visitor did not ask for; or cache a 404, because a cached error is permanent.

## 16. The install test, which is the only real test

The audit checks the mechanism; the install test checks the promise. Five steps, on a real device, once:

1. **Open the site on the phone's browser** over a normal connection.
2. **Install it** from the browser's menu or the install prompt, and confirm the icon on the home screen looks right - which is where a non-maskable icon shows itself.
3. **Open it from the home screen** and confirm it opens standalone, at the right `start_url`, with the right splash colour.
4. **Turn off the network** (aeroplane mode), then open an app and use it: compress a photo, read a PDF, do the thing the app is for.
5. **Uninstall it**, and confirm the site is unchanged for a visitor who never installed anything.

**What each step catches:** the icon step catches the maskable failure; the launch step catches a `start_url` that is not cached; the offline step catches the cache list; the uninstall step catches a service worker that has left the browser in a state the visitor cannot get out of, which is rare and very bad.

**Why a device and not an emulator:** the install prompt's behaviour, the icon's cropping and the splash screen are all platform features that an emulator approximates. The rule's claim is about the visitor's phone, so the test is on a phone.

## 17. Where the claim and the mechanism can drift apart

Three ways a site can end up promising more than it delivers, all of them common and all of them invisible to a build:

- **The copy is written before the mechanism.** A marketing sentence says "install" because it sounds good, and the engineering work is scheduled for later. The rule's answer is to change the sentence until the work lands.
- **The mechanism is built for the shell and not the apps.** The manifest and the worker exist for `/en/`, so the homepage installs, and the apps behind it do not work offline. The visitor installs a catalogue that cannot open its own tools.
- **The mechanism is built and then rots.** A new app is added without adding its files to the cache list, so it is the one app that fails offline. The check that catches this is the install test on the newest app, not on the first one.

**The discipline:** the install test is run on the app that shipped most recently, because the cache list is the thing that goes stale first and the newest app is the one most likely to be missing from it.

## 18. What this rule is not

It is not an argument that every page should be a PWA. Most pages should not: an article does not need a manifest, and a marketing page that installs is a page that takes up space on someone's home screen for no reason.

**It is an argument about honesty in one specific sentence.** If the copy says "install", the four conditions apply. If the copy says "runs in your browser", they do not. The distance between those two sentences is a day of work or a minute of editing, and the rule's job is to make the choice explicit rather than leaving the page promising something nobody built.

**And it is an argument about the audit's last criterion**, which is the one that connects this rule to the rest of the section: the load. An installable app that takes three seconds to arrive on 3G does not install, which means 5.3, 5.6 and 5.8 are prerequisites for this rule rather than neighbours of it.

## 19. The objections, continued

**"The manifest is generated by the framework."** Then check the panel, because a generated manifest with a missing icon is a common failure and the framework will not tell you.

**"The service worker is registered by a plugin."** Then check its cache list, because a plugin's default is often the shell and not the app.

**"We tested it and the prompt appeared."** On which browser, at which connection speed, with which icon? The source's blog had the prompt appear sometimes, and the reason was the load.

**"Offline support is a lot of work for a small site."** Then change the sentence. The rule does not require the work; it requires that the page not promise work that was not done.

**"Our apps are static, the browser cache handles it."** A browser cache is evicted under pressure and is not a guarantee; a service worker is. The difference is the difference between "usually" and "keeps working offline".

## 20. The record

```
14.4 - installability, <page>, <date>

claim on page:     <yes|no>  "<the quote>"
https:             <yes|no>  <mixed content: none|list>
manifest:          <path>    name <…> start_url <…> display <…>
icons:             192 <yes|no>, 512 <yes|no>, maskable <yes|no>
service worker:    <registered|not>, scope <…>, cache list <n files>
offline reload:    <works|fails at: …>
audit:             <pass|fail> on <Slow 4G, 4x CPU>, <what it named>
install test:      <device>, icon <ok|wrong>, launch <ok|wrong>, offline use <ok|fail>
```

**The two lines that decide the verdict:** the claim, because a page without one is not bound by the rule; and the offline reload, because it is the only line that tests the promise rather than the mechanism.
## 21. Provenance

- **Source:** KO-1 (ZeroCho, 8 Jul 2019): the four requirements, and the observation that the audit also requires a fast load on 3G, which is why his own blog was installable only sometimes.
- **The claim:** quoted from our own homepage, `/en/`, read 24 Dec 2026.
- **Transcript status:** a written source read rather than transcribed; the claim is quoted from the page as served.
- **What is mine:** the "claim makes it load-bearing" framing, the offline reload test, the throttled audit, the install-and-use test on a device, and the report line.
- **Where the claim was checked:** the claim's existence, on our own page; the mechanism, nowhere.
- **Owed:** the manifest path, the icon sizes, the service worker's scope and cache, the audit on a throttled connection, and one real install-and-use-offline test on a device.

## 9. The four requirements, and what each one actually needs

**HTTPS.** Not just a secure top-level document: every subresource secure too, or the page is mixed content and the install prompt does not appear. A single `http://` image is enough to fail it, and it is the kind of failure that a lane checking only the address bar will miss.

**The manifest.** Linked from the document with `<link rel="manifest" href="/manifest.webmanifest">`, and carrying the fields the install prompt reads: `name`, `short_name`, `start_url`, `display` of `standalone` or better, `background_color`, `theme_color`, and the icons. The two sizes are not a suggestion - 192 for the home screen and 512 for the splash and the store listing - and a manifest with one of them fails.

**The service worker.** Registered, scoped, and **caching what the app needs**: the document, the CSS, the script, the font, and the data the app fetches. A service worker that caches the shell and not the app is the most common partial failure, and it produces the worst experience - an installed app that opens and then fails.

**The audit.** Chrome's installability report and Lighthouse's PWA category both check the three above plus the load. Run it throttled, because the load criterion is measured on the connection the visitor has, not the one the lane has. The source's own case is the proof: three requirements met, install prompt absent, because the page was slow on 3G.

## 10. What offline actually requires

"Works offline" is a claim about every request the app makes, and a lane that has not listed them cannot make it.

**The list, for one of our apps:**

- the document itself
- the stylesheet, including the font file
- the app's script, and any library it loads
- any data file it reads at start
- the icon, for the installed state

**Then the test:** load the app once, switch the network off in DevTools, reload, and use it. If anything is missing, the app shows a blank page, a broken layout, or an error - and each of those tells you which request the cache missed.

**The subtlety:** an app that works offline after one visit is different from an app that works offline after the page it lives on was visited. The service worker has to be registered from the app's own page (or from a page in its scope) and cache the app's own resources, or the visitor installs a shell that does not know about the tool they wanted.

**And the promise's limit:** an app that processes a file entirely in the browser can work offline; one that calls a server cannot. Our apps are the first kind by design - the homepage says everything stays on the device - which is exactly why the offline claim is plausible and why it needs the test.

## 11. The audit, and the criteria that are easy to miss

The installability audit is a list, and four of its criteria are the ones lanes miss:

- **A registered service worker with a fetch handler.** A worker that registers and does nothing fails.
- **A `start_url` that responds 200 when offline.** The URL the installed app opens must be in the cache, not just the page the visitor was on.
- **Icons that are actually reachable.** A manifest that names a 512 icon at a path that 404s fails, and the failure is invisible until the install prompt does not appear.
- **The load.** The audit measures the page's load, and a slow page fails it regardless of the other three. This is the one the source hit, and the one a lane running the audit on a fast connection will never see.

**How to run it:** Chrome DevTools, Application, Manifest (for the fields), Service Workers (for the registration and the offline behaviour), then Lighthouse with the PWA category and Slow 4G throttling. The three panels together cover all four criteria, and each one names what is missing rather than just failing.

## 12. The copy, when the mechanism is not there

There is a decision here that belongs to the owner, and the rule should make it visible rather than decide it:

- **Build the mechanism:** a manifest, two icons, a service worker that caches each app's resources. A day's work for a site whose apps are static, and it makes the claim true.
- **Change the claim:** "Every app runs in your browser" is true today and needs no manifest; "install" and "offline" are the two words that create the obligation.
- **Both, in stages:** change the claim now, build the mechanism next, and put the claim back when the audit passes. That is the honest sequence when the mechanism is not a day's work.

**What the rule forbids is neither of the first two options; it forbids the third state**, where the claim stays and the mechanism does not arrive. That was the state the site was in on 24 Dec 2026, and it was resolved that evening by the second option: the word became **save**, and the save was proven by a real run (section 25). The install claim is gone, so the state is no longer the forbidden one.


## 25. The worked example, settled: both facts side by side, and the outcome

This is the case the rule was written from, and as of 24 Dec 2026 it has an outcome rather than two options.

**The two mechanisms, measured from outside:**

| The promise | The mechanism that would deliver it | Its state, 24 Dec 2026 |
| --- | --- | --- |
| "Install any app" | a web app manifest, plus 192 and 512 icons, plus a service worker in scope | **absent.** `/manifest.json`, `/manifest.webmanifest` and `/site.webmanifest` all 404; no `<link rel="manifest">` in the HTML; the only icon is `/favicon.svg`. No manifest and no icons means no install prompt, no home-screen icon, no one tap. |
| "and it keeps working offline" | a service worker with a precached shell, per-app caching and an offline page | **present and engineered.** `/sw.js` is 200, 7,173 bytes: shell precached in full, apps cached as used, a `SAVED` cache a deploy does not delete, and a per-app offline page in the person's language. |

**So the promise was half true, and the true half was the harder half.** The offline work exists and is good. The install mechanism does not exist at all, and the word "install" was the thing that was wrong - not the engineering.

**The outcome: the word changed to save, everywhere, and it was proven rather than asserted.** The front-door lane opened `/en/tafqit/`, pressed save, and the page reported a service worker controlling it, with one registration and a `warsha-saved` cache holding nine entries for that card. Then it cut the network and reloaded: the title came back, the heading came back, the app mounted, 906 characters of text rendered, and `navigator.onLine` was false. That is the proof of the claim the page now makes, and it is a proof of the mechanism - not of a similar mechanism, and not of the manifest's absence.

**Why save and not the manifest:** the honest word costs nothing and asks nothing of a stranger. A PWA prompt is a permission dialog, and this page's pitch is that nothing leaves the person's device; asking for a permission to make that true would undercut it. The manifest remains an option if the owner ever wants the install prompt, and the rule below is what would make it honest.

## 26. The general rule this case teaches

**A capability claim is proven by the mechanism that delivers it, not by an adjacent mechanism that delivers something similar.**

Three ways to apply it:

1. **Name the mechanism before you write the claim.** "Install" needs a manifest and icons; "offline" needs a service worker with a cache; "one tap" needs an install prompt. If the mechanism is not named, the claim has no test.
2. **Measure each half separately.** A claim with two halves - install *and* offline - has two mechanisms, and proving one proves nothing about the other. The failure mode is a lane that sees the service worker, sees that it works, and concludes the promise is kept.
3. **When the mechanisms disagree, change the claim to match the mechanism that exists.** That is what happened here, and it is cheaper and more honest than building a manifest to justify a word.

**The test:** for every capability verb on the page - install, save, sync, export, run offline, work without an account - point at the thing in the code that delivers it. A verb with no mechanism is a defect in the copy, and a verb whose mechanism is adjacent rather than exact is the same defect with better camouflage.

## 13. The objections a lane will raise

**"Our apps do not need to be installed."** Then the copy should not say they can be. The rule is about the promise, and the promise is on the page.

**"The service worker is a build concern."** It is a page concern: it registers from the page, its scope is a URL, and its cache list is a decision about what the app needs.

**"The audit passes."** On which connection? The source's own blog passed the manifest checks and failed the load, and the install prompt never appeared.

**"Offline is a nice-to-have."** Then it is not a promise, and the copy should say "runs in your browser" instead of "keeps working offline".

**"We will add it after the redesign."** Then the claim is false until then, and the redesign is the moment to either build the mechanism or change the sentence.

**"Our apps are just static files, so they work offline anyway."** A static file still needs to be in a cache to load with no network. Without a service worker, the browser's cache may serve it - and "may" is the state the source's blog was in when it was installable only sometimes.

## 22. The fifteen minutes that would settle it for our site

The rule is owed and the cost of closing it is small, so it is worth writing down as a sequence a lane can follow without deciding anything:

1. Open `https://warsha-4ye.pages.dev/en/` in Chrome. DevTools, Application. **One minute:** is there a manifest, and is there a service worker?
2. Read the manifest panel: the fields, the icons with their sizes, any error. **Two minutes.**
3. Application, Service Workers: is it activated, what is its scope, and what does it report for the cache. **Two minutes.**
4. Lighthouse, PWA category, Slow 4G and 4x CPU. **Five minutes** for the run and the read.
5. Open the photo compressor with the network off and try to compress an image. **Two minutes.**
6. Write the six lines of the record from section 20, and either change the rule's status to proven or hand the finding to whoever owns the build.

**What each outcome means:** if all four pass, the promise is kept and the file says so with a date. If the manifest or the worker is missing, the homepage's second paragraph is the defect, and the fix is either a day of work or a sentence of copy. Either way the visitor stops being told something the repository cannot show.

## 23. The sentence this rule exists to prevent

"Install our app" on a page with no manifest is a sentence that costs the visitor a minute and the site its credibility, and it is invisible in every test that checks that the page loads. The rule's four conditions are the price of that sentence, and the alternative is a different sentence - "every app runs in your browser, and your files stay on your device" - which is true today and asks nothing of the build.

And the check is fifteen minutes, which is less than the time a visitor spends wondering why the install prompt never appears.

That is the rule: a promise with four conditions, or no promise at all.

## 24. The claim and the copy, one last time

The page's second paragraph says "Install any app and it keeps working offline, with one tap." Everything in this file exists to make that sentence either true or gone, and both are acceptable outcomes. What is not acceptable is the state it is in today: a promise on the page, no artifact in the repository, and a lane that would have to guess. The fifteen minutes in section 22 is the whole distance between that state and a verdict.
