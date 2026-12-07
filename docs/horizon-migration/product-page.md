---
icon: lucide/shirt
---

# Product page

## In short

The product page (PDP) is where shoppers pick a colour, size or pack and add it to the cart. Horizon already gives us the page layout, the image gallery, the price, quantity, the add-to-cart button and the accordion tabs, so most of the page is set up in the theme editor. The hard part is our **custom variant picker**: pack prices, size measurements, sock styles, colour swatches and "product groups" that stretch bundles past Shopify's three-option limit. We also need to rebuild the "Select your size" button, the sizing calculator and the inline popups. We estimate **about 17–27 developer days (4–6 weeks for one developer)**, including rebuilding the templates and testing.

!!! info "Which version of the theme this is based on"
    This page describes the `refactor/dec-2026-tidy` branch. That branch has already deleted Dawn's original product section (`main-product`), the guarantee section (`manmade-cfg`), quick add, the first sizing calculator and all landing pages. So the custom variant picker and buy buttons are now shared with **only one** other place: the featured product on the Black Friday article.

See the [overview](../index.md) for totals and the [section matrix](section-matrix.md) for every section in one table.

## At a glance

| What | On Horizon | Verdict | Effort |
|---|---|---|---|
| Layout and image gallery | Native product section and gallery | ✅ Built in | — |
| Image overrides from product data | Small add-on to the gallery | 🧩 Small add-on | 1–2 days |
| Title, price, subtitle, description | Native blocks; title badge and checklist added | 🧩 Small add-on | ½ day each |
| Variant picker (packs, sizes, socks, swatches) | Base is native; our extras are custom | 🛠️ Custom build | 1–2 weeks |
| Bundles and product groups | Custom picker, or Shopify combined listings | 🛠️ Custom build | 3–5 days |
| "Select your size" (no size preselected) | Custom buy-buttons block and script | 🛠️ Custom build | 1–2 days |
| "Coming soon" SKUs, Shop Pay banner | Small additions, or retire | 🧩 Small add-on | ½ day each |
| Sizing calculator | Rewrite against Horizon's picker | 🛠️ Custom build | 1–2 days |
| Inline popups | Custom block on Horizon's pop-up window | 🧩 / 🛠️ | 1–2 days |
| Trust row and accordion tabs | Native groups, icons and accordion | ✅ / 🧩 | ½ day |
| Feature callout | Custom section | 🛠️ Custom build | ½–2 days |
| FAQ, video, brand statement, "As seen on" | Small custom sections | 🧩 Small add-on | ½ day each |
| Related products | Native recommendations | ✅ Built in | — (needs product card) |
| Okendo, Back in Stock | Re-add the apps | 🔌 App | ½ day + checks |
| Mobile "Add to cart" jump buttons | Horizon's sticky add-to-cart bar | 🗑️ Remove | — |

## Page layout and gallery

**What it does today.** Two columns on desktop: images on the left, product info on the right, which stays in view as you scroll. The gallery shows thumbnails on the left, fits images inside the frame and becomes a swipeable slider on mobile. Hovering over an image magnifies it. Two optional product fields can swap in a different featured image, or replace the image at a given position in the gallery.

**On Horizon.** The layout, gallery, video, 3D and "hide other variants' images" settings are all native. We will accept Horizon's **click-to-zoom** instead of hover magnify. The two image overrides need a small edit to the gallery. We should first check whether any products still use them.

**Verdict:** ✅ Built in for the layout. 🧩 Small add-on, 1–2 days, for the image overrides.

??? note "Technical details"
    - Layout: `manmade-main-product.liquid:184-192` (`media_position: left`, `enable_sticky_info: true`); white panel and padding are inline CSS (`:48-72`). Horizon: `product-information.desktop_media_position`, `_product-details.sticky_details_desktop`.
    - Gallery: `snippets/manmade-product-media-gallery.liquid` (Dawn fork), `assets/manmade-media-gallery.js`. Settings on all templates: `gallery_layout: thumbnail`, `media_fit: contain`, `constrain_to_viewport: true`, `mobile_thumbnails: hide`. Horizon: `_product-media-gallery`.
    - `hide_variants` is `true` only on the gift-card template.
    - Featured image override: `descriptors.featured-pdp-image` (`manmade-product-media-gallery.liquid:44-48`), ½ day.
    - Extended media: `descriptors.extended-media` list of {pos, image} (`manmade-product-media-gallery.liquid:51,131-143,184`; `manmade-product-thumbnail.liquid:77-97`), ½–2 days.
    - Landing-page image (`descriptors.pages`, `:57-103`) belongs to [Content & pages](content-and-pages.md).
    - Hover zoom: `assets/magnify.js`, `image_zoom: hover` on 5 templates (none on gift card). Video looping is on for product, no-reviews and socks; the `global.js` resume-play patch isn't needed.

