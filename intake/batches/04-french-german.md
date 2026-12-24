# Playbook extraction - French and German batch (1/1)

Creators surveyed: French - Grafikart (Jonathan Boyer), Benjamin Code, Lior Chamla. German - Stefan Baumgartner, Robin Wieruch, Maximilian Schwarzmüller, Golo Roden.

Items carried: 3 (1 French, 2 German). All new.

---

## FR-1 | scope: site + agents | NEW (security rule we did not have)

**Rule:** Treat every string a user can influence as an attack payload, and test it on a local copy of the site, never against production.

**Source:** Grafikart (Jonathan Boyer), "Une vulnérabilité sur Grafikart.fr", 3 September 2026, https://grafikart.fr/blog/faille-xss-grafikart

**What the post records:** a critical vulnerability on his own site that let an attacker take control of an account when a logged-in user clicked a crafted link. It was found by running an AI model over the source with a local test environment, then qualifying each finding by hand with proof-of-concept videos. He also states plainly that pentesting the live site is not allowed: it degrades performance, creates junk accounts and makes cleanup harder.

**Check:** a payload string (quote, angle bracket, `javascript:`, encoded variant) is submitted to every user-writable field on a local copy and comes back inert; no test traffic is sent to the production host.

---

## DE-1 | scope: site | NEW

**Rule:** Prefer union types over `enum` in TypeScript; an enum is the one common type construct that ships runtime code.

**Source:** Stefan Baumgartner, "Tidy TypeScript: Prefer union types over enums", 19 November 2020, https://oida.dev/tidy-typescript-avoid-enums/

**Line:** "Enums, like classes, create both a type and a value... emits code in the JavaScript output."

**Check:** no `enum` declaration in the source; the compiled bundle contains no enum IIFE; the type still narrows correctly at the call sites.

---

## DE-2 | scope: site | NEW

**Rule:** Compose components with `children` instead of drilling props; a prop passed through more than two components is a composition problem, not a prop problem.

**Source:** Robin Wieruch, "React Component Composition", 30 January 2019, https://www.robinwieruch.de/react-component-composition/

**Check:** no prop crosses more than two component boundaries; the intermediate component takes `children` rather than a named slot prop.

*Note: the "two boundaries" number is my operationalization of his pattern, not a number he states. Flagging it so the playbook does not put it in his mouth.*

---

## Not carried

- **Benjamin Code, Lior Chamla**: video teaching and CSS craft content; nothing with a check that the three above do not already carry.
- **Maximilian Schwarzmüller**: enormous reach, but the material is course curriculum across many stacks; no independent practice claim to test.
- **Golo Roden**: writes about Node and TypeScript architecture, but the accessible posts are news commentary rather than practice.

## Coverage note

French has one genuinely independent practitioner-writer at this depth, Grafikart, and his most useful recent piece is an incident writeup rather than a guide. German is the opposite case and worth saying plainly: the German-speaking web scene is strong, but its best-known writers (Wieruch, Baumgartner, Schwarzmüller) publish in English, so the German-language layer is thinner than the German scene. Anyone counting German-language sources will overstate what is there.
