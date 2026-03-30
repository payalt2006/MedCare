# Architecture - MedCare

## Overview

MedCare is a responsive, single-page marketing website for a holistic medical care practice. It presents the clinic's approach, introduces specialists, highlights patient-focused services and guides visitors towards booking an appointment.

## Tech stack

- HTML5
- CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (ES6)
- Google Fonts
- Pexels stock media

## How it fits together

- The site is a single static HTML document with no build step or runtime dependencies.
- `style.css` uses BEM-style class names and CSS custom properties for theming.
- `script.js` wraps all logic in an IIFE and splits behaviour into small numbered sections: navbar scroll, mobile menu, scroll reveal and hotspot interactions.
- Reveal animations use `IntersectionObserver` and add `.visible` classes as elements enter the viewport.

## Project layout

```
index.html                  -> page markup and content sections
style.css                   -> layout, theme tokens and responsive rules
script.js                   -> navbar, mobile menu, scroll reveal and hotspots
hero_section_video/         -> background video used in the hero
people/ landscape/ etc.     -> image assets for sections and cards
CONTRIBUTORS.md             -> project contributors
```

## Design notes

- Calm clinical palette with warm accent color for calls to action.
- Large editorial typography paired with generous whitespace.
- Video hero establishes atmosphere while content cards keep information scannable.
- Motion is subtle and respects reduced-motion preferences where supported.
