---
name: rule-2-2-security-headers
description: "Rule 2.2 of the Warsha playbook: security headers are set, and tightened. Use when a response's headers are being set, reviewed or claimed, and when a CSP is about to be called done. Carries the header list with expected values, the unsafe-eval and unsafe-inline rule, the canary that closes the gate's blind spot, and the one command that turns this rule from owed into proven."
primary-agent-roles: [task_agent]
---

# Rule 2.2: security headers are set, and tightened

**Scope:** `site`
**Door:** incident. The reel lists «حط سكيورتي هدرس» (set security headers), «أمن كوكيز السشن» (session cookies) and CORS.
**Status:** **owed, and one command from proven.** The site sends a `content-security-policy`, a `referrer-policy: strict-origin-when-cross-origin` and a `base-uri 'self'`, per the merged playbook's record. The CSP it sends is `script-src 'self' 'unsafe-inline' 'unsafe-eval'`, and those two words are what this rule is about. **The check is the command in section 3 and the pass is the list in section 4**; a lane with network access runs `curl -sS -D -` against the production host and gets a verdict header by header. This file is written so that run produces a verdict rather than a paragraph.

The reason it is owed rather than proven is narrow and worth stating: this lane's surface returns rendered page text, not raw response headers, so it cannot run the one command the rule needs. That is a tool limit, not a judgement about the site.

## 1. The rule, stated so it can be broken

**Every response carries the security headers the site can support, and each header's value is tightened to the narrowest that still works.** A header set to a permissive value is a header that documents an intention rather than enforcing one.

The five that matter for this site, and what "tightened" means for each:

1. **`content-security-policy`** - the one that does the work. `'unsafe-inline'` and `'unsafe-eval'` in `script-src` make it mostly decorative: the first allows any injected inline script, the second allows `eval` and `new Function`. The rule: `'unsafe-eval'` may not be in the served header unless a specific card needs it, and each card that needs it says so in its own record.
2. **`referrer-policy`** - `strict-origin-when-cross-origin` is set today, and it is the right default: the full path for same-origin, the origin only for cross-origin.
3. **`base-uri 'self'`** - set, and it matters because a page with a `<base>` injected can redirect every relative URL on it.
4. **Session cookies** - `HttpOnly`, `Secure`, `SameSite=Lax` or stricter, and a `__Host-` prefix where the cookie is host-only. A session cookie without `HttpOnly` is a session any script can read, which is 2.1's subject as well.
5. **CORS** - an explicit allow-list, never `*` on an endpoint that reads or writes anything tied to a person, and no `Access-Control-Allow-Credentials: true` with a wildcard origin.

Broken by: a CSP with `'unsafe-eval'` in `script-src` and no record of why; a cookie without `HttpOnly`; a CORS header with `*` on an authenticated endpoint; a header count that is green while the live response is not.

## 2. Why it exists

The reel's list is a checklist, and the repository's own record already shows the interesting part: the site sends a CSP, and the CSP is permissive. A header that exists and does not restrict is worse than no header, because a scan that counts headers passes and a reader believes the page is protected.

The second part of the record is the gate's blind spot, found on 24 Dec: **dropping a card from the exception list stays green because the header and the check read the same file.** A check that reads the same source as the thing it checks cannot detect that source's error. The remedy is a canary on the live paths, not a header count.

- **Source:** the reel door, incident; the three items in the merged playbook's 2.2 entry, and the repository's own finding about the CSP's two permissive words and the gate's blind spot.
- **My reading:** the expected-value list, the canary procedure, the verdict format, and every check are mine. The three items are the reel's.

## 3. The steps

1. **Read the live headers.** `curl -sS -D - https://<production-host>/ -o /dev/null` and the same for one app path. The headers on `/` and on an app page can differ, and the app page is the one with the session.
2. **Compare to the list in section 4**, header by header, and write the actual value next to the expected one.
3. **Find every place a header is set.** The host's config, the build's `_headers` file, a worker, a middleware. A header set in two places is a header that will disagree with itself.
4. **Tighten one header at a time**, with a canary after each: load the page, load an app, run the app's main action. A tightened CSP that breaks a card is a finding about the card.
5. **Record the exception, if one is needed**, in the card's own record: which card, which directive, why, and the date.
6. **Re-read the live headers after the deploy** and record them again. The proof is the live response, not the config file.

