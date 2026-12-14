# My Doctor's Recipe - Shopify theme

Theme export of the MDR development theme, committed on 15 December 2026.
Based on "Greenboxdesigns 5.31.22". The theme sits at the repository root in
Shopify CLI layout, so `shopify theme push` and `shopify theme dev` work from here.

## Build Your Own Nutrition Box

The mix and match subscription box builder lives in three files:

| File | Status |
| --- | --- |
| `sections/byo-nutrition-box.liquid` | New section. All builder markup, CSS and JS. |
| `templates/page.build-your-own-box.json` | New page template, pre-filled with the three ranges. |
| `sections/cart-drawer.liquid` | Existing theme file, modified to group a box into one cart line. |

### How it works

* Flavours come live from the Range blocks, using a product list (preferred) or a
  collection as fallback, so prices, images and stock never go stale.
* Box sizes are 12, 15 and 20 tubs. Add to cart is only enabled when the box is
  exactly full and a delivery schedule is selected.
* Each flavour posts as its own line to `/cart/add.js`, sharing a `_byob_box`
  line item property. The cart drawer reads that property and renders one
  grouped box line with an expandable flavour breakdown. Removing the box
  removes every tub in it, so no loose tubs are left behind.
* Normal product adds from any other page are untouched. The original per item
  loop in the cart drawer is preserved and only guarded by a property check.
* After an add, the builder calls the theme's own `get_cart_details()` so the
  drawer re-renders and opens immediately.

### Before go live

The three Delivery frequency blocks in the page template have empty
`selling_plan_id` values. Until Shopify Subscriptions selling plans are created
with the discount configured on each plan (15% at 4 weeks, 10% at 8 weeks,
5% at 12 weeks) and the numeric plan IDs pasted into those blocks, the page will
display a discounted per delivery price that checkout will not charge.

## Theme editor files

`templates/page.build-your-own-box.json` and the files under `config/` are owned
by the theme customizer, which rewrites them on every editor change. Pull before
editing them in code, and expect the store copy to be the newer truth.
