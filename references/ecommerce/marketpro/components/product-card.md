# Product card (vertical) — measured from source
```
<div class="product-card border border-line rounded-[16px] px-5 py-4 relative transition duration-200 linear hover:border-main group">
  <a class="Add pill absolute top-4 right-4 bg-main-50 text-main hover:bg-main hover:text-white rounded-pill px-6 py-[11px] text-xs font-medium">Add <PhShoppingCart/></a>
  <span class="badge absolute top-0 left-0 bg-danger text-white text-xs px-2 py-1 rounded-[16px_0_16px_0]">Sale 50%</span>
  <a class="thumb flex-center overflow-hidden aspect-square"><img class="group-hover:scale-120 transition duration-300"/></a>
  <div class="mt-3"> price "$14.99 /Qty" (16/600 heading + muted /Qty) + struck "$28.99" (16/600 gray-400)
     rating: "4.8" 12/700 + ★ warning + "(17k)"
     title 18/600 heading font, 2-line clamp, mt-3 mb-5
     vendor line: store icon + "By Lucky Supermarket" 12px (variant)
     progress: 4px pill track `surface`, bar `main`; "Sold: 18/35" 12/500 </div>
  [variant] full-width soft "Add To Cart" pill (`main-50`/`surface`, 12/500) at bottom instead of top-right Add.
</div>
```
- Electronics adds: "19% OFF" green text tag, "Fulfilled by Marketpro" pill, "Delivered by Aug 02".
- Fashion adds: round white "+" top-right, navy countdown overlay on image bottom, "-29%" / "HOT" badges.
- Image box: fixed aspect-square, transparent PNG centered, no bg (grocery) or `surface` (fashion).
- States: hover (border main, image zoom 1.2, Add fills); loading skeleton (square + 4 lines); sold-out = progress full + disabled Add.
- Grid: 6 per row @1440 (gap 24), 4 @1024, 2 @375 with card padding 12.