**Gate:** the live response is the gate. A config file that says the right thing and a live header that does not is the blind spot this rule exists to close.

## 4. The header list, with expected values

| Header | Expected | Why |
| --- | --- | --- |
| `content-security-policy` | present, `script-src` without `'unsafe-eval'`; `'unsafe-inline'` only with a nonce or hash, or a recorded exception | the one header that restricts script execution |
| `referrer-policy` | `strict-origin-when-cross-origin` | path stays home, origin goes out |
| `x-content-type-options` | `nosniff` | stops a browser reinterpreting a type |
| `base-uri` (in the CSP) | `'self'` | an injected `<base>` cannot redirect relative URLs |
| `frame-ancestors` (in the CSP) | `'none'` or an explicit list | clickjacking |
| `permissions-policy` | a short explicit list; unused features `=()` | shrinks what an injected script can reach |
| `strict-transport-security` | `max-age` at least six months, `includeSubDomains` where the domain allows | the site cannot be downgraded |
| `cross-origin-opener-policy` | `same-origin` where the app does not need cross-origin popups | isolates the browsing context |
| `set-cookie` (session) | `HttpOnly; Secure; SameSite=Lax` or stricter | the session is not readable by script |
| `server`, `x-powered-by` | absent or versionless | a version is a shopping list |
| `access-control-allow-origin` | an explicit origin on anything authenticated | a wildcard with credentials is an open door |

**How to use the table:** a lane runs the command, fills in the actual column, and the rule's verdict is the number of rows that match. The table is the pass condition; a paragraph is not.

## 5. The check

- **What to measure:** the headers on `/` and on one app path, compared to section 4, with the actual values recorded.
- **Where the number comes from:** `curl -sS -D -` against the production host, run by a lane with network access, output pasted into the artifact.
- **What passing looks like:** "11 rows, 11 matched, CSP has no `'unsafe-eval'`, session cookie has `HttpOnly; Secure; SameSite=Lax`."
- **What failing looks like:** a header count from a config file; a CSP with `'unsafe-eval'` and no card record; a wildcard CORS on an authenticated path.
- **Watch it fail first:** the repository's own record is the red state - a CSP containing `'unsafe-inline' 'unsafe-eval'` - and the canary is the step that proves a tightening did not break a card.

## 6. When it does not apply

- **A static asset response** - an image, a font: most of the list is irrelevant, and the rule says which rows apply rather than pretending all do.
- **A header the host sets and the site cannot override** - recorded as such, with the host named.
- **A CSP on a page with no script** - `script-src 'none'` is the tightening, and it is the easiest win on the list.
- **Never** for a page that sets a session cookie. That is the row that matters most and the one most often left permissive.


**Why the eleven rows are split into five and six:** a lane that sees eleven rows defers the job; a lane that sees five finishes it. The five free rows are section 27, they cost ten minutes and no breakage risk, and they move this rule from owed to half proven on their own. The six that need a deploy are the second pass, and the artifact for the first is the same `curl` with five rows changed.

## 7. What a CSP actually has to do here

The site serves pages, runs apps in the browser, registers a service worker, and fetches nothing from a third party that anyone has recorded. That shape makes a strict CSP cheap, and the repository's current header is expensive for no reason.

**The directives, with the value this site can support:**

```
default-src 'self';
script-src 'self' 'sha256-<hash of each inline script>' ;
style-src 'self' 'unsafe-inline';   # if the inline styles are unavoidable, and read below
img-src 'self' data: blob:;
font-src 'self';
connect-src 'self';
worker-src 'self';
manifest-src 'self';
frame-ancestors 'none';
base-uri 'self';
form-action 'self';
```

**Why `'unsafe-eval'` can go:** nothing in a page that renders text and runs a compressor in WASM needs `eval`. If a library does, that library is the finding, and the card that uses it records the exception with a date.

**Why `'unsafe-inline'` is harder than `'unsafe-eval'`:** inline scripts are everywhere in a hand-written page - a JSON blob, a bootstrap call, a service worker registration. The fix is a hash per inline script, computed at build time, and the build is the right place to compute it because the build knows the script's bytes.

