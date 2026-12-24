# 7.21 - Fail fast, print the error, log to a file; a hang is worse than a crash

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** English, item EN-5.

## The rule

Every command a lane runs has a timeout, fails with an error a reader can act on, and writes its output to a file the lane can read afterwards. A hang is worse than a crash, because a crash ends and a hang spends the run.

## Where it comes from

- Armin Ronacher, "Agentic Coding Recommendations", 12 June 2025, read 24 Dec 2026. https://lucumr.pocoo.org/2025/6/12/agentic-coding/
- His lines: "Crashes are tolerable; hangs are problematic." And: "I am not only printing the output to my terminal, I'm also always logging it to a file."

## The check a lane runs

1. Every long command in the record carries a timeout, and the timeout value is visible in the command as it was run.
2. A second start of the same service errors with "already running" instead of binding the port twice, which is the test of whether the tool fails fast.
3. The log file exists and the lane's report quotes from it, which proves the lane could read what happened rather than reconstructing it.

Runnable as: the commands with their timeouts, and the log path. A lane that reports "it hung and I retried" without a timeout in the command has not applied the rule.

## Why it matters here more than in general

This repository's own history has the case: a release walk that could not finish in one run because a slice has to fit inside a 120-second tool call while the runner needs several minutes of startup. That is a hang-shaped problem in a bounded environment, and the fix that worked was to run the expensive gate directly with a budget so it writes its cache in pieces. A lane without timeouts does not find that; it reports a timeout as a mystery.
