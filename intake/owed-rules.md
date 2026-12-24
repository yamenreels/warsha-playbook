# The rules held as owed, with the artifact and the producer

**Written:** 24 Dec 2026, 22:37, after the parent's decision at 22:33.
**Why this file exists:** six rules cannot be written as skills by this lane, because the artifact each one needs is not reachable from this lane's surface. Writing them anyway would produce files whose status lines all say owed, which reads as coverage and is not coverage. The parent's instruction was to hold them here, named, with the producer.

**What "held" means:** the rule's number and title are fixed in the index, its source is recorded, its artifact is named, and its producer is named. No skill is written. When the artifact arrives, the rule is written as a skill and this entry is deleted.

## The six

### 2.3 - Look for exposed files and secrets in git history, and rotate what you find [site]

- **Source:** reel door, incident; recorded in the merged playbook's 2.3 entry.
- **The artifact owed:** the history scan's output over the site repository's full history - every blob, not every commit's diff - plus, for anything found, the rotation record with the provider and the time.
- **The producer:** the site lane, which holds the repository. This lane has no access to that history.
- **The check it will carry:** a scan tool run over the history with its output pasted, and a count of commits and blobs scanned.
- **Why it is not written now:** a rule about reading a history this lane cannot read is a rule about an imagined history. The scan's shape is knowable; its result is not, and the result is what the rule would have to teach.

### 2.4 - Unused packages and stale dependencies are attack surface [site]

- **Source:** reel door, incident.
- **The artifact owed:** the dependency manifest, the unused-package list with the tool that produced it, and the removal commit with its build still passing.
- **The producer:** the site lane.
- **The check it will carry:** the manifest's package count before and after, and the build's result.
- **Why it is not written now:** the count is the rule's whole content, and this lane has no manifest.

### 3.1 - Deletion is blocked at the tool, not by asking nicely [server]

- **Source:** reel door, incident.
- **The artifact owed:** a throwaway row, a delete attempted through the tool, and the tool's own refusal captured verbatim.
- **The producer:** whoever holds the database. This lane has no server or database surface.
- **The check it will carry:** the refusal's text, and a second attempt through the UI showing the same refusal.
- **Why it is not written now:** a rule about a tool's refusal needs the tool.

### 3.2 - Every migration runs in a transaction [server]

- **Source:** reel door, incident.
- **The artifact owed:** one migration's log showing the transaction opened, the statements, and the commit or rollback.
- **The producer:** whoever holds the database.
- **The check it will carry:** the log's first and last lines, and a deliberately failing migration showing the rollback.
- **Why it is not written now:** the log is the rule; without it the file would describe a transaction in the abstract.

### 3.3 - The agent that writes queries gets a read-only user [server]

- **Source:** reel door, incident.
- **The artifact owed:** the grant statement, and the agent's write attempt being refused by the database with its error text.
- **The producer:** whoever holds the database.
- **The check it will carry:** the grant read back from the database's own catalogue, and the refusal.
- **Why it is not written now:** the same reason, and this is the one where a plausible file would be most dangerous: a rule about least privilege that has never seen a grant is a rule a lane would follow into a production database believing it was protected.

### 3.4 - Anything that runs on production is measured with EXPLAIN ANALYZE first [server]

- **Source:** reel door, incident.
- **The artifact owed:** one query's plan before and after its index, with the row estimates and the actual times.
- **The producer:** whoever holds the database.
- **The check it will carry:** the two plans side by side, and the query's runtime from the application's own log.
- **Why it is not written now:** a plan is data from a real table; this lane has no table.

## What is not on this list, and why

- **2.1 and 2.2 are written** (batch 10), each with its gap named and a runnable check, because both are reachable: 2.1's scan runs on a build the site lane produces, and 2.2's check is one `curl` for a lane with network access.
- **1.x and 4.x-7.x** are written. They are the rules this lane could prove or name an artifact for.

## The rule this file follows

7.1: a claim carries its artifact. A rule with no artifact is owed, and an owed rule is named with its producer rather than dressed as a skill. The index carries the status; this file carries the reason.