**Why `'unsafe-inline'` for styles is sometimes acceptable and sometimes not:** a style injection is a weaker attack than a script injection, and many pages have inline styles they cannot easily hash. The honest position is: script inline gets hashes, style inline gets a recorded exception, and the exception names the reason.

**The one directive people forget:** `form-action 'self'`. A page with a form and no `form-action` can be made to post a person's input to another origin by an injected `<base>` - which is also why `base-uri 'self'` is on the list.

## 8. The canary, and the blind spot it closes

The repository's own finding: **dropping a card from the exception list stays green, because the header and the check read the same file.** A check that reads the config cannot detect a config that is wrong; it can only detect a config that changed.

**The canary is a live check on the paths that matter:**

1. **Pick the paths:** `/`, `/en/`, `/ar/`, and one app page per family (`/en/tafqit/`, and any app whose card has an exception).
2. **For each, read the live response** and record the CSP it actually serves.
3. **For each, load the page and run its main action** - the compressor compresses, the save saves, the app mounts. A tightened CSP that breaks an app is a finding, and the canary is what finds it.
4. **Record the pair per path:** the header served, and the action's result. The pair is the artifact.
5. **Run it after every deploy**, not once. A header set in a middleware can be lost by a routing change, and nothing in the config file will show it.

**Why a count cannot do this job:** a count says eleven headers are present. It says nothing about their values, nothing about which path they are on, and nothing about whether the page still works. The canary says all three, per path, and it is the only form of this check that survives a deploy.

## 9. Session cookies, in detail

The cookie rows are the ones a reader should look at first, because a session cookie is the browser acting as the person.

- **`HttpOnly`** - not readable by script. Without it, any injected script reads the session, which is why 2.1 and 2.2 share this row.
- **`Secure`** - sent only over HTTPS. Without it, one plain-HTTP request hands the session to the network.
- **`SameSite`** - `Lax` for a normal site, `Strict` where the flow allows, `None` only with `Secure` and a reason. `None` without `Secure` is refused by modern browsers, and `None` with it is a cross-site cookie by design.
- **The `__Host-` prefix** - forces `Secure`, no `Domain`, and `Path=/`. It is the strongest form and it costs nothing where the cookie is host-only.
- **Lifetime** - a session cookie that lives for a year is a year of exposure for every session that was ever issued. Short, refreshed on use.

**The check:** read the `set-cookie` line in the raw response, and read what the browser stores. Two reads, because a cookie set by script does not appear in the response's header.

## 10. CORS, stated for the people who will get it wrong

CORS is the header set that decides which other origins may read a response. Three rules that prevent the common failures:

1. **`Access-Control-Allow-Origin: *` never goes on an endpoint that reads or writes something tied to a person.** A wildcard with credentials is refused by browsers, so a lane that adds credentials to make it work has built the open door the browser was trying to prevent.
2. **An allow-list is a list, not a prefix check.** `startsWith('https://warsha')` allows `https://warsha.evil.example`. The comparison is exact, on the full origin, including the port.
3. **`Access-Control-Allow-Credentials: true` requires an exact origin.** Always. No exceptions, and no wildcard anywhere in the same response.

**Why CORS belongs in this rule and not in its own:** it is a header set, it is read from the response, and the check is the same `curl`. A rule per header set would produce four files that a lane reads separately and applies inconsistently.

**The check:** for each API path the browser calls, read the response's CORS headers and record the origin that is allowed. An API with no CORS headers at all is fine - it is same-origin only, which is the tightest value.

## 11. The headers a host sets and the site cannot

Some headers come from the host: `strict-transport-security` on a managed platform, `server` on almost any host. The rule's position: a header the site cannot set is recorded as the host's, with the host named, and the site's own list starts from what it controls.

**What not to do:** claim the host's header as the site's. A report that lists `strict-transport-security` as set when the platform sets it is a report that will be wrong on the day the site moves, and nobody will know which headers moved with it.

**The check:** for each row in section 4, say who sets it - the host, the build, or a worker. A row with no owner is a row nobody is maintaining.

