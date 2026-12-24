---
name: rule-6-5-share-card
description: "Rule 6.5 of the Warsha playbook: every page ships a share card that renders as a card rather than a bare link - og:title, og:description, og:image at 1200x630, and a favicon - and after a change the card is re-fetched through a version query because the old one is cached. Use before a page ships, when a page is forwarded and arrives as a blue line, when a card's title is added, and when the share image is changed. Carries the source, the steps, the check, the failure it prevents, and a worked example measured on our own site."
primary-agent-roles: [task_agent]
---

# Rule 6.5: Every page ships a share card

**Scope:** [site]
**Door:** instruction (external source, 24 Dec 2026), confirmed by our own measurement the same day
**Status:** proven on the shell and on the app pages: the five tags exist, `/en/piskel/` and `/ar/piskel/` each carry their own language's title, the image returns 200 at exactly 1200x630, and the favicon returns 200. Owed: the card rendered once in a real client, and a per-app image, since every app page currently points at the one shared `og.png`.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Every page that anyone might forward ships five things: `og:title`, `og:description`, an `og:image` that measures exactly 1200 by 630 and returns 200, a favicon, and the page's own title. The card is rendered once in a real client or a previewer rather than assumed, and after any change to the image or the tags the card is fetched again through a versioned URL, because the old one is cached at the messenger.

Stated as what it forbids:

- It is broken by a page with no `og:image`, which forwards as a bare blue line.
- It is broken by an `og:image` that returns 200 and measures 1200 by 630 in the tag but is a different size in the file, because the tag is a claim and the file is the fact.
- It is broken by an `og:image` that returns 404, which is worse than none: the messenger shows an empty frame.
- It is broken by an `og:title` that is the site's name on every page, so every link in a chat looks identical.
- It is broken by an `og:description` that is the meta description's text repeated verbatim, which is allowed and usually the best available, and broken by one that is empty.
- It is broken by a favicon that 404s, which is the cheapest of the five to fix and the one most often missing.
- It is broken by a change that is not re-fetched through a versioned URL, so the card in every chat still shows the old image and the team concludes the fix did not work.
- It is not broken by a page whose image is generated per page rather than shared, provided it measures 1200 by 630.
- It is not broken by a card that renders in one client and not another, provided the record says which client was checked and which was not.
- It is not broken by a page that no one will ever forward, provided the record says that is why it has none.

The unit is the page and the card. A site whose homepage has a card and whose app pages do not is a site where the links people actually share are the bare ones.

## 2. Why it exists

The rule comes from a reel about a site whose links arrived in WhatsApp as a bare blue line.

- Reel: `DgaAIbJOQZt`, 1 Dec 2026, @misarahamed.webdeveloper, watched in the twelve-reel harvest with audio transcription and six frames read. Record: `intake/harvest-misarahamed.md`, item 2.
- His five items: `og:title`, `og:description`, `og:image` at 1200 by 630, and the favicon; and the fifth, which is the one that makes people give up: after the fix, WhatsApp still serves the old card, and the cure is a version query on the link.
- Door: instruction. The rule entered because the reel states the five as a checklist and names the cache as the reason a correct fix looks like a failed one.
- **My reading:** the "tag is a claim, the file is the fact" distinction, the per-page requirement for app pages, the check's exact commands, the "render it once in a real client" step, the exception path, and the worked example are mine. His are the five items and the cache.

What the rule is protecting: the first impression a link makes in a chat, which for our site is most of its distribution. Warsha is a set of tools people send to each other: "use this to shrink a photo" arrives as a link, and whether that link shows a card with a name and a picture or a bare blue line decides whether it is opened. A card is not decoration; it is the whole of the page's advertising in the place where the page is most often seen.

There is a second thing it protects, and it is specific to a site with 311 apps. Each app is a page someone might share, and each app's card should say which app it is. A site where every app's link shows the same site-wide card is a site where a chat full of links is a chat full of identical blue rectangles, and the recipient has to open each one to find out what it is.