## Title, price and description

**What it does today.** The product name is the page heading, with the price beside it. Some products show a small badge chip next to the title, a subtitle under it, and a rich-text description. One template shows the description as a checklist with red ticks.

**On Horizon.** Title, price (including compare-at and unit price), subtitle and description are native blocks that can read product data. The **title badge** needs a small custom block. The checklist is a style option plus some CSS, and its hardcoded font should come from our design tokens.

**Verdict:** ✅ Built in, plus 🧩 Small add-on (½ day each) for the badge and the checklist.

??? note "Technical details"
    - Title + inline price: `title` block, `price_inline_with_title` (`:206-310`); price sizes 14/14px (self-gift 17/15). Horizon: `group` (row) with `product-title` + `price`; font sizes via block typography presets.
    - Badge: `descriptors.misc.title.badge` {scheme, content, shadow} or `descriptors.support-label`; `:263-285`, inline `.chip` CSS with hardcoded Acumin. Horizon badges are card-level only.
    - Price: `snippets/manmade-price.liquid` (Dawn price minus "From"). `show_badges: false`.
    - Subtitle: `descriptors.subtitle` (self-gift uses a `translations_pdp` string).
    - Description: `descriptors.description`, `text-description` block `:882-930` (hardcoded Apercu 14px, colour, border); `checklist: true` only on self-gift.

## Variant picker

**What it does today.** Shoppers choose options with buttons and colour circles. On top of the standard picker we add a lot, all driven by **metafields (extra product data stored in Shopify admin)** and metaobjects (reusable content entries in Shopify admin):

- per-unit prices under pack buttons (for example a 7-pack);
- body measurements under each size button;
- prices under sock-style buttons;
- colour swatches from a metaobject, with a "New" badge on new colours;
- options shown in a custom order on bundles;
- a custom "Size" label and note, and a sizing guidance card, on some products.

**On Horizon.** Horizon's picker covers buttons, dropdowns, native swatches and combined listings, but none of our extras. We will build a **custom variant picker block** and reuse it on the Black Friday article. For swatches we recommend moving to **Shopify's native colour swatches** and retiring the metaobject. For bundle option order, the simplest route is to keep Shopify's order in the code and reorder visually with CSS.

**Verdict:** 🛠️ Custom build, **1–2 weeks** (with the buy buttons and popups). This is the **biggest risk** on the page.

??? note "Technical details"
    - Files: `snippets/manmade-product-variant-picker.liquid` (247 lines) → `manmade-product-variant-options.liquid` (283) + 8 child snippets; `assets/manmade-custom-option.js`; `sections/manmade-product-groups.liquid`. All templates: `picker_type: button`, `use_option_grid: true`, `swatch_shape: circle`. Horizon: `variant-picker` (`show_swatches`, `variant_button_width`).
    - Bundle order: `descriptors.misc.bundle.order`; Liquid reorder `manmade-product-variant-picker.liquid:36-56`; JS remaps back (`manmade-product-info.js:82-88`, `data-positions` `manmade-main-product.liquid:10-12`). Horizon reads values in DOM order (`horizon/assets/variant-picker.js:272`). 1–2 days.
    - Pack labels: `descriptors.product-pack` (`product-option-pack-label` with `[:price:]`, units, single/pack price product refs) → `snippets/manmade-input-pack.liquid`. ½ day.
    - Size subtitles: `descriptors.boxer-brief-sizes`, `descriptors.sock-sizes`, `descriptors.size-spec` → metaobject `product-size-spec` {sizes, enable-automatic-selection}; `snippets/manmade-input-size.liquid`, `manmade-product-variant-options.liquid:20-58,143-174`. ½ day.
    - Sock styles: `descriptors.sock-style-option-name`, `misc.bundle.prices.min/max`; `snippets/manmade-input-sock-styles.liquid`. Price is tied to button index 0 and 1, which is fragile. ½ day.
    - Swatches: `descriptors.color-swatch` list {field-name, swatches[{name, color/image}]}; `manmade-input-swatch.liquid`, `manmade-swatch.liquid`, `component-manmade-swatch.css`. Used when native swatches are empty. ✅ if data is migrated, else 🧩 ½ day.
    - "New" badge: `custom.new_color_badge` → metaobject name (`manmade-input-swatch.liquid:33-35,63-65`; CSS `manmade-main-product.liquid:100-114`). ½ day.
    - Size label/note override (self-gift only; matches Size / Taille / "Boxer Brief Size" / "Taille des Boxers"): `manmade-product-variant-picker.liquid:107-118`. ½ day.
    - Sizing guidance card: `descriptors.sizing_guidance`, `snippets/manmade-sizing-guidance-card.liquid`. ✅/🧩 ½ day; placement under Size needs the custom picker.

