# Quick-add drawer + added-to-cart modal
- Drawer: right off-canvas, 360px (100vw on mobile as bottom sheet), full height, white, ink 40% scrim, slides 280ms ease-out. × button top-left.
- Content: badge · H2 title · rating · "0+ bought in the past month" dark pill · image carousel with "1 / 4" counter and round prev/next · price row · qty stepper (− 1 +, pill border) · full-width yellow "Add to cart" · outline "Details" link.
- After add: centered modal 520px, radius 12, fade+scale 200ms over the same scrim: "Product has been added to your cart", upsell row of 3 mini cards, buttons "Go to Cart" (outline) + "Continue shopping" (ink filled). Live region announces "1 item in cart"; header badge +1.
- Closes on ×, scrim click, Esc. Focus returns to the + button. Never stack a third layer.
