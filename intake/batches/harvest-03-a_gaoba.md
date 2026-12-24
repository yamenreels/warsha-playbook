# Harvest batch 3 — @a_gaoba (Abdulrahman Gaoba), 24 recent posts surveyed, 6 watched

Account: id 8649924504, handle **a_gaoba** with one underscore — the brief that reached me had two, which is how a wrong handle gets copied into a citation. 272 posts, Gulf Arabic, AI engineering. Downloaded with yt-dlp, audio transcribed at 16 kHz mono, six frames read per reel. Where audio and on-screen text disagree I say so; none of the six did.

Numbers: checked against the index as sent at 18:57, and I know it is being written to. Where a number may be taken I say which section owns the subject and leave the number to the owner.

---

## 13. DhR_UdYCx24 — 23 Dec 2026 — the twelve pieces, and the one line that was forgotten

**Says.** A breach traced to one forgotten line, and the fix is twelve pieces: hashing so a password is never stored as typed; HTTPS on every page; CORS so only named origins can call your API; CSRF so another site cannot send a request as your user; rate limiting so attempts are finite and a bot stops; row-level security so a user sees only their own rows; secrets kept out of the code; two-factor so a password alone is not enough; input validation checked on the server, not in the browser; logging so you know who signed in and what changed; backups so data comes back; and least privilege, permissions no wider than the job. The frames carry the same list as numbered chips and show the enabling line for row-level security being the one that was missing.

**Scope.** Mixed. Items 1, 3, 4, 5, 6, 8, 9, 10, 11, 12 are `server`; item 7 (secrets out of the code) is 2.1 and applies to us today; item 2 (HTTPS) is already passing on our site.

**Outcome: credit 2.1 for the secrets item, and the list becomes a guide, not a rule.** A twelve-item checklist with no single failing check is a guide by the playbook's own door: it is the procedure for a job we will do the day a card gets a login. It should sit with the held rules as the checklist that fires when the stack changes, and 2.1 should cite it for its own item.

**Check for 2.1, unchanged.** No secret in anything the browser receives. What this reel adds is the neighbouring failure: a key that was in the code and then moved to a config file that is committed anyway.

---

## 14. Dge3mJrICjY — 3 Dec 2026 — ten thousand bots on the login endpoint

**Says.** Ten thousand bots, each from a different address, one or two requests each, so blocking addresses catches nothing. The login endpoint is the most expensive thing the server does, because password hashing is deliberately slow — so every fake attempt burns real CPU, and enough of them is an outage. The attempts are not guesses: they replay credentials leaked from other sites in the hope people reuse them, and each account gets one or two tries so a five-attempt lockout never fires. Locking accounts instead is worse, because then an attacker can lock out real users on purpose. The fix is to decide early: a cheap risk check in front of the expensive one, so the expensive work only happens for requests that look real. Fingerprint the client from what it says about itself when it opens a secure connection — a real phone app and a Python script look different even when both claim to be an iPhone — and combine signals rather than trusting one, because a bot can fake any single one: the fingerprint, how many attempts this client has failed, and whether the device has been seen before. Low risk passes, medium gets a captcha, high is dropped before it touches the hasher.

**Scope.** `server`.

**Outcome: new held rule.** Nothing in the index owns this, and it is a real rule with a real check: **the cheap risk check goes in front of the expensive one, and the decision is a route rather than a block.** Trigger, in the style of the other held rules: the day any card gets a login. Number is the owner's to assign — H14 is race conditions and H15 is mine, so this is the next free one.

**Check when the trigger arrives.** The expensive path (password hashing) is reachable only after the risk decision, proven by a counter that shows hashes attempted per request source. A single signal is never the decision. The three routes exist and are distinguishable in logs: pass, challenge, drop.

---

## 15. Dg4WtamI3Xy — 13 Dec 2026 — two builders, one request, and why one app collapsed

**Says.** Ahmed and Salem gave the same request to the same tool; Ahmed's app fell over. Ahmed let the model choose everything — framework, database, auth — and cannot say what his app is built on. Salem wrote an architecture page first, with those choices on it, so every piece has a place. Ahmed's first screen is the gradient-and-rounded-cards screen every model produces; Salem wrote a design skill with his brand's colours, spacing and button shapes. Ahmed's code used an API that is deprecated and stopped, because the model writes from its training data; Salem reached the current documentation through MCP, so it wrote from the source. Ahmed writes "build this and do not make mistakes"; Salem writes a structured prompt: the context, the task, the constraints, the shape of the output. Ahmed lets the model pick auth and database silently; Salem tells it to ask him questions until it has enough context, so the decision stays his. Ahmed said "clean up the tables nobody uses" and the model dropped the users table in production; Salem gates anything that can delete or break behind his approval. Ahmed shipped a change that broke checkout for any email with a plus sign and found out from a customer; Salem has tests on every change and an agent reviewing the diff before it ships. Ahmed does not know his app has errors; Salem collects production errors and opens a pull request from them.

