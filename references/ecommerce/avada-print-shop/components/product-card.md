# Product card
- Container: no radius, no shadow; grid cells separated by 1px `line`. Whole card is a link to the product.
- Image: 1:1 box on `surface`, `object-contain`, padding 8%. Hover may swap to 2nd photo (home grid) — optional.
- Quick add: 40px `add` circle, ink "+" (Lucide `Plus` 20px), bottom-right 12px inset, `shadow-float`; opens `quick-add-drawer.md`.
- Body (padding 12px): badge (`badge` bg, `badge-ink` text, 11/600, radius 2) → title 17/500 two-line clamp → rating (5 stars 12px, count) → meta rows 14px muted with icons (palette: color names; ruler: sizes) → price row: sale price 16/700 `sale` + original 14 `faint` line-through + "17% Off" pill (`sale` bg, white 11/600) → "View details" outline pill (hover: ink fill, white text, 160ms).
- Variant for New Arrivals: replace View details with full-width yellow "Add to cart" pill.
- Mobile: 2 columns, hide meta rows, keep price row on one line.
- States: loading = skeleton matching image + 3 lines; missing image = `surface` box with Lucide `Image` icon `faint`; out of stock = grey "Sold out" badge, Quick add disabled.
