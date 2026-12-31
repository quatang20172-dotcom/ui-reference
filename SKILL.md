---
name: ui-reference
description: Build high-quality, non-generic web UI from a natural-language brief using curated foundations, anti-AI-slop rules and analyzed real-site references (DESIGN.md, tokens, components, sample data, screenshots). Use when asked to design or build a landing page, storefront, dashboard or any web UI, or to restyle an existing one.
---

# UI Reference

## Workflow
1. **Brief** — answer the 5 strategy questions in `foundations/01-cau-truc-9-tang.md` (goal, audience, key action, real content, sitemap). Missing goal/key action/real content → ask the user.
2. **Rules** — read `foundations/02-chong-ai-slop.md` (reject list) and skim `03-tu-vung.md` so you name patterns precisely.
3. **Pick a reference** — open `catalog.json`; filter `references[]` by `category`/`industries`, then `vibe` and `palette`. Choose 1 primary (+ max 1 secondary). Do not open folders you did not pick.
4. **Load the system** — read the primary's `DESIGN.md`, import its `tokens.css` as the Tailwind v4 `@theme`, read `sections.md`. Pull blocks from any reference's `components/` (listed in `catalog.json`) but always style them with the primary's tokens.
5. **Write the project DESIGN.md** — use `foundations/06-design-md-template.md`. Adapt, never copy logos, names or brand colors of the reference.
6. **Content** — start from the reference's `sample-data.json`; swap values for the customer's industry/language keeping field shapes. Images: real customer photos, else Unsplash/Pexels, else `placehold.co`. Icons: Lucide (or Phosphor), never mixed, always labeled.
7. **Build** — React + Tailwind v4 + shadcn/ui, mobile first, all states (`foundations/05-quy-trinh.md`).
8. **Verify** — run `foundations/07-checklist.md`; screenshot at 375 and 1440 px and compare side by side with the reference `screenshots/`. Fix and re-shoot until it passes. Report what you checked.

## Priority when rules conflict
User brief > reject list > project DESIGN.md > reference DESIGN.md > library defaults.

## Libraries
`libraries/links.json` lists 128 libraries by layer. Defaults: shadcn/ui, Tailwind v4, Lucide, Recharts, Motion. Use others only when the brief needs them (maps, data grids, 3D…).
