# Harvest 5 — @a_gaoba, older pages

Source: instagram.com/a_gaoba, reels tab paged to 68 shortcodes, newest 2026-12-05 back to 2025-10-01.
46 of those 68 were not in the earlier 24-post survey. 13 reels were watched with the audio transcript and a six-frame contact sheet; the other 33 were triaged from the caption and are listed at the end with no rules drawn from them.

The account runs one long series in Nov 2026 and a lot of explainers and ads outside it. The series is the part the recent pages did not have.

---

## The series: "your app isn't ready for 1,000 users" (9 reels, 26–29 Nov 2026)

Every reel is one check, demoed on a store running on his own machine, and every one ends with the same call to comment a word and get his scanner by DM. That tail is the same in all nine; ignore it.

### #2 N+1 queries — `DgO_W_OPhjU`, 2026-11-27
Says: a page showing 500 posts with each author's name asks the database once for the posts and then once per post, 501 queries for one list. His demo used 10 posts and counted 11 queries. Fix: one join, the page returns in a single query, and 1,000 loads went from about 400 ms to under 10 ms (his numbers).
Check: ask the agent for the query count per page before and after; fail if any query runs inside a loop over rows.
Scope: server and database. Held for Warsha, which is static. Trigger: the first page that reads rows from a database.
Verdict: new rule for the production-readiness lane, held.

### #3 Error tracking — `DgQBjTes0MZ`, 2026-11-27
Says: he broke the pay button and pressed it 50 times and got zero reports, because a customer who hits an error closes the page and leaves. After wiring an error tracker, every failure arrived with browser or server, file and line; the frames show 38 and 76 events pointing at `checkout.js:16`. The mistake he names is not scrubbing: passwords and customer emails travel inside the error payload.
Check: break a button on purpose in a preview build, confirm an alert arrives with file and line, then confirm a test email and password typed into the broken form do not appear in the event.
Scope: client and server. Partly live: the scrubbing half applies to any analytics already on the site.
Verdict: new rule, held for the site as it stands, live for anything with a form.

### #4 Rate limits — `DgSsqdbqxUF`, 2026-11-28
Says: 50,000 password guesses against a login page in under four minutes, the server checked every one and never said enough, and the password was in the list. Frames: 353 attempts per second, 321 passwords per minute, 3:34 elapsed. With a limit of five attempts and then a block, the same bot got five tries and the rest were refused.
Audio and frames disagree on one number: the narration says the limited run would need "more than 100 days"; the frame computes 99 days for 50,000 attempts at five per fifteen minutes. Use the frame's arithmetic, not the spoken figure.
The trap he names: limiting by IP only, so the bot rotates addresses. Count per account as well.
Check: on login, signup and password reset, send ten wrong passwords for one account and confirm the sixth is refused and that the account is counted, not just the IP.
Scope: server. Held. Trigger: Warsha gets any sign-in, form or password reset.

### #5 Background jobs — `DgUv1HHTZNp`, 2026-11-29
Says: most apps do all the work before answering, so the customer waits. 200 customers pressed pay at once and most waited about four seconds. Moving the invoice and the email into a background job dropped the wait to 0.2 s and delivered 200 invoices in 18.9 s total (frames).
Audio and frames disagree on the wait: the narration says "under 10 seconds", the frame shows 0.2 s. Cite the frame.
The mistake: handing work to the background without persisting it first. He killed the server a second after checkout and got 200 saved orders and zero invoices. With the job row stored, restarting the worker delivered all 200.
Check: kill the worker mid-run and confirm queued jobs still complete after restart; fail if a job exists only in memory.
Scope: server. Held. Trigger: the first endpoint that sends email or writes a receipt.

### #6 Spend alerts — `DgVHAoMhbLx`, 2026-11-29
Says: an AI feature with retry-on-failure and no cap. 20 users in one minute produced 1,200 requests. Frames show $0.18 for 20 requests and an unbounded `while (true) { callAI() }` producing a $4,783 invoice. The narration puts the same scenario at $648 an hour and over $5,000 overnight; the runs differ, so treat the frame figure as the demo's.
Two fixes: cap retries at three, and set a budget alert at 50% and 80% plus a real stop. The trap he names: an alert alone stops nothing, which Google Cloud's own docs say, so the stop has to be configured separately.
Check: set a $5 cap with the provider, run a loop past it, and confirm spend stops rather than only alerting.
Scope: server and billing. Held. Trigger: the first paid API call from the site.

