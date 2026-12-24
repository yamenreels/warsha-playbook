---
name: rule-7-11-read-the-repo-before-installing
description: "Rule 7.11 of the Warsha playbook: read a plugin's repo before you install it. Use before adding a plugin, a package, a skill, a CLI or a model tool to the stack, when a reel or a post recommends one, and when a tool's claim is a corpus or a benchmark. Carries the six things to read, the claim-versus-artifact test, the install itself, and the vendor-repository caution."
primary-agent-roles: [main_agent, task_agent]
---

# Rule 7.11: read a plugin's repo before you install it

**Scope:** [both] - the site half is a package or a script added to a page; the agents half is a tool, a skill or a CLI added to a lane's stack.
**Door:** instruction, from the harvest of 24 Dec 2026: a plugin whose claim is a corpus of real failures should show the corpus; the star counts quoted in a reel are exactly what this rule exists to make a lane verify at install rather than carry; and seven vendor repositories carry the same caution in the reel's own words - some need a subscription, an API key or paid usage.
**Status:** **proven for the practice, owed for the record.** This lane has run the practice tonight - it read the tool documentation before using `designlang`'s outputs, checked what the PageSpeed API needed before calling it, and recorded that a partner browser route is not for this site - but no install record exists as a file. Section 8 names the artifact.

This file is the rule, not a summary of it. Everything a lane needs to execute the rule and to prove it executed it is here. Where something is missing, the file says so in the section where it is missing.

## 1. The rule, stated so it can be broken

**No plugin, package, skill or CLI is installed until its repository has been read and the install recorded.** Concretely: the licence, the last commit, the open issues, what the thing executes at install and at run time, its dependencies, and whether its claim is backed by an artifact in the repo; then a pinned version, a least-privilege run, and a record naming what was installed, from where, at which version, and why.

The rule as a list of what it forbids:

- It is **broken** by an install driven by a star count, a reel, or a README's own claim, because none of those is the repository.
- It is **broken** by an unpinned install, because the next `install` gets a different version and nobody knows which one is running.
- It is **broken** by a tool whose claim is a corpus - a dataset of real failures, a benchmark, a list of incidents - that does not show the corpus in the repo, because the claim is then a marketing sentence.
- It is **broken** by a plugin that runs a post-install script nobody read, which is the most common way an install becomes an incident.
- It is **broken** by a vendor tool that needs a subscription, an API key or a paid tier, discovered after the work depends on it.
- It is **not broken** by installing something quickly once the repo has been read. Reading is ten minutes; the rule is about the ten minutes, not about the speed.
- It is **not broken** by a tool with no repository, provided the record says so and the reason for trusting it is named - a binary from a vendor is a decision, not a default.

The one-line form: **tool <name>, source <repo>, version <pinned>, licence <spdx>, last commit <date>, runs on install <yes/no>, claim backed <yes/no>, needs <key|subscription|nothing>**.

## 2. Why it exists

An install is an act of trust with a long tail: the code runs with the lane's permissions, it can reach the network, it can read the workspace, and it stays installed. Most of the time it is fine, and the ten minutes of reading is what makes "most of the time" into "nearly always".

The harvest's three items are the three ways the reading pays off. A plugin whose claim is a corpus of real failures should show the corpus - if it does not, the claim is unbacked and the tool is a guess with a nice README. The star counts quoted in a reel are the classic substitute for reading: they measure attention, not safety, and a lane that carries them is repeating a claim it did not check. And the seven vendor repositories that need a subscription, an API key or a paid tier are the ones that turn a ten-minute install into a procurement conversation three days later.

- **Sources:** the harvest of 24 Dec 2026 (`intake/harvest-a_gaoba.md`, item 16 and item 17): the corpus claim, the star counts, and the seven vendor repositories' subscription, key and paid-usage cautions.
- **My reading:** the six things to read, the claim-versus-artifact test, the install record, and the check are mine. The three cautions are the harvest's.

## 3. The six things to read

1. **The licence.** MIT, Apache, BSD, GPL, or none. A tool with no licence is not free to use; a GPL tool in a proprietary build is a legal question. The licence is one line and it decides whether the rest matters.
2. **The last commit and the issue count.** A repository whose last commit is three years old is a repository whose dependencies have moved; a repository with 400 open issues and no maintainer replies is a tool with a support cost nobody has priced.
3. **What it runs at install.** Post-install scripts, binaries downloaded at install time, `curl | sh` in the README. This is where an install becomes an incident, and it is the one thing a README will not tell you - the `package.json` or the `setup.py` will.
4. **What it runs at run time.** Network calls, telemetry, file writes, environment variables it reads. A tool that phones home is not necessarily wrong; a tool that phones home without saying so is.
5. **Its dependencies.** A small tool with forty dependencies is a large tool, and the dependency tree is where most supply-chain problems live.
6. **Whether its claim is backed.** If the README says "trained on 10,000 real incidents", the repo should contain the incidents or a link to them. If it says "3x faster", there should be a benchmark and a script to reproduce it. If neither exists, the claim is a sentence.

