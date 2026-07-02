# PRD — ROSÉE Shopify Theme

**Status:** v1.0 · **Owner:** @a7mdg4do · **Last updated:** 2026-07-02

---

## 1. Problem & Opportunity

Independent cosmetics and beauty brands on Shopify face a gap between free themes (generic, not beauty-oriented) and premium themes ($300+, bloated with features they don't need). Brands in the "clean luxury" segment — inspired by editorial boutiques like Nourr Collection — need a theme that communicates elegance, ingredient transparency, and ritual, out of the box.

**Opportunity:** A lightweight, single-purpose Shopify Online Store 2.0 theme purpose-built for cosmetics/beauty brands with a pink, editorial visual identity, achieving a boutique look with zero apps and near-perfect performance scores.

## 2. Goals & Non-Goals

### Goals
- G1. Deliver a complete, installable OS 2.0 theme (layout, sections, templates, snippets, config, locales).
- G2. Editorial "clean luxury" aesthetic: serif display type, blush-to-raspberry pink palette, generous whitespace, subtle motion.
- G3. Working AJAX cart drawer (add, update, remove, free-shipping progress) with a no-JS fallback cart page.
- G4. Fully merchant-configurable via the Shopify theme editor — colors, menus, hero, sections, and blocks with sensible presets.
- G5. Performance: no JS frameworks, no jQuery, one CSS file, one JS file (<15 KB), system-safe font loading.
- G6. Accessibility: semantic landmarks, skip link, ARIA labels, keyboard-dismissable drawer, reduced-motion support.

### Non-Goals (v1)
- Multi-currency/market selectors, mega-menu, product filtering/faceting.
- Subscriptions, bundles, or app integrations.
- Additional locales beyond `en` (structure supports adding them).

## 3. Target Users

| Persona | Needs |
|---|---|
| **Indie beauty founder** | Launch a boutique-looking store without a designer or apps. |
| **Freelance Shopify dev** | A clean, conventional codebase to customize per client. |
| **Marketing lead** | Edit all copy/imagery in the theme editor without touching code. |

## 4. User Stories & Acceptance Criteria

### 4.1 Home page
- *As a shopper*, I see a hero, trust marquee, collection grid, featured products, brand story, testimonials, and newsletter.
- **AC:** All seven sections render from `templates/index.json`; each is reorderable/removable in the editor; hero supports image or animated-orb fallback.

### 4.2 Product discovery
- *As a shopper*, I can browse collections in a paginated grid and search products.
- **AC:** Collection template paginates (configurable 4–24 per page); product cards show sale/new badges, compare-at pricing, and a quick-add button; sold-out products show a disabled state.

### 4.3 Product page
- *As a shopper*, I can pick a variant (e.g. shade), adjust quantity, and add to bag without a page reload.
- **AC:** Variant radios update price/availability/hidden variant ID; gallery thumbnails swap the main image; accordions (description, ingredients, how-to-use, shipping) are merchant-editable blocks; related products render from Shopify recommendations.

### 4.4 Cart
- *As a shopper*, I can open a slide-out bag from any page, change quantities, remove lines, and see a free-shipping progress bar.
- **AC:** Drawer uses `/cart.js`, `/cart/add.js`, `/cart/change.js`; badge count updates live; threshold configurable in theme settings; `/cart` page works with JavaScript disabled; Escape key and overlay click close the drawer.

### 4.5 Merchant configuration
- **AC:** Theme settings expose brand colors (5 tokens), logo, favicon, and free-shipping threshold; all storefront strings live in `locales/en.default.json`.

## 5. Functional Scope

| Area | Included |
|---|---|
| Templates | index, product, collection, list-collections, cart, page, search, 404 |
| Section groups | header (announcement + header), footer |
| Home sections | hero, marquee, collection-list, featured-products, brand-story, testimonials, newsletter |
| Snippets | product-card, price, cart-drawer |
| Assets | base.css, theme.js (vanilla, dependency-free) |

## 6. Design Principles

1. **Pink is the brand.** Five-token palette from `#fff7f9` (blush) to `#8e2f56` (deep rose); all mapped to editor settings.
2. **Editorial typography.** Cormorant Garamond for display, Jost for UI.
3. **Motion with restraint.** Scroll reveals, floating petals, marquee — all disabled under `prefers-reduced-motion`.
4. **Graceful placeholders.** Every section renders beautifully with zero store data (CSS-drawn bottles, gradient cards) so the theme demos well on a fresh store.

## 7. Success Metrics

- Lighthouse (mobile, home): Performance ≥ 90, Accessibility ≥ 95.
- Theme Check: 0 errors.
- Time-to-first-sale setup for a new merchant: < 30 minutes using editor only.
- Zero required third-party apps for core storefront features.

## 8. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Google Fonts adds render latency | `preconnect` + `display=swap`; can be swapped to Shopify font_picker in v1.1 |
| AJAX cart fails (network/JS off) | Full server-rendered `/cart` page fallback |
| Merchant stores lack imagery | CSS placeholder art in every image slot |

## 9. Future Roadmap (v1.1+)

- Shopify `font_picker` settings; predictive search overlay; product filtering; lookbook/gallery section; Instagram feed section; additional locales (FR, AR with RTL); color scheme presets ("Rose", "Noir", "Ivory").