## 12. The tightening order, if a lane has one deploy

A site with a permissive CSP and one deploy to spend should spend it in this order:

1. **`frame-ancestors 'none'` and `base-uri 'self'`** - no breakage risk, both are pure restrictions on things the site does not do.
2. **`x-content-type-options: nosniff`** - no breakage risk.
3. **The session cookie's flags** - `HttpOnly; Secure; SameSite=Lax`. The risk is a flow that reads the cookie from script; if one exists, it is the finding.
4. **`form-action 'self'`** - no breakage risk unless the site posts to another origin.
5. **`'unsafe-eval'` removal** - the risk is a library that uses `eval`; the canary finds it.
6. **`'unsafe-inline'` to hashes** - the largest change, and the one that needs the build to compute the hashes.
7. **`permissions-policy`** - pure restriction, and the risk is a feature the site uses and did not know it used.

**Why the order matters:** the first four are free, the fifth is one canary, the sixth is a build change. A lane that starts at six spends its deploy on the hardest change and ships nothing else.

## 13. The report line

```
2.2: path <url>, rows matched <n>/11, csp: unsafe-eval <present|absent>, unsafe-inline <present|hashed|n/a>,
     session cookie <flags>, canary <pages loaded, actions run, breaks>
```

One block per path. A report with one path and no canary is a partial report, and the file says so.

## 14. How a lane runs this without network access

This lane cannot run the command, and that is the reason the rule is owed rather than proven. What a lane in that position can still do, in order:

1. **Read the config file that sets the headers** and write down what it claims. That is not the proof, and it is the input to the proof.
2. **Find every place a header is set** - the host config, `_headers`, a worker, a middleware - and check that they agree. A disagreement is a finding that needs no network.
3. **Write the exact command** for the lane that can run it, with the host and the path filled in, so the proof is one paste away.
4. **Report the status as owed**, with the artifact named and the producer named. Not as "headers are set", and not as "cannot verify".

**What not to do:** treat a config read as a live check. The repository's own blind spot is exactly this - the header and the check reading the same file - and a lane that repeats it in its own report has reproduced the defect it was asked to fix.

## 15. The one-command proof, written out

```
# 1. the headers on the site root
curl -sS -D - https://<production-host>/ -o /dev/null

# 2. the headers on an app page (the one with the session and the worker)
curl -sS -D - https://<production-host>/en/tafqit/ -o /dev/null

# 3. the same two with a plain-HTTP request, to see the redirect and any HSTS
curl -sS -D - http://<production-host>/ -o /dev/null
```

Three commands, and the verdict is section 4's table filled in twice. The third is the one people skip: a plain-HTTP request shows whether the redirect happens before anything else, and whether `strict-transport-security` is on the response that does the redirecting.

**What to paste into the artifact:** the raw header blocks, verbatim, with the timestamps. A parsed summary is a second artifact and it hides the ordering, which is the part that shows a header being set twice.

## 16. What "tightened" means when the site grows

Every new capability widens a CSP: a font from a new host, a widget from a partner, an API on another origin, a worker with a new scope. The rule's position: **a widening is a decision with a record**, and the record names the capability, the directive it widened, and what would close it again.

Three examples of the pattern:

- **A new font host** widens `font-src`. The record says which host and why it is not self-hosted. If it later becomes self-hosted, the record closes and the directive narrows.
- **A new worker** widens `worker-src` and possibly `connect-src`. The record names the worker's script and its scope.
- **A new API origin** widens `connect-src`. The record names the origin and the calls.

**Why the record and not just the header:** a header is a current state; a record is the reason. A year later, the lane that reads `connect-src 'self' https://api.example` cannot tell whether the second origin is needed, and will leave it. The record is what makes narrowing possible.

## 17. The two failure modes of this rule

**17.1 The green count.** Eleven headers present, all permissive. The scan passes, the reader relaxes, the page is unprotected. This is the repository's own near miss, and the answer is that the count is not the check - the values are.

**17.2 The blind gate.** The check reads the same file as the header, so a mistake in the file is a mistake in the check. The answer is the canary on the live paths, and there is no substitute for it: any check that derives its expectation from the artifact it is checking is not a check. (7.28 now carries this shape in its taxonomy, section 17, and its inverse - a check that asserts the echo against the source that fed it. The canary is the repair specific to headers and stays here.)

