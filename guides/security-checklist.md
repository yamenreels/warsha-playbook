---
name: guide-security-checklist
description: "The twelve-piece security checklist for the day a card gets a login, an account or a payment. A guide, not a rule: it has no single failing check, so it fires with the stack change rather than on every release. Use when the first card takes an account, when a form starts writing to a server, or when a payment is being added."
primary-agent-roles: [task_agent]
---

# The twelve pieces

A guide enters before the work. It is the procedure for a job we already know how to do, and its acceptance check is what keeps it from being a guess. This one comes from reel `DhR_UdYCx24` (23 Dec 2026, @a_gaoba), which traces a breach to one forgotten line, and its twelve pieces are the twelve things that line could have been.

**When this fires:** the day any card takes an account, a login, a stored record or a payment. Not before: Warsha has no server, no database and no accounts today, and a checklist run against a static site is theatre.

**What it is not:** a rule. There is no single failing check, so it does not gate a release. It is the procedure for the release that changes the stack, and every item in it lands on an existing rule or a held one.

## The twelve, with where each one lands

1. **Hash passwords, never store what was typed.** Hashing is deliberately slow, which is also why H16 exists: the slow path is the expensive one and needs a cheap gate in front of it. Trigger: the first account.
2. **HTTPS on every page.** Already true on the site. The item that stays true is that it must stay true, so the check is a redirect test rather than a build step.
3. **CORS: only named origins can call the API.** An origin list, not a wildcard. This is 2.1 read from the server side.
4. **CSRF: another site cannot send a request as your user.** Same-site cookies plus a token, and a test that a cross-origin POST fails.
5. **Rate limiting, so attempts are finite.** H16's cheap gate is the version of this that protects the expensive endpoint; a plain limiter is the floor.
6. **Row-level security: a user sees only their own rows.** H15 is the same idea at the API: an id in a request is not an authorization.
7. **Secrets out of the code.** 2.1, and the neighbouring failure the reel shows is worth repeating: a key that was in the code and then moved to a config file that is committed anyway. Check both.
8. **Two-factor, so a password alone is not enough.** Trigger: the first account that matters, which for us is the first account that can spend or publish.
9. **Input validation on the server, not in the browser.** 2.5 is the client-side cousin: strings a user can influence are payloads. This is the same rule where it counts.
10. **Logging, so you know who signed in and what changed.** H16's three routes have to be distinguishable in the logs, which is where this item becomes concrete.
11. **Backups, so data comes back.** 5.1, including the half it gained today: a backup you never restored is not a backup.
12. **Least privilege, permissions no wider than the job.** 7.17, and 3.3 for the database user.

## The order to do them in

The reel shows the twelve as numbered chips and the frame shows the enabling line for row-level security being the one that was forgotten. The order that matters for us is not the reel's numbering, it is this:

1. Secrets out of the code and out of the config (7), because everything else assumes it.
2. HTTPS (2) and CORS (3), because they are configuration and take an hour.
3. Hashing (1), CSRF (4), server-side validation (9), because they are in the first endpoint and retrofitting them is a rewrite.
4. Row-level security (6) and least privilege (12), because they decide the shape of every query.
5. Rate limiting (5) and the cheap gate (H16) before the first login is exposed, not after.
6. Logging (10) and two-factor (8), before the first account that can spend.
7. Backups (11) with a restore performed, before the first row that matters exists.

## The acceptance check

The guide is done when, on a local copy of the stack:

- a request with another user's id is refused, signed in or not (H15);
- a cross-origin POST without the token is refused (4);
- a script from another origin is refused by the policy (3);
- the expensive endpoint refuses before hashing when the risk check says drop, proven by a counter (H16);
- the config file has no key in it, and the history has no key in it (7);
- a restore has been run and its date is in the record (11);
- the twelve are each ticked with a line of evidence or explicitly waived with a reason.

A waiver is allowed. A silent gap is not, and the difference is the whole point of writing the twelve down before the first login rather than after the first breach.
