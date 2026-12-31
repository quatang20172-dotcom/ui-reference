# Header + navigation
Interchangeable block. Tokens: `tokens.css`.
- **Top bar** 34px, `ink` bg, white 14/600 text. Left: 4 social icons (16px). Center: ticker swapping 2 messages every ~5s (fade). Right: "Track Order" (opens centered modal), "Help Center" with icon.
- **Main row** ~88px, white: logo left · search pill (flex 1, max 800px, `surface` bg, height 48px) with a left `<select>` "All ▾" for category and a divider · right cluster: Deliver to (pin icon, 2-line label 12/14), Account (2-line "Welcome, sign in / Account & Orders ▾"), Cart icon with red count badge + "Cart".
- **Nav row** 48px: Products ▾, How it works, Resources, Pages ▾, Special Offers (tag icon in `sale`), Personalized Gifts (gift icon). Hover/active = 2px ink underline. 1px `line` bottom border.
- **Mega menu (Products)**: full-width white panel under nav, 200ms fade/slide. Left link column (Shop, Collections, New Arrivals, Bestsellers, Eco-Friendly, On Sale) · "BROWSE BY CATEGORY" 5 circle tiles · 3 link columns (Popular / Labels / Brands) · promo image card right. Closes on pointer leave, Esc, or click outside.
- **Mobile (≤768, inferred)**: top bar shows ticker only; row 1 = hamburger · logo · account · cart; row 2 = full-width search; nav moves into a left drawer (85vw) with accordion submenus.
- a11y: menu buttons `aria-expanded`, focus trap in drawer, search has a visible label (sr-only ok).
