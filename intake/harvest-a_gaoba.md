# Harvest: @a_gaoba, 24 posts surveyed, 6 watched

**Received** 24 Dec 2026, batch 3, kept verbatim as `intake/batches/harvest-03-a_gaoba.md`. Handle is **a_gaoba** with one underscore, id 8649924504: the earlier brief had two, and a wrong handle propagates into a citation. Method as before: yt-dlp, 16 kHz mono audio, six frames per reel, a line reported as the reel's only where audio and on-screen text agree.

**What it produced:** 2 new numbered rules (7.25, 7.26), 1 new held rule (H16), 1 new guide (`guides/security-checklist.md`), 1 new guide for a lane (`guides/two-builders.md`), 11 amendments, 1 reel that carries nothing and is recorded as such.

## New rules

**7.25 - The agent reads the current documentation, not its memory of it.** [agents] From item 15, reel `Dg4WtamI3Xy` (13 Dec 2026). The failure in the reel is concrete: one of two builders gave the same request to the same tool, and his app stopped because the code used an API that is deprecated. The model writes from its training data; the builder who read the current documentation through MCP wrote from the source. Check: every external call in the diff cites the documentation page and the date it was read, and the version constraint is in the file; a call that exists only in the model's memory is a defect. This is the rule that would have caught the class of error where a plausible function is invented, and it is the first rule here that makes a citation mandatory in the code rather than in the report.

**7.26 - The agent asks until it has enough context instead of choosing silently on a decision that belongs to the person.** [agents] From the same reel. Ahmed let the model pick the framework, the database and the auth, and could not say what his app was built on; Salem told it to ask him questions until it had enough context, so the decision stayed his. Check: the decisions that were the person's are listed in the record with who decided them, and an unanswered one is a question in the report rather than a default in the code. **Why this one matters beyond the reel:** the model choosing a database is the same failure as a lane choosing a subscription, and 6.4 exists for the money half of exactly this. A lane that defaults a decision it does not own has spent something that was not its to spend, whether the currency is money or a stack.

**H16 - The cheap risk check goes in front of the expensive one, and the decision is a route rather than a block.** [server, trigger: the day any card gets a login] From item 14, reel `Dge3mJrICjY` (3 Dec 2026). Ten thousand bots, each from a different address, one or two requests each, so blocking addresses catches nothing; the login endpoint is the most expensive thing the server does because password hashing is deliberately slow, so every fake attempt burns real CPU; and the attempts are credential replays from other breaches, one or two per account so a five-attempt lockout never fires. Locking accounts instead is worse, because an attacker can then lock out real users on purpose. The fix: decide early with a cheap risk check so the expensive work only happens for requests that look real, fingerprint the client from what it says about itself when it opens a secure connection, and combine signals because any single one can be faked. Check when the trigger arrives: the hashing path is reachable only after the risk decision, proven by a counter of hashes attempted per request source; a single signal is never the decision; the three routes (pass, challenge, drop) are distinguishable in the logs. **The argument worth keeping even while held:** blocking and lockouts both fail, because the attacker's cost is near zero and the lockout punishes the customer. That is a money-and-people argument, not a security one.

## The two guides

**`guides/security-checklist.md`** - the twelve pieces from item 13, reel `DhR_UdYCx24` (23 Dec 2026), which is a breach traced to one forgotten line: hashing, HTTPS, CORS, CSRF, rate limiting, row-level security, secrets out of the code, two-factor, server-side input validation, logging, backups, least privilege. It is a guide and not a rule because a twelve-item checklist has no single failing check: it is the procedure for a job we will do the day a card gets a login, and it fires with the stack change. 2.1 cites it for its own item, and gains the neighbouring failure the reel shows: a key that was in the code and then moved to a config file that is committed anyway.

**`guides/two-builders.md`** - the eight differences from item 15, as the guide Main asked for: a lane reading it end to end behaves differently from a lane reading eight separate rules. Each of the eight is credited to the rule that already half-holds it, and the two that were not held anywhere became 7.25 and 7.26.

## The 11 amendments

- **2.1** (no secret in the browser) gained the neighbouring failure: a key moved out of the code into a config file that is committed anyway, and the checklist that lists it among eleven others.
- **3.1** (deletion blocked at the tool) gained the incident that makes it concrete: "clean up the tables nobody uses" and the model dropped the users table in production.
- **7.5** (a skill is a guide loaded on demand) gained two things: take a configuration that someone who works in the tool every day actually uses rather than inventing one, recording which repository and which date it came from (item 17); and the AI-writing-tells method (item 21), where the list of tells has a source and a date rather than being the model's opinion of itself.
- **7.11** (read the repo before installing) gained three: the plugin whose claim is a corpus of real failures should show the corpus (item 16); the star counts in a reel are exactly what 7.11 exists to make a lane verify at install rather than carry (item 16); and the seven vendor repositories carry the same caution in the reel's own words, some need a subscription, an API key or paid usage (item 17).
- **7.15** (state the practice, not the tool) gained the two practices worth keeping out of item 16: plan-then-delegate-and-review, and a review checklist built from a corpus of real failures rather than from imagination.
- **7.16** (plan read before the first edit) gained the architecture page and the structured prompt from item 15.
- **7.17** (least privilege) gained item 17's closing caution, which is the same principle applied to a vendor's own configuration.
- **7.18** (the diff is read before it is accepted) gained item 15's checkout bug, a change that broke checkout for any email with a plus sign and was found by a customer.
- **7.21** (fail fast, log) gained the production-error loop from item 15: errors collected and turned into a pull request rather than discovered by a customer. And the retry-storm incident from the 18 uncarried posts, a system that sent 97 emails before the market opened: never retry a send blind.
- **14.1** (tests, mostly integration) gained "tests on every change" as the thing that separated the two builders.
- **7.1** and **6.4** gain nothing from this batch; the two instruments it names are credited in the batch file and handled below.

## Nothing carried, and one no-rule line

- Item 18 (`DhHXGstNH-U`, 19 Dec 2026): the website and the chat can write text but cannot see your files; what sees files and runs commands is an agent installed on the machine. That explains which product is which. No check a lane could fail, so it is a line here and not a rule.
- The other eighteen of the twenty-four posts are accounted for by category in the batch file: fifteen system-design and deployment ladders, four AI-news items, two jokes, one free image-to-SVG model, one plugin list already covered, and the speed reel already in the playbook as 5.5 to 5.8.

## The account, as the harvest judged it

Half of it is system-design ladders a static site cannot use, and the other half is real security and Claude Code material. Worth watching, not worth a standing subscription on the strength of this batch.
