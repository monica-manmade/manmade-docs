---
icon: lucide/table
---

# Section matrix

## How to read the verdicts

Every section and feature in these pages gets one of five verdicts:

| Verdict | What it means | Typical effort |
|---|---|---|
| ✅ **Built in** | Horizon already does this. We set it up in the theme editor. | Setup only |
| 🧩 **Small add-on** | Horizon does most of it; we add a small piece of custom code. | ½ day each |
| 🛠️ **Custom build** | Horizon has nothing equivalent; we build it. | ½ day to 2 weeks |
| 🔌 **App** | An app we already pay for provides it. We switch it back on. | Minutes |
| 🗑️ **Remove** | Unused or replaced. We don't bring it over. | — |


This is the full list of the **86 sections** in our theme: the building blocks merchants add to pages in the theme editor. For each one it says whether Horizon already covers it, what we'd do on Horizon, roughly how long that takes, and which page explains it. The list is sorted with the biggest jobs first.

| Verdict | Sections |
|---|---:|
| 🛠️ Custom build | 17 |
| 🧩 Small add-on | 11 |
| 🔌 App | 1 |
| ✅ Built in | 34 |
| 🗑️ Remove | 23 |

!!! tip "Reading the table"
    - **Origin:** *Ours* means we wrote it. *Dawn (changed)* is a section from the old theme that we've customised. *Dawn (unchanged)* is stock.
    - **In use:** how many times the section appears in our page templates. "(+2 off)" means it's also on two templates but switched off. A **0** isn't always "unused": a few sections are loaded behind the scenes, such as the cart drawer and recently viewed products.
    - **Effort** is developer time for that section alone. The [overview](../index.md) has the totals.
    - The seven sections still in use but marked **Remove** are the old customer-account pages. Horizon replaces them with Shopify's new customer accounts.

## Sections not on a page today

23 sections exist in the theme's code but aren't placed on any page in the theme editor. **We don't migrate any of them except one.**

| What happens | Sections |
|---|---|
| **Dropped (16).** Not used anywhere on the site. | `collage` · `collection-list` · `contact-form` · `featured-blog` · `footer` · `header` · `image-banner` · `multirow` · `newsletter` · `page` · `quick-order-list` · `slideshow` · `collapsible-content` (switched off on 4 templates) · `cart-notification-button` and `cart-notification-product` (only used with the "notification" cart style; ours is set to "drawer") · `ds-split-hero` (our old homepage hero; only comes back if the hero does) |
| **Horizon has its own (6).** The site loads these in the background when a shopper does something, so the *feature* is needed, but Horizon already provides it. Nothing to migrate. | `predictive-search` (search suggestions as you type) · `pickup-availability` ("Pickup available at…" on the product page) · `cart-live-region-text` (announces cart changes to screen readers) · `main-404` (switched off today; Horizon has its own 404 page) · `cart-drawer` (side cart) · `cart-icon-bubble` (cart count in the header) |
| **Carried over (1).** Ours, and Horizon has nothing like it. | `ds-recently-viewed-card`: the cards in the "Recently viewed" row on product pages. Horizon only shows recently viewed products inside the search pop-up. |

