# Harvest batch 2 — @misarahamed.webdeveloper, the other six reels

Same method and the same rule as batch 1: audio transcribed, six frames read per reel, a line reported as the reel's only where the audio and the on-screen text or caption agree.

With this batch the account is covered: 12 recent posts, all 12 watched.

---

## 7. DgI-Yn9hhXg — 24 Nov 2026 — the agent works without eyes

**Says.** Asking the agent to "make the site professional" returns the same purple site because it is working blind. Five things give it sight: a frontend-design skill so it has taste instead of the most common choice; tweakcn to hand it a theme of your colours and fonts; 21st.dev so it assembles components that were built properly instead of inventing them; Playwright so it opens the page, screenshots it and sees its own mistake; and a closing prompt that makes it critique the design as a designer would and then fix it.

**Scope.** `agents`.

**Outcome: credit to 7.1 and 7.18.** 7.1 already requires the lane to take its own screenshot in the run, and this names the instrument (Playwright) that makes that cheap. 7.18 says the output is read before it is accepted and the reader can explain it; the closing prompt is that rule turned on the agent's own render. No new number. 7.11 (read a plugin's repo before installing it) already governs the skill and the component library.

**Check.** Unchanged from 7.1: the screenshot is in the record, taken in this run. What this reel adds to the check is that the screenshot is read back with a critique before the work is shown, and the critique names what changed.

---

## 8. DhNTztEheWb — 21 Dec 2026 — lifting a palette and a type scale in three seconds

**Says.** Chrome DevTools, More Tools, CSS Overview, Capture: every colour and font on a page you like, in one panel. Right-click a button, Inspect, Copy Styles, and its CSS is yours. Hand those to the agent as the brand identity and the site stops looking like the template.

**Scope.** `site`.

**Outcome: no number of its own; it is the method under the design rule from batch 1 item 5.** It is a technique without a check: nothing in it fails a build. It belongs in that rule's steps as the way to arrive at a palette and a type scale instead of defaulting.

**Caution for the owner.** Copying a specific site's palette and fonts wholesale is a licensing and taste question, not only a technique. Write it as "arrive at our own identity with this instrument", not "copy the site you like".

---

## 9. DhLjSnjm7A2 — 20 Dec 2026 — a scroll-driven effect with no JavaScript

**Says.** A product that turns and travels with the scroll, in three CSS steps: fix the element in the middle of the screen; write keyframes that give it a position at each part of the page; and `animation-timeline: scroll(root)`. The gotcha he demonstrates is ordering: written before the `animation` shorthand it does nothing, after it works. He says it works in Chrome, Safari and Firefox.

**Scope.** `site`.

**Outcome: credit to 5.6.** 5.6 says ship only the JavaScript the page uses; this is the zero-JS way to get an effect that would otherwise be a library. The ordering gotcha is a craft detail with no rule in it.

**Check.** Unchanged from 5.6: total script bytes, and no blocking script in the head. A scroll effect adds zero bytes to the script total, and if it needs a library it is a 5.6 failure rather than a design choice.

---

## 10. DhD03Qekn0h — 17 Dec 2026 — why every AI site looks the same, from the people who make the model

**Says.** Three sites by three different people, and they are the same site. Not a coincidence: Anthropic's own post says that left to itself the model produces the same site every time, Inter and a purple gradient on white. The author of Tailwind joked that the purple he picked five years ago has become the colour of every AI site. His three checks: Inter, a purple gradient, a centred hero over three emoji cards; two of the three and the customer knows in the first second. The fix he offers is Anthropic's own frontend-design skill plus a prompt that makes the model choose type and colour from the brand.

**Scope.** `site`.

**Outcome: this is the artifact for the design rule in batch 1 item 5. Credit it there; no new number.** 7.1 requires a claim to carry an artifact rather than a taste. One person's "these sites look AI-made" is a taste; a vendor saying its own model defaults to it, with a second vendor joking about the same colour, is the artifact. The rule should cite this reel for that reason and record the vendor statement as the source.

**Check.** As in batch 1 item 5. What this reel adds is the reason the rule is not someone's opinion.

---

## 11. DhBQEFXGqPM — 16 Dec 2026 — an id in a URL is not a permission

**Says.** Change the last digit of your own order link and another customer's name, phone and address appear. The flaw is IDOR, on the OWASP list; his incident is the McDonald's recruitment system and 64 million applicants. The fix is one condition: the server checks the record belongs to the user who is asking, rather than fetching it by id alone. The agent instruction is the useful part: do not ask it whether the code is secure, ask it to review every API that takes an id and confirm who owns the record.

**Scope.** `server`. Warsha has no backend, no accounts and no orders, so it cannot be obeyed today.

**Outcome: new held rule.** Section 3 and the H list own server rules that wait for a trigger. Proposed: **H14 — an id in a request is not an authorization; the server checks the owner**, with the trigger written the way the other held rules write it: the day any card takes an account or an order. Credit 2.5 as its sibling — 2.5 is about strings a user can influence as payloads, and this is about ids a user can change as permissions.

**Check when the trigger arrives.** For every endpoint that takes an id: an unauthenticated request with another user's id is refused, and a request from a signed-in user with someone else's id is refused. The agent-side move is the method: ask the lane to enumerate every endpoint that takes an id and confirm ownership, never to answer "is it secure".

---

## 12. Dg-rRy4gYxH — 15 Dec 2026 — three models, one prompt, one measured page each

**Says.** The same prompt to three models, each building a single-page restaurant site, measured on mobile PageSpeed: ChatGPT 81 on speed, heavy images, the hero image taking five seconds; Gemini 86 but the page jumps while it loads and it forgot the meta description, SEO 91; Claude 97 speed and 100 SEO, nothing jumps. His conclusion is the line worth keeping: none of the three got 100 everywhere, so a person still reviews.

**Scope.** `both`.

**Outcome: credit to 5.8 and 7.18.** 5.8 says measure the visitor's device, not yours, and these are mobile numbers with the failures that only show on mobile. 7.18 says the output is read before it is accepted, and this is the evidence that the model's own good score is not the review.

**Caveat for the owner.** One run, three pages, numbers read off a screen in the reel. We did not verify them. They are a reason to measure, not a benchmark to cite as ours.

---

## What the account amounts to

Twelve reels, twelve watched, ten of them carrying something a lane can act on. Two new numbered rules (markup semantics, share card), one new rule in section 14 for the template look, one new rule in section 7 for the three-attempts stop, one new held rule (H14), and five credits (1.4, 2.2, 5.6, 5.8, 6.1/6.2, 7.1/7.18). The account is the best of the five for us and worth a standing subscription to its grid rather than waiting for him to forward a reel.
