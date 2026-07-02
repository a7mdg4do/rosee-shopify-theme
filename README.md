# 🌸 ROSÉE — Shopify Theme

A clean-luxury **cosmetics & beauty Shopify theme** with an editorial pink identity. Built on **Online Store 2.0** (JSON templates, section groups, app-block-ready), dependency-free, and fully configurable from the theme editor.

**Live static concept demo:** https://rosee-cosmetics-b4812159-b0ca8cb5.sites.vm0.io

---

## ✨ Features

- **Editorial pink design system** — 5-token palette (blush → deep rose), Cormorant Garamond + Jost, subtle motion with `prefers-reduced-motion` support.
- **AJAX cart drawer** — add / update / remove via the Shopify Cart API, live badge, free-shipping progress bar (threshold set in theme settings), with a full no-JS `/cart` fallback page.
- **Product page** — variant swatches with live price/availability, gallery with thumbnails, quantity stepper, editable accordions (ingredients, how-to-use, shipping), Shopify-powered related products.
- **7 home sections** — hero (image or animated orb), trust marquee, collection grid, featured products, brand story with stats, testimonials, newsletter — all with editor presets and blocks.
- **Graceful placeholders** — every section looks finished on an empty development store (CSS-drawn bottles and gradient art).
- **Performance-first** — no frameworks, no jQuery; one CSS file and one small vanilla JS file.
- **Accessible** — semantic landmarks, skip link, ARIA labels, keyboard-dismissable drawer.

## 📁 Structure

```
rosee-theme/
├── assets/            # base.css, theme.js
├── config/            # settings_schema.json, settings_data.json
├── layout/            # theme.liquid
├── locales/           # en.default.json
├── sections/          # header/footer groups + 15 sections
├── snippets/          # product-card, price, cart-drawer
├── templates/         # index, product, collection, cart, page, search, 404, list-collections (JSON)
└── docs/              # PRD.md
```

## 🚀 Getting Started

### Prerequisites
- A Shopify store (a free [development store](https://shopify.dev/docs/api/development-stores) works)
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) ≥ 3.x

### Local development

```bash
git clone https://github.com/a7mdg4do/rosee-shopify-theme.git
cd rosee-shopify-theme
shopify theme dev --store your-store.myshopify.com
```

### Deploy to your store

```bash
# Push as a new unpublished theme
shopify theme push --unpublished --theme "ROSÉE"

# Or publish directly
shopify theme push --publish
```

Alternatively, zip the repo and upload it via **Online Store → Themes → Add theme → Upload zip file**.

### Lint

```bash
shopify theme check
```

## ⚙️ Configuration

Everything is configured in the theme editor (**Customize**):

| Setting | Location | Default |
|---|---|---|
| Brand colors (5 tokens) | Theme settings → Colors | Pink palette |
| Logo & favicon | Theme settings → Branding | Text logo (shop name) |
| Free-shipping threshold | Theme settings → Cart | 60 |
| Menus | Header / Footer sections | `main-menu`, `footer` |
| Home sections | Index template | 7 preset sections |

**Product badges:** tag a product `new` to show the "New" badge; sale badges appear automatically from compare-at pricing.

## 📖 Docs

- [Product Requirements Document](docs/PRD.md)

## 📄 License

MIT — free to use for client and commercial projects. Attribution appreciated.

---

*ROSÉE is a concept theme inspired by the editorial style of clean-beauty boutiques, reinterpreted in an original pink design system.*
