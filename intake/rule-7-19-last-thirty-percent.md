# 7.19 - The last thirty per cent is work, so plan for it

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** English, item EN-2.

## The rule

A task is estimated and reported as the whole job, not the generated part: the agent's first working version is about seventy per cent of the work, and the ambiguity, the debugging and the integration are the other thirty. "Done" is not declared at the first green build.

## Where it comes from

- Addy Osmani, "AI-Assisted Engineering: My 2025 Substack Recap", 28 March 2025, read 24 Dec 2026. https://addyosmani.com/blog/ai-assisted-engineering/
- The claim is his "70% problem": a model produces a plausible first solution quickly, and the remaining work is where the cost sits.

## The check a lane runs

1. The brief's estimate names the review and the debug time separately from the build time.
2. The status report has a line for what is not working yet, even when it is empty, so "done" is a claim about the whole job rather than about the first green run.
3. A close that says "done" at the first green build is a finding, and the finding names which of the three parts was skipped.

Runnable as: the estimate file and the close, compared. A close with no "not working yet" line is not necessarily wrong; a close with no line and no test of the integration is.

## Why it earns a rule rather than a note

It is the only rule here about the shape of an estimate, and estimates are how the owner decides whether to start. The failure it prevents is the one this repository has already seen: a lane reporting a change as done while the walk that would prove it was eight gates into three hundred and fifty.