## 3. The steps

1. **Put the five on every page, from the shell rather than per page.** `og:title`, `og:description`, `og:image`, `og:url`, and `link rel="icon"`. The shell owns the tags; a page overrides the title and the description, and an app page overrides the image too if it has one. A card that ships its own tags and forgets one is the ordinary failure, which is why the shell provides all five and the card provides the values.
2. **Make the image a real file at 1200 by 630, and check the file rather than the tag.** The tag declares the size; the file has one. `og:image:width` and `og:image:height` are hints to the messenger, not instructions to the image, and a 1200 by 630 declaration over a 800 by 800 file produces a cropped card.
3. **Write the title and the description for the card, not for the search result.** The card's title is the page's subject and the card's description is one sentence about what the page does. Reusing the page's `<title>` is right; reusing a 160-character meta description usually truncates at about 80 characters in the card, so the first clause has to carry the meaning.
4. **Add `og:url` and the locale pair.** `og:url` is the canonical URL, which matters for our two-language site: the Arabic page's card should point at the Arabic URL. `og:locale` and `og:locale:alternate` tell the messenger which language the card is in, which is the difference between a shared Arabic link showing Arabic text and showing the English fallback.
5. **Give every app page its own title, and its own image when it has one.** The app's name in the title, the app's one-line description, and an image that shows the app rather than the site. This is the step that turns a chat full of identical cards into a chat where each link says what it is.
6. **Render the card once, in a real client or a previewer.** The tag inspection is not the render. Paste the URL into a chat with yourself, or use a card previewer, and look at the card. This is the step that catches the 404 image, the truncated title, the image with the wrong crop, and the locale fallback.
7. **After a change, re-fetch through a versioned URL.** `https://example.com/page/?v=2` is a different URL to the messenger's cache, so it fetches the new tags and the new image. This is the fifth item from the reel and the one that stops a correct fix from being reverted because it "did not work".
8. **Record the five values per page in the card's own file, and re-check them when the card changes.** A card whose tags were verified on the day it shipped and never again is a card that may have lost a tag to a refactor.

**The one line a lane pastes into its report.** `Card: og:title=<yes> og:description=<yes> og:image=<url> <bytes> <WxH> og:url=<yes> icon=<yes>; rendered in <client>; version query <url> re-fetched <date>.`

### The image, in detail

The image is the half of a card that people remember, and it fails in ways a tag check cannot see.

- **1200 by 630 is 1.91 to 1.** It is the size every large-card messenger crops from, and it is close enough to 16:9 that an image made at 16:9 crops acceptably while one made square does not. Make the file at exactly 1200 by 630 and design within it, rather than declaring the size over a differently shaped file.
- **The safe area.** Messengers crop the edges when they render the card at different widths, and some overlay the site name in a corner. Keep the text inside the middle 80 per cent and the top-left clear, and the card survives every renderer.
- **Text on the image is read at thumbnail size.** A card in a chat is often shown at about 300 px wide, so a title set at 48 px in the file arrives at 12 px on the screen. One line of large text and the logo is what reads; a paragraph does not.
- **The file's weight.** A 1200 by 630 PNG of a photo is 200 KB or more; the same image as a JPEG at quality 80 is 40 KB, and the messenger does not care which. Our own file is 32,726 bytes as a PNG, which is fine because it is flat artwork rather than a photo; a photographic card should be a JPEG or a WebP.
- **The alt.** `og:image:alt` is read aloud by screen readers and shown when the image fails to load. It is one sentence about what the image shows, not a repeat of the title.

A card image that follows these five is a card that looks deliberate at every size. One that does not is a card that looks fine in the previewer and unreadable in the chat.

### The cache, and why a correct fix looks broken

The fifth item in the source's list is the one that costs teams an evening: the fix is correct and the card still shows the old thing.

