# Playbook extraction - English batch (1/1)

Creators surveyed: Addy Osmani, Simon Willison, Armin Ronacher, Harry Roberts, Josh Comeau, Kent C. Dodds, Philip Walton (web.dev). Picked for depth and for advice other practitioners actually repeat, not reach.

Items carried: 9, all new. Two disagreements named at the end.

---

## EN-1 | scope: agents | NEW

**Rule:** AI-written code is a draft; no line merges until a human has read it and can explain why it works.

**Source:** Addy Osmani (engineering lead, Google Chrome), "Treat AI-Generated code as a draft", 25 November 2025, https://addyosmani.com/blog/treat-ai-generated-code-as-a-draft/

**Line:** "Treat AI-generated code as a draft. It can write the first version, but never outsource the reading."

**Check:** the pull request shows a named human reviewer and a comment tracing behaviour back to intent; a merge with zero human review fails the gate.

---

## EN-2 | scope: agents | NEW

**Rule:** Plan for the 70/30 split: the agent gets about 70% of a working solution, and the last 30% (ambiguity, debugging, integration) is human work that belongs in the estimate.

**Source:** Addy Osmani, "AI-Assisted Engineering: My 2025 Substack Recap", 28 March 2025, https://addyosmani.com/blog/ai-assisted-engineering/ (the "70% problem" piece)

**Check:** task estimates and status reports carry review and debug time; "done" is not declared at the first green build.

---

## EN-3 | scope: agents | NEW

**Rule:** Never combine private data, untrusted content and an outbound channel in one agent without a human gate on the way out.

**Source:** Simon Willison, "The lethal trifecta for AI agents: private data, untrusted content, and external communication", 16 June 2025, https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/

**Check:** a capability inventory of the agent exists; if all three are present, either one is removed or every outbound send needs explicit approval.

---

## EN-4 | scope: agents | NEW (conflicts with AR-5, AR-6 and EN-1; see disagreements)

**Rule:** If you turn off permission prompts for speed, isolate the environment instead, and treat the isolation as the control.

**Source:** Armin Ronacher, "Agentic Coding Recommendations", 12 June 2025, https://lucumr.pocoo.org/2025/6/12/agentic-coding/

**Line:** "I disable all permission checks... you can manage those risks with moving your dev env into docker."

**Check:** the agent runs in a disposable container with no production credentials and no route to the host.

---

## EN-5 | scope: agents | NEW

**Rule:** Every tool an agent uses must fail fast, print a clear error and log to a file; a hang is worse than a crash.

**Source:** Armin Ronacher, same post, 12 June 2025, https://lucumr.pocoo.org/2025/6/12/agentic-coding/

**Lines:** "Crashes are tolerable; hangs are problematic." / "I am not only printing the output to my terminal, I'm also always logging it to a file."

**Check:** each command has a timeout; starting the dev server twice errors with "services already running" instead of binding the port twice; the agent can read the log file.

---

## EN-6 | scope: site | NEW

**Rule:** Write tests, not too many, mostly integration: cover the user flows before growing a unit-test pile.

**Source:** Kent C. Dodds, "The Testing Trophy and Testing Classifications", 3 June 2021, https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications

**Check:** every user flow has an integration test; unit tests do not outnumber integration tests without a written reason.

---

## EN-7 | scope: site | NEW

**Rule:** Font sizes in rem, borders and hairlines in px.

**Source:** Josh W. Comeau, "The Surprising Truth About Pixels and Accessibility", 17 May 2022, updated 15 May 2025, https://www.joshwcomeau.com/css/surprising-truth-about-pixels-and-accessibility/

**Check:** no `font-size` declared in px in the stylesheet; at 200% browser zoom and with a raised default font size the layout holds without clipping.

---

## EN-8 | scope: site | NEW

**Rule:** A script that decides what to load has to be inline in the head and tiny, or it doubles the work it was meant to save.

**Source:** Harry Roberts (CSS Wizardry), "Obs.js: Context-Aware Web Performance for Everyone", 27 August 2025, https://csswizardry.com/2025/08/obs-js-context-aware-web-performance/

**Line:** "it needs to be inlined in the `<head>` before any HTML, CSS, or JavaScript that might depend on it... under 1.5KB Gzipped and takes less than 5ms to run on a low-end device"

**Check:** inline in the head, not async and not a module; measured at or under 1.5 KB gzip and under 5 ms on a throttled low-end device.

*Note: Roberts is writing about his own library. The rule generalizes; the numbers are his measurement of that library, not a universal budget.*

---

## EN-9 | scope: site | NEW (threshold rule)

**Rule:** The pass line is field p75: LCP at or under 2.5 s, INP at or under 200 ms, CLS at or under 0.1.

**Source:** Philip Walton, web.dev, "Web Vitals", published 4 May 2020, last updated 31 October 2024, https://web.dev/articles/vitals

**Check:** CrUX or own RUM at p75 meets all three on mobile; a Lighthouse lab score alone does not count.

---

## Disagreements, both kept

**Autonomy vs review.** Ronacher (EN-4) turns off permission checks and puts the control in a container. Anqoudi (AR-6) grants each tool the least permission it needs, and Osmani (EN-1) requires a human read before merge. These are not reconcilable in one sentence: the playbook should state which applies when - unattended batch work in a disposable container can take EN-4; anything that touches production, a user's account or money takes AR-6 plus EN-1.

**Token cost vs visual proof.** Ronacher avoids screenshots and browser interaction for token efficiency; our own practice requires a visual check wherever the result is visual. Not a contradiction once scoped: his rule is about code work where text output is enough, not a ban on looking at the page.

## Coverage note

English is the source layer. Most of what the other language communities teach is a translation or a re-telling of these seven people, so an English item that duplicates a translated one should keep the English source and credit the translation.