## Bundles and product groups {#bundles}

**What it does today.** Bundles work in two ways.

1. **A single bundle product** has up to three options. The picker shows them in a custom order, with pack prices, size measurements and sock-style prices. The sizing calculator can pick sizes for each option.
2. **A product group** is a family of up to about 12 bundle products (for example the 12 Anniversary Bundle products) shown as one product. Extra option rows let shoppers move between the products in the family. Clicking one loads the other product's info in place and updates the URL. This works around Shopify's limit of three options per product.

A third kind, Simple Bundles with a Cart Transform, is used only in-store (POS), per [Bundles](../bundles.md). It has no product-page code.

**On Horizon.** Horizon's closest feature is **combined listings**, which swap between related products natively. They need the Combined Listings app, which as far as we know is Shopify Plus only. The data would need remodelling, and each child product can only be told apart by up to three parent options, so families with six options may not fit. Otherwise we port the product-group logic into the custom picker. Single bundle products need the custom picker either way.

**Verdict:** 🛠️ Custom build, **3–5 days**. Moving to combined listings would save about 3–5 days of picker work but add catalogue work.

**Decision needed:** keep our product groups, or move bundle families to combined listings (see [decisions](decisions.md), D1). The "line-item bundle ID" problem in [Bundles](../bundles.md) is a Cart Transform/app concern, not a theme one.

**Known issues to keep in mind:**

- The page embeds every variant of every product in the group, which can be large (2,592 variants for the Anniversary example).
- After switching product, the sections below the main info (feature callout, video, FAQ, recommendations, reviews) **still show the previous product**.
- On the "short" product template the extra options render but do nothing, because a supporting section is missing. This is a latent bug if any grouped product uses that template.

??? note "Technical details"
    - Data: `descriptors.product-group` → metaobject {items: [{product, state (JSON)}]}; `misc.product-options` injects `custom-product-options` metaobjects (values [{name, product, state-key, state-value, picker-type, swatch-color}], position) as extra rows.
    - A click merges `state-key`/`state-value` into the current state (current variant's options plus the product's group `state`), picks the most specific item, resolves the variant, fetches `<url>?variant=<id>&section_id=<main>` and swaps only `<manmade-product-info>`, with `history.replaceState` (`manmade-custom-option.js:438-447`).
    - Files: `manmade-product-variant-picker.liquid:38-46,172-213`, `manmade-product-variant-custom-option.liquid` (129), `assets/manmade-custom-option.js` (482) + `.css` (52), loaded on every product page by `layout/theme.liquid:62-65`.
    - `sections/manmade-product-groups.liquid` (64 lines) outputs `<script type="application/json" data-product-group>` with `items`, `productMap`, `variantMap`. Present on product, no-reviews, socks and self-gift; missing on short-productpage and gift card, so clicks there resolve nothing (`manmade-custom-option.js:61-64`).
    - Horizon analogue: `data-connected-product-url` / `connectedProductUrl` → morph `main` (`horizon/assets/variant-picker.js:78-105`).
    - Calculator auto-select uses the hardcoded `productTypeMap` per option index.

## "Select your size" and buy buttons

**What it does today.** We deliberately **don't preselect a size**. The add-to-cart button reads "Select your size" until the shopper picks one. Products with only one size, and some hardcoded products (toques, caps, gift cards), are preselected; others (such as the boxer brief, 7-pack and pants) are forced to stay unselected. Two SKUs show "Coming soon", and the Back in Stock button for them reads "Join the waitlist". A Shop Pay Installments banner appears on prices of $35 or more, with custom styling. Store pickup and the gift card recipient form are on.