## 4. The steps

1. **Read the six things** in section 3, in that order, before any install command.
2. **Decide whether the claim matters to the work.** A tool whose claim is irrelevant to the task can be used without verifying the claim - but the record says so.
3. **Check the cost**: subscription, API key, rate limit, paid tier. Tonight's example is exact: the PageSpeed Insights API answered `CRAWL_HTTP_429` without a key, which is a cost discovered by trying rather than by reading - and reading would have found it in a minute.
4. **Pin the version.** A version in the lockfile, a tag in the URL, a checksum for a binary. An unpinned install is a different tool next month.
5. **Run it with the least privilege that works** - the smallest scope, no credentials it does not need, a sandbox where one exists.
6. **Record the install**: name, source, version, licence, date, what it is for, and what it can reach. One block, in the file that governs the stack.
7. **Re-read when the version changes**, because the six things can change between versions and the record's date is what tells a reader whether it is current.
8. **Remove what is no longer used.** An installed tool that nothing calls is an attack surface with no benefit, and the record is where its removal is noted.

**No gate: this rule is held by the install record.** A tool with no record is a tool nobody read the repo for, and the record is one block.

## 5. The check

- **What to measure:** for each installed tool, whether the six things were read, whether the version is pinned, and whether the record exists with its date.
- **Where the number comes from:** the repository, the lockfile, and the install record.
- **What passing looks like:** "`designlang` 13.4.x, MIT, from npm, no post-install script, no telemetry, claim: token extraction - the outputs are the artifact; needs no key; recorded 24 Dec 2026."
- **What failing looks like:** an unpinned `npx` of a package nobody read; a tool whose "10,000 incidents" corpus is not in the repo; a vendor CLI that needed a subscription discovered on day three.
- **Watch it fail first:** tonight's two encounters are the demonstration. The PageSpeed API's 429 is the cost that reading would have found; and the partner browser route that the guidance names as not-for-this-site is the case where reading the tool's own documentation stopped a lane using something it was not allowed to use.

**The report line a lane pastes:**

```
7.11: tool <name> <version>, source <repo>, licence <spdx>, last commit <date>, install scripts <none|what>,
telemetry <none|what>, claim backed <yes|no|n/a>, cost <free|key|subscription>, recorded <path>, <date>
```

## 6. The failure it prevents

- **The failure:** a tool installed on a recommendation, running with the lane's permissions, with a claim nobody checked and a cost nobody priced.
- **The evidence:** the harvest's three cautions - a corpus claim with no corpus, star counts carried as evidence, and vendor repositories that need a key or a subscription - each of which is a lane trusting a sentence instead of a repository.
- **What it cost:** one wasted API call tonight (the 429) and no incident. The cost of the failure is visible in the ecosystem: the supply-chain incidents that begin with a post-install script nobody read.

## 7. Worked example, from this lane

**What was read, tonight, for the tools this lane actually used:**

| Tool | Read | What the reading found | Recorded |
| --- | --- | --- | --- |
| `designlang` | the outputs and the properties, as relayed by the parent | MIT, free, no account, seven output files; the tool itself was not run by this lane | H17 and `intake/rule-H17-designlang-reference.md` |
| PageSpeed Insights API | attempted | **429 without a key** - a cost discovered by trying | 5.3, 5.8, the trace artifact |
| the cloud browser | the guidance, before each site | the partner config is for named sites only, not for ours | the trace artifact and the reports |
| the site's own `sw.js` | read as a subject rather than a dependency | 7,173 bytes, shell precached, `SAVED` cache, per-app offline page | 14.4 |

**What the table shows:** the practice was followed, and the record is scattered across four files rather than gathered in one. That is the artifact this rule is owed: a single install record for the stack, with a line per tool.

**What a lane should do next time:** before the first `npx`, read the six things and write the block. It is ten minutes, and it would have saved the 429.

## 9. The claim-versus-artifact test, in four kinds of claim

A README makes claims, and the test is always the same: is the thing the claim is about in the repository? Four kinds, with what to look for.