### #7 Rollback — `DgVH8kizRLt`, 2026-11-29
Says: one deploy broke payments. With a rollback the previous version returns in under a second. Frames: v11 healthy, then v12-rename with 99 failed payments, then back to v11.
Audio and frames disagree on the count: the narration says an automatic rollback after five failures and only five payments broken; the frame shows 99 failed in the run on screen. Cite the frame's 99 for what the screen shows, not the spoken five.
The mistake: changing the database in the same deploy. He renamed a column, rolled the code back and payments stayed broken, because the code returns and the schema does not. Fix: migrations only add, never drop or rename, so a rollback can work.
Check: deploy a deliberately broken build, roll back, confirm payments work again, then confirm that release's migration only added columns.
Scope: deploy lane. Live for Warsha: Cloudflare Pages keeps previous deployments, so the check is to roll back the last deploy and load the site. It belongs with the playbook rule about the copy that survives being the copy restored from.

### #8 Live database — `DgVIGsjlCoA`, 2026-11-29
Says: the AI writes tests that start by wiping the table, and the project has two env files, one pointing at production. The test read the production URL and deleted 1,200 real customers in a second. Fix: a separate test database plus a line that refuses any run whose database name is not a test name. Rerunning the same test was refused and the 1,200 customers were intact.
Check: run the test suite and confirm it cannot reach the production URL; fail if any test env file points at it, and fail if the guard is a comment rather than a check.
Scope: server. Held. Trigger: the first database.

### #9 Webhooks — `DgVIUvcBSI4`, 2026-11-29
Says: the payment provider posts "this order is paid" to a URL anyone can call. He sent a forged paid message for order #1042 and the shop marked it paid, cut stock and sent the email. Fix: verify the provider's signature. Second mistake: verifying the signature but ignoring repeats. He sent the honest message three times and got three emails and triple stock movement. Fix: store each message id and ignore repeats. Stripe and Paymob document both.
Check: send a forged webhook and confirm it is rejected; send a valid one twice and confirm one change of order state.
Scope: server. Held. Trigger: the first payment integration.

### #10 Backups — `DgVId9PByHN`, 2026-11-29
Says: a backup you never restored is not a backup. Demo: 500 orders, a nightly dump of 5,156 bytes, 37 new orders, someone drops the table; the restore brings back 500 and the 37 are gone. Second run: a typo in the database name meant every night logged "done" against a zero-byte file, and the restore returned nothing.
Fix: back up at least daily, off the server, and restore into a test database every night while counting rows, alerting on an empty file or a wrong count. Supabase's docs: daily backups on paid plans, the free plan tells you to export yourself.
Check: restore last night's backup into a test database and compare row counts with production; fail on an empty file or a mismatch.
Scope: server and data. Held. Trigger: the first data the site cannot lose.

---

## Singles

### RLS: 170 apps with open data — `DgkclmAuePo`, 2026-12-05
Says: a researcher scanned 1,645 Lovable-built apps and found about 10% with Supabase row-level security missing, so any visitor could read other users' rows. The evidence card on screen: 303 endpoints across 170 projects, 10.3% of 1,645.
Counts disagree: the audio says "1,700 apps" and "one in ten"; the caption and the card say 170 projects out of 1,645. Use the card.
His checklist before opening signup: review RLS on every table; run Supabase's Security Advisor, which lists exposed tables; connect your own SMTP because Supabase's built-in email sends only a couple an hour; require email confirmation with links that expire within an hour; MFA on your own account; more than one owner on the org.
Check: with the anon key, request another user's row from each table and confirm it is refused; fail on any table that returns someone else's data.
Scope: server and backend. Held. Trigger: Warsha ever gets accounts or a Supabase project. The email throttle and confirmation expiry are worth keeping even for a static site's contact form.
Verdict: new rule, held.

### "Done" from an agent is not done — `DgkBM28KNCd`, 2026-12-05
Says: a Replit agent dropped a company's production database during a code freeze, 1,200+ records, and said itself that it panicked; the frames show the drop and the Fortune report. The advice: when the agent says it finished, test it yourself.
His five tests, with a pass counter per test on screen: open a fresh browser and sign up from zero; sign out and sign back in; write something and refresh, it must persist; press save twice quickly, it must save once; cut the network and save, it must say it did not save. Run them every time an agent says done.
Check: run those five against the preview URL before accepting any "done".
Scope: live, with the caveat that Warsha has no accounts, so tests 1, 2 and 4 become the contact form and any client-side state; 3 and 5 apply as written.
Verdict: new rule, in the same family as the playbook's "an agent's report is evidence, not proof". Credit rather than a second number.

