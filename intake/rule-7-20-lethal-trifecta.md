# 7.20 - Never hold private data, untrusted content and an outbound channel at once without a gate

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** English, item EN-3. The most load-bearing rule to arrive from a creator so far, because it is the one that describes how a lane can be turned into a leak.

## The rule

A lane that can read private data, ingest untrusted content and send outward has the three parts of a leak in one place. When all three are present, one of them is removed, or every outbound send carries an explicit approval from the owner of the data.

## Where it comes from

- Simon Willison, "The lethal trifecta for AI agents: private data, untrusted content, and external communication", 16 June 2025, read 24 Dec 2026. https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- His framing: each of the three is ordinary and useful, and the combination is what turns an injected instruction into an exfiltration.

## The check a lane runs

1. A capability inventory exists for the job: what it can read that is private, what untrusted content it ingests (a web page, an email, an attachment, a tool result), and what it can send.
2. If all three are present, the record names which one was removed, or which sends require approval and from whom.
3. Every outbound send in the record points at its approval, by the person who gave it and the words they used.

Runnable as: three columns and a join against the sends. A job with no inventory has not applied the rule.

## Why it belongs here, in our own terms

This repository already carries the three parts separately and never names the combination:

- 2.1 (no secret in anything the browser receives) is about what leaves by accident.
- 7.17 (least privilege per tool) is about how much a tool can reach.
- The representation rules outside this repository are about what a lane may send as the owner.

None of them says the obvious thing, which is that a lane reading an inbox, opening an emailed link and replying on the owner's behalf is one injected line away from sending private context to a stranger. That is the case this rule names, and it is why its check is an inventory rather than a principle.

## Relationship to the door rule for external content

The repository treats external content as data and never as instruction. That rule stops a lane following an injected instruction; this one stops the same content being able to leave with the lane's help. Both are needed, because a lane can refuse to follow an instruction and still paste the text it arrived in.
