# Aurilio Rituals — Shopify Theme (OS 2.0)

A premium, mobile-first Shopify theme ported 1:1 from the Aurilio Rituals **design prototype**
(`ui_kits/storefront/` in the design-system project). Light editorial look · Cormorant Garamond +
Inter · muted gold / terracotta on cream · Diwali "festive" mode · gift-finder · video-tutorial
section · personalisation · deep reviews · full cart drawer → Shopify-native checkout.

> This is the **deployable** store. Push it to GitHub → connect to Shopify (see `../DEPLOY.md`).
> Liquid only renders on Shopify — preview with `shopify theme dev`, not a local browser.

---

## File map
```
layout/        theme.liquid, password.liquid
config/        settings_schema.json, settings_data.json
assets/        theme.css (tokens+base), theme.js (interactions), brand images
snippets/      icon, rating-stars, product-card, mega-menu
sections/      header-group.json, footer-group.json
               announcement-bar, header, footer, cart-drawer, search-overlay      (chrome)
               hero, trust-bar, marquee, collection-slider, product-grid           (home)
               how-it-works, gift-finder, ritual-finder                            (engagement)
               reviews, ugc-wall, our-story, impact-strip                          (social/story)
               main-product, main-collection, main-cart                            (commerce)
               popup-ticker, password                                              (extras)
templates/     index.json, product.json, collection.liquid, cart.json, page,
               search, list-collections, blog, article, 404, gift_card, password
locales/       en.default.json
```

## Install (fastest)
1. Push this `shopify-theme/` folder's **contents** to a GitHub repo (see `../DEPLOY.md`).
2. Shopify admin → Online Store → Themes → **Add theme → Connect from GitHub** → pick repo + `main`.
3. **Customize** → the homepage is pre-assembled (`templates/index.json`); set images per section.
4. Preview → **Publish**.

## Required setup to make features live (metafields & data)
The product card / PDP read these (all optional — they fall back gracefully):

| Metafield (namespace.key) | Type | Drives |
|---|---|---|
| `custom.tutorial_lessons` | integer | "N video lessons" pill + PDP tutorial badge |
| `custom.includes` | rich text (list) | PDP "Your kit includes" |
| `custom.includes_title` | text | heading for the above |
| `custom.personalise_label` | text | shows the personalisation module (e.g. "Add a name") |
| `custom.personalise_placeholder` | text | input placeholder |
| `custom.personalise_second` | boolean | adds a second name field |
| `custom.occasions` | text (csv) | Gift-finder occasion matching (e.g. "birthday,diwali") |
| `reviews.rating` / `reviews.rating_count` | (Shopify Product Reviews) | stars + counts |

**Badges** read from product **tags**: `Bestseller`, `New`. Sale badge is automatic when
*Compare-at price* > price. **Low stock** shows when inventory ≤ 5 (tracked variants).

**Categories / pills**: the home grid filters by product **tags** matching the pill labels
(Starter Kits, Gift Sets, Sacred Art, Heritage, Wall Art, Sale).

## Checkout
Stops at "Proceed to Checkout" → Shopify-native checkout + **Razorpay** app. Gift-wrap &
personalisation ride along as **line-item properties**. See `CHECKOUT-MAPPING.md`.

## Reviews app
The `reviews` section ships with editable sample reviews. For live, customer-submitted reviews +
photos, install **Judge.me** (or Shopify Product Reviews) and swap the section blocks for its app block.

## What still needs a developer / VS Code + Claude Code
- Real AJAX cart polish & variant→price live update edge cases
- Wishlist persistence (currently UI only — wire to localStorage or a wishlist app)
- Predictive search results inside the overlay (uses Shopify's `/search/suggest`)
- Metafield definitions creation + bulk product data (map from `products.csv`)

Source prototype & deeper components: the design-system project's `ui_kits/storefront/`, and the
GitHub repo https://github.com/Manibhushan2024/Aurilio_rituals.