- **Where the cache lives.** The messenger stores the card against the URL. It does not re-fetch on every paste, and it does not know that the image changed. The cache is at the messenger, not at our host, so clearing our CDN changes nothing.
- **The cure is a different URL.** `?v=2`, `?v=20261224`, or a path that changed. The messenger treats it as a new page, fetches it, and shows the new card. The URL in the chat is the versioned one, which is why the version is worth putting on the link people are about to send rather than only on a test.
- **What the cure costs.** A versioned URL is a second URL for the same page, and a search engine may treat it as a duplicate. Our canonical `og:url` should stay the unversioned one, so the card's link points at the canonical page even when the fetch was made through the versioned URL.
- **How to know it worked.** Paste the versioned URL into a chat with yourself and look. A header check cannot tell you; the card is rendered by the messenger, and the messenger is the instrument.
- **How long to wait.** Some clients refresh a card on their own schedule, which is measured in days rather than minutes. If the versioned URL shows the new card and the old URL does not, the fix is done and the old URL is simply stale.

The pattern to recognise: a card change reported as "not working" is almost always a cache, and the first question is not what the tags say but which URL was fetched.

### The app pages, measured with the real route shape

The route shape is `/<lang>/<slug>/` with `lang` only `ar` or `en`, and no `/apps/` segment. Three shapes in one place so nobody guesses again:

- the card's own page: `/<lang>/<slug>/`, e.g. `/en/piskel/` and `/ar/piskel/`
- the app's document that the card frames: `/apps/<slug>/`
- its licence: `/licenses/<slug>/LICENSE.txt`
- the catalogue is the homepage itself. There is no `/en/apps/` index, which is why that path 404s and why a guessed path proves nothing.

**Measured 24 Dec 2026 on both app pages:**

- `/en/piskel/` returns 200 with `<title>Pixel art editor — Warsha</title>`, `og:title` the same string, `og:image` at `/og.png`, and the SVG favicon.
- `/ar/piskel/` returns 200 with `<title>محرر البكسل — ورشة</title>`, its own Arabic `og:title`, the same `og:image`, and the same favicon.

So the app pages do carry their own titles in their own language, which is the half of this rule that matters most for a site of 311 apps. What they share is the image: every app page points at the one `og.png`. That is the honest state - the title says which app, the picture says only "Warsha" - and the fix is the per-app image described above, not a defect in the tags.

### Cards for 311 apps

Our site's shape makes this rule harder than it is on a five-page site, and the difficulty is worth naming because it is where the rule usually gets dropped.

- **Every app page needs its own title and description.** The app's name and one line about what it does. The shell provides the tags; the app provides the values. Without this, every app's link shows the site's card, and a chat full of app links is a column of identical rectangles.
- **Every app page needs its own image, or an honest shared one.** A per-app image is 311 images to make, which is a project; a shared image with the app's name composited at build is one template and a build step, and it is the answer that scales. A shared image with no name is the answer that does not.
- **The route shape has to be enumerated, not guessed.** This lane guessed `/en/app/<slug>/` and got a 404, which is the practical lesson: the app routes come from the site's own router, and a card check that guesses the path reports a site broken that is not.
- **The card check belongs in the build, once per app route.** A loop over the route list, the five fetches per route, and a summary line per app. That is the version of this rule that holds for 311 pages rather than for the homepage.
## 4. The check

The check is five fetches and one render, and it runs on the live page because the card is fetched by a messenger from the live URL.

```bash
# 1. the tags, as served
curl -s https://warsha-4ye.pages.dev/en/ | grep -oE '<meta (property|name)="(og:|twitter:|description)[^"]*"[^>]*>|<link rel="icon"[^>]*>|<title>[^<]*</title>'
# 2. the image, as a file
curl -s -o /tmp/og.png -w 'status=%{http_code} type=%{content_type} bytes=%{size_download}\n' https://warsha-4ye.pages.dev/og.png
ffprobe -v error -show_entries stream=width,height -of csv=p=0 /tmp/og.png
# 3. the favicon
curl -s -o /dev/null -w 'favicon=%{http_code} type=%{content_type}\n' https://warsha-4ye.pages.dev/favicon.svg
# 4. the same three on an app page and on the Arabic side
# 5. the versioned URL, after a change
```

