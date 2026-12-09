# KRIVETY — design + interaction notes

The locked reference for the Home mockup and, later, the production build.
Everything here is derived from the approved catalogue data and the originally
chosen references (Hadox, Hatch, Shopify Motion, Two Good).

## Visual system — locked

| Token | Value |
|---|---|
| Chalk / page base | `#F4F1EA` |
| Porcelain / alternate band | `#FBFAF7` |
| Tile / product plinth | `#F1EDE4` |
| Ink | `#0B1A26` |
| Brand blue | `#004D90` |
| Sky micro-accent | `#009EE3` |
| Hairline | `rgba(11,26,38,.15)` |
| Headline face | Instrument Serif |
| UI face | Manrope |
| Wrap | 1280 px + `clamp(18px, 4vw, 56px)` gutters |

Rules: 1 px hairlines, generous whitespace, serif headlines at tight leading,
small-caps labels, products on a plain tile with a hairline plinth. No shadows
except the floating Collections cards; no gradients except the finish swatches.

## Motion ownership (production)

- **GSAP + ScrollTrigger** — scroll-linked sequences and timelines.
- **Motion (`motion/react`)** — hover, press, layout and presence.
- **Lenis** — smooth scrolling only; it does not own animation.

The static mockup emulates the same behaviour with CSS transitions and
`requestAnimationFrame`.

## Hero — three-slide concept

Three full-bleed catalogue still lifes inside `.hero-slider`:

| Slide | Image | Eyebrow | Headline | Caption |
|---|---|---|---|---|
| 01 | `hero-urban.jpg` | 304 stainless steel · Rajkot | Everyday, *elevated.* | Urban 304 · five-piece set |
| 02 | `hero-essence.jpg` | Essence 304 series | Ten pieces, *one series.* | Essence 304 · five-piece set |
| 03 | `hero-elite.jpg` | Elite series | Five finishes, *one house.* | Elite · five-piece set |

Behaviour:

- Headline is split into two masked lines; each line rises into place with an
  **80 ms stagger** when its slide becomes active.
- Images cross-fade over **0.7 s**.
- Dot controls `01 02 03` sit under the image; the active dot is blue.
- Auto-advance every **7 s**. It pauses on hover and while focus is inside the
  hero, and is disabled under `prefers-reduced-motion`.
- Arrow keys move between slides when a dot has focus.
- Only one `<h1>` exists; inactive headline groups are `aria-hidden`.

Copy is catalogue-factual. No finish, material or performance claim is added.

## The Line — scroll story

`#story` sits between the category index and Selected Pieces.

- Left column: sticky `THE LINE` label, headline, one sentence of context.
- Right column: a 1 px blue rail whose fill follows scroll progress through the
  section, using the same `requestAnimationFrame` discipline as the top progress
  hairline.
- Three stops: `01 Choose a series`, `02 Pick a finish`, `03 Ask for the set`.
- Stops reveal with the shared `IntersectionObserver` as they enter view.
- Mobile: one column, rail on the left, no sticky label.
- Reduced motion: rail fully drawn and all stops visible with no transitions.

The production version may pin the section with GSAP ScrollTrigger, but the
reading order and copy stay the same.

## Series strip

Below the six category rows: `Or browse by series` plus twelve chips — Urban,
Luxe, Essence, Nova, Elite, Matrix, Flux, Imperia, Aura, Lyra, Nexo, Vertex.
Chips wrap on desktop and scroll horizontally with snap on mobile. They link to
the series block on `collections.html`.

## Hover + reveal rules

- Links: 1 px underline grows from the left; arrows move 3 px up-right.
- Category rows: blue rule sweeps in, name shifts 7 px, arrow lifts.
- Product cards: image scales to `1.045`, plinth line turns blue, title turns blue.
- Swatches: scale to `1.055`.
- Reveals: 20 px rise + fade over 0.9 s, staggered with `--d`.
- `prefers-reduced-motion`: all reveals are immediately visible, the top
  progress line still reflects scroll, and no element scales or slides.

## Review decisions — recorded as built

No changes requested, so the mockup stands as built:

1. Hero headline — `Everyday, elevated.` on slide 01.
2. Finish swatches — the five CSS gradients are the reference.
3. Hardware band — stays on Home; it is the "second line" section.
4. Stats row — stays (12 series / 05 finishes / 180+ models / 304 steel).
5. Mobile product tiles — square (`aspect-ratio: 1 / 1`).

Any of these can be changed in one focused edit later.

## Content rule

Never invent product names, codes, specs, certifications, prices, finishes or
contact details. Use only the catalogue, the handle brochure and the confirmed
company details. Prices are MRP in INR and are always shown when known.
