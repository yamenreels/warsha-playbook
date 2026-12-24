---
name: rule-2-1-no-secret-in-the-browser
description: "Rule 2.1 of the Warsha playbook: no secret in anything the browser receives. Use when a build, a bundle, a page, an env file or an error path is about to ship, and when a lane needs to tell an execution test from an exposure test. Carries the key-shaped scan, the source-map and inline-JSON checks, the field inventory, and the honest half of this rule that is still owed."
primary-agent-roles: [task_agent]
---

# Rule 2.1: no secret in anything the browser receives

**Scope:** `site`
**Door:** incident. «أي مفتاح في متصفح أي حد بيشوفه» - any key in a browser, anyone can see it.
**Status:** **half proven, half owed, and the halves are named.** The execution half has an artifact: 644 pages crawled, 626 fields found, 3,756 injections sent, 0 executed (`intake/browser-checks-2026-12-24.md`). That measures whether anything *runs*. It does not measure whether anything *is exposed*, and the parent's correction is the sentence this file is built around: a corpus that measures execution is not a corpus that measures exposure, and the second is the one that matters when the browser is holding a session. **Owed:** the secret-shaped scan over everything the browser fetches, run against a real build, with its output recorded.

The distinction is not academic. A bundle can contain a live API key and no injection will ever find it, because nothing in the corpus reads the bundle's contents. A key is not a vulnerability that executes; it is a value that sits in a file the visitor already has.

## 1. The rule, stated so it can be broken

**Nothing the browser receives may contain a secret.** The browser's copy of the site - HTML, JavaScript bundles, CSS, JSON, source maps, inline script, error messages, response headers - is public, whatever the page says about who can see it.

The list of places a secret hides, because a lane that only greps the HTML misses most of it:

1. **The bundles.** An `import` of a server module, a `process.env` read that survived the build, a constant inlined at compile time.
2. **The source maps.** If they ship, they ship the comments, the variable names, the original paths and sometimes the original config.
3. **The inline JSON.** A serialized state object on the page - the app's initial data - carrying a token or an internal endpoint.
4. **The headers.** A `set-cookie` with a session value in it, a `server` header with a version, a debug header with an internal host.
5. **The error path.** A stack trace rendered to the page, an API error passed through with its request URL in it.
6. **The static files.** `.env` left in the output, a `config.json` with a key in it, a `.map` for a file that was never meant to be public.
7. **The third-party embeds.** A widget initialised with an account key, a map with an unrestricted key, a font service with a token.
8. **The client-side storage keys.** Not a secret in themselves, but the names tell a reader what the app keeps and where - and a key written to `localStorage` from a secret is a secret in the browser.

Broken by any one of those. Not broken by a secret that is genuinely public - a publishable key designed to be in the client, provided the rule that governs it says which one it is and what it is allowed to do.

## 2. Why it exists

The source line is the whole argument in six words: any key in a browser, anyone can see it. There is no "hidden" in a file the client downloads. There is no obfuscation that survives a browser's own devtools, and no minification that removes a string literal.

The second reason is about what a leak costs. A leaked client key is not a vulnerability report; it is a bill, an account takeover, or a quota exhausted by someone else's traffic. And it is not detected by anything the site does, because the site is working as designed - the key is being used, just not by the site.

- **Source:** reel door, incident; the line «أي مفتاح في متصفح أي حد بيشوفه» is recorded in the merged playbook's 2.1 entry, which also fixes the check: grep the built output for key-shaped strings (`sk-`, `AIza`, `ghp_`, bearer tokens), and a hit is a red gate, not a review note.
- **My reading:** the eight hiding places, the execution-versus-exposure distinction, the field inventory, the publishable-key clause, and the runnable checks are mine. The instruction and the key-shaped grep are the reel's.

## 3. The steps