- **What to measure:** five booleans and two numbers - the image's status and its dimensions - per page.
- **Where the numbers come from:** the live page, the image file, and the render.
- **What passing looks like:** all five tags present, the image 200 at exactly 1200 by 630, the favicon 200, the card rendered in a client, and after a change the versioned URL showing the new card.
- **What failing looks like:** an `og:image` declared 1200 by 630 whose file is 800 by 800; a favicon that 404s; an app page whose `og:title` is the site's name; a card that was fixed and never re-fetched, so every chat still shows the old image.
- **Watch it fail first:** fetch a page with no `og:image` and confirm the grep returns nothing, then fetch ours and confirm it returns the tags. A grep that returns nothing on both is a grep with the wrong pattern, which is the failure mode of a tag check written against a different markup style.
- **The second half:** paste the URL into a real chat and look. The render is the only instrument that answers the question the rule exists for, and it is the one step that cannot be done with `curl`.

### Where the five tags come from in our stack

Our site is a static build on Cloudflare Pages, which decides how the tags get there and where they can go wrong.

- **The shell owns the tags.** One template renders the five, so a page that forgets one is a page that overrode the shell badly rather than a page that had none. The override is the risk: a card that sets `og:title` and forgets `og:image` produces a card with a title and no picture, and the failure is in the override rather than in the shell.
- **The build is where per-page values are computed.** An app's title, description and image path come from the app's own data file, which the build reads. That means the card for 311 apps is one template and one loop rather than 311 hand-written blocks, and it means a new app gets a card by existing.
- **The language pair is a build concern.** `/en/` and `/ar/` differ in title, description, `og:locale` and the image's text. A build that emits one card for both languages emits a card that is wrong in one of them, which is the two-language version of the site-wide card problem.
- **The image path is a public file, and it is cached like one.** `og.png` at the root is fetched by every messenger that renders a card, which makes it one of the most-requested files on the site and one whose name must never change without a version.
- **Nothing about the card needs a server.** The tags are static, the image is a file, and the render happens at the messenger. That is why this rule is cheap for us and why it has no excuse for being unfinished.

### Two failures a card check catches that nothing else does

- **The share of a page that no longer exists.** A link sent to an app that was renamed shows the old card until the messenger refreshes, and the recipient opens a 404 with a card that promised something. The card's `og:url` pointing at the canonical page is what makes the mismatch visible, and the version query is what makes it fixable.
- **The Arabic link that renders as English.** A messenger rendering a shared `/ar/` link with the site's English card is a link that looks foreign to the person receiving it, in a chat where the sender wrote in Arabic. It is fixed by `og:locale` and by an Arabic image, and it is invisible to every check that only looks at the English page.

Both are the kind of defect that a person notices and a build does not, which is why the render step is in the rule rather than in a wishlist.
### The card and the search result are different jobs

Both read the page's title and description, and they want different things, which is why a page that optimises one usually degrades the other.

- **The search result** is read by someone scanning a list of ten links, so the title wants the query's words and the description wants the page's content in a sentence. Length is measured in pixels, and truncation is the enemy.
- **The card** is read by someone in a chat who already has context from the person who sent it, so the title wants to say what the thing is and the image wants to be recognisable at 300 px. The description is often hidden entirely.
- **The overlap is the title**, which is why the title is the one field worth writing carefully once and reusing. A title that works as a search result ("Shrink a photo without uploading it - Warsha") usually works as a card, and a title that is a slogan ("Do more, faster") works as neither.
- **The description can differ.** `og:description` may be a shorter, more concrete sentence than the meta description, and it should be if the meta description is written for a search engine's snippet.

