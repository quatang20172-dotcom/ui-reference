# Avada Print Shop — DESIGN.md
Source: https://classic.avada.com/print-shop/ · captured 2026-12-31 · desktop 1440px

## 1. Visual theme
Bright, flat, conversion-first retail storefront. White page, black utility bars, one loud royal-blue hero, and two accents doing all the selling: **orange-red for price/urgency**, **yellow for "add"**. Product cards are square, shadowless and separated by hairlines, so the photos carry the page. Feels like a cleaner Amazon/Temu.

## 2. Color tokens
| Token | Hex | Use |
|---|---|---|
| bg | #FFFFFF | page |
| surface | #F6F6F6 | image tiles, trust strip, FAQ/spotlight panels, hover |
| ink | #0F0F0F | promo bar, footer, headings (#161616) |
| text-muted | #6E6E6E | body, subtitles |
| text-faint | #A8A8A8 | strikethrough price, empty stars |
| line | #EAEAEA | card hairlines, dividers |
| hero | #3A64DC | hero panel only |
| hero-ink | #1A295A | coupon pill on hero |
| sale | #D9481F | sale price, % off badge, line icons, FAQ carets |
| promo | #EF5F1C | promo banners, duotone category tiles |
| add | #F8DC19 | quick-add circle, Add to cart pill, marquee band (black text) |
| badge-bg / badge-ink | #B4E2B7 / #1F7A2E | "Bestseller" label |

Rule: at most one saturated panel per screen. Yellow only on add-to-cart actions; orange-red only on price/discount/urgency.

## 3. Typography
One geometric sans for everything (looks like Google Sans; use `"Google Sans", "Manrope", "Inter", sans-serif` — inferred).
- H1 hero: 56px / 1.05 / 700, tight tracking
- H2 section: 30px / 1.2 / 700, near-black
- H3 card title: 17px / 1.35 / 500
- Body: 15–16px / 1.6 / 400, muted grey
- Eyebrow: 12px / 600 / uppercase / +0.08em
- Price: 16px / 700; sale price in `sale`, original struck in `text-faint`

## 4. Components
- **Buttons:** all pills (`rounded-full`). Secondary = 1px `line` outline, ink text, trailing `›`. Primary add = solid `add` yellow, black text. Coupon = dark pill.
- **Quick-add:** 40px yellow circle with `+`, bottom-right of image tile.
- **Product card:** square image on `surface`, hover swaps to 2nd photo; badge → title → stars → color/size meta rows → price row (+ `% Off` chip in `sale`, white text) → outline "View details" pill. Radius 0–4px, no shadow, 1px hairline grid.
- **Category:** 120px circle thumbs with label below; hover = `surface` rounded box.
- **Panels:** FAQ / spotlight / "inspiration" containers use radius 12–16px.
- **Header:** logo · big pill search with category select prefix · Deliver to · Account · Cart with red count badge; 2nd row menu with icon links for offers.

## 5. Layout
- Container 1400px, page gutter ~260px at 1920 / 24px mobile; section padding ~64–80px vertical.
- Section header pattern: H2 + one-line subtitle left, outline pill CTA right.
- Grids: categories 6-up, products 4-up (bestsellers) or 5-up (catalogue), blog 3-up, steps 4-up. Mobile: products 2-up, categories horizontal scroll.

## 6. Depth & motion
Flat. Shadows only on floating things (overlap card, quick-add, chat). Hover = image swap + surface tint. Marquee band scrolls slowly.

## 7. Do / Don't
- DO lead with a promo bar + trust strip (shipping, refunds, count, % off).
- DO keep cards shadowless with hairlines; let photos on #F6F6F6 sell.
- DON'T add gradients, glassmorphism or purple; DON'T use yellow for anything but adding to cart.
- DON'T round product cards; DO round panels and every button.

## 8. Agent prompt guide
"Build a storefront in the Avada Print Shop style: black promo bar, pill search header, one royal-blue hero with coupon pill and trust strip, circle categories, 4-up flat hairline product grid with yellow + quick-add and orange-red sale prices, FAQ accordion, black footer."