1. **Build the thing.** The scan runs on the output, not on the source: a secret in the source that the build strips is not shipped, and a secret the build inlines is shipped even though the source looked clean.
2. **Run the key-shaped scan** over every file the browser can fetch: `rg -n -i 'sk-[a-z0-9]{16,}|AIza[0-9A-Za-z_-]{35}|ghp_[0-9A-Za-z]{36}|xox[baprs]-|-----BEGIN [A-Z ]*PRIVATE KEY-----|bearer [a-z0-9._-]{20,}' dist/`.
3. **Run the config-shaped scan:** `rg -n -i '(api[_-]?key|secret|token|password|passwd|private[_-]?key)\s*[:=]' dist/` - this finds the assignments the first scan's patterns do not match.
4. **List the static files and check for the ones that should not be there:** `.env`, `.map`, `config.json`, `*.pem`, `*.key`, `backup*`, `.git`.
5. **Read the headers** with a raw request (`curl -sS -D -`) and check `set-cookie` and any header that names an internal host or a version.
6. **Read the inline state.** Find the serialized object the page ships and read its keys; a `token`, a `key`, a `secret` or an internal URL is a finding even if the value looks harmless.
7. **Inventory the fields.** 626 fields is the repository's number; each field that takes input is a place a value could reach the page, and each field whose name suggests a credential is a field to read by hand.
8. **Record the result as a count, not an opinion:** files scanned, hits, and for each hit whether it is a secret or a publishable key with its scope.

**Gate:** a hit is a red gate. The build does not ship with a key-shaped string in it, and the report names the hit or says the scan was clean with its command.

## 4. The check

- **What to measure:** the number of files scanned, the number of key-shaped and config-shaped hits, and the disposition of each hit.
- **Where the number comes from:** the scan commands in section 3, run against the build output, with the output saved.
- **What passing looks like:** "1,842 files scanned, 0 key-shaped hits, 0 config-shaped hits, 3 `.map` files found and removed, headers clean."
- **What failing looks like:** a hit, or a scan that ran over `src/` instead of `dist/`, or a "clean" with no count.
- **Watch it fail first:** not run in this repository. The injection corpus is the near miss: 3,756 injections and 0 executed proves the pages do not execute injected script, and it says nothing about the bundles - which is exactly the gap this rule's status line names.

## 5. The failure it prevents

- **The failure:** a live key in a bundle, found by someone else's bill.
- **The evidence:** the reel's line; and the shape of the repository's own evidence, where the exposure test has never been run, which is why the rule is written with its gap rather than as a claim.
- **What it costs:** the key's scope, and the time to notice.

## 6. When it does not apply

- **A publishable key**, designed for the client, restricted by origin and by scope: allowed, provided the rule that governs it says so and the restriction is verified at the provider.
- **A public identifier** - a project id, a public bucket name: not a secret; the test is whether knowing it grants anything.
- **A build that never ships to a browser** - a server bundle: out of scope, and this rule says so rather than pretending it covers it.
- **Never** for anything that grants access, costs money, or reads private data. That is the whole rule.

## 7. Execution is not exposure

This is the distinction the parent drew, and it is worth its own section because a lane that confuses the two will report a clean bill from a test that could not have found the problem.

**An execution test** sends input and asks whether something ran: the corpus's 3,756 injections, 0 executed. Its subject is the page's handling of untrusted input. Its evidence is a count of executions.

**An exposure test** reads what the browser was given and asks whether anything in it should not be there. Its subject is the content of the response. Its evidence is a list of hits and their disposition.

A page can pass every execution test and ship a key. A page can ship no secrets and execute every injection. They are independent, and a site needs both.

**The practical form:** the two tests have different commands, different artifacts and different failure modes. A report that says "no security issues" from one of them is a report that has not run the other, and the honest close says which was run.

**The third test, for completeness:** a *capability* test asks what the page can be made to do with the access it already has - the session, the cache, the storage. That is where the browser "holding a session" matters, and it is neither of the first two.

## 8. The eight hiding places, with the check for each

**8.1 The bundle.** Check: the key-shaped and config-shaped greps over `dist/`, then a read of the bundle's string literals. A minified bundle is still readable by `strings`; a lane that assumes minification hides anything has not looked.

