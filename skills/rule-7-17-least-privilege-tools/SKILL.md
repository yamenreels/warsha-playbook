---
name: rule-7-17-least-privilege-tools
description: "Rule 7.17 of the Warsha playbook: every connected tool, plugin, MCP server or account gets the narrowest scope the task needs, and a scope no task uses is revoked rather than left available. Use when a tool is connected, when a brief is written for a lane, when an OAuth screen is about to be approved, at the close of any job that granted something, and when someone asks whether a lane can be given a repository, a mailbox or an account. Carries the source, the steps, the check, the failure it prevents, and a worked example from our own lanes."
primary-agent-roles: [task_agent]
---

# Rule 7.17: Every tool gets the least permission the task needs

**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026), with a scoped exception agreed the same day
**Status:** proven on our own lanes by a scopes table, with the exception in section 6 written down rather than assumed

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. If something is missing, the file says so in the section where it is missing rather than leaving the gap silent.

## 1. The rule, stated so it can be broken

Every connected tool, plugin, MCP server, integration or account is granted the narrowest scope the task needs, and a scope that no task uses is revoked rather than left available. Every job keeps a scopes table: the tool, the scope granted, the task that needed it, the date it was granted. At the close, every scope whose task has finished is listed for revocation.

Stated as what it forbids:

- It is broken by a token with write access to a repository that the task only reads.
- It is broken by a mailbox connection with send permission when the task drafts and a person sends.
- It is broken by a calendar with write access when the task answers a question about availability.
- It is broken by a database user that is not read-only, on a task whose queries only select.
- It is broken by a browser session carrying the user's saved logins, on a task that reads one public page.
- It is broken by a scopes table with a row whose task column says "various" or "the work", because a scope with no single task beside it is a scope nobody can revoke.
- It is broken by a scope granted for a task that finished a week ago and never revoked, which is the common case and the quiet one.
- It is not broken by an admin scope that names the one task that needs admin, with a person's approval and a time box.
- It is not broken by a tool with no scopes at all, such as a public page fetcher, because there is nothing to narrow.
- It is not broken by a lane working inside a disposable container with no reach beyond it, provided the exception in section 6 is met: the container is destroyed, and nothing real is reachable from it.

The unit is the scope, not the tool. A tool is rarely too broad in itself; a scope is, and the difference is what lets a lane keep a tool and drop half of what it can do.

## 2. Why it exists

The rule comes from an Arabic guide on working with a coding agent, in the section about permissions.

- Source: Faisal Al Anqoudi (فيصل العنقودي), "دليل Cursor AI العملي", updated 4 Oct 2026, read 24 Dec 2026, https://anqoudi.com/ar/guides/cursor-ai-guide. Batch record: `intake/batches/01-arabic.md`, item AR-6.
- His line: «امنح كل واحد أقل صلاحية يحتاجها، لأن وكيلاً بصلاحيات واسعة قد يسبب ضرراً واسعاً» - give each one the least permission it needs, because an agent with wide permissions can cause wide damage.
- Door: instruction. The rule entered because he states it as a condition with a reason, not because one of ours broke. The exception in section 6 came the same day from a lane that needed to run unattended inside a container, and the disagreement is named there rather than smoothed.
- **My reading:** the scopes table as the check, the revocation at close, the classification of scopes into read, write, delete, admin, send and pay, the container exception's conditions, and the worked example are mine. His is the sentence and the reason. The claim that the quiet failure is the un-revoked scope rather than the over-granted one is mine, and it comes from how our own tool lists have grown.

What the rule is protecting: the blast radius of a mistake. A lane with read access that makes a mistake produces a wrong report, which is cheap and fixable. A lane with write access that makes the same mistake produces a change, which someone has to notice, understand and revert. A lane with delete or admin access produces a state that may not be recoverable at all. The scope decides which of those three a mistake becomes, and the scope is chosen before anyone knows what the mistake will be.

There is a second thing it protects, which is specific to how we work: the ability to leave a lane unattended. A lane with narrow scopes can be trusted to run without a person watching, because the worst it can do is small. A lane with wide scopes needs supervision forever, and supervision is the thing that stops work from scaling. Narrow scopes are what buy autonomy, not the other way round, and that inversion is the part people find surprising.

## 3. The steps