**A third, rarer:** the header that breaks the page and nobody notices, because nobody ran the action after the deploy. The canary's second half - run the app's main action - is what catches it.

## 18. Provenance

- **Source:** the reel door, incident; the three items in the merged playbook's 2.2 entry, and the repository's own recorded finding about `'unsafe-inline' 'unsafe-eval'` and the gate's blind spot.
- **Transcript status:** the reel was transcribed by the researching lane; this file quotes the merged playbook's summary.
- **What is the reel's:** the three items - set security headers, secure the session cookie, CORS.
- **What is mine:** the header table with expected values, the tightening order, the canary procedure, the widening record, and the one-command proof.
- **Where the claim was checked:** nowhere live. The config's own claims are in the merged playbook; the live response has not been read by this lane.
- **Owed:** the `curl` output for `/` and one app path, with section 4's table filled in; and a canary run after a tightening, with the actions' results.

## 19. The one thing to remember

A header that exists is not a header that restricts. The check is the live response and the page still working, in that order, every deploy.

## 20. A worked example: what the site's own record shows

The repository's record of 24 Dec says the site sends a `content-security-policy`, a `referrer-policy: strict-origin-when-cross-origin` and a `base-uri 'self'`, and that the CSP's `script-src` is `'self' 'unsafe-inline' 'unsafe-eval'`. Read against section 4, that is:

| Row | State | What it means |
| --- | --- | --- |
| CSP present | yes | the header exists |
| `'unsafe-eval'` absent | **no** | any injected string can be evaluated as code |
| `'unsafe-inline'` hashed or nonced | **no** | any injected inline script runs |
| `base-uri 'self'` | yes | good, and it is the cheapest row |
| `referrer-policy` | yes, right value | good |
| `x-content-type-options` | not recorded | probably absent; needs the live read |
| `frame-ancestors` | not recorded | probably absent; needs the live read |
| `permissions-policy` | not recorded | probably absent |
| `strict-transport-security` | not recorded | may be the host's |
| session cookie flags | not recorded | needs the app page's response |
| CORS | not recorded | needs an API path |

**The reading:** two rows are confirmed good, two are confirmed weak, and seven are unrecorded. A rule whose subject is "headers are set, and tightened" cannot be called proven on that table, and this file's status line says owed for exactly that reason.

**What the two weak rows cost:** `'unsafe-eval'` means an injected string becomes code; `'unsafe-inline'` means an injected `<script>` runs. Together they mean the CSP is a header that documents the site's intentions and does not restrict it. That is the state the rule exists to end, and it is one deploy from ending for the first of them.

**The seven unrecorded rows are not a mystery:** each is one line in the same `curl` output. A single command fills the table, which is why the parent's instruction was to make the check the command and the pass the list.

## 21. The session cookie, on this site specifically

The site registers a service worker and saves apps for offline use. That shape makes the session question sharper than it looks:

- **A worker can read the page's storage and can fetch on the page's behalf.** A session in `localStorage` is therefore readable by any script the worker or the page runs, which is the exposure 2.1 measures and this rule's cookie rows try to prevent.
- **The `SAVED` cache holds the app's shell.** If a page rendered with a session is cached, the session may be in the cache. The check: read the cache's entries and confirm none of them is a response that varies by session.
- **`SameSite` matters more with a worker.** A worker's fetches carry the cookie under the same rules, and a `SameSite=None` cookie widens what a cross-origin page can cause to be sent.

**The check:** after a session starts, read the cookie's flags from the raw response, read the page's storage keys, and read the cache's entries. Three reads, all local to the browser, and none of them needs a probe.

## 22. What the canary looks like when it is written down

```
path: /en/tafqit/
served CSP: <the header, verbatim>
rows matched: 6/11
action: open, save, cut the network, reload
result: app mounted, 906 characters, navigator.onLine false
breaks: none
```

That block is a real canary from tonight's save proof, with the header rows added. A lane can produce it in five minutes on a page it can open, and the block is the artifact this rule's status line is waiting for.