**8.2 The source map.** Check: `find dist -name '*.map'`. A map is a copy of the source; if the source had a key in a comment, the map has it. Maps are also a gift to anyone reading the site's structure, which is a separate decision.

**8.3 The inline JSON.** Check: search the HTML for `__INITIAL_STATE__`, `__NEXT_DATA__`, `window.__`, and any `<script type="application/json">`. Read the keys, not the values first - a key named `apiKey` with an empty value is a placeholder, and a key named `theme` with a 40-character value is a secret in disguise.

**8.4 The headers.** Check: `curl -sS -D - https://<host>/ -o /dev/null`. Read `set-cookie` (a session value in a response the client keeps is a secret the browser holds), `server`, `x-powered-by`, `x-aspnet-version`, and any `x-` header naming an internal host.

**8.5 The error path.** Check: request a route that fails - a missing id, a bad parameter - and read the response. A stack trace, a query string, a bucket name or an internal URL in an error is an exposure.

**8.6 The static files.** Check: `ls` the build output's root and any `public/`-style folder for `.env`, `.map`, `config.json`, `*.pem`, `*.key`, `*.sql`, `backup*`, `.git/`. The build's own copy step is where these get in.

**8.7 The third-party embeds.** Check: read every `<script src>` and every widget's initialisation for an account id, a key or a token. A map widget with an unrestricted key is the common case, and the key is usually in the page.

**8.8 The client storage.** Check: read what the app writes - `localStorage`, `sessionStorage`, `IndexedDB` - and whether any of it came from a secret. A key stored after a fetch is a key the browser now holds, and the rule's subject is what the browser receives, which includes what the app hands it.

**What all eight share:** the check is a read of something the browser already has. None of them needs a probe, an exploit or a session; they need a lane to look at the artifact.

## 9. The publishable key, and how to tell one

A publishable key is designed to be in the client, and the test is not its shape but its restrictions:

1. **Origin-restricted.** The provider refuses requests from other origins. A key with no origin restriction is not publishable, whatever its name.
2. **Scope-restricted.** It can read the one resource it needs and nothing else.
3. **Rate-limited or quota-limited** at a level where abuse costs the provider's attention rather than the owner's money.
4. **Named in a record.** The repository's own record says which key is public, what it can do, and who decided.

A key that fails any of the four is a secret in the client, whatever the provider calls it. The name "publishable" is a claim by the provider; the restriction is the fact.

## 10. The report line

```
2.1: files scanned <n>, key-shaped hits <n>, config-shaped hits <n>, maps <n>, disposition <secret|publishable+scope>
```

A close with hits and no disposition is an incomplete close; a close with no count is not a close.

## 11. Why the browser's copy is different from a leak

A server that is compromised leaks what it holds. A browser that receives a key has been *given* the key, by the site, deliberately, in a response the site built. That is why this rule is about the build rather than about an attacker: the exposure is authored.

Three consequences:

1. **There is no "later".** A key in a bundle is exposed the moment the bundle is fetched, which for a public page is the moment it is deployed. A scan that runs after the deploy is a scan that finds a leak that already happened; that is why the gate is before the deploy.
2. **Rotation is the remedy, not deletion.** Removing the key from the bundle and redeploying does not un-expose it; anyone who fetched the bundle has it. The rule's remediation is rotate, then remove, then verify - and the rotation record is the artifact.
3. **Caching makes it worse.** A bundle with a long cache lifetime keeps the key available long after the fix, which is why the repository's own rule about cache-busting (a new hash for a new bundle) is part of the remedy.

**The shape of the incident this prevents:** a key is inlined during a debugging session, ships in a Friday deploy, is found on Tuesday, and the bill arrives on Thursday. Every step in that sequence is a normal engineering action; the rule is the one check that breaks the sequence at step one.

## 12. What a lane does when it finds a hit

In order, and the order matters:

1. **Stop the deploy** if it has not gone out. A hit is a red gate, not a review note.
2. **Identify the key's scope at the provider** - what it can read, write and spend. A key that can only read a public bucket is a different incident from a key that can spend.
3. **Rotate it.** The old key is compromised from the moment it was fetched; deleting it from the repository does not help. The rotation record names the provider, the time, and who did it.
4. **Remove it from the build**, and find how it got there - the inlined `process.env`, the copied `.env`, the constant in a config module. The mechanism is the finding; the key is the symptom.
5. **Re-scan the output** and record the clean count.
6. **Report the exposure window**: first deploy that carried it, last fetch that could have had it, and the rotation time. A window that cannot be bounded is reported as unbounded.

**What a lane must not do:** quietly remove the key and report "fixed". The exposure happened, and a report that hides it leaves the owner unable to judge the risk.

## 13. The field inventory, and why 626 is a number worth having

The repository's crawl found 626 fields across 644 pages. That number is the exposure test's denominator in a different sense: every field is a place a value enters the page, and a field whose name suggests a credential (`apiKey`, `token`, `secret`, `password`, `auth`) is a field to read by hand rather than by scan.

**The procedure:**

1. **List the fields by page**, from the crawl's own table.
2. **Filter by name** to the credential-shaped ones.
3. **Read each one's handling**: does the value go into a URL, a header, a storage key, an error message? A value that reaches a URL reaches the logs; a value that reaches storage reaches the next session.
4. **Record the count**: fields total, credential-shaped fields, and the disposition of each.

**What the number does not tell you:** whether any of those fields is wired to a secret. That is the hand read, and the count is only what makes the hand read finite.

## 14. How this rule meets the repository's other rules

- **2.2 (headers):** the `set-cookie` check is shared. A session value in a header is 2.1's subject and 2.2's too, and the two files say which one owns which finding.
- **2.3 (git history):** the same secret can be in the history and in the bundle. 2.1 reads the bundle; 2.3 reads the history; a hit in either is the same incident, and the rotation is the same rotation.
- **7.1 (a claim carries its artifact):** the scan's output is the artifact. "No secrets" without the scan is a claim with nothing behind it.
- **7.13 (test first):** the scan is the check, and it can be watched failing - put a fake key in a test fixture and confirm the scan finds it. That is the control this rule's scan has not yet had.
- **7.15 (practice, not tool):** the patterns in section 3 are examples of key shapes, not the rule. A new provider's shape gets added to the pattern list; the practice is "scan for the shapes of the keys this project can hold".

## 15. Provenance

