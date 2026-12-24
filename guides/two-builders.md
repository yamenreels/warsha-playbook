---
name: guide-two-builders
description: "Two builders, the same request, the same tool, and one app that collapsed. The eight differences as a sequence a lane can follow, rather than eight rules scattered across sections. Use when a lane is about to start a build of more than a few files, when a task is going badly and nobody can say why, or when a delegation is being written for work that will run unattended."
primary-agent-roles: [task_agent]
---

# Two builders, one request

A guide enters before the work. This one is a sequence, not a rule: a lane that reads it end to end behaves differently from a lane that meets the same eight points as eight separate rules on eight different pages.

The source is reel `Dg4WtamI3Xy` (13 Dec 2026, @a_gaoba). Ahmed and Salem gave the same request to the same tool. Ahmed's app fell over. The eight differences are below in the order the work happens, each with the rule that already half-holds it, and the two that had no rule until this guide existed.

## 1. Write the architecture page first, and put the choices on it

Ahmed let the model choose the framework, the database and the auth, and could not say what his app was built on. Salem wrote an architecture page with those choices on it, so every piece has a place.

**Rule:** 7.16 (a plan is read and corrected before the first file is touched). **What this adds:** the plan is not a task list, it is the shape of the thing, and the shape is the part a model will otherwise decide silently.

## 2. Name the design before the first screen

Ahmed's first screen was the gradient-and-rounded-cards screen every model produces. Salem wrote a design skill with his brand's colours, spacing and button shapes.

**Rule:** 14.6 (the page must not look like the template it was built from), and 7.5 for the skill that holds it. **What this adds:** the design is decided before the code, not fixed after it, because the fix for a template look is a decision rather than a coat of paint.

## 3. Read the documentation, not the memory

Ahmed's code called an API that is deprecated and stopped, because the model writes from its training data. Salem reached the current documentation through MCP and wrote from the source.

**Rule:** 7.25 (the agent reads the current documentation, not its memory of it). **This is one of the two that had no rule**, and it is the failure that looks most like bad luck and is not.

## 4. Send a structured prompt, not an instruction plus a wish

Ahmed wrote "build this and do not make mistakes". Salem wrote the context, the task, the constraints and the shape of the output.

**Rule:** 7.2 (the acceptance check is written before the lane runs), read as a prompt shape rather than as a test. **What this adds:** "do not make mistakes" is not a constraint, and a brief with no output shape produces work nobody can check.

## 5. Ask until you have context, and leave the person's decisions with the person

Ahmed let the model pick the auth and the database silently. Salem told it to ask him questions until it had enough context, so the decision stayed his.

**Rule:** 7.26 (the agent asks until it has enough context instead of choosing silently on a decision that belongs to the person). **This is the other one that had no rule**, and it is the same failure as a lane choosing a subscription: something spent that was not its to spend.

## 6. Gate anything that can delete or break

Ahmed said "clean up the tables nobody uses" and the model dropped the users table in production. Salem gates anything destructive behind his approval.

**Rules:** 3.1 (deletion is blocked at the tool) and 7.17 (least privilege). **What this adds:** the gate is on the action, not on the sentence, because a polite instruction is not a permission.

## 7. Test every change, and read the diff before it ships

Ahmed shipped a change that broke checkout for any email with a plus sign and found out from a customer. Salem has tests on every change and an agent reviewing the diff.

**Rules:** 14.1 (tests, mostly integration) and 7.18 (the diff is read before it is accepted, and the reader can explain it). **What this adds:** the plus sign is the detail worth remembering, because it is the class of bug that a happy-path test never catches and a customer always does.

## 8. Collect the errors instead of hearing about them

Ahmed does not know his app has errors. Salem collects production errors and opens a pull request from them.

**Rule:** 7.21 (fail fast, print the error, log to a file) and 5.2 (an alert that wakes someone). **What this adds:** the loop closes back into a change, so the error becomes a diff rather than a report.

## The acceptance check for a lane

Before a lane says a build is done, it answers eight questions with a line each:

1. Is there an architecture page, and does it name the framework, the database and the auth?
2. Is the design decided in a file, with a named accent colour and type scale?
3. Does every external call cite the documentation page and the date it was read?
4. Does the brief state the context, the task, the constraints and the shape of the output?
5. Are the decisions that belonged to the person listed, with who decided them?
6. Is every destructive action behind an approval, at the tool and not in the sentence?
7. Is there a test for the change, and has someone who is not the author read the diff?
8. Do production errors arrive as a pull request rather than as a customer's message?

Eight yeses is a lane that behaves like Salem. Any no is a finding, and the finding names which of the eight.

## Why this is a guide and not eight more rules

Each of the eight is already a rule, or became one while this guide was written. What the reel adds is that they are one behaviour: a lane that does 1, 3 and 6 and skips 2, 5 and 7 is not two-thirds safe, it is Ahmed with better habits. A guide is the only shape that holds a sequence, and a sequence is what a lane actually follows.