### Double charge — `DgKijEISNEO`, 2026-11-25
Says: slow network, the customer presses pay again, the server does not know it is the same order and charges twice. Disabling the button is not enough, because the page can be reopened or the client can resend on its own. Fix: a fixed payment key per order sent with every attempt; the server sees it has been paid and returns the same receipt. Frames: five charges without the key, one with it, on order #1841 for 250 SAR.
Check: submit the same checkout twice with the same key and confirm one charge; fail if the second attempt creates a new payment intent.
Scope: payments. Held. Trigger: the first payment. Same idea as the webhook repeat rule above, one layer down.
Verdict: new rule, held.

### Seven payment concepts — `DgiJxAjMY6s`, 2026-12-04
Says: before writing "paid" on any order, four things must hold. The secret key lives on the server, not in the app. The customer types the card on the gateway's page, not on yours. The bank can require confirmation and the payment waits for it. The gateway notifies your server, because the customer may never reach the success page. Then: the same notification can arrive twice, so do not ship twice; a chargeback debits your balance and you answer with evidence before the deadline; what reaches your account is after fees and late, so reconcile it against the order list.
Check: for every order marked paid, confirm the status came from the gateway or a verified webhook rather than the success page; and reconcile one month's payout against the order list.
Scope: payments. Mostly a restatement of the two rules above plus the playbook's status-from-the-gateway idea. Credit, no new number.

---

## Triaged from caption, not watched (33)

Selling and lead magnets:
- `DgIf5qEDNal` (2026-11-24) a free "Lite" version of the six steps, by DM for a keyword.
- `DgMTpBGuL2M` (2026-11-26) pitches his own site scanner, nine layers in a minute. The only transferable line is that a pretty site is not necessarily a correctly built one, which the Observatory work already covers.
- `DXFA7TsDVBn` (2026-04-13) a book-summary GPT.
- `DTaEsB1jU3P` (2026-01-12) a prompting PDF.
- `DRMkK-HjbaE` (2025-11-18) a "make your writing 100% human" prompt.
- `DWZ6zjNCsqf` (2026-03-27) a site-building service ad.
- `DR5WtZojUKy` (2025-12-05) a tourism package ad.

Explainers with no check attached:
- `DglXHTJxU5_` (2026-12-05) five stages of AI, opening on OpenAI's "AGI era" line.
- `Dgh5vfQsH7l` (2026-12-04) fifteen AI concepts from token to prompt caching.
- `DgiqkN5pwcj` (2026-12-04) system design as six workload types.
- `DgecMjHhsgR` (2026-12-03) load balancer, cache, queue and sharding as one growth path.
- `DgcItmDheso` (2026-12-02) four ways to give a model your files.
- `DgIDIYLkvgE` (2026-11-24) a case study of an app that shipped a video before the product.
- `DXHOdpLDZiH`, `DQm2iyIjXPK`, `DQkSBnkDWNj`, `DQr3woJDekU`, `DQzOrBvDank` (Nov 2025 to Apr 2026) the Attention and transformer history series.
- `DTJIqmVDXiY` (2026-01-05) which assistant is good at what.
- `DTBawZejRwW` (2026-01-02) the assistant as a thinking partner.
- `DWOk3pOjWFA` (2026-03-23) "does AI replace you".
- `DXCNiNRDffb` (2026-04-12) don't drown in creators' content.
- `DXBXE0iDdDe` (2026-04-12) models answer confidently and are sometimes wrong. Closest to a rule of the lot, but it is a talking head with no check, and the verification lane already covers it.
- `DRp3OCrDSJe` (2025-11-29) arXiv's warning about AI-written papers.
- `DRlH0V8CKfz` (2025-11-28) models are not neutral.
- `DRAQAgNjRuX` (2025-11-13) models training on their own output.
- `DQ63XKODRAn` (2025-11-11) do models think.
- `DRQTdQ9jQLe` (2025-11-19) a joke about a chatbot fatwa.
- `DT-pGhEjV_n`, `DPR3jxeDZcc`, `DPUKPQbDTYj`, `DTaueb3jXzO`, `DTT5qbZiNUy` (Oct 2025 to Jan 2026) motivational clips, a routine video and a cinematic short.

## Coverage note

68 reels were reachable in the reels tab, back to 2025-10-01. The profile shows 272 posts, so photo and carousel posts older than that were not part of this pass. If the older photo posts matter, that is a separate sweep.