The practical rule: write the title once for both, and write the description twice if the page matters enough to share, which for the app pages it does.

### What a card check costs when it runs per page

The check in section 4 is five fetches and a render for one page. For 311 app pages it is 311 times that, which is why it belongs in the build as a loop rather than in a person's afternoon.

- **The loop**: for each route in the site's own route list, fetch the page, grep the five, fetch the image, check its status and dimensions, and print one line per route. A route that fails prints its failure; a route that passes prints `ok`.
- **The cost**: about a second per route, so about five minutes for the whole site, and it can run on every deploy without anyone noticing.
- **The report**: one summary line - `<n> routes checked, <n> ok, <n> failing, <n> with a shared image` - and the failing list. The "shared image" count is the useful one for us: it is the number of app pages whose card looks like every other app's.
- **What it cannot do**: render. The loop verifies the tags and the file; the render is a person pasting one URL per release into a chat, which is enough because the renderer is the same for every page.

That is the shape of this rule at our size: a loop for the five, one render per release, and a version query when anything about the card changes.
## 5. The failure it prevents

- **The failure:** a link shared into a chat arrives as a bare line, or as a card with no picture, or with a picture from last month, and the recipient does not open it.
- **The evidence:** the reel's own before-state, which is exactly that bare line; ours is the measurement in section 7, which shows the shell passes and leaves two things owed.
- **What it cost:** in the reel's case, a site whose links were forwarded and not opened. In ours, nothing measured: the shell's card is in place and the render has not been checked in a client, so the honest statement is that we know the tags exist and do not know what the card looks like.
- **The specific cost for a site of 311 apps:** every app's link, in every chat, showing the same site card. The recipient has to open it to find out which tool it is, and the share is doing half its work.

Three shapes worth recognising:

1. **The tag without the file.** `og:image` points at an image that was renamed in a refactor. The tag check passes, the card shows an empty frame, and the fix is one path.
2. **The fix that did not work.** The image was replaced, the tags were right, and the chat still shows the old card because the messenger cached it. The team reverts a correct change.
3. **The site-wide card on every page.** Every app's link is identical, so the chat is a column of the same rectangle. The fix is per-page titles and images, and it is the difference between a card that says "Warsha" and one that says "shrink a photo".

## 6. When it does not apply

- **A page that will never be shared** - such as a print view, an error page, or an internal route; the record says so, and the shell's default card still applies if it is reachable.
- **A page behind authentication** - because the messenger's fetcher cannot reach it and will show the default; record it, and give the page a title and description anyway for the clients that render from the page itself.
- **A page whose content is the image**, such as a generated share image - because the card is the image; the rule's five still apply to the page that hosts it.
- **Never** is the answer for "the homepage has a card, that is enough". The links people share are the app pages, and the homepage is the page they are least likely to send.
- **When the rule seems impossible** because the card cannot be previewed without posting it somewhere, the substitute is a previewer or a self-chat: both are private, and neither requires publishing the link.

## 7. Worked example, from our own site

**Measured 24 Dec 2026 on `warsha-4ye.pages.dev`, with the commands in section 4:**

