# 7.30 - A session that writes or debugs site code starts with its five capabilities, named as capabilities and not as commands

**Status:** new rule, intake only. Its skill is not written. **Instruction only:** no lane of ours has run the set yet.
**Scope:** [agents]
**Door:** instruction (external source, 25 Dec 2026).
**Source:** reel `DhXsG7uhGea`, 25 Dec 2026, @misarahamed.webdeveloper, 34 s, Egyptian Arabic voiceover plus cards, https://www.instagram.com/misarahamed.webdeveloper/reel/DhXsG7uhGea/ - names and install commands taken from the cards, because the voiceover names none of them.

## The rule

Before a session in which an agent writes or debugs site code, five capabilities are installed and visible in the session: design, so the page does not look generated; current-docs lookup, so the code is written against today's documentation and not the model's memory of it; browser error reading, so the lane reads the console and the `file:line` itself; security guidance, so a hole is flagged while the line is being written; and a review pass, so the diff is read before it ships. Each is named as the capability it buys, and the routes seen so far are listed under it with the source that gave each. A command is a route with a date on it, never the rule.

## The routes seen, and which source gave each

| Capability | Route seen | Source | Owning rule |
| --- | --- | --- | --- |
| design | `/plugin install frontend-design` | `DhXsG7uhGea`, 25 Dec 2026 | 14.8, 14.6 |
| current-docs lookup | `/plugin install context7` | `DhXsG7uhGea`, 25 Dec 2026 | 7.25 |
| browser error reading | `claude mcp add chrome-devtools npx chrome-devtools-mcp@latest` | `DhTRtG5kaA5`, 23 Dec 2026 | 7.24 |
| browser error reading | `/plugin install chrome-devtools-mcp` | `DhXsG7uhGea`, 25 Dec 2026 | 7.24 |
| security guidance | `/plugin install security-guidance` | `DhXsG7uhGea`, 25 Dec 2026 | 2.5 |
| review pass | `/plugin install code-review` | `DhXsG7uhGea`, 25 Dec 2026 | 7.18 |

One capability arrived as two routes, one day apart, which is the reason this rule is written the way it is.

## The check a lane runs

The session's own plugin or tool list (`/plugin list`, or the equivalent listing for the stack in use) shows all five before the first edit, and the record names the list, the five capabilities, and the route each was installed by. One missing is a partial session; none is a session that has not started. A list quoted from a brief rather than read in the session is not the check.

## What is not merged, and why

- **The five capability rules are not restated here.** 14.8 and 14.6, 7.25, 7.24, 2.5 and 7.18 each own their capability's steps, check and failure. This entry owns the set and the moment it is required, credits each rule rather than copying it, and exists because no rule owned the set: a lane could hold all five rules and still start a session with none of them installed.
- **"Free plugins, paid host" is recorded, not adopted as a rule.** The five plugins are free; the host the reel uses needs a subscription, which the reel says plainly. That is a price he approves and never a lane's to start. A lane on a stack without that host substitutes the equivalent capability - any documentation fetch, any browser driver, any linter or review pass - rather than buying a seat.
- **The closing card's comment-for-the-commands carries nothing.** Every command in the reel is on its cards.

## Why the general form matters more than the list

The same capability arrived as an MCP server one day and as a plugin the next. An entry that records the command is wrong the week the route changes; an entry that records the capability and lists its routes is right until the capability itself changes. The general form also landed inside 7.24, where the first route arrived, so a lane reading the debugging rule meets it there too.