- **Source:** the reel door, incident; the line «أي مفتاح في متصفح أي حد بيشوفه» and the key-shaped grep are recorded in the merged playbook's 2.1 entry.
- **Transcript status:** the reel was transcribed by the researching lane; this file quotes the merged playbook's summary.
- **What is the reel's:** the instruction and the grep's pattern list.
- **What is mine:** the eight hiding places, the execution-versus-exposure split (which is the parent's correction, in his words), the publishable-key test, the incident sequence, and every check.
- **Where the claim was checked:** the execution half, by the corpus (3,756 sent, 0 executed). The exposure half, nowhere.
- **Owed:** the scan run against a real build with its output; a control (a fake key in a fixture) proving the scan finds one; and the field inventory's credential-shaped subset read by hand.

## 16. The one thing to remember

If it reaches the browser, it is public. The only question is whether it was supposed to be.

## 17. The scan as a script

A rule a lane has to assemble from six greps is a rule that gets run three times. This is the whole scan as one script, with an exit code, so the gate is mechanical:

```
#!/bin/sh
# 2.1 exposure scan. Run from the build output's parent. Exit 1 on a hit.
set -e
OUT="${1:-dist}"
fail=0
echo "files: $(find "$OUT" -type f | wc -l)"
if rg -n -i 'sk-[a-z0-9]{16,}|AIza[0-9A-Za-z_-]{35}|ghp_[0-9A-Za-z]{36}|xox[baprs]-|-----BEGIN [A-Z ]*PRIVATE KEY-----|bearer [a-z0-9._-]{20,}' "$OUT"; then fail=1; fi
if rg -n -i '(api[_-]?key|secret|token|password|private[_-]?key)\s*[:=]\s*["'"'"'][^"'"'"']{8,}' "$OUT"; then fail=1; fi
maps=$(find "$OUT" -name '*.map' | wc -l); echo "maps: $maps"; [ "$maps" -gt 0 ] && fail=1
for f in .env config.json .git; do [ -e "$OUT/$f" ] && { echo "static file: $f"; fail=1; }; done
echo "exit: $fail"
exit $fail
```

**Three properties that make it a gate rather than a habit:** it runs on the output (`dist`), it counts what it scanned, and it returns non-zero. A lane can paste its output into the report, and a reader can see both the count and the verdict.

**What the script does not do:** decide whether a hit is a secret or a publishable key. That is section 9's read, and the script's job is to make the read necessary rather than optional.

## 18. Source maps are a decision, not an accident

A `.map` file is a full copy of the source, and whether it ships is a decision the repository should be able to point at.

**Ship them if:** the site is open source, or the maps are behind an auth wall, or the debugging value is worth the exposure. **Do not ship them if:** the source contains anything the browser should not receive - comments, internal paths, config, a key in a fixture.

**The rule's position:** a map in the output is a hit in the scan, because the map's contents are unknown to the scan. The lane either removes the maps or records that they are deliberate and reads their contents. "We ship maps" without that read is the accident the scan exists to catch.

## 19. The three ways a server value reaches a client bundle

1. **The prefix convention.** A bundler inlines any variable with the public prefix (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`). A lane that renames a secret to have the prefix has published it, and the rename looked like configuration.
2. **The import that crosses the boundary.** A client module imports a file that also exports a server constant. The bundler includes the file, and the constant goes with it.
3. **The shared config object.** A single `config.ts` used by both sides, with the server's keys in it. The client build takes what it imports and the tree-shaking may or may not drop the rest - "may" is the problem.

**The check for all three:** the scan runs on the output, not the source, which is the only place all three are visible at once.

## 20. A worked example, on a page like ours

Take a page with a photo compressor that runs in the browser, and a save that registers a service worker. Where could a secret sit?

- **The compressor's WASM or JS bundle:** if the library was fetched at build time with a private registry token, the token is in the lockfile, not the bundle - a different file, and 2.3's subject.
- **The service worker's cache list:** the list is public by design; a URL in it with a token in the query string would be a secret, and that is the check - read the cached URLs.
- **The inline state:** the page's initial data, if any, is the common place for an internal endpoint.
- **The headers:** the response's `set-cookie` and any `x-` header.
- **The error path:** a failed save with the network off should render the offline page, not a stack trace.

**What the repository can say about this today:** the injection corpus covered the fields on 644 pages and found nothing executing. It did not read a bundle, a map or a header. So the honest sentence is "no execution, exposure unmeasured", which is the status line at the top of this file.

## 21. The excuses, and the answer to each

**"It is only a test key."** Test keys reach test accounts, and test accounts hold data. The scan does not distinguish; the disposition does, and "test" is a disposition only when the key's scope is empty.

**"It is obfuscated."** A string literal survives obfuscation. The scan greps the literal.

**"It is a preview deploy."** A preview deploy is a public URL, and it is the deploy most likely to have the debug config in it. The rule applies to every build that serves a browser.

**"The key is restricted."** Then it is a publishable key, and section 9's four tests decide whether the restriction is real. "Restricted" without the four is a hope.

**"We will scan before launch."** The scan is cheapest before the first deploy, because the first deploy is the one that starts the exposure window.

## 22. Where the session makes it worse

The parent's sentence is the one to keep: the exposure test is the one that matters when the browser is holding a session. A bundle with a key is bad; a session cookie in a header the client keeps is worse, because the session is the thing that acts as the person.

**The session-shaped exposures, in order of severity:**

1. **A session value in the page's HTML or JSON.** The page hands the session to any script that runs, including an injected one - which is why 2.1 and the injection corpus are two halves of one question.
2. **A session value in `localStorage`.** Survives a tab close, readable by any script on the origin, and there is no `HttpOnly` equivalent.
3. **A session cookie without `HttpOnly`.** Readable by script; 2.2 owns the cookie flags, and this rule owns the question of whether the value is in the page at all.
4. **A token in a URL.** It reaches the logs, the referrer and the history.

**The check:** read the page's own storage after a session starts, and read the headers that set it. The list of keys is the artifact, and any key whose value is a session is a finding for 2.2's cookie rules as well as this one.

## 23. The control the scan needs

A scan that has never found anything may be a scan that cannot find anything. The control is one fixture:

1. Add a fake key to a test file in a scratch build - a string shaped like a real one, with no provider behind it.
2. Run the scan.
3. It must fail, and the output must name the file.

**Why this matters more than the clean run:** the clean run is the result the lane wants, and a lane that wants a result is a lane that will accept one. The control is the only thing that distinguishes a clean build from a blind scan. The repository has not run this control, and section 15 names it as owed.

**The same principle as the injection corpus's own control:** a corpus with no known-reflection control cannot tell "nothing executed" from "the instrument was asleep". Both rules need the same shape of proof, and neither has it yet.

## 24. Closing checklist

1. The build output exists, and the scan ran on it rather than on the source.
2. The scan's count is in the report: files, key-shaped hits, config-shaped hits, maps, static files.
3. Every hit has a disposition: secret, or publishable with its four restrictions named.
4. The headers were read with a raw request, and the `set-cookie` line was read.
5. The inline state's keys were read, not just grepped.
6. The session-shaped exposures were checked: HTML, storage, cookie flags, URLs.
7. The control was run, or its absence is reported.
8. If there was a hit: the rotation is recorded, and the exposure window is bounded or reported as unbounded.

Eight lines, and a lane that fills them has done what this rule can do without a browser session of its own.

## 25. What this rule asks of the build, not of the lane

The deepest point in this file is that the rule is about a property of the output, and a property of the output can be enforced by the build rather than by a lane's memory. Three enforcements, in increasing strength:

1. **The scan in the deploy script.** The script above, run before the upload, with a non-zero exit stopping the deploy. This is the minimum and it catches the common case.
2. **A build-time refusal.** A bundler plugin that fails the build when a variable with a private name is inlined into a client chunk. This catches the case before the artifact exists.
3. **A secret-free client by construction.** The client bundle has no access to the server's environment at all - separate configs, separate entry points, no shared module. This is the only form that cannot regress, and it is a decision about the build's shape rather than a check on its output.

A repository that reaches the third does not need the first two; a repository that has none of the three needs all three. Ours has none, which is why the scan is the next step and the construction is the one after it.

## 26. The sentence to keep

Anything the browser receives, it has. The scan exists to make sure the list of things it has is the list the site meant to give it.

## 27. One more hiding place: the build's own metadata

The last place a secret turns up is the file nobody reads: the build's manifest, its asset list, its integrity hashes, its comment header. A bundler writes a `/*! library v1.2.3 */` banner, and a lane that added a registry token to the build command may have written it into the banner or the lockfile.

The check is one line: read the first ten lines of every JS and CSS file in the output, and read the build's own metadata file if it has one. Ten seconds, and it closes the last place the eight in section 8 do not cover.

## 28. Why the count is the artifact

A rule that says "no secrets in the browser" cannot be proven by an opinion, and it cannot be proven by a clean scan that does not say what it scanned. The count is the artifact because it makes the claim finite: this many files, these patterns, this many hits, this disposition each. A reader can re-run it; a reader cannot re-run a paragraph.

That is the same reason the injection corpus records 644 pages and 3,756 injections rather than "we tested the site". The numbers are the claim's shape, and a claim with a shape can be checked by someone who was not there.

## 29. Where to start tonight

The next lane with a build in hand runs the script in section 17 and pastes the count. That is the whole distance between this file's status line and a proof, and it is one command long.

The count is what a reader can re-run; the paragraph is what a reader has to trust.