If we decide to ditch Upcart: We don't migrate Dawn's side cart or cart count: Horizon has both. We do **add our own upsells and free-shipping bar** to Horizon's cart drawer, because we're replacing the Upcart app (6–10 days, see [Apps: build or buy](apps.md#cart)).

The **7 Remove sections that *are* on a page** are the old customer-account pages. Horizon replaces them with Shopify's new customer accounts.

??? success "Already removed by the tidy-up branch (30 sections)"
    `bulk-quick-order-list` · `main-collection-product-grid` · `main-list-collections` · `main-product` · `malomo_order_tracking` · `manmade-career-listing` · `manmade-cfg-fixed` · `manmade-cfg` · `manmade-custom.liquid` · `manmade-habs-page` · `manmade-image-banner-boxer-brief` · `manmade-image-banner-boxer-socks-bundle` · `manmade-image-banner-custom-on-content` · `manmade-image-banner-trustpilot` · `manmade-image` · `manmade-main-collection-product-grid-v2` · `manmade-main-collection-product-grid` · `manmade-multicolumn` · `manmade-order-tracking-hero` · `manmade-paper-grid` · `multicolumn-with-description` · `videowise-image-with-text` · `wonderment-custom-html` · `wonderment-fairing` · `wonderment-featured-collection` · `wonderment-hero` · `wonderment-kno` · `wonderment-loop` · `wonderment-rebuy` · `wonderment-starter`

## All sections

| Section | Origin | In use | On Horizon | Verdict | Effort | Details |
|---|---|---|---|---|---|---|
| `ds-image-with-text` | Ours | 6 (+1 off) | Copy across as is | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `manmade-main-product` | Ours | 6 | Horizon's product section plus our size picker, add-to-cart, pop-ups and sizing calculator | 🛠️ Custom build | 3–6 days | [Product page](product-page.md) |
| `cart-drawer` | Dawn (unchanged) | 0 | Horizon's cart drawer plus our own upsells and free-shipping bar, replacing Upcart | 🛠️ Custom build | 6–10 days | [Apps](apps.md#cart) |
| `manmade-main-collection-product-grid-v3` | Ours | 4 | Copy of Horizon's collection grid with Quality Tiles added | 🛠️ Custom build | 2–3 days | [Collection & cart](collection-and-cart.md) |
| `manmade-product-groups` | Ours | 4 | Rebuild bundle families (or use Combined Listings) | 🛠️ Custom build | 2–3 days | [Product page](product-page.md) |
| `ds-product-feature-callout` | Ours | 3 | Copy across; replace old-theme styling | 🛠️ Custom build | ½–1 day | [Product page](product-page.md) |
| `ds-rich-text` | Ours | 2 | Copy across as is | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `ds-image-banner` | Ours | 1 | Copy across as is | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `ds-multicolumn` | Ours | 1 | Copy across as is | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `ds-recently-viewed` | Ours | 1 | Copy across, plus a small script on product pages | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `ds-shop-the-range` | Ours | 1 | Copy across; depends on the product card decision | 🛠️ Custom build | ½–1½ days | [Design system](design-system.md) |
| `ds-testimonials` | Ours | 1 | Copy across; swap in Horizon's slider | 🛠️ Custom build | ½–1½ days | [Design system](design-system.md) |
| `manmade-header` | Ours | 1 | Horizon's header plus mobile-menu cards and the Canada ↔ US switcher | 🛠️ Custom build | 2–3 days | [Global](global.md) |
| `manmade-holiday-shipping-deadlines` | Ours | 1 | Seasonal: rebuild only if needed | 🛠️ Custom build | ½–1½ days | [Content & pages](content-and-pages.md) |
| `manmade-sizing-calculator` | Ours | 1 | Reuses the product page's sizing calculator | 🛠️ Custom build | ½ day | [Content & pages](content-and-pages.md) |
| `ds-recently-viewed-card` | Ours | 0 | Copy across (loaded behind the scenes) | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `ds-split-hero` | Ours | 0 | Not in use; copy only if the homepage hero returns | 🛠️ Custom build | ½ day | [Design system](design-system.md) |
| `manmade-brand-statement` | Ours | 5 | Horizon section with text and image blocks | 🧩 Small add-on | ½ day | [Product page](product-page.md) |
| `manmade-product-faq` | Ours | 5 | Horizon's accordion plus a block that reads our FAQ entries | 🧩 Small add-on | ½ day | [Product page](product-page.md) |
| `announcement-bar` | Dawn (changed) | 1 | Horizon's announcement bar; countdown is extra if we keep it | 🧩 Small add-on | ½–1 day | [Global](global.md) |
| `main-page-with-accordion` | Ours | 1 | Horizon's page section plus our FAQ block | 🧩 Small add-on | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-contact-form` | Ours | 1 | Paste the Gorgias form code into a Horizon section | 🧩 Small add-on | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-featured-product` | Ours | 1 | Horizon's featured product plus our product-page blocks (Black Friday article only) | 🧩 Small add-on | ½–1½ days | [Content & pages](content-and-pages.md) |
| `manmade-footer` | Ours | 1 | Horizon's footer plus our styling | 🧩 Small add-on | ½–1½ days | [Global](global.md) |
| `manmade-image-banner` | Ours | 1 (+1 off) | Horizon's hero; small change for text below the image on mobile | 🧩 Small add-on | ½–1 day | [Content & pages](content-and-pages.md) |
| `manmade-main-list-collections` | Ours | 1 | Small change to Horizon's collection list (hide some, add paging) | 🧩 Small add-on | ½–1 day | [Collection & cart](collection-and-cart.md) |
| `manmade-map-with-text` | Ours | 1 | Horizon's image-with-text plus a small map block | 🧩 Small add-on | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-order-tracking-hero-aftership` | Ours | 1 | Horizon's hero plus the AfterShip embed | 🧩 Small add-on | ½ day | [Content & pages](content-and-pages.md) |
| `cart-icon-bubble` | Dawn (changed) | 0 | Horizon's own cart count (no Upcart sync needed) | ✅ Built in | — | [Collection & cart](collection-and-cart.md) |
| `apps` | Dawn (unchanged) | 16 (+1 off) | Add the app blocks to any Horizon section | 🔌 App | ½ day | [Content & pages](content-and-pages.md) |
| `rich-text` | Dawn (changed) | 28 (+3 off) | Horizon's Rich text section | ✅ Built in | ½–1 day | [Content & pages](content-and-pages.md) |
| `custom-liquid` | Dawn (unchanged) | 20 (+4 off) | Horizon's divider or custom-liquid section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| Horizon's page section | Dawn (unchanged) | 10 (+6 off) | Horizon's page section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `featured-collection` | Dawn (changed) | 8 | Horizon's product list (after the product card is built) | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-as-seen-on` | Ours | 6 (+1 off) | Horizon section with a row of logos | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-related-products` | Ours | 5 | Horizon's recommendations (after the product card is built) | ✅ Built in | ½ day | [Product page](product-page.md) |
| `manmade-video` | Ours | 5 | Horizon's video section | ✅ Built in | ½ day | [Product page](product-page.md) |
| `main-article` | Dawn (unchanged) | 3 | Horizon's article page, plus a small share button | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `wonderment-faq` | Ours | 3 | Horizon's FAQ section (plus optional Google FAQ data) | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `featured-product` | Dawn (changed) | 2 (+1 off) | Horizon's featured product section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `main-collection-banner` | Dawn (unchanged) | 2 | Horizon section with text blocks | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `manmade-image-banner-custom` | Ours | 2 | Horizon's hero with text | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-main-collection-banner` | Ours | 2 | Horizon's hero with separate mobile image | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `manmade-trust-badges` | Ours | 2 | Horizon section with four columns | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `multicolumn` | Dawn (changed) | 2 | Horizon's Multicolumn section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `email-signup-banner` | Dawn (unchanged) | 1 | Horizon's password page | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `image-with-text` | Dawn (changed) | 1 | Horizon's Image with text section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `main-blog` | Dawn (changed) | 1 | Horizon's blog page, plus small tag filters | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `main-cart-footer` | Dawn (unchanged) | 1 | Horizon's cart page | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `main-cart-items` | Dawn (unchanged) | 1 | Horizon's cart page | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `main-password-footer` | Dawn (unchanged) | 1 | Horizon's password page | ✅ Built in | — | [Collection & cart](collection-and-cart.md) |
| `main-password-header` | Dawn (unchanged) | 1 | Horizon's password page | ✅ Built in | — | [Collection & cart](collection-and-cart.md) |
| `main-search` | Dawn (unchanged) | 1 | Horizon's search page | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `manmade-highlight-review` | Ours | 1 | Horizon's Pull quote section with star icons | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-image-responsive` | Ours | 1 | Horizon's hero with separate mobile image | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-image-with-text` | Ours | 1 | Horizon's Image with text section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `main-page` | Dawn (unchanged) | 10 (+6 off) | Horizon's page section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-plain-page` | Ours | 1 | Horizon's page section (content only) | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `manmade-product-care-images` | Ours | 1 | Horizon section with accordion rows | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `related-products` | Dawn (changed) | 1 | Horizon's recommendations | ✅ Built in | ½ day | [Product page](product-page.md) |
| `video` | Dawn (unchanged) | 1 | Horizon's video section | ✅ Built in | ½ day | [Content & pages](content-and-pages.md) |
| `main-404` | Dawn (unchanged) | 0 (+1 off) | Horizon's 404 page | ✅ Built in | ½ day | [Collection & cart](collection-and-cart.md) |
| `pickup-availability` | Dawn (unchanged) | 0 | Built into Horizon's add-to-cart block | ✅ Built in | — | [Product page](product-page.md) |
| `predictive-search` | Dawn (changed) | 0 | Horizon's search suggestions (an improvement) | ✅ Built in | — | [Collection & cart](collection-and-cart.md) |
| `main-account` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | ½ day | [Collection & cart](collection-and-cart.md) |
| `main-activate-account` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `main-addresses` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `main-login` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `main-order` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `main-register` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `main-reset-password` | Dawn (unchanged) | 1 | Replaced by Shopify's new customer accounts | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `cart-live-region-text` | Dawn (unchanged) | 0 | Not needed on Horizon | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `cart-notification-button` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `cart-notification-product` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `collage` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `collapsible-content` | Dawn (unchanged) | 0 (+4 off) | Switched off everywhere | 🗑️ Remove | — | [Product page](product-page.md) |
| `collection-list` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `contact-form` | Dawn (changed) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `featured-blog` | Dawn (unchanged) | 0 | Not used (Horizon has its own blog posts section) | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `footer` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Global](global.md) |
| `header` | Dawn (changed) | 0 | Not used | 🗑️ Remove | — | [Global](global.md) |
| `image-banner` | Dawn (unchanged) | 0 | No longer used on this branch | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `multirow` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `newsletter` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `page` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
| `quick-order-list` | Dawn (unchanged) | 0 | Not used | 🗑️ Remove | — | [Collection & cart](collection-and-cart.md) |
| `slideshow` | Dawn (unchanged) | 0 | No longer used on this branch | 🗑️ Remove | — | [Content & pages](content-and-pages.md) |
