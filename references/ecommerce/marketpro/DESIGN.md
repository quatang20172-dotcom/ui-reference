# MarketPro — friendly multi-vendor marketplace, rounded and card-heavy
Source: https://ritmeda.com/marketpro/ (+ index-two, index-three) · captured 2026-12-31 · tokens read from the template's real CSS.
One design system, three skins: **grocery** (index), **electronics** (index-two), **fashion** (index-three). Pick the variant in `variants/`, set `data-variant` for `tokens.css`.

## How to use this system
1. Read this file, then `variants/<variant>/sections.md` for page order.
2. Load `tokens.css`; switch skin with `<html data-variant="…">`.
3. Compose from `components/`; fill with `sample-data.json`; compare with `screenshots/` (desktop full + mobile 375 full for grocery/electronics).

## Priority order
Customer brief > repo reject list > this file > variant sections > library defaults.

## Global rules
1. Pills everywhere: buttons, inputs, tabs, filter chips (`radius-pill`). Cards 16px, banners 24px.
2. Cards are border-only (1px `line`), never shadowed; hover = border turns `main` + image scales 1.2 inside `overflow:hidden` (200–300ms linear).
3. One brand color (`main`) carries all primary actions; `main-50` is its soft partner for secondary "Add" buttons and tinted panels.
4. Red is only for sale badge/price; orange `warning` only for stars and "New"; green `success` only for subscribe/stock.
5. Headings in the variant's display font (Quicksand / Exo / Outfit), everything else Inter.
6. Section header = H5 title left + "View All Deals" link + round ‹ › arrows right, or + pill filter tabs right.
7. Countdowns are dark `neutral` (grocery) or `main` (electronics) rounded squares: "318 D · 13 H · 8 M · 57 S".
8. Product card always shows: price/Qty + struck price, rating "4.8 ★ (17k)", 2-line title, vendor line, sold progress bar, add button.
9. Dense grids: 6-up product rows at 1440 (grocery/electronics), 4-up (fashion).
10. Header is 3-tier: colored top bar → logo/search/actions → category button + nav. Sticky on scroll with `shadow-header`.

## Page shell
- Container 1320px; section spacing 80px (`pt-80`); footer 120px (grocery) / 80px.
- Mobile 375 (captured): top bar keeps the countdown/offer; header = logo + icons + hamburger; "Browse Categories" becomes a full-width pill button; product grids → 2 columns; carousels become horizontal scroll; footer columns stack. No horizontal overflow measured at 375 (scrollWidth = 375).

## When to ask
- Which skin? Grocery/daily needs → grocery; tech/gadgets → electronics; apparel/lifestyle → fashion. Unclear → ask.
- No real product photos → use cut-out PNGs on white/`surface`; the system depends on transparent product shots.

## Reject list (real drift seen on the source and in AI copies)
1. **Vertical stacked coupon text on mobile** — the source's "FREE25BAC" pill breaks into one letter per line at 375px. Keep coupon codes `white-space: nowrap` and let the banner stack instead.
2. **Text over busy photos without a scrim** — the "$5 off your first order" cards put dark text over food photos; on mobile it becomes unreadable. Put text on a solid/tinted half or add a scrim.
3. **Placeholder data repeated** — 8 identical "Instax Mini 12…" / "Taylor Farms Broccoli…" cards. Every card must have a distinct real product.
4. **Badge soup** — "New", "Sale 50%", "Best Sale", "HOT", "-29%" all at once. Max one badge per card.
5. **Too many accents in one viewport** (blue + red + orange + purple + green). Keep to brand + red sale + one more.

## Foundations
- Color, type scale, radius, shadow, motion → `tokens.css` (values from source CSS).
- Typography: hero title ≈53px/700 (h2 clamp), section title ≈22px/700 (h5 clamp), card title 18/600 heading font, body 16/400 Inter, meta 14, badges/rating 12/500–700.
- Iconography: source uses **Phosphor** (regular + fill for stars). Keep Phosphor (or swap all to Lucide — never mix). Icons sit inside 40px circle buttons for arrows, inline 16–20px in buttons.
- Imagery: transparent product cut-outs on white/`surface`; lifestyle photos only inside rounded banners. Release-safe: Unsplash/Pexels, or `https://placehold.co/400x400/F1F1F1/999999?text=Product`. Never ship the template's images/logo.
- Motion: `.2s linear` for border/fill hovers, image zoom 1.2 on card hover, hero slider fade/slide with left-right text entrance, `wow`/AOS fade-ins on scroll (keep subtle or drop), marquee ticker continuous (fashion), countdown ticks per second. Disable under reduced motion.

## Components
`components/header.md`, `category-menu.md`, `product-card.md`, `product-list-card.md`, `deal-countdown.md`, `promo-banner.md`, `section-header-tabs.md`, `newsletter.md`, `footer.md`.

## Interaction states
- Nav items with carets open hover dropdowns; hovered label turns `main`, caret flips. "New" badges float above Pages/Vendors.
- "All Categories / Browse Categories" opens a vertical mega list; rows have › and expand sub-items; button turns `main-50`.
- Product card hover: border `main`, image zoom; round "+"/"Add" turns solid `main` with white text.
- Pill tabs swap product panels in place.
- Sliders: hero, categories (autoplay), brands, testimonials, Instagram — round 40px ‹ › buttons.
- Header becomes sticky (`fixed-header`) after scroll.