**Scope.** `agents`.

**Outcome: five credits and two new rules.**

Credits: 7.16 (a plan is read and corrected before the first file is touched) for the architecture page and the structured prompt; 7.17 and 3.1 for the approval gate on anything destructive; 7.18 for the diff read before it ships; 14.1 for tests on every change; 7.21 for production errors being collected rather than discovered by a customer.

New rule one: **the agent reads the current documentation, not its memory of it.** This is the deprecated-API failure and it is enforceable: the record names the source and the version it was read from, and a call that exists only in the model's memory is a defect. Section 7.

New rule two: **the agent asks until it has enough context instead of choosing silently on a decision that belongs to the person.** Also section 7, and it is the one that keeps us out of the user's wallet and his stack without a word from him — the model choosing a database is the same failure as a lane choosing a subscription.

**Check.** For the first: every external call in the diff cites the doc page and its date, and the version constraint is in the file. For the second: the decisions that were the person's are listed in the record with who decided them; an unanswered one is a question in the report, not a default in the code.

---

## 16. DhHor1DTm5R — 19 Dec 2026 — five free plugins, and what each one is actually for

**Says.** Five free Claude Code plugins on GitHub: one that makes the agent ask what you are building, write the plan and send agents to build and review each task (he quotes 340k stars); one built from 681 real vulnerability reports so it hunts bugs before anyone else does (39k); a diagram one that draws in the brand's colours and type; an App Store compliance one that checks 128 rejection reasons before Apple says no; and one that lets the agent drive other programs.

**Scope.** `agents`.

**Outcome: credit 7.11 and 7.15; no new number.** 7.11 already says read a plugin's repo before installing it, and the star counts in the reel are exactly the claim 7.11 exists to make a lane verify at install rather than carry. 7.15 says state the practice, not the tool: the two practices worth keeping are plan-then-delegate-and-review, and a review checklist built from a corpus of real failures rather than from imagination.

**Check.** Unchanged from 7.11: repo, licence and star count read at install, with the date. What this reel adds to the check is that a plugin which claims a corpus should show the corpus.

---

## 17. DhIgCyItuwL — 19 Dec 2026 — seven repositories from the vendor itself

**Says.** Do not start every project from zero: the vendor published seven repositories free. Their developer-relations team's real configuration for the coding agent — settings, hooks, workflows, skills — so you can see how people who work in it every day set it up. A skills repository of ready instructions for specific jobs. Their official plugin set. One that builds a first version of an agent from a description and tests it against your conditions. Plugins per function: sales, marketing, finance, legal. Quick-start projects if you are building against their API. And a nine-chapter interactive course on how instructions change the output. His own caution at the end is the part that matters to us: some of them need a subscription, an API key or paid usage, so check the setup and the permissions before running anything.

**Scope.** `agents`.

**Outcome: credit 7.5, 7.11 and 7.17.** 7.5 (a skill is the same guide, loaded on demand) is what those repositories are made of; 7.11 governs installing any of it; 7.17 (least permission the task needs) is what the reel's own closing caution demands. No new number.

**Check.** Unchanged. The practice worth naming in 7.5: take a configuration that someone who works in the tool every day actually uses, rather than inventing one, and record which repository and date it came from.

---

## 18. DhHXGstNH-U — 19 Dec 2026 — the wrong product, not a broken one

**Says.** If the assistant says it has no access to your machine, you opened the wrong one: the website and the chat can write text but cannot see your files or run anything. What sees files and runs commands is an agent installed on the machine; he names three and notes one works without an account.

**Scope.** `agents`.

**Outcome: no rule.** One line for the no-rule list: it explains which product is which. 7.15 already keeps the playbook from naming products, and there is no check a lane could fail here.

---

## The eighteen a_gaoba posts that carried nothing

The other 18 of the 24 recent posts, by category rather than one by one, since none can carry a check of its own: system-design and deployment ladders (fifteen concepts, seven levels of system design, eight levels from vibe coder to engineer, seven levels of deploy) are ladders, not rules; AI news (an agent benchmark being gamed, a model solving olympiad problems, a company losing money to an automated mailer, three funded projects that earned nothing) is news; two are jokes; one is a free image-to-SVG model and one a plugin list already covered; and one is the speed reel already in the playbook as 5.5 to 5.8. The one exception I would flag rather than drop: the automated-mailer incident, where a system sent 97 emails before the market opened, is a retry-storm story, and the rule it points at (never retry a send blind) is 7.21's and does not need a new number from this account.
