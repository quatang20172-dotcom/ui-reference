# Avada Print Shop — bright, flat, promo-first retail storefront
Source: https://classic.avada.com/print-shop/ · captured 2026-12-31 · tokens in `tokens.css`, layout in `sections.md`, blocks in `components/`, content in `sample-data.json`.

## How to use this system
1. Read this file top to bottom, then load `tokens.css` as the Tailwind theme.
2. Build the page from `sections.md`, composing blocks from `components/` (they can be mixed with other references' blocks).
3. Compare your render with `screenshots/` at 1440 px and check the mobile rules in §Page shell; fix, re-shoot.

## Priority order
1. Customer brief and real content → 2. Reject list (repo `foundations/02` + §Reject list below) → 3. This file → 4. `sections.md` → 5. Library defaults.

## Global rules
1. One saturated panel per screen (hero blue OR promo orange, never both side by side).
2. Yellow `add` is ONLY for adding to cart (quick-add circle, Add to cart pill, marquee). ✗ yellow "Subscribe" ✓ black pill.
3. Orange-red `sale` is ONLY for price, discount and urgency. ✗ orange section titles.
4. Every button and input is a pill. Product cards and image tiles stay square (radius 2px).
5. Cards are flat: 1px `line` hairlines, no shadow. Shadow only on floating things.
6. Product photos sit on `surface` #F6F6F6 with a fixed 1:1 aspect box (no layout jump).
7. The whole product card is clickable; Quick add and View details are separate targets on top.
8. Section header = H2 + one-line subtitle on the left, outline pill CTA with › on the right.
9. Button labels say the action: "Add to cart", "Go to Cart", "Continue shopping" — never "OK" / "Submit".
10. Badges only for real states: Bestseller, % Off, Sale!, New. Max one badge per card.

## Page shell
- Top bar 34px black → header (logo · pill search with category select · Deliver to · Account · Cart+count) → nav row with mega menus → content in 1400px container → black footer.
- Breakpoints: 1440 desktop (grid 4–5 cols) · 1024 (3 cols) · 768 (2 cols, nav collapses to drawer) · 375 (2-col products, categories as horizontal scroll, search full width under logo, sticky bottom Add to cart on product page). *Mobile layout inferred — not captured from the live site.*
- No horizontal overflow at 320px.

## When to ask
- Brief has no real products or photos → ask, or use `sample-data.json` with clean placeholders and say so.
- Customer has brand colors → replace hero/sale/add values, keep the roles.

## Reject list (most common drift when agents copy this style)
1. Dark text on the orange `promo` banner or on photos → text on `promo`/`hero` is white; on photos add a 40% ink scrim.
2. Marquee/ticker text clipped or wrapping inside its band → single line, `white-space: nowrap`, duplicate the track for a seamless loop, band height fixed 40px.
3. Yellow used for non-cart actions, or yellow with white text (fails contrast) → ink text only.
4. Rounded, shadowed product cards ("SaaS cards") → square, flat, hairline.
5. Price row breaking onto 3 lines on mobile → sale price + struck price on one line, % Off pill wraps below.

## Foundations
- Color, type scale, radius, shadow, motion: see `tokens.css` (roles in comments).
- Typography: one sans for all; H1 56/700, H2 30/700, card title 17/500, body 16/400 muted, meta 14/400, eyebrow 12/600 uppercase +0.08em, badge 11/600.
- Iconography: **Lucide** (stroke 1.75, 20px in UI, 24px in trust strip/steps), always with a text label; line icons tinted `sale`. No emoji. Brand logos (payments, socials) from Simple Icons.
- Imagery: product shots on #F6F6F6 seamless background, lifestyle photos for hero/banners. Release-safe sources: Unsplash / Pexels (free license, credit optional), or clean placeholders `https://placehold.co/800x800/F6F6F6/A8A8A8?text=Product`. Never ship the Avada demo photos or the "avadaprint" logo.
- Motion: hover 160ms (pill inverts to solid ink with white text; nav gets black underline); mega menu 200ms fade + 8px slide-down on hover, closes on pointer leave or Esc; drawer slides from right 280ms `ease-out` with ink 40% scrim; modal fades + scales 0.96→1 in 200ms; top-bar ticker swaps message every ~5s with a soft fade; marquee loops slowly (~40s). All off under `prefers-reduced-motion`.

## Components
See `components/`: `header-nav.md`, `product-card.md`, `quick-add-drawer.md`, `filter-sidebar.md`, `product-page.md`, `cart.md`, `footer.md`.

## Interaction states (live site)
- Nav hover → black underline; Products/Pages open full-width mega menus on hover.
- Quick add "+" → right off-canvas drawer (~360px): badge, title, rating, image carousel 1/4, price, qty stepper, yellow Add to cart, outline Details; × top-left.
- Add to cart → centered modal (~520px) "Product has been added to your cart" + 3 upsell cards + "Go to Cart" (outline) / "Continue shopping" (black). Header badge increments.
- Cart icon → full cart page (no drawer in demo).
- Track Order → centered modal. Choose Location → account login.
- View details pill → hover inverts to black. Swatches → ring on hover/selected; product swatch swaps gallery image.
- Product card hover: no lift, no shadow.

## Blocks
19 home sections in `sections.md`; shop listing and product page in `components/`.