- `/en/` carries 12 `og:` tags: `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:locale` (`en_US`), `og:locale:alternate` (`ar_AR`), `og:image`, `og:image:type`, `og:image:width` (1200), `og:image:height` (630), and `og:image:alt`. Plus `twitter:card` set to `summary_large_image`, a `twitter:title`, a `twitter:description`, a `twitter:image`, a meta description and `<title>Warsha — Small apps that run inside your browser.</title>`.
- `/ar/` carries the same set with the Arabic title, the Arabic description, `og:locale` `ar_AR` and the alternate `en_US`. The two-language pair is correct on both sides, which is the part a single-language site does not have to get right and ours does.
- **The image file: `og.png` returns 200, `image/png`, 32,726 bytes, and measures exactly 1200 by 630.** That is the tag and the file agreeing, which is the check that a tag-only inspection misses.
- **The favicon returns 200 as `image/svg+xml`.** An SVG favicon is correct for modern browsers and is not rendered by some messengers, which is worth knowing rather than fixing tonight: the card is the thing being checked here.
- **What was owed, and what closed it.** The app pages were first reported as unchecked because this lane guessed the route: `/en/app/piskel/` and `/en/apps/` both returned 404. The route shape is `/<lang>/<slug>/`, and with it both app pages were measured and pass - `/en/piskel/` with its own English title and `/ar/piskel/` with its own Arabic one, both pointing at the shared `og.png`. **Still owed: the render in a real client.** The tags and the file are verified; the picture in a chat is not.

**What a lane should have done differently.** The render should have been part of the release that added the tags, and the app pages should have been enumerated from the site's own route list rather than guessed. Neither is a defect in the card; both are the difference between "the tags exist" and "the cards work".

**What to do the next time a page ships.** Add the five values to the card's file, run the five fetches on the live page, paste the URL into a self-chat and look at it, and if anything changed, re-fetch through a versioned URL. That is four minutes, and it is the difference between a card and a blue line.

### One sentence for the card's file

`Card verified <date>: five tags present, image 200 at 1200x630, favicon 200, rendered in <client>, version query <url> fetched <date>.` A card's file that carries this line is a card whose next change starts from a known state.
### What to do when a card cannot be previewed

Some clients cache aggressively enough that a self-chat shows the old card for a day. The substitute is a card previewer that renders from the URL without posting it, and the record says which previewer and when. If neither is available, the honest line is "tags and file verified, render owed", which is exactly the status this rule's own file carries for our site tonight.
### The five, as a checklist a person can run in four minutes

1. Fetch the page and confirm `og:title`, `og:description`, `og:image`, `og:url` and the icon. Two minutes.
2. Fetch the image and confirm its status, its type and its dimensions against 1200 by 630. One minute.
3. Paste the URL into a chat with yourself and look at the card. Thirty seconds.
4. If anything changed, paste the versioned URL and look again. Thirty seconds.

Four minutes, five items, and one of them is the render that no script replaces. That is the whole rule in the form a person can hold.
### The card as a release artefact

A card change is a release, and it should be recorded like one: the old image, the new image, the version query that proves the new one is being served, and the date. The reason is the cache: without the record, the next lane cannot tell a card that was never updated from a card that was updated and not re-fetched, and those two need different fixes. One line per card change, in the card's own file, is enough.
## 8. Provenance

- **Reel:** `DgaAIbJOQZt`, 1 Dec 2026, @misarahamed.webdeveloper, watched in the twelve-reel harvest: audio transcribed at 16 kHz mono, six frames read, the five items checked against the captions. Record: `intake/harvest-misarahamed.md`, item 2.
- **Transcript status:** machine Arabic from the audio, cross-checked against the on-screen captions. The five items are his; the wording here is a summary.
- **What is mine:** the "tag is a claim, the file is the fact" distinction, the per-page requirement for app pages, the locale pair as a two-language requirement, the exact commands in section 4, the render step, the three shapes in section 5, and the worked example, which is our own measurement.
- **What is his:** the five items, the 1200 by 630 figure, and the version-query cure for the cache.
- **Where the claim was checked:** the reel was watched on 24 Dec 2026. The tags, the image's status and dimensions, and the favicon's status were measured on the live host the same day with `curl` and `ffprobe`, and the numbers in section 7 are those measurements rather than estimates. The 404s on the two guessed app routes are recorded as what happened.
- **What this file does not have:** a render. No card has been looked at in a client, and the app pages have not been checked, which is why the status line says "owed" for both rather than claiming the site's cards work.
