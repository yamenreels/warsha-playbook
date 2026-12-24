# 7.17 - Every tool gets the least permission the task needs

**Status:** new rule, intake only. Its skill is not written.
**Scope:** [agents]
**Door:** instruction (external source, 24 Dec 2026).
**Batch:** Arabic, item AR-6. Noted as disagreeing with an English item (EN-4) that has not arrived yet; both will stand when it does, with the disagreement named.

## The rule

Every connected tool, plugin, MCP server or account is granted the narrowest scope the task needs, and a scope that no task uses is revoked rather than left available. A wide-scope tool is a wide-scope accident.

## Where it comes from

- Faisal Al Anqoudi, "دليل Cursor AI العملي", updated 4 Oct 2026, read 24 Dec 2026.
- https://anqoudi.com/ar/guides/cursor-ai-guide
- His line: «امنح كل واحد أقل صلاحية يحتاجها، لأن وكيلاً بصلاحيات واسعة قد يسبب ضرراً واسعاً» - give each one the least permission it needs, because an agent with wide permissions can cause wide damage.

## The check a lane runs

1. A scopes table exists in the job's record: tool, scope granted, the task that needed it, the date granted.
2. Every write, delete or admin scope in that table maps to a task in the record. A scope with no task beside it is a finding.
3. The table is re-read at close and any scope granted for a task that finished is listed for revocation.

Runnable as: the table, joined against the session's task list. A job with no table has not applied the rule, which is a different and equally reportable state.

## Where it already touches the repository

- 2.1 (no secret in anything the browser receives) is the same principle applied to what a page can see.
- 3.3 (the agent that writes queries gets a read-only user) is the same principle applied to a database.
- 6.4's step 5 (read the repository before installing) is the same principle applied at install time.

This rule is the general form of the three, and the three stay where they are: a rule that names its own subject is easier to run than a general one, and this file is the one a lane reads when the tool is new and none of the three quite fits.