**Why the action line is in the block:** a header change that breaks the save is worse than the header being loose, because the page's promise is the save. The canary's job is to hold both facts at once - the header and the action - and a block with only one of them is half a check.

## 23. Two objections

**"A strict CSP breaks our inline scripts."** Then the build computes hashes, which is a build change and a known cost. The alternative - shipping `'unsafe-inline'` forever - is the state the site is in, and it is not a state that improves on its own.

**"The host sets the headers, so this is not ours."** Then the rule's job is to read them and record who owns each row. "The host's" is an answer to who sets it, not an answer to whether it is right.

## 24. Closing checklist

1. The raw headers for `/` and one app path, verbatim, with timestamps.
2. Section 4's table filled in, row by row, with the actual value.
3. Every place a header is set, named, and checked for agreement.
4. The session cookie's flags read from the response and from the browser's storage.
5. The CORS headers on every API path the browser calls.
6. A canary after any tightening: the path, the action, the result.
7. Each widening recorded with its capability and its reason.
8. The report line from section 13, once per path.

## 25. What this rule asks of the next deploy

Three changes, in the order section 12 gives, and each one with a canary behind it:

1. **`frame-ancestors 'none'` and `base-uri 'self'`** if the second is not already there, plus `x-content-type-options: nosniff`. No breakage risk, and the canary is a page load.
2. **The session cookie's flags**, read from the app page's response, with the app's save action run after.
3. **`'unsafe-eval'` out of `script-src`**, with the canary on the page that runs the compressor and the page that registers the worker.

Each is one line in the config and one canary in the artifact, and the three together move the table in section 20 from two confirmed rows to five. The remaining rows - `'unsafe-inline'` to hashes, `permissions-policy`, the CORS list - are the second deploy, and they need the build and the API's own paths.

**The honest note:** none of those three has been run by this lane, and the file says so rather than presenting the order as work done.

## 26. What a lane should never write in a report

Three sentences that read as progress and are not:

- **"Security headers are configured."** Configured where, read from what, on which path. The config is not the response.
- **"CSP is in place."** A CSP with `'unsafe-inline'` and `'unsafe-eval'` is in place and restricts almost nothing. The value is the claim.
- **"The check is green."** Which check, reading what, and does it read the same file as the thing it checks.

**The replacement sentence, in the rule's own terms:** "The live response for `/` and `/en/tafqit/` carries these eleven rows with these values; the two weak rows are `'unsafe-inline'` and `'unsafe-eval'`; the canary loaded both pages and ran the save with no breakage." That sentence is longer and it is checkable, which is the trade this whole repository makes.

## 27. The rows that are free

Five of the eleven rows cost nothing and break nothing on this site, and a lane that does only them has moved the table further than a lane that spends a deploy on the hardest row and ships nothing:

- `frame-ancestors 'none'` - the site is not framed anywhere.
- `base-uri 'self'` - already set, and it is the cheapest defense against an injected `<base>`.
- `x-content-type-options: nosniff` - no behavior change on a site that serves correct types.
- `form-action 'self'` - no form posts off-origin.
- `server` / `x-powered-by` removed - no behavior change at all.

**Why they are listed separately:** a lane reading the eleven rows sees a large job and defers it. The five free rows are a ten-minute job, and the artifact for them is the same `curl` with five rows changed. The rule's status line moves from owed to half proven on the strength of those five, which is worth more than a plan to do all eleven.

**What the other six need:** the session cookie's flags need the app page's response and a look at any script that reads the cookie; `'unsafe-eval'` needs a canary on the compressor and the worker; `'unsafe-inline'` needs the build to compute hashes; `permissions-policy` needs an inventory of the features the site actually uses; CORS needs the API paths; `strict-transport-security` may be the host's, and the row's owner has to be named either way.

Ten minutes of the free rows is a real half proof, and it is the half a lane can finish tonight.

A row with no owner is a row nobody is maintaining, and that is the state to look for before the state of any single header.

## 28. Where this rule ends

The rule ends where the live response ends: eleven rows, read from the production host, on the paths that matter, with a canary behind each change and a record of every widening. Everything above is how to get there from a config file that claims the right things and a CSP that permits almost everything.
