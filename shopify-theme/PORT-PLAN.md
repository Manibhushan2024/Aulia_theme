# Aurilio Rituals — Prototype → Shopify Liquid Port Plan

Goal: rebuild the React prototype (`ui_kits/storefront/`) as a real, deployable Shopify OS 2.0 theme
in `shopify-theme/`, then push to GitHub → Shopify (see `DEPLOY.md`).

How we work: **one batch per round**, each batch = real Liquid files + a preview render here +
verification before moving on. Visual fidelity is built here; live data/checkout wiring is finished
later in VS Code / Claude Code with `shopify theme dev`.

Legend: ⬜ not started · 🔧 in progress · ✅ done

---

## PHASE 0 — Theme skeleton (foundation)
**Batch 0** ⬜
- `layout/theme.liquid` (head, fonts, global CSS/JS includes, header/footer render, `{{ content_for_layout }}`)
- `config/settings_schema.json` (theme settings: colours, fonts, announcement) + `settings_data.json`
- `assets/theme.css` — port `colors_and_type.css` + shared kit CSS tokens
- `assets/theme.js` — small vanilla JS for interactions (slideshow, drawer, tabs)
- `snippets/icon.liquid` — the icon set as inline SVG snippets
- `templates/index.json` — empty homepage that section blocks plug into
*Deliverable: a theme that loads, with header + footer, ready for sections.*

---

## PHASE 1 — Chrome (header + footer)
**Batch 1** ⬜
- `sections/header.liquid` — logo, nav, search trigger, wishlist, cart, festive toggle, **mega-menu** (schema-driven links)
- `sections/footer.liquid` — columns, newsletter, socials, payment badges
- `sections/announcement-bar.liquid` — offer/promo strip
*Verify: header sticky + mega-menu open; footer renders.*

---

## PHASE 2 — Home hero + trust + marquee
**Batch 2** ⬜
- `sections/hero.liquid` — light slideshow hero (auto-rotate, floating cards, CTAs) — schema for slides/headline
- `sections/trust-bar.liquid` — 4 icon trust items
- `sections/marquee.liquid` — scrolling ticker
*Verify: hero slideshow animates; trust + marquee render.*

---

## PHASE 3 — Product card + grid + collections
**Batch 3** ⬜
- `snippets/product-card.liquid` — image + **hover 2nd image**, badges, **tutorial pill**, wishlist ♡, **thread swatches**, price, quick-add
- `sections/product-grid.liquid` — sticky **category pills** filter + responsive grid (Shopify collection-driven)
- `sections/collection-slider.liquid` — "Shop by Mood" horizontal cards
*Verify: grid pulls products; hover-swap + swatches work; pills filter.*

---

## PHASE 4 — Engagement & gifting sections
**Batch 4** ⬜
- `sections/how-it-works.liquid` — video-tutorial promise + 4-step journey + trust row
- `sections/gift-finder.liquid` — occasion chips + budget slider → matched products (JS)
- `sections/ritual-finder.liquid` — "Know Your Type" interactive matcher
*Verify: gift finder filters; ritual finder matches.*

---

## PHASE 5 — Social proof & story
**Batch 5** ⬜
- `sections/reviews.liquid` — rating summary + photo review cards (static, or Judge.me hook noted)
- `sections/ugc-wall.liquid` — #StitchedWithAurilio grid
- `sections/our-story.liquid` + `sections/impact-strip.liquid` — artisan narrative + impact stats
*Verify: all render light/on-brand.*

---

## PHASE 6 — Product page (PDP)
**Batch 6** ⬜
- `sections/main-product.liquid` — gallery + thumbnails, price, variants (real Shopify variants),
  **gift-wrap** (line-item property), **personalisation** (line-item properties + live preview),
  **tutorial badge**, kit-includes, **accordion**, quantity + add-to-cart (real form),
  **sticky add bar**, **bundle**, **recently-viewed**
- `templates/product.json`
*Verify: variant/price changes; add-to-cart posts to `/cart/add`; properties attach.*

---

## PHASE 7 — Cart & checkout
**Batch 7** ⬜
- `sections/cart-drawer.liquid` / `snippets/cart-drawer.liquid` — line items, qty, **free-wrap progress**, gift message
- `templates/cart.json` + `sections/main-cart.liquid` — full cart page
- Checkout: **use Shopify's native checkout** (the 4-step OTP/Razorpay prototype maps to Shopify
  Checkout + Razorpay app — documented, not hand-built, since Shopify owns checkout)
*Verify: add → drawer updates via AJAX cart; proceed to Shopify checkout.*

---

## PHASE 8 — Extras, polish, festive mode
**Batch 8** ⬜
- `sections/newsletter-popup.liquid` (or app) · live "just gifted" ticker · search overlay
- Festive (Diwali) mode as a theme setting toggle
- Loading states, transitions, a11y pass
*Verify: toggles + overlays work.*

---

## PHASE 9 — Data, deploy, handoff
**Batch 9** ⬜
- Wire `templates/index.json` to assemble all sections in order
- Map `products.csv` / `collections.csv` to real products; metafields for tutorial/personalise/occasion
- Final pass + `DEPLOY.md` push (GitHub → Shopify) + Claude Code/VS Code handoff notes for live wiring
*Deliverable: pushable theme matching the prototype.*

---

## Honest notes / boundaries
- **Checkout** stays Shopify-native (OTP/Razorpay via app) — the prototype's custom 4-step flow is a
  demo; real Shopify checkout is more secure and required by Shopify.
- **Reviews** need a real app (Judge.me) for live data; I'll build the section + note the hook.
- **Personalisation** uses Shopify **line-item properties** (no extra app needed for basic text).
- I build/verify visuals here; **final live wiring (real cart AJAX, apps, metafields)** is best
  finished in VS Code with `shopify theme dev` against your store.
- Big job → **one phase per round**, verified, so nothing breaks.

## Suggested order to actually ship
Phase 0 → 1 → 2 → 3 → 6 → 7 first (a *shoppable* store), then 4 → 5 → 8 → 9 (engagement + polish).
This gets a working store live fastest, then layers on the marketing sections.
