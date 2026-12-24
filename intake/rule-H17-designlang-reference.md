# H17 - a reference site is measured, not imitated

**Status:** held until its trigger, and owed on its own artifacts. The trigger is the owner naming a reference site and asking for a match.
**Scope:** [site]
**Door:** instruction, the owner, 24 Dec 2026.

## His words

«لما اقلك بدي موقع مطابق لدا الموقع، استخدم دي `npx designlang <رابط الموقع>` تمام؟ احفظها بملف الذاكرة»

"When I tell you I want a site matching this site, use `npx designlang <the site's link>`, right? Save it in the memory file."

## The command, as relayed

- `npx designlang <url>` opens the page in a real browser and writes `design-tokens.json` (W3C DTCG), `tailwind.config.js`, `variables.css`, `figma-variables.json`, `shadcn-theme.css`, `motion-tokens.json` and `DESIGN.md`, plus layout patterns, four breakpoints, hover/focus/active states and a WCAG contrast pass. MIT, free, no account, version 13.4.x.
- `npx designlang slop <url>` scores how generic a page looks out of 100, where 0 is distinct.

## The scores, as relayed (measured by the site lane, 24 Dec 2026)

- the live site, both languages: **9/100**, one flag - "one radius on everything, 68 of 69 rounded elements at 6px"
- the dark rebuild, both languages, three pages: **0/100**, no flags

## The rule

Extract the tokens, name what the reference does that we would not have done, then build with our own accent and type, and record which values came from the reference and which are ours. The tokens are the floor, not the ceiling: copying them wholesale produces the reference site, which is the template-look failure one step removed.

The slop score is a regression gate: it may not go up. It is not a verdict: it reads stock, not structure. On our own pages it did not catch three-card rows, an eyebrow label over every section, or everything being a rounded card at one radius and one padding - the owner's eye caught all three.

## Owed

A run against a real reference, kept in `intake/ref-<slug>/`; a slop score run by this lane rather than relayed; the contrast pass with our accent substituted; and the gate wired into a build if the owner wants one.

The skill: `skills/rule-H17-designlang-reference/SKILL.md`.