**On Horizon.** Horizon always preselects the first available variant, so "Select your size" needs a **custom buy-buttons block and script**. It also affects the sticky add-to-cart bar and links that include a variant. Pickup, the gift card form and the Shop Pay banner are native; only our $35 rule and styling need porting (Horizon's own styling may be enough). "Coming soon" could become a variant metafield, or be removed if those SKUs have launched. Quantity is native. Dynamic checkout buttons are off on all templates today.

**Verdict:** 🛠️ Custom build, 1–2 days for "Select your size". 🧩 Small add-on (or 🗑️ Remove), ½ day each, for "Coming soon", the waitlist label and the Shop Pay banner.

**Decision needed:** keep "Select your size", or accept Horizon's preselect? This decides 1–2 days of custom work and how the sticky bar behaves.

??? note "Technical details"
    - `snippets/manmade-buy-buttons.liquid` (263 lines): variant is `product.selected_variant` unless the product has exactly one size option (`:14-59`); button label `:145-150`, block setting `choose_size_label`. Default-variant handle lists `:16,53-55` (forced: `the-boxer-brief`, `blue-boxer-brief`, `7-pack-boxer-briefs`, `pants`). `manmade-input-size.liquid:28-30` checks a size only with `has_default` or `?variant=`. Horizon uses `selected_or_first_available_variant` (`horizon/blocks/buy-buttons.liquid:9`).
    - Coming soon SKUs `SS102-BLK-3XL` / `SS102-BLU-3XL` appear in 3 places: `manmade-buy-buttons.liquid:15,134-145`, `manmade-main-product.liquid:1089-1093`, `assets/manmade-product-info.js:224-238`; string `window.variantStrings.soon` (`theme.liquid:428`).
    - Waitlist relabel: MutationObserver on `#BIS_trigger` (`manmade-main-product.liquid:1082-1125`).
    - Shop Pay banner: `payment_terms`, threshold $35, hidden by `custom.hide_spi_banner`, restyled through shadow DOM (`manmade-buy-buttons.liquid:126-128,203-263`). Check Horizon's `payment-terms-styles`.
    - Pickup: `show_pickup_availability: true` hardcoded (`:166-199`). Gift card: `show_gift_card_recipient: true` → Horizon `buy-buttons.gift_card_form`.
    - Quantity selector, quantity rules, volume pricing (Dawn `:437-645`; volume pricing use unknown, B2B) → Horizon `quantity` + `volume-pricing-info`.

## Sizing calculator

**What it does today.** A button opens a window where shoppers enter height and weight. Our own sizing service suggests a size, the page selects it and shows "We've selected [size]". It appears when a product field turns it on.

**On Horizon.** Nothing native. The auto-select relies on a **hardcoded list of products and option positions** tied to Dawn's picker, so it must be rewritten against Horizon's picker. Off the live domain it returns fake data, so preview themes can't test it for real.

**Verdict:** 🛠️ Custom build, 1–2 days.

??? note "Technical details"
    - `snippets/manmade-sizing-calculator-button.liquid` (167), `manmade-sizing-calculator-v2.liquid` (447), `assets/section-manmade-sizing-calculator-v2.js` (398). Shown when `descriptors.show_sizing_calculator`; 5 label overrides, blank on all templates.
    - API: `https://api.manmadebrand.com/v1/sizing-calculator?height&weight` (`:27`). Mocked unless the hostname ends in `manmadebrand.com` (`:6-20`). Needs CORS.
    - Hardcoded handle → product-type map with option indexes, `productTypeMap` (`:137-165`); the comment at `:286` notes a Dawn input-name "trailing newline" quirk.

## Inline popups

**What it does today.** Short links under the price or buy button ("pack pricing details", "sizing and returns") open a pop-up window. The link text comes from a metaobject: bold text becomes the link, italic text a subtitle, with one or two rows with icons, in an inline or card layout. Items in the trust row can open them too. A size-calculator link inside a popup opens the calculator, with a Back button.

**On Horizon.** Horizon's popup link block covers the pop-up window but not our link format. We will build a custom popup block on Horizon's dialog, keeping only the style settings actually in use (there are about 15).

**Verdict:** 🧩 / 🛠️, 1–2 days. Plus 🧩 ½ day for the calculator link inside a popup.

??? note "Technical details"
    - `inline_popup` block → `snippets/manmade-inline-popup.liquid` (155); modal `:969-999`; CSS `component-manmade-inline-popup.css` (164), `component-manmade-modal.css` (65).
    - Content: product metafield `custom.<handle>` → metaobject `inline_popup` (anchor, anchor_2, title, desc). Keys in use: `pack_pricing_details` (inline, price-tag icon), `sizing_and_returns_popup` (card, custom icon, `#f5f5f5`), `cfg` (self-gift).
    - Calculator-in-popup script: `manmade-main-product.liquid:1001-1054`. Horizon: `popup-link`, `dialog`.

## Trust row and accordion tabs

**What it does today.** Under the buy button, a row of three icons with short text (the third opens the sizing-and-returns popup). Below that, four accordion tabs: Why we made this, Materials, Care, Shipping & returns, with icons. Only one tab opens at a time.

**On Horizon.** The trust row becomes a group of icon and text blocks, with the popup via the popup link. The tabs and their icons are native. "Only one open" can be dropped or done with a one-line HTML attribute.

**Verdict:** ✅ Built in for the tabs. 🧩 Small add-on, ½ day each, for the trust row and "one open at a time".

??? note "Technical details"
    - Trust row: `snippets/icon-with-text.liquid` (modified Dawn, +61 lines); images and headings from `metaobjects.translations_pdp`; `|` = line break. US overrides image_1 on short and socks. Item 3's popup depends on the inline-popup port.
    - Tabs: `collapsible_tab` blocks `:419-436`, `snippets/icon-accordion.liquid` (192) → Horizon `accordion` + `_accordion-row` (icons `clipboard`, `leather`, `heart`, `box`).
    - Exclusive open: inline script `:1127-1149`; or `<details name>`.

## Sections below the product

**What it does today.** Further down the page: a feature callout (image plus a list of features), a product video, "As seen on" press logos (Canada only), a brand statement, product FAQs, Okendo reviews and related products.

**On Horizon.**

- **Feature callout** loops over a list in a metaobject, which Horizon's dynamic sources can't do, so it is a custom section (🛠️ ½–2 days).
- **FAQ** also loops over a metaobject list: a small custom section reusing Horizon's accordion (🧩 ½ day).
- **Video** becomes a video block; hiding it when there's no video needs a small wrapper (🧩 ½ day). Today, products with no video show a hardcoded YouTube fallback.
- **Brand statement** moves its hardcoded English/French copy into settings (🧩 ½ day). **"As seen on"** is a heading plus three logos (✅/🧩 ½ day).
- **Related products** is native, but depends on the product card port in [Collection & cart](collection-and-cart.md). We'd replace the "no-recommendation" tag with Search & Discovery's native exclusions (🧩 ½ day if the tag must stay).
- **Okendo reviews** are re-added as an app block (🔌).

??? note "Technical details"
    - Feature callout: `sections/ds-product-feature-callout.liquid` (247), `snippets/ds-product-feature-row.liquid`, `assets/ds-product-feature-callout.css` (165). Data `custom.feature_callout` → `section_feature_callout` {product_features: list of `product_feature` {icon, title, body}, image, heading}; renders nothing if missing. On product, no-reviews, self-gift. Keep it DS-token-based; it loads `ds-tokens.css` itself (redundant with the global tag).
    - FAQ: `sections/manmade-product-faq.liquid` (159); `faq_handler = product.metafields.descriptors["product-faq-group"].value` → `metaobjects['product-faq-group'][handle].faqs` ({question, answer}); title from locale `sections.manmade-product-faq.title`; reuse `accordion-custom-component`.
    - Video: `sections/manmade-video.liquid` (292, Dawn fork, adds `video_height`); `video-section.{heading,source,description}`; hidden by `descriptors.misc.video.hidden`; fallback YouTube `_9VUPq3SxOc`; on product, no-reviews, socks, self-gift and 2 pages.
    - As seen on: `sections/manmade-as-seen-on.liquid` (164); logos `translations_pdp.translations.as_seen_on_image_1..3`; disabled in every `.context.us.json`.
    - Brand statement: `sections/manmade-brand-statement.liquid` (102) + CSS (90); switches on `localization.language.iso_code`; inline SVG mark; DS tokens; copy via Translate & Adapt. On 5 templates.
    - Related: `sections/manmade-related-products.liquid` (302), `routes.product_recommendations_url?section_id&product_id&limit=4` (`global.js:1174-1194`), cards `manmade-card-product-v3` (`hide_support_label`, metaobject swatch label), `manmade-card-swatch.js`, skips tag `no-recommendation`, uppercased locale heading. Gift card uses Dawn `related-products` (5 changed lines). Horizon: `product-recommendations` (related intent).
    - Okendo `reviews-widget`: in the `apps` section on product, short, socks, self-gift (disabled on no-reviews). Horizon has no `apps` section: use `_blocks` (`horizon/sections/_blocks.liquid:27`).
    - Socks custom-liquid renders `descriptors.product-description.value.content` → ✅ text block with dynamic source; drop leftover Tolstoy CSS.

## Apps

- **Okendo** star rating and reviews: re-add the app blocks and embed (🔌).
- **Back in Stock**: re-add the embed, check it still attaches to Horizon's buy buttons, and decide on the "Join the waitlist" label (🔌 + 🧩 ½ day).
- **Upcart** (the cart drawer) is being replaced by Horizon's own cart drawer with our upsells and free-shipping bar, so add-to-cart uses Horizon's events as they are (see [Apps: build or buy](apps.md#cart)).
- **Shop Pay Installments** is native. The sizing calculator's API stays as is.

## Templates and markets

We have six product templates: default, no reviews, short, socks, self-gift (a themed Q4 gift page with checklist description and custom size label) and gift card. Four have US-only overrides. Each must be rebuilt in Horizon's editor for Canada and the US, in English and French, and every link to the `translations_pdp` metaobject rebound by hand (✅, ½ day for the overrides; the rebuild and testing are inside the total). The theme can't tell us which products use which template; we need an export from Shopify admin.

??? note "Technical details"
    Main block order: anchor custom_liquid → title (inline price) → [subtitle] → [Okendo stars] → [pack pricing popup] → description → variant picker → quantity → buy buttons → [popup] → icon-with-text → 4× collapsible tab.

    | Template | Sections (disabled in *italics*) | US override |
    |---|---|---|
    | `product.json` | main (15 blocks; popups `pack_pricing_details`, `sizing_and_returns_popup`), product-groups, ds-product-feature-callout, as-seen-on, video, custom-liquid (mobile ATC), apps (Okendo), custom-liquid (mobile ATC #2), brand-statement, product-faq, related | Disables as-seen-on, moves it after main; adds a *disabled* Klaviyo popup (form VBWPCY) for 14 hardcoded product IDs |
    | `product.no-reviews.json` | main (14, has Okendo stars), product-groups, as-seen-on, feature-callout, video, *custom-liquid ×2*, *collapsible-content*, *apps*, brand-statement, product-faq, related | none |
    | `product.short-productpage.json` | main (13, no popup), as-seen-on, *collapsible-content*, apps (Okendo), custom-liquid (mobile ATC), brand-statement, product-faq, related | Disables as-seen-on; icon_with_text image_1 → `Free_Shipping_From_PA.png` |
    | `product.socks.json` | main (14), product-groups, as-seen-on, custom-liquid (socks description), video, custom-liquid (mobile ATC), *collapsible-content*, apps (Okendo), custom-liquid (mobile ATC), brand-statement, product-faq, related | Same as short |
    | `product.v2-selfgift.json` | main (15; `size_label`/`size_note`, `checklist: true`, price 17/15px, `cfg` popup), product-groups, feature-callout, *custom-liquid (Easter egg)*, video, as-seen-on, product-faq, custom-liquid (mobile ATC, pt 32), *collapsible-content*, apps (Okendo), custom-liquid (mobile ATC), brand-statement, related | none |
    | `product.gift-card-product.json` | main (7 blocks, `hide_variants: true`, zoom none, recipient form), as-seen-on, related-products (Dawn) | Disables as-seen-on |

    - `translations_pdp` has 65 references in templates; also `translatable_content_single_line_text`. Same dynamic sources work in Horizon block settings.
    - Market overrides are 4 `.context.us.json` files.
    - Structured data (`{{ product | structured_data }}`, `:1076`) is native in `product-information.liquid:1-3`.

## Other product sections

- **Featured product on the Black Friday article** reuses our picker, gallery and calculator button, so we build the picker once as a reusable block.
- **Dawn's featured product section** is used on the Easter-egg and upselling pages (and a disabled sizing-calculator page). Horizon's equivalent covers it (✅ ½ day), unless those pages are retired.
- **Removed:** the mobile "Add to cart" jump buttons (replaced by the sticky bar), disabled collapsible-content and custom-liquid sections, an orphaned "Bundle and Save" block, unused Dawn blocks and Dawn's product scripts (🗑️).

??? note "Technical details"
    - `sections/manmade-featured-product.liquid` (`article.bfcm`) reuses `manmade-product-variant-picker`, `manmade-product-media-gallery`, `manmade-sizing-calculator-button`.
    - `sections/featured-product.liquid` (Dawn, 1,501 lines, 18 changed): `page.easter-egg` (product `white-pair-of-socks`), `page.upselling-page` (`the-boxer-brief-old`), `page.sizing-calculator` (disabled).
    - `featured_bundle` block: schema only (`:3204-3214`), no render branch.
    - Unused schema blocks: `price`, `sku`, `inventory`, `description`, `share`, `popup`, `rating`, `complementary`, `support-icons`, `@app`.
    - Dawn's quick add expects `<product-info>`, so it would break against `manmade-main-product`; quick add is `none` on all collection templates. `main-product` (deleted on the tidy branch) wasn't referenced by any JS; Horizon's quick add uses `section-rendering-quick-add`.

## Horizon improvements we'll accept

- The **sticky add-to-cart bar** instead of our mobile jump buttons.
- **Click-to-zoom** instead of hover magnify, plus Horizon's mobile gallery dots/counter and optional large first image.
- **Smoother variant updates** (less layout shift, focus kept) instead of Dawn's swap.
- **Combined listings** in the picker, if we remodel the data.
- **Native colour swatches** instead of the swatch metaobject (needs data migration).
- Native accordion icons; optional inventory, SKU, line-item property and review blocks for later.

## Decisions needed

1. **"Select your size" or preselect?** Keeping no preselected size costs 1–2 days of custom work and changes how the sticky bar behaves.
2. **Product groups or combined listings?** Combined listings save about 3–5 days of picker code but need Shopify Plus, the app and a catalogue remodel, and may not fit six-option families ([decisions](decisions.md), D1).
3. **Native colour swatches?** Migrating swatch data lets us drop the swatch metaobject and its custom code.
4. **Move hardcoded lists into product data?** The default-variant product lists and the sizing calculator's product map would then be editable by merchandisers instead of developers.
5. **Product-group swap scope:** should switching product also refresh the sections below (callout, video, FAQ, reviews), as Horizon's combined listings do?

## Open questions

1. Which products use which template, and which product fields are actually filled in (bundle order, pack, size spec, extended media, featured image, colour swatch, "New" badge, title badge)? Unused features can be retired. This needs an admin export.
2. Are `SS102-BLK-3XL` / `SS102-BLU-3XL` still "coming soon"? Are the old boxer brief product, the Easter-egg page and the disabled US Klaviyo popup still needed?
3. Does any grouped product use the "short" template, where its extra options don't work?
4. Should products with no video really show the fallback YouTube video?
5. Which products should the cart suggest with each product? (Complementary products for the cart upsells; see [Apps](apps.md#cart).)
6. Is the FAQ product field a text handle or a metaobject reference?
7. Should the sizing calculator be testable off the live domain? Today it returns fake data there.

??? info "Full technical inventory"
    **Snippets, JS and CSS**

    | Name | Purpose | Verdict |
    |---|---|---|
    | `manmade-product-variant-picker` (247), `-variant-options` (283), `-variant-custom-option` (129), `manmade-input-pack/-size/-sock-styles` | Custom picker | 🛠️ |
    | `manmade-input-swatch`, `manmade-swatch`, `swatch-for-custom-option`, `component-manmade-swatch.css` (24) | Metaobject swatches + New badge | 🧩 / 🗑️ if migrated |
    | `manmade-sizing-calculator-button` (167), `-v2` (447), `section-manmade-sizing-calculator-v2.js` (398) | Calculator | 🛠️ |
    | `manmade-sizing-guidance-card` (66) | Guidance card | 🧩 |
    | `manmade-buy-buttons` (263) | Size logic, Coming soon, Shop Pay banner, pickup | 🛠️ logic / ✅ rest |
    | `manmade-inline-popup` (155), `component-manmade-inline-popup.css` (164), `component-manmade-modal.css` (65) | Popups | 🧩 / 🛠️ |
    | `icon-with-text` (modified Dawn) | Trust row | 🧩 |
    | `icon-accordion` (192) | Accordion icons | 🗑️ |
    | `manmade-product-media-gallery` (394), `manmade-product-thumbnail` (174), `manmade-media-gallery.js` (108) | Gallery; port only metafield logic | 🧩 |
    | `manmade-price` (134) | Price without "From" | ✅ (Horizon `price`) |
    | `product-media-modal`, `product-modal.js`, `magnify.js` | Dawn zoom | 🗑️ |
    | `ds-product-feature-row`, `ds-product-feature-callout.css` | Feature callout | 🛠️ |
    | `manmade-product-info.js` (443) | Dawn `product-info.js` fork: option remap, Coming soon, cross-product swap, Section Rendering API updates | 🗑️ (re-implement remap + Coming soon only) |
    | `manmade-custom-option.js` (482) + `.css` (52) | Product-group logic | 🛠️ (🗑️ with combined listings) |
    | Dawn `product-info.js` (loaded at `:148` but unused), `product-form.js`, `pickup-availability.js`, `recipient-form.js`, `price-per-item.js`, `show-more.js` | Dawn plumbing | 🗑️ |
    | `global.js` (modified: `viewTransition` swap, modal scroll lock below 990px only, DeferredMedia resume) | Dawn runtime; re-check scroll-lock preference on Horizon dialogs | 🗑️ |
    | `section-main-product.css` (+90), `section-main-product-support.css` (37), `component-product-variant-picker.css` (+67) | Product styling; port the intent, not the code | 🧩 |
    | `manmade-brand-statement.css` (90) | Section CSS | 🧩 |
    | `manmade-card-swatch.js` (41), `manmade-card-product-v3` (793) | Related-product cards | see [Collection & cart](collection-and-cart.md) |

    `manmade-main-product.liquid` is 3,403 lines (about 1,150 of markup and script; schema from `:1151`), a fork of Dawn `main-product` 15.0, with custom element `<manmade-product-info>`. Lots of inline CSS with hardcoded fonts and colours (Acumin, Apercu, `#04273f`). Settings in use: `enable_sticky_info`, `price_inline_with_title`, `media_size: medium`, `constrain_to_viewport`, `media_fit: contain`, `gallery_layout: thumbnail`, `media_position: left`, `image_zoom: hover`/`none`, `mobile_thumbnails: hide`, `hide_variants`, `enable_video_looping`, padding 20/4. Horizon mapping: `product-information` + `_product-media-gallery` + `_product-details`. File references are `path:line` in the manmade repo (Dawn 15.0.0 base, commit `51205de2`; tidy branch commit `c88419d6`); `horizon/…` paths are stock Horizon 4.5.0.

    **Section Rendering API (the way the theme fetches a fresh piece of a page)**

    - `<product url>?section_id=<main>&option_values=<ids>`: variant change (`manmade-product-info.js:186-196`); a different URL fetches the full page and swaps `<main>`.
    - `<product url>?variant=<id>&section_id=<main>`: product-group swap (`manmade-custom-option.js:438-447`).
    - `<url>?variant=<id>&section_id=<main>`: quantity-rules refresh on cart update (`manmade-product-info.js:355-368`).
    - `routes.product_recommendations_url?section_id=…&product_id=…&limit=4`: related products.
    - Horizon: `variant-picker.js` fetch + morph, `product-recommendations` block.

    **Product metafields**

    - `descriptors`: `subtitle`, `description`, `why-we-made-it`, `material`, `support-label`, `product-description`; `misc` (JSON: `bundle.order`, `bundle.prices.min/max`, `title.badge`, `video.hidden`, `product-options[]`); `product-group`; `product-pack` (has-pack, product-option-name, product-option-single-label, product-option-pack-label, units, single-/pack-price-product-reference); `boxer-brief-sizes`, `sock-sizes` ({product-option-name[], sizes}); `size-spec` (JSON map option → `product-size-spec` handle); `sock-style-option-name`; `color-swatch`; `show_sizing_calculator`, `sizing_guidance`, `featured-pdp-image`, `extended-media`, `pages`, `has-cfg`, `product-faq-group`.
    - `custom`: `care-guide`, `hide_spi_banner`, `new_color_badge`, `feature_callout`, popup keys `pack_pricing_details`, `sizing_and_returns_popup`, `cfg`.
    - `video-section`: `heading`, `source`, `description`.
    - `reviews`: `rating`, `rating_count` (only in the unused `rating` block).

    **Metaobjects:** `translations_pdp`, `translatable_content_single_line_text`, `custom-product-options`, `product-size-spec`, `product-faq-group`, `inline_popup`, `section_feature_callout` / `product_feature`.

    **Apps:** Okendo `star-rating` (main, 5 templates) and `reviews-widget` + theme embed; Back in Stock Customer Alerts (injects `#BIS_trigger`); Upcart cart drawer embed; Klaviyo onsite (US popup, disabled); Shop Pay Installments (`form | payment_terms`); external API `api.manmadebrand.com` (hostname gate `endsWith('manmadebrand.com')`).

    **Locale keys added on the product page:** `products.product.choose_size`, `.soon`, `.wait_list`, `general.new`, `sizing-survey.*`, `sections.manmade-product-faq.title`, `sections.manmade-as-seen-on.title`, `sections.related-products.title`.