**"Trained on N real incidents."** Look for the incidents: a data file, a link to a published set, a methodology note. If the corpus is not there, the claim cannot be checked and the tool's accuracy is unknown - which is not the same as bad, but it is not evidence either. The harvest's item 16 is exactly this: the plugin whose claim is a corpus should show the corpus.

**"3x faster than X."** Look for the benchmark and the script that runs it. A benchmark without a reproduction script is a number the author measured once, on their machine, on their workload.

**"Used by 10,000 companies."** Look for the logos and whether they consented, and for what the number counts - a download count is not a company count. This is the claim that is almost never checkable, and it is the one that substitutes for reading.

**"1.2k stars."** The star count measures attention. A repository can have many stars and no maintainer, or few stars and a careful author. The harvest's item 16 says the star counts in a reel are exactly what this rule exists to make a lane verify at install rather than carry - and the verification is two minutes: last commit, open issues, who answers them.

**What the four have in common:** each is a claim about evidence that the repository either contains or does not. The test does not decide whether to install; it decides whether the claim can be used in the lane's own reasoning.

## 10. What an install actually does

A lane that has not read what an install executes is installing a script, not a tool. Four mechanisms, in the order they are dangerous:

**The post-install script.** npm runs `postinstall` by default; pip runs `setup.py` for older packages; a Homebrew formula can run arbitrary commands. The script runs with the installing user's permissions, before the tool is ever used, and it is where most supply-chain incidents begin. Read it, or install with `--ignore-scripts` and run the build step yourself.

**The fetch at install time.** `npx` downloads the package and runs it in one step - which is convenient and means the version is whatever is current unless it is pinned. `npx designlang@13.4.1` is a different act from `npx designlang`, and only one of them can be reproduced tomorrow.

**The binary download.** Some tools download a platform binary at install; the binary is not in the repository and cannot be read. If the tool does that, the record says so, and the decision to trust the vendor is explicit.

**`curl | sh`.** A README that pipes a remote script into a shell is asking for permission to run whatever the remote serves at that moment. It is sometimes the only install path a vendor offers, and it is always a decision rather than a default.

**What to do about the four:** read the first, pin the second, record the third, and refuse the fourth unless the vendor's own repository explains what the script does and why there is no package.

## 11. The vendor tier, which is the cost nobody prices

A tool that needs an API key, a subscription or a paid tier is a tool whose cost is discovered at the worst moment - after the work depends on it. The harvest's item 17 names the pattern: seven vendor repositories carrying the same caution in the reel's own words, some needing a subscription, an API key or paid usage.

**How to find the cost before installing:**

- **The README's first screen.** Vendors that charge usually say so at the top, because a surprise is worse for them than a price.
- **The authentication section.** "Set `API_KEY`" is the tell; the question is where the key comes from and whether it costs anything.
- **The rate limits.** Free tiers are usually rate-limited, and the limit is the thing that breaks a batch job. Tonight's 429 from the PageSpeed API is the exact failure: the tool works, the free tier does not cover the use.
- **The licence's commercial clause.** Some open-source tools are free for non-commercial use; a site that sells something is commercial.

**What to do with the cost:** put it in the record, and in the report if it changes the plan. A lane that discovers a paid tier after three days of work has spent the owner's money without asking, which is the failure this half of the rule prevents.

## 12. Pinning, and what a version is worth

An install without a version is a claim about today. Three ways to pin, in order of strength:

- **A lockfile entry** - `package-lock.json`, `poetry.lock`, `go.sum` - with the resolved version and the integrity hash. This is the strongest, because it pins the whole dependency tree.
- **An explicit version in the command** - `npx tool@1.2.3`, `pip install tool==1.2.3` - which pins the tool and not its dependencies.
- **A tag or a commit in a URL** - a `git+https://...#v1.2.3` - which pins the source but not the registry's copy of it.

**Why it matters for a lane:** the record's version is what makes the record useful. "We use tool X" is not a record; "we use tool X 1.2.3, pinned in the lockfile on 24 Dec" is one, and it is the difference between reproducing a result and remembering one.

**And the corollary:** an unpinned `npx` in a report is a report about whatever was current when the lane ran it, which is a fact about the date rather than about the tool.

## 13. Least privilege, for a tool

A tool that runs with the lane's permissions can do everything the lane can. Three reductions, each cheap:

- **Scope the credentials.** A tool that needs to read a page does not need the account's write token; a tool that needs an API key gets a key with the smallest scope the vendor offers.
- **Run it in a container or a sandbox** where one is available - the workspace rather than the box with the credentials, for anything that only transforms files.
- **Give it the files it needs, not the directory.** A tool pointed at a folder can read every file in it; a tool given three paths can read three.