1. **List the tools the job will actually load, and for each one the scope it will run under.** Not the tools the platform offers: the ones the brief will use. For each, write the scope in the vendor's own words, because "read access" means different things on a repository and on a calendar.
2. **Classify each scope, because the classes carry different consequences.** Six classes, in rising order of what a mistake costs:
   - **read**: the tool returns data and cannot change it.
   - **write**: the tool creates or edits, and the edit is visible to others.
   - **delete**: the tool removes, and removal may not be reversible.
   - **admin**: the tool changes who can do what, which includes changing the scope of everything else.
   - **send**: the tool speaks as the user to another person, which cannot be unsaid.
   - **pay**: the tool spends money or credits, which cannot be unspent.
   A scope that spans two classes is recorded twice. Send and pay are the two that a lane almost never needs at full width, and they are the two that are granted most casually.
3. **Grant the narrowest form of each scope that the task can still finish under, and test the narrowness by asking what would break.** Three moves, in order:
   - **Narrow the object**: one repository rather than the organisation, one folder rather than the drive, one calendar rather than the account.
   - **Narrow the verb**: read rather than write, draft rather than send, select rather than execute.
   - **Narrow the time**: a scope that expires with the job, where the vendor supports expiry, and a revocation step where it does not.
   If narrowing breaks the task, that is information: the task needs a wider scope, which is a decision, and the decision goes in the record with its reason. If narrowing does not break the task, the wider scope was never needed.
