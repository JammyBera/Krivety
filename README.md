# KRIVETY

**FOR LUXURY HOME**

Product catalogue and company website for KRIVETY, a bath accessories and home hardware brand based in Rajkot, India.

> **Status:** design stage. There is no production app yet. The Home and Collections design mockups are being developed on the `Jammy` branch.

---

## At a glance

| | |
|---|---|
| Brand | KRIVETY |
| Tagline | FOR LUXURY HOME |
| Company | Shree Hari Enterprise |
| Location | Rajkot 360022, Gujarat, India |
| Phone | +91 80001 45004 |
| Site type | Catalogue and company website |
| Audiences | End customers, wholesalers, retailers |
| Transactions | None — no cart, checkout, accounts or payments |
| Language | English |
| Currency | INR (MRP) |

## What the site does

Visitors can:

- browse products by category and series
- view product details, finishes and prices
- contact KRIVETY by phone or through the website

Prices are shown openly. The site does not use “price on request” for products that have a price.

## Product range

Roughly **180–190 models** and **~250 SKUs** across six categories:

| Category | What it includes |
|---|---|
| Bath Sets | One five-piece set for each of the 12 bath series |
| Bath Accessories | Soap dishes, dispensers, tumbler holders, towel bars, robe hooks, napkin rings and more |
| Shelves | Plate, Light, Classic and Titan shelves, in multiple sizes |
| Floor Drains | 11 designs, 5×5 and 6×6 |
| Door & Cabinet Hardware | 56 cabinet and door handles — names, SKUs and prices pending |
| Kitchen | Stainless steel chopping boards |

**12 bath series:** Urban, Luxe, Essence, Nova, Elite, Matrix, Flux, Imperia, Aura, Lyra, Nexo, Vertex.

**5 finishes:** SS, Antique, Z Black, PVD Gold, PVD RG.

**Material:** 304 stainless steel for the bath line.

Series are collections and filters, not top-level categories. The 12 “5 Pcs SET” entries are bundles, not separate individual products.

## Design direction

The visual direction is under review, based on the Home mockup:

- Chalk/cream base, ink graphite text, stone hairlines
- Brand blue `#004D90`; sky `#009EE3` as a micro-accent
- Instrument Serif for headlines, Manrope for UI
- “The Line” as the signature detail — hairlines that draw, product plinths and divider rules

## Current status

| Stage | State |
|---|---|
| Product data and taxonomy | Explored; six-category split approved |
| Home page design mockup | Design-lock pass applied; awaiting approval |
| Collections page mockup | Built; six stacked category cards |
| Interaction notes | `mockups/DESIGN-NOTES.md` |
| Production app | Not started |
| Product data | Partial; hardware details and some contact details pending |
| SEO | Planned; not implemented |

The mockup is a static design artifact:

```text
mockups/
├─ index.html          # Home — three-slide hero, The Line story, series strip
├─ collections.html    # Collections — six full-size stacked category cards
├─ DESIGN-NOTES.md     # locked tokens, motion and interaction spec
├─ assets/
│  ├─ site.css         # shared design tokens and components
│  └─ logo, hero, hardware and product crops
└─ previews/           # 1440 / 768 / 360 full-page screenshots
```

The Home hero cycles three catalogue still lifes with line-by-line text reveals; the Collections page uses sticky, full-size rectangles, each pinning while the previous cards scale down. No build step is needed. Open `mockups/index.html` or `mockups/collections.html` in any browser, or view the preview images.

## Planned stack

Not installed yet. Intended for the production build:

- Vite + React 19 + TypeScript
- React Router 7 with pre-rendered routes
- Tailwind CSS v4 + Radix UI
- GSAP 3.13 (ScrollTrigger, Flip, CustomEase) for scroll and timelines
- Motion (`motion/react`) for hover, layout and presence
- Lenis as the only smooth scroller
- JSON + Zod product data; MiniSearch/cmdk for search
- Vitest, Playwright and Lighthouse CI

**Motion ownership:** GSAP for scroll, Motion for interaction, Lenis for smooth scroll.

## Repository notes

- `main` — project README and future production code
- `mockup` — original static Home page design mockup
- `Jammy` — working branch for the Home and Collections mockups
- Large source catalogues and image packs stay local and are excluded via `.gitignore`
- The catalogue and image pack are the source of truth for product data
- No product claims, specs, certifications, prices or contact details should be invented

## Contact

**Shree Hari Enterprise**  
Rajkot 360022, Gujarat, India  
+91 80001 45004  
[krivetyhardware.com](https://www.krivetyhardware.com)

Email and WhatsApp are still to be confirmed.

---

Repository: [github.com/JammyBera/Krivety](https://github.com/JammyBera/Krivety)  
Mockup branch: [github.com/JammyBera/Krivety/tree/mockup](https://github.com/JammyBera/Krivety/tree/mockup)