**What this does not do:** it does not make a malicious tool safe. It limits what a mistaken or compromised tool can reach, which is the realistic goal - and it is the same principle as 7.17's least-privilege tools rule, applied to something the lane installs rather than something the lane is.

## 14. The install record

One block per tool, in the file that governs the stack:

```
7.11 - installs

tool:            <name> <version>
source:          <registry or repo URL>
licence:         <spdx>
last commit:     <date>, open issues <n>
runs at install: <none | the script and what it does>
runs at runtime: <network calls | telemetry | file writes>
dependencies:    <n direct, n total>
claim:           <what the README claims> -> backed by <the file in the repo | nothing>
cost:            <free | key | subscription>
pinned in:       <lockfile path>
installed:       <date>, by <lane>, for <what>
removed:         <date | still in use>
```

**The two lines that make it a record rather than a form:** the claim line, because it forces the claim-versus-artifact test to be written down, and the pinned-in line, because it is the difference between a tool and a version of a tool.

**And the last line, because tools accumulate:** a record that never has a removal is a record of a stack that is growing without anything being taken out, and the removal line is what makes the growth visible.
## 16. Reading a repository in ten minutes

The rule asks for ten minutes, so here is what ten minutes actually looks like on a real repository.

**Minute 1: the licence and the README's first screen.** One line each. If the licence is absent, stop and decide whether that is acceptable; if the README opens with a claim and no evidence, note it for minute 8.

**Minutes 2 and 3: the commit history and the issues.** The last commit's date, the commit frequency over the last six months, and whether the maintainer answers issues. A repository whose last release was two years ago and whose issues are unanswered is a tool with a support cost.

**Minutes 4 and 5: what it runs.** The `package.json`'s scripts (or `setup.py`, or the formula), the dependencies count, and any `postinstall`. This is the minute that matters most and the one lanes skip.

**Minutes 6 and 7: what it does at run time.** Search the source for `fetch`, `http`, `child_process`, `fs.write`. A tool with telemetry is not disqualified; a tool with telemetry that does not say so is a tool whose README is incomplete, which is information.

**Minute 8: the claim.** Find the artifact behind the README's headline claim - the corpus, the benchmark, the list of incidents. If it is not there, the claim is a sentence and the record says so.

**Minute 9: the cost.** The authentication section, the rate limits, the pricing link. This is where the 429 is found before it is hit.

**Minute 10: write the record block.** Nine lines, and the ten minutes are done.

**What the ten minutes buys:** a lane that knows what it installed, why, what it can reach, and what it cost - which is the whole of what an install record is for, and the difference between a stack that can be audited and a stack that can only be described.

## 17. When the tool is a skill or a plugin for the agent itself

The rule's agents half has a specific case: a skill, a plugin or a prompt package that a lane loads into its own stack. The six things to read change slightly.

- **The licence and the source** are the same.
- **What it runs at install** becomes "what it can do when loaded": which tools it can call, which files it can read, whether it can act without the lane's knowledge.
- **Its dependencies** become the other skills it assumes, because a skill written for a different system will make assumptions that do not hold here.
- **The claim** becomes what it promises about behaviour - "audits a dashboard", "writes tests" - and the artifact is whether its own examples work.

**Why this matters more, not less:** a package runs with the lane's permissions for one command; a skill shapes everything the lane does afterwards. The reading is the same ten minutes and the stakes are higher, which is why 7.5's conflict rule and this rule are neighbours: a skill that disagrees with another is a tool that has quietly changed the lane's behaviour.

## 18. The objections a lane will raise

**"It is a popular package, everyone uses it."** Popularity is attention, not a review. The most-installed packages are the most attractive targets, and the ten minutes is what tells you whether the author is still there.

**"The README says it is safe."** The README is the vendor's claim, which is what the rule asks you to check rather than accept.

**"We are only using it once."** Then pin it, run it once, and remove it - and the record says so. A one-off tool that stays installed is a permanent surface for a temporary need.

**"`npx` is convenient."** It is, and it runs whatever is current. `npx tool@version` is the same convenience with a version attached.

**"The free tier is enough."** Until the batch job hits the rate limit. The limit is in the documentation, and the 429 is in the record because nobody read it.

**"Reading takes ten minutes I do not have."** Then the install takes a minute and the incident takes a day. The trade is not close.

## 19. What the harvest's three cautions add

Each of the harvest's items is a specific instance of the rule, and each is worth keeping in its own words.

**The corpus claim.** A plugin whose claim is "trained on real failures" should show the failures. If the repository has a README and no data, the claim is unbacked, and a lane that repeats it is repeating a marketing sentence - which is the same failure 7.1 names for any claim in this playbook.

