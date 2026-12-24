# Status lines to carry into the playbook source

Added to the repository on 24 Dec 2026 as a verification section at the end of each rule skill. Reproduced here so the playbook lane can carry them into the source, where they belong, rather than lose them when a tarball next overwrites the file. The artifact they cite is verification/four-checks-2026-12-24.md.

## skills/rule-5-5-images/SKILL.md


---

## Verification status: not applicable on this site (24 Dec 2026)

Measured on the five documents that carry the site: 0 `<img>` elements, 0 CSS background images (element, `::before`, `::after`, `list-style`), 0 `<canvas>`, `<video>`, `<iframe>` or `<picture>`, and 0 image requests. The largest contentful paint on every one of them is a paragraph of text.

So the check in this file has no subject here. That is not a pass and must not be recorded as one: a rule about the largest image's format and its `loading` attribute only means something on a page with a hero image, and this site has none. Two image files exist on the origin and no page renders either: `/og.png`, referenced only from `og:image`, and `/favicon.svg`, which is browser chrome.

One correction to the page list, because this rule is measured per page: the four pages in the brief are three documents. `/` is a 2,408-byte redirect shim that sets `location.replace` and never paints, and the apps listing **is** `/en/`. The measured set is `/` (shim), `/en/`, `/ar/`, `/en/about/`, `/ar/about/`.

Artifact: `verification/four-checks-2026-12-24.md`, section 1.
## skills/rule-2-5-strings-as-payloads/SKILL.md


---

## Verification status: proven, with bounds that travel with the numbers (24 Dec 2026)

The payload test ran against a local mirror of 644 URLs with the live CSP reproduced, never against the live site. 260 pages carry fields, 626 writable fields, 3,756 injections. Result: 0 scripts executed, 0 network requests, 0 injected elements, 0 form elements created.

The bounds are part of the result. A report that quotes the zeros without them is lying by omission:

- Fields that only appear after an in-app action were not enumerated.
- `/en/audio/` never built its UI on the mirror, so it is reported **blocked**, not clean.

Artifact: `verification/four-checks-2026-12-24.md`, section 3.
## skills/rule-14-5-markup-semantics/SKILL.md


---

## Verification status: proven as a runnable check, and the site fails two of the five (24 Dec 2026)

The four measured pages pass all five queries. Site-wide, two fail, and the failures are named here because they are the rule working rather than the rule failing:

- 16 fields with no accessible name, across cyberchef, mdnotes, pdftotext and runningpace, in both languages.
- 2 images without an `alt` attribute.

The measured set is three documents rather than four pages: `/` is a 2,408-byte redirect shim that never paints, and the apps listing **is** `/en/`. A gate scoring the raw `/` document sees 0 `h1` because of the shim, which is a trap rather than a finding.

Artifact: `verification/four-checks-2026-12-24.md`, section 2.
## skills/rule-5-10-dom-budget/SKILL.md


---

## Verification status: proven, and it reproduces (24 Dec 2026)

Re-run on 24 Dec 2026, on a phone viewport after `load`: 5,865 elements and depth 13 on both about pages, a 625-child parent on each, 1,565 on the homepage, identical on a second run.

Two definitions travel with those numbers or they will be quoted wrongly:

- **Element count, not node count.** 5,865 counts elements; the same pages carry 12,321 DOM nodes once text nodes are counted, a 2.1x gap. A lane reporting against this rule says which of the two it counted.
- **The 625-child parent is `div#shell-sheet`, the app menu every page carries.** It is a property of the shell, not of the about page, so removing the about page's table does not move it.

The measured set is three documents rather than four pages: `/` is a 2,408-byte redirect shim that never paints, and the apps listing **is** `/en/`.

Artifact: `verification/four-checks-2026-12-24.md`, section 4.