4. **Write the scopes table before the first tool call.** Four columns: tool, scope, task, date. One row per scope, and the task column names one task, not a phase. The table lives in the job's record beside the plan, because it is read at the close and the close reads the record.
5. **Re-read the table whenever a tool is added mid-job.** The accretion failure is the ordinary one: a job starts with a fetch tool, gains a repository tool for one commit, and ends with both still loaded. Each addition is a row and a re-answer of step 3, which costs a minute.
6. **At the close, list every scope whose task has finished, and revoke it.** The list is part of the close, not a follow-up. Two forms: revoke the credential (disconnect the account, delete the token), or record why it stays (a standing integration the user owns, with the user's own decision named). A scope that stays without a named reason is a finding at the next read.
7. **Record the exception when a scope cannot be narrowed.** Some vendors grant coarse scopes: a calendar tool that cannot separate read from write, an integration whose only option is full account access. The exception is a line in the table with the reason, the substitute (a gate on the action rather than on the scope), and the date it was reviewed. The substitute matters: if the scope cannot be narrow, the gate moves to the action, which is 7.20's gate or the representation rules' approval.
8. **Re-read the whole table when the stack changes.** A static site has no server and no database, so the database scopes do not exist; the day one exists, the table grows a class. The rule is cheap to keep and expensive to reconstruct, which is why it is a file rather than a habit.

**The one line a lane pastes into its report.** `Scopes: <n> tools, <n> read, <n> write, <n> delete, <n> admin, <n> send, <n> pay; narrowest-form checked for <n>; revoked at close: <n>; kept with a named reason: <n>; exceptions: <n>.`

### The six scope classes, and what a mistake costs in each

The classification in step 2 is only useful if the classes are understood as different kinds of mistake rather than as labels. One paragraph each, because a lane granting a scope should know what it is buying.

- **Read.** A mistake with a read scope is a wrong answer: the lane reads the wrong record, or reads a record it should not have and reports a fact about someone. It is recoverable in the sense that nothing changed, and it is not recoverable in the sense that the fact was said. This is why read scopes on private data still appear in 7.20's inventory: a read plus a send is a leak, and the read is the half that looks harmless.
- **Write.** A mistake with a write scope is a change someone else has to notice. The cost is not the change; it is the noticing. A wrong write that nobody notices is worse than a wrong write that fails loudly, which is why the rule for anything automated that writes is that it fails loudly (7.21) and that its output is read (this rule's sibling, 7.18).
- **Delete.** A mistake with a delete scope is a state that may not exist any more. This is the class where the least-privilege rule pays for itself in one incident: a lane with no delete scope cannot delete, whatever it decides or whatever a document tells it to do. A delete scope is granted for a named task, with the object named, and revoked the same day.
- **Admin.** A mistake with an admin scope is a change to who can do what, which includes the ability to grant everything else. This is the class that makes the other five moot, and it is the one that should almost never be granted to a lane: a lane that needs an admin change asks for it as a task and a person performs it.
- **Send.** A mistake with a send scope is words in someone else's inbox that cannot be taken back. This is the class where the representation rules and this rule meet: the scope decides whether the lane can send at all, and the approval decides what it may say. A lane with a send scope and no approval gate is 7.20's third leg, and the two rules are designed to be read together.
- **Pay.** A mistake with a pay scope is money gone. This is the class that never belongs to a lane at full width: a lane may prepare a checkout, and the spend is a person's, with the amount on screen and the approval recorded. A pay scope that a lane holds for a standing purpose is a standing authorisation to spend, which is a different and much larger thing than a task.

The classes are ordered by what a mistake costs, and the ordering is the practical part: when a lane is deciding whether it needs a scope one class up, the question is not "would it help" but "what is the worst mistake this class allows, and can I describe it in one sentence". A lane that cannot describe the worst mistake has not understood the scope.

### The scope a lane inherits, and the one it chooses

Most wide scopes are not chosen; they are inherited. A lane starts from a template that has the tool already connected, or from an integration whose default is the widest option, or from a brief written for a previous task. The rule's step 5 exists for that reason: the table is re-read whenever a tool is added, and the question asked of an inherited scope is the same as of a chosen one - which task needs it, and would the narrower form finish that task. A lane that cannot answer for an inherited scope has a scope it did not decide, and undecided scopes are the ones that stay for months.
### The two questions that decide a scope

Every scope decision in this rule reduces to two questions, and a lane that asks them in order gets the right answer most of the time.

1. **What is the narrowest object this task can finish on?** One repository rather than the organisation, one folder rather than the drive, one calendar rather than the account, one page rather than the browser. The object is the first thing to narrow because it is the cheapest: the vendor usually offers it, and the task usually does not need the wider one.
2. **What is the narrowest verb that still finishes the job?** Read rather than write, draft rather than send, select rather than execute, prepare rather than pay. The verb is the second thing to narrow, and it is the one that decides what a mistake costs, because the verb is the class.

A lane that has answered both and still cannot finish the task has a task that needs a wider scope, which is a decision with a reason, and the reason goes in the table. A lane that has not asked both has a scope it inherited from a default, which is how most wide scopes arrive: not from a decision, but from the first option on a screen.

### Revocation, per kind of integration

Revocation is the step that gets skipped, so it is worth being specific about what it means for each kind of connection.

- **An OAuth integration**: disconnect the account in the integration's own settings, which is the only revocation that actually ends the grant. Removing the tool from a brief does not revoke anything; the token stays valid until it is revoked or it expires.
- **A token in an environment**: delete the variable and confirm the tool now fails, because a token that was copied into a shell history or a log is still live even after the variable is gone. The check is a call that returns an authentication error, not a line removed from a file.
- **A browser profile**: sign out of the sites, or use a profile that was never signed in. A profile that was signed in and is left signed in is a scope that persists across every future task that uses the same profile, which is why the harvest lane's profile is the widest thing in our tree.
- **A local credential file**: delete the file and check that the tool that read it now fails. A credential that is merely moved is not revoked.
- **A vendor API key**: revoke it at the vendor and issue a new one if the task continues. Rotating without revoking leaves the old key live, which is 2.3's rule applied to keys rather than to git history.

The test for every one of them is the same: after the revocation, the thing that used the scope fails. A revocation that cannot be observed failing has not been verified, which is the same discipline 7.1 asks of a claim.

### What the close looks like, in order

The close is the step that gets skipped, so it has a fixed order and it is short.

1. **Read the table.** Every row, including the ones granted at the start and forgotten since.
2. **Mark the finished tasks.** A scope whose task is done is a revocation candidate, whatever the scope is.
3. **Revoke, and watch the thing fail.** Disconnect the account, delete the token, sign out of the profile, revoke the key. Then make the call that used it and confirm it now fails. A revocation nobody observed is a revocation that may not have happened.
4. **Write the decision for anything that stays.** A standing integration the user owns, with the user's own decision named and its date, or the row stays flagged.
5. **Paste the line.** The counts from section 4, in the report, where the parent can read them without opening the table.

Five steps, and the third is the one that turns a list into a fact. Everything before it is bookkeeping; everything after it is a record.

### The scopes table's shape

One table per job, in the job's record, with five columns and no prose:

```
tool            | scope                          | task                | granted  | revoked
memory          | read-only mount                | read standing prefs | 24 Dec   | n/a (read-only)
workspace       | write /workspace/warsha-...    | write the skills    | 24 Dec   | n/a (job)
agent_message   | send to parent only            | report              | 24 Dec   | n/a (structural)
github          | read (public repo)             | read the remote     | 24 Dec   | 24 Dec
browser         | user profile with saved logins  | fetch reels         | 24 Dec   | 24 Dec: decision - dedicated profile, no saved logins
```

Two rows in that example carry the whole rule. The `github` row was granted for a read and revoked the same day, which is what the close looks like when it is done. The `browser` row is the one that took a decision rather than a revocation: the scope was wider than the task, the decision is that harvesting moves to a profile with no saved logins, and the row stays in the table so the next lane reads the decision instead of rediscovering the problem. A table whose widest row carries a decision and a date is a table that is doing its job.

- **What to measure:** the number of scopes in the table, and the number of write, delete, admin, send and pay scopes that do not map to a named task. The second number must be zero.
- **Where the numbers come from:** the table, and the tool list the run actually loaded - not the platform's catalogue. The table is checked against the run: a scope the run used and the table does not have is a finding in the other direction, and it is the one that catches a lane that quietly gained a capability.
- **What passing looks like:** every scope has a task; every write, delete, admin, send and pay scope has a task that needed it and a sentence saying why the narrower form would not finish the job; the close lists the revocations; the exceptions are dated.
- **What failing looks like:** a table with a row reading `github | full | various | 24 Dec`; a send scope whose task was "read the inbox"; a scope granted eleven days ago for a job that closed; a tool that the run used and the table never listed, which is the failure that reads as a clean table.
- **Watch it fail first:** take one scope that is wider than the task and try to remove it. If the task still finishes, the scope was never needed and the check has found a real over-grant. If the task breaks, the table's reason for the scope was missing and the check has found a documentation gap. Either result is a finding, and a check that has never produced one has not been run on a real table.
- **The second half:** ask of every scope, "if this lane went wrong in the most plausible way, what would this scope let it damage". A lane that cannot answer in one sentence has a scope it does not understand, and an un-understood scope is the one that causes the wide accident.

## 5. The failure it prevents

- **The failure:** a lane with a scope wider than its task makes an ordinary mistake and the scope turns it into damage that has to be noticed, understood and undone by someone else.
- **The evidence:** the source's sentence and its reason. Ours is the shape of our own tool lists, measured in section 7, and the general case is well known enough that every integration vendor ships a scope picker and most people click the top option.
- **What it cost:** in the general case, a force-push over a branch, a mailbox rule that forwarded everything, a calendar event that went to the wrong audience. In our case nothing yet, and the honest status says so; the rule is written from the configuration rather than from a loss.
- **The quiet cost, which is the one this rule is really about:** autonomy. A lane whose scopes are wide cannot be left alone, so every task it does costs a person's attention. That cost never appears in an incident report and it is the largest one, because it is paid on every task rather than once.

Three shapes worth recognising, all of them ordinary:

1. **The repository token for a one-line read.** A lane is given write access to clone a repository so it can read one file. It never pushes, and the token stays in the environment for the rest of the job, where the next step - a script that rewrites a config - has the ability to push.
2. **The mailbox for a summary.** A lane is given the user's mailbox to summarise the week. The summary is the task and the send permission came with the read, so an injected line in one email has somewhere to go, which is 7.20's trifecta assembled by an OAuth screen rather than by a decision.
3. **The browser with the saved session.** A lane opens a public page in the user's own browser profile because the page renders badly without cookies. Now the lane can act as the user on every site the profile is signed into, and nothing in the brief said so.

## 6. When it does not apply

- **A tool with no scopes**, such as a public page fetcher or a static search: nothing to narrow, and the table records it as read-only with no credential.
- **A vendor whose only scope is full access** - because the vendor does not offer narrower; record the exception, move the gate to the action (7.20's approval, or a draft-then-approve step), and date the review. The substitute is never "accept it and be careful".
- **A task that genuinely needs admin**, such as changing who can deploy: allowed with a named task, a person's approval, and a time box after which the scope is revoked. An admin scope with a time box is a decision; an admin scope without one is the failure.
- **A read scope on a source the user already made public**: no narrowing is owed, because there is no private object behind it. The table still records it, since the next reader needs to know the lane could read it.
- **The container exception, which is the one that needs its conditions written out.** A lane running inside a disposable container with no reach beyond it - no network to the user's accounts, no mounted credentials, no access to a real repository - may run without per-action prompts and with broad scopes inside the container, because the blast radius is the container. Three conditions, all of them required: the container is destroyed at the end of the job; nothing inside it is mounted from outside; and the moment the lane can reach something real, least privilege and read-before-accept govern again. A lane that is unsure which case it is in is in the second, not the first. This is the scoped exception that settles the disagreement between this rule and the autonomy a lane needs to be useful, and it is written here rather than left to judgement.
- **When the rule seems impossible** because the integration offers one switch, the substitute is the action-level gate, not a shrug. Narrow the verb at the point of use: a lane that can send but drafts, with the send behind an approval, has narrowed the effective scope even though the OAuth screen did not.

## 7. Worked example, from our own site

**Measured 24 Dec 2026, on the lanes this repository runs on.**

- **This lane.** `/memory` is mounted read-only, which is the narrowest form of the read it needs and the mount enforces it rather than the lane's good behaviour. The workspace is writable, which is required: the job is writing files. The send is `agent_message` to its parent only, which the platform enforces and which is narrower than the tool's own capability. Email, browser, repository and payment tools are not loaded at all, which is the strongest form of least privilege: not a narrow scope, but no tool. Three tools, three scopes, all read-or-write-local except one send to one recipient.
- **The harvest lane's browser profile, and the decision taken on it.** Its one wide scope is a browser session carrying the user's saved logins, used to fetch reels when `yt-dlp` is rate-limited. That scope can act as the user on every site the profile is signed into, and it is the widest scope in the tree. **The decision, taken 24 Dec 2026:** harvesting runs on a profile with no saved logins of his, and if Instagram refuses without a session the answer is a dedicated account for harvesting rather than his identity. The reason, in one line: the strongest form of least privilege is not a narrow scope but no tool, and a login is a tool. The narrowing that was available and was not taken is now the decision rather than a finding, because "it was only used for reels" is a fact about what happened and not about what could have.
- **The site lane.** It writes to the site's tree and deploys, which are write scopes that map to named tasks. Its read of the live site is a fetch, not an account. Its scopes are the narrowest form that finishes the job, and the one to watch is the deploy: a deploy scope is a write to production, and the rule's answer is that it is time-boxed to the release rather than held open.
- **What the table showed that nobody had written down:** the three lanes together hold a read of the user's memory, a send as the user, a deploy to production and a browser session with the user's logins. Each is narrow for its own task and the set is wide, which is why 7.20 exists beside this rule: scopes decide what one lane can damage, and the trifecta decides what one lane can leak.

**What a lane should have done differently.** The harvest lane's browser scope should have been a separate profile from the first reel, because the reason it was not - one sign-in is annoying - is exactly the reason a wide scope persists. The next time a lane needs a logged-in browser, the profile is created for the lane, and the user's own profile is not used for fetching.

**What to do the next time a tool is connected.** Write the row before the first call, name the task, and ask whether the narrower verb would finish the job. That is a minute per tool, and it is the difference between a lane that can be left alone and a lane that needs a person watching the screen.

## 8. Provenance

- **Source:** Faisal Al Anqoudi (فيصل العنقودي), "دليل Cursor AI العملي", updated 4 Oct 2026, https://anqoudi.com/ar/guides/cursor-ai-guide. Read at the source on 24 Dec 2026 by the research lane. Batch record: `intake/batches/01-arabic.md`, item AR-6; decision record `intake/batch-ledger.md` (7.17). No reel.
- **Transcript status:** not applicable; the source is a written guide in Arabic, read at the source. The line quoted is his.
- **What is mine:** the scopes table, the six scope classes, the three narrowing moves, the revocation-at-close step, the conditions of the container exception, the two numbers the check measures, the three shapes in section 5, and the worked example, which is our own lanes' tool lists.
- **What is his:** the rule and its reason. The general form is his; the three specific rules this repository already had - 2.1 for what a page can see, 3.3 for the database user, 6.4's step 5 for reading a repository before installing - stay where they are, because a rule that names its own subject is easier to run than a general one, and this file is the one a lane reads when the tool is new and none of the three quite fits.
- **Where the claim was checked:** the guide was read at its source on 24 Dec 2026 and the sentence is as quoted. The lane scopes in section 7 are the tool lists those lanes actually ran with, not a description of what they were meant to have.
- **What this file does not have:** an incident. No scope in our tree has caused damage, and section 7 says so; the evidence is the configuration, including the one wide scope that should be narrowed.