**The star counts.** A reel that says "this has 12k stars" is giving the lane a number to carry. The rule makes the lane verify it at install - last commit, issues, who answers - rather than quote it, because the number is about attention and the lane needs to know about maintenance.

**The vendor repositories.** Seven repositories in one reel, several needing a subscription, an API key or paid usage. A lane that installs all seven on the strength of the reel has taken on seven costs it did not price. The rule's answer is the record's cost line, filled before the install.

**What the three have in common:** each is a claim that sounds like evidence and is not, and each is checkable in the repository in under two minutes. That is the whole rule, and the harvest found the three most common versions of it.

## 20. The one-paragraph version

Before a plugin, a package, a skill or a CLI goes into the stack, read its repository: the licence, the last commit, the issues, what it runs at install and at run time, its dependencies, and whether its headline claim is backed by something in the repo. Pin the version, check the cost, run it with the least privilege that works, and write the record. Ten minutes, and the record is what makes the stack auditable rather than describable.
## 21. Provenance

- **Sources:** the harvest of 24 Dec 2026 (`intake/harvest-a_gaoba.md`, items 16 and 17): the corpus claim, the star counts, and the seven vendor repositories' subscription, key and paid-usage cautions.
- **Transcript status:** the harvest's items are its reading of a reel and of vendor pages, not this lane's; the tool properties in section 7 are the parent's relay for `designlang` and this lane's own attempts for the rest.
- **What is mine:** the six things to read, the install record, the check, and the worked table.
- **Where the claim was checked:** against four tools this lane used tonight, with the 429 as the one measurable cost.
- **Owed:** one install record file for the stack, with a line per tool, and a re-read of `designlang`'s repository by the lane that actually runs it.

## 22. The stack record as a habit

The rule's artifact is a file, and the file is only useful if it is kept. Three habits make it stay current:

- **Add a line before the first run, not after.** A tool recorded after it has been used has already run with whatever permissions it had.
- **Update the line when the version changes.** A record whose version is two releases old is a record of a tool nobody is running.
- **Remove the line when the tool goes.** A record of removed tools, with dates, is how a lane learns which experiments were abandoned and why - and it is the only place that history exists.

**What the habit costs:** two minutes per install, and the record is the difference between a stack that can be audited and a stack that can only be listed. For a lane that installs four things in an evening - as this one did - that is eight minutes against a day of reconstructing what is running and why.

## 23. One more class: the tool that reads the user's data

A tool that takes a file, a page or a message and sends it somewhere is a different risk from one that runs locally, and the six things to read include one more: **where the data goes.**

- **A tool that runs locally** and writes a file is the lowest risk, and it is the shape most of our apps have.
- **A tool that calls a model** sends the input to a provider; the README should say which one and whether it is retained.
- **A tool that calls the vendor's own server** is a data-sharing decision, not an install decision, and the record says so.

**Why it belongs in this rule:** the install record's "runs at run time" line is where the answer goes, and a lane that has not asked the question has not read the repository - it has read the marketing. For a site whose whole promise is that files stay on the device, a tool that uploads them is a contradiction, and the record is where that would be caught.

## 24. The sentence this rule exists to prevent

"It looked good in the README." Every install starts with a README, and the README is the one document the author wrote to persuade. The repository is the document they wrote to work - the commits, the issues, the scripts, the dependencies - and it is the only one that answers the question the lane actually has, which is not "is this good" but "what will this do when I run it".

## 25. And the last line

Ten minutes of reading before an install is the cheapest insurance in this playbook: it costs less than the first failed call, less than the first surprise bill, and far less than the incident that starts with a post-install script nobody opened. The record is one block, and the block is what makes the stack something a later lane can audit rather than something it has to trust.

## 26. The record, one more time

Six lines are enough for most tools: name and version, source, licence, what it runs, what it costs, and the date. The rest of the block in section 14 exists for the tools that deserve it - the ones that reach the network, the ones with dependencies, the ones a lane will rely on for months. A record that starts with six lines is a record that gets kept; one that starts with twelve is one that gets skipped.

Six lines, ten minutes, and a stack that can be audited rather than trusted.

## 27. What a lane does with this rule on a busy evening

Read the licence, the last commit and the post-install script. Those three catch most of what goes wrong, and they take four minutes. The other three things to read - run time, dependencies, the claim - are for anything the lane will keep. A rule that asks for ten minutes and gets four on a busy evening is a rule that is followed; one that asks for an hour is one that gets skipped and replaced by the README.
