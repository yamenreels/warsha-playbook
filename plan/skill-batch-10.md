# Skill batch 10: 2.1 and 2.2, plus the owed entries for 2.3, 2.4 and section 3

**Written:** 24 Dec 2026, 22:36, **before the first skill in the batch** - which is 7.13's order kept, after batch 9 broke it.
**Decided by:** the parent, 22:33. His words: "write 2.1 and 2.2 with their gaps named and a runnable check each, and hold 2.3, 2.4 and all four of section 3 as owed entries that name the artifact and its producer. Eight files whose status lines all say owed would read as coverage and would not be coverage."

## What this batch writes

| # | Rule | Scope | Status to write | The runnable check |
| --- | --- | --- | --- | --- |
| 2.1 | No secret in anything the browser receives | `site` | **half proven, half owed** - the injection corpus is an execution measurement, not an exposure measurement | a secret-shaped scan over everything the browser fetches, plus the field inventory |
| 2.2 | Security headers are set, and tightened | `site` | **owed, one command from proven** | `curl -sS -D -` against the production host, compared header by header to a list with expected values |

## What this batch holds as owed, with the producer named

| # | Rule | The artifact owed | Who produces it |
| --- | --- | --- | --- |
| 2.3 | Exposed files and secrets in git history | the history scan's output, and the rotation record for anything found | the site lane, which holds the repository |
| 2.4 | Unused packages and stale dependencies | the dependency manifest, the unused list, and the removal commit | the site lane |
| 3.1 | Deletion blocked at the tool | the tool's own refusal, captured, on a throwaway row | whoever holds the database |
| 3.2 | Every migration in a transaction | one migration's log showing the transaction wrapping | whoever holds the database |
| 3.3 | The query-writing agent gets a read-only user | the grant, and the agent's attempt to write being refused | whoever holds the database |
| 3.4 | EXPLAIN ANALYZE before production | one query's plan, before and after its index | whoever holds the database |

## Why 2.1 is only half, in the parent's words

"A corpus that measures execution is not a corpus that measures exposure, and the second is the one that matters when the browser is holding a session." The repository's corpus (3,756 injections, 0 executed) proves nothing runs. It says nothing about whether a key, a token or a private endpoint is sitting in a bundle the browser already has.

## Why 2.2 gets written now

It is one command from proven, and the rule is worth more as a check a lane runs than as a paragraph a lane reads. The check is the command; the pass is the header list with expected values; a lane that runs it gets a verdict.

## The floor

Both skills over 5,000 words, per the standing floor.

## What this batch does not do

No section-3 skill is written. The lane has no server or database surface, and a confident file about a migration it cannot run is the failure the parent named.
