# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development

This is a static single-file site — no build step, no package manager, no test suite. Open `index.html` directly in a browser to preview changes.

## Architecture

Two files: `index.html` (structure) and `style.css` (all styling). No build step, no preprocessor, no framework.

**CSS design tokens** — All brand values live as CSS custom properties in `:root` inside `style.css`. Key tokens: `--clr-primary` (#154212 dark forest green), `--clr-green` (#006e1c vibrant green), `--ff-display` (Montserrat), `--ff-body` (Inter), `--container` (1280px), `--section-y` (96px vertical section padding), `--gap` (24px grid gap).

**Fonts & icons** — Google Fonts CDN: Montserrat (800, 700, 600) for headings, Inter (700, 500, 400) for body. Material Symbols Outlined for icons — icon name goes as the text content of `<span class="material-symbols-outlined">icon_name</span>`. Social icons (Facebook, Instagram) use inline SVG since Material Symbols doesn't include brand logos.

**Component naming** — BEM-style class names. Each section has a block (`.service-card`, `.why-card`, `.testimonial-card`) with element suffixes (`__img`, `__body`, `__icon`). Shared utilities: `.btn`, `.btn--green`, `.btn--ghost`, `.btn--lg`, `.btn--full`; `.eyebrow` / `.eyebrow--line` for section labels; `.section-heading` for all major headings.

**Page layout** — Linear sections with anchor IDs for nav: `#home` → `#services` → `#about` → `#why-us` → `#areas` → `#testimonials` → `#contact`. Nav links use these anchors. All images are external (`lh3.googleusercontent.com`).

**No JavaScript** — No JS logic. Form submit, "Learn More" buttons, and nav CTA are not wired to a backend.

## Placeholder content to replace

- Phone number: `(000) 000-0000` / `href="tel:0000000000"`
- Email: `hello@porterlawnservices.com`
- Address: `Main Street Office, DFW Area`
- Social links: footer icon anchors point to `#`
- Nav anchor links all point to `#`
