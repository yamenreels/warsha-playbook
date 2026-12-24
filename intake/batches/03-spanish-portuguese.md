# Playbook extraction - Spanish and Portuguese batch (1/1)

Creators surveyed: Spanish - Miguel Ángel Durán (midu), Carlos Azaustre, Fernando Herrera, Fazt. Portuguese - Willian Justen, Diego Fernandes (Rocketseat), Filipe Deschamps, André Rafael (Origamid).

Items carried: 4 (3 Spanish, 1 Portuguese). All new.

---

## ES-1 | scope: site | NEW

**Rule:** A page is not fast because Lighthouse says so; the verdict is field data from real users at p75.

**Source:** Miguel Ángel Durán (midu), "Métricas de Web Performance", 6 November 2021, https://midu.dev/metricas-web-performance/

**Line:** distinguishes "datos de laboratorio" (Lighthouse on a simulated machine) from "datos de campo" (real users, Performance Timings API), and says the field data is what tells you how the page actually behaves.

**Check:** the performance record quotes field p75 numbers (CrUX or own RUM), not only a lab score; a lab-only claim fails the gate.

---

## ES-2 | scope: site | NEW (cross-check with 5.5, which already bans lazy on the LCP image)

**Rule:** Lazy-load with the native `loading` attribute on `img` and `iframe`; do not ship a JavaScript library for it.

**Source:** midu, "Lazy Loading de imágenes en HTML sin escribir JavaScript", 25 July 2021, https://midu.dev/lazy-loading-imagenes-html/

**Line:** "puedes hacer un lazy load nativo de tus imágenes e iframes gracias al nuevo atributo `loading` de HTML... sin necesidad de cargar bibliotecas externas"

**Check:** `loading="lazy"` present on below-the-fold images and iframes; no lazy-load library in the bundle; the LCP image is `eager`, per 5.5.

---

## ES-3 | scope: site | NEW

**Rule:** Mobile-first means the base stylesheet is the small screen and every breakpoint adds; a `max-width` media query means the design was written desktop-first and adapted down.

**Source:** Carlos Azaustre, "¿Es tu web realmente Mobile First?", https://carlosazaustre.es/blog/es-tu-web-realmente-mobile-first (undated, read 2026-12-24)

**Line:** "Progressive Enhancement se basa en comenzar por un diseño adaptado a smartphones y poco a poco lo vamos adaptando... Esta técnica se conoce también como Mobile First."

**Check:** the stylesheet has no `max-width` media queries; base rules style the smallest viewport and `min-width` queries add from there.

---

## PT-1 | scope: site | NEW (a real number for a budget we did not have)

**Rule:** Keep the DOM under about 1,500 nodes, depth at most 32 and no parent with more than 60 children; a long list is paginated, not printed whole.

**Source:** Willian Justen, "Performance Web: Evite escrever HTML demais", 29 May 2018, https://willianjusten.com.br/performance-web-evite-escrever-html-demais

**Line:** "Tenha menos que 1500 nós no total / Tenha no máximo uma profundidade de 32 nós no documento / Evite que o elemento pai tenha mais que 60 filhos"

**Evidence he gives:** his own home page shipped 2,824 nodes; after paginating to 21 posts per page the node count dropped and he measured FCP -310 ms (about 22%), Speed Index -1060 ms (about 49%), Estimated Input Latency -33 ms (about 39%).

**Check:** DevTools node count under 1,500 on the heaviest template; no parent over 60 children; Lighthouse "excessive DOM size" clear.

---

## Not carried

- **Fernando Herrera, Fazt, Filipe Deschamps, André Rafael (Origamid), Diego Fernandes (Rocketseat)**: large and respected, but the material is course and video teaching. Rocketseat's React performance article returned no crawlable content, so nothing could be verified from it. No rule with a check came out of them that the four above do not already carry.
- Spanish and Portuguese accessibility writing was checked and mostly restates WCAG rather than adding a practice.

## Coverage note

Spanish and Portuguese are the two strongest non-English scenes here: both have practitioners who write in their own language about their own measurements, not translations. Spanish is deeper on performance metrics, Portuguese on the DOM and on React. Both also have a very large course-teaching layer (Herrera, Fazt, Origamid, Rocketseat) that is easy to mistake for a practitioner layer - it is not, and I did not carry rules from it.
