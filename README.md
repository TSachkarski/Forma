# Forma — Curated Living Objects

A luxury e-commerce website for a fictional furniture and homeware brand, built as a UX/UI portfolio project. Forma sells curated objects from small European studios, and the site is designed to translate the feel of a physical showroom into a considered digital experience.

---

## Project Overview

| | |
|---|---|
| **Type** | Portfolio project — UX/UI Design & Front-end |
| **Stack** | HTML · CSS · Vanilla JavaScript |
| **Pages** | Homepage · Collection · Product · Journal · Checkout |
| **Status** | Complete — single-file, no dependencies |

---

## Features

### Design
- Custom design system with a 6-tone natural material palette (Obsidian, Linen, Parchment, Sand, Slate, Charcoal)
- Editorial typography pairing: Cormorant Garamond (display) + DM Sans (body)
- Consistent spacing scale, component library, and design principles documented separately in the case study

### Interactions
- **Custom cursor** — dot + trailing ring, adapts colour on dark backgrounds
- **Page transitions** — full-screen curtain wipe between every page
- **Scroll reveal animations** — IntersectionObserver fade-ups with staggered delays
- **Ken Burns hero** — slow zoom-pan on the homepage hero image
- **Marquee announcement bar** — scrolling ticker
- **Slide-out cart drawer** — opens over the current page without navigation
- **Checkout modal** — delivery form with field validation and confirmation
- **Working filter system** — collection chips filter the product grid and update the count live
- **Product gallery** — thumbnail strip + arrow navigation with fade transition
- **Animated accordion** — smooth max-height transition on product detail sections
- **Toast notifications** — lightweight feedback for cart additions, newsletter, and form submission
- **Cart bump animation** — count badge bounces on item add

### Accessibility
- Keyboard navigation on all interactive elements
- ARIA labels, roles, and `aria-expanded` / `aria-pressed` / `aria-live` throughout
- Visible focus rings styled to match the brand palette
- Screen-reader-only labels for icon buttons and form inputs
- Semantic HTML structure with `nav`, `aside`, `footer`, `role="dialog"` on modals

### Responsive
Three breakpoints with layout-specific decisions at each:

| Breakpoint | Changes |
|---|---|
| Desktop `>900px` | Split hero, 3-col grid, sticky product gallery, full footer |
| Tablet `≤900px` | Stacked hero, hamburger nav, 2-col grid, non-sticky gallery |
| Mobile `≤600px` | Single-col grid, full-width cart drawer, stacked forms, compact footer |

---

## Pages

### Homepage
Split-screen hero with Ken Burns image and brand statement. Featured product grid (3 items), brand story two-column section, materials philosophy strip, newsletter capture, and full footer.

### Collection
Filter bar (category + material) that live-filters the product grid. Editorial break mid-grid. Product cards with image zoom and quick-add hover overlay. Load more button.

### Product
Sticky image gallery with thumbnail strip and arrow navigation. Variant swatches for upholstery and frame finish. Quantity control and add-to-cart flow that opens the slide-out cart drawer. Animated accordion for description, dimensions, materials, and sustainability. Related products grid.

### Journal
Editorial landing page with a featured article hero, a 6-article grid (categorised by Makers / Materials / Process), and a newsletter strip. Designed as a brand content hub.

### Checkout
Modal-based checkout flow triggered from the cart drawer. Includes a 3-step progress indicator, live order summary, and a delivery form with client-side validation.

---

## File Structure

The entire project is a single self-contained HTML file with no external dependencies beyond Google Fonts.

```
forma-improved.html   — complete site (HTML + CSS + JS)
forma-case-study.docx — UX/UI design case study document
README.md             — this file
```

---

## Running the Project

No build step, no package manager, no server required. Open the file directly in any modern browser:

```bash
open forma-improved.html
```

Or drag the file into a browser window.

---

## Photography

All photography sourced from [Unsplash](https://unsplash.com) under the Unsplash License. Images are loaded directly via URL and lazy-loaded for performance. No images are bundled in the file.

---

## Design Decisions

A full writeup of the design process — research, design system rationale, page-by-page decisions, responsive strategy, and reflections — is available in `forma-case-study.docx`.

Key principles that guided every decision:

- **Restraint first.** Every element must earn its place. When in doubt, remove rather than add.
- **Whitespace is the message.** Generous spacing signals quality before a single product is seen.
- **Motion has weight.** All transitions use a dramatic cubic-bezier that mimics the deliberateness of physical objects.
- **The brand speaks before the product.** Copy and narrative precede the catalogue — the customer buys the worldview first.

---

## Brand

Forma is a fictional brand created for this portfolio project. All product names, maker profiles, prices, and editorial content are invented. Any resemblance to real brands is coincidental.

---

*Portfolio project — [Your Name] · [Year]*
