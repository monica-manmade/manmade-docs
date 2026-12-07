---
icon: lucide/layout-grid
---

# Collection, cart, search & accounts

## In short

This page covers everything a shopper sees between browsing and checkout: collection pages, the product card, search, the cart, customer accounts, the blog, and a few utility pages (404, password, gift card). Horizon handles most of it out of the box: search, the cart page, the blog, 404 and password pages need configuration only. The real work is the **collection grid with Quality Tiles** (review and guarantee tiles mixed in between products) and the **manmade-specific parts of the product card**, both of which need custom building. The cart drawer shoppers see comes from the Upcart app, so it carries over, but we must test it on Horizon. We estimate **about 11–17 developer days** for this area, including testing across markets.

!!! info "Branch scope"
    This page is based on the `refactor/dec-2026-tidy` branch. That branch already deleted the old v1/v2 product grids, card v2, all quick add code and the old list-collections section, so none of those need porting.

## At a glance

| What | On Horizon | Verdict | Effort |
|---|---|---|---|
| Collection grid with Quality Tiles | Horizon's grid can't hold tiles; fork it | 🛠️ Custom build | 3–5 days |
| Mobile "horizontal list" layout | Only used by a US split test | 🛠️ Custom build | 1–2 days (inside grid work) |
| Collection banners, trust badges, rich text | Hero, section and text blocks | ✅ Built in | ½ day |
| Okendo reviews carousel on collections | Re-add the Okendo app block | 🔌 App | ½ day |
| Product card basics (title, price, badges, borders) | Horizon's product card | ✅ Built in | ½ day |
| Card support label, image override, rating | Small custom card blocks | 🧩 Small add-on | 1–2 days |
| Card colour swatches | Native swatches, or a custom block | 🧩 Small add-on or 🛠️ Custom build | ½ day to 3–5 days |
| Filters and sorting | Filters block, just switch on | ✅ Built in | ½ day |
| Search and predictive search | Horizon's search, richer results | ✅ Built in | ½ day |
| Cart page | Horizon's cart section | ✅ Built in | ½ day |
| Cart drawer | Horizon's cart drawer plus our own upsells and free-shipping bar, replacing Upcart | 🛠️ Custom build | 6–10 days, counted on [Apps](apps.md#cart) |
| Dawn's cart drawer and cart popup | Horizon's drawer replaces them | 🗑️ Remove | — |
| Customer account pages | Horizon only supports new accounts | 🗑️ Remove | ½ day (admin switch) |
| Blog and articles | Horizon's blog sections | ✅ Built in | ½ day |
| Blog tag pills and article share | Two small custom blocks | 🧩 Small add-on | 1 day |
| All-collections page | Small fork for paging and hiding | 🧩 Small add-on | ½–1 day |
| 404, password, gift card pages | Horizon's own pages | ✅ Built in | ½ day |

## Collection grid and Quality Tiles

**What it does today.** All four collection templates use one custom grid section. On Shop All (and its split-test copy) four **Quality Tiles** sit between the product cards: review quotes, a guarantee tile, stars, images and buttons. Each tile has its own position at each screen size, and its text comes from translated store content. The grid shows 16 or 36 products per page with numbered pages. Filters, sorting and quick add are all switched off.

**On Horizon.** Horizon's collection section only renders filters and product cards; it has no place for extra tiles in the grid. We'd **fork it into a custom section** that reuses Horizon's grid, filters and card unchanged and adds a Quality Tile block. The tiles also need the design-system button styles ported (see [Design system](design-system.md)). Horizon's column settings are approximate rather than our exact 2/3/4/5 steps; we'll accept that or add a little CSS.

**Verdict:** 🛠️ Custom build, 3–5 days (4–5 days with the list layout and market overrides).

**Risks.**

- A forked section doesn't get Horizon updates automatically; we'll keep the fork thin.
- Horizon offers **infinite scroll**. Each loaded page restarts the tile positions, so infinite scroll must stay off on tiled pages, or the fork must calculate positions per page.
- Today the tiles appear on every page of results. We need to decide if that should continue.
- US market overrides change tile order, so the new block settings must keep the same names for them to keep working.

**Mobile horizontal list layout.** One layout option shows phones a single product per row (photo left, details right). Only the US version of the Shop All split-test template uses it. It needs custom CSS against Horizon's card: 🛠️ Custom build, 1–2 days inside the grid work. If the Shoplift test has ended, we can drop both the layout and the test template (saves about 1 day).

??? note "Technical details"
    - Section: `sections/manmade-main-collection-product-grid-v3.liquid` (813 lines, forked from Dawn `main-collection-product-grid`). Used by `collection`, `collection.gift-card-collection`, `collection.shop-all`, `collection.shop-all-split-b` plus US/CA contexts.
    - Products get `order: forloop.index` (v3:260-262); tiles get a CSS `order` per breakpoint, mobile/750/1400/1800px (v3:279-285; tile snippet 292-335). Columns 2/3/4/5, 2400px max (v3:115-131).
    - Tiles: `quality_tile` section blocks (schema ~l.524-760), `snippets/manmade-quality-tile.liquid` (442 lines), `assets/verified.svg`, `ds-button` classes. Settings in use: `order*` ×4, `image`, `review`, `author`, `url`, `enable_stars`/`stars`, colours, `text_size`, `gap`; US split-b adds `image_position: above`, `heading`, `heading_size: tile-mid`. Unused: `background_image`/overlay, `badge_label`, `button_label`.
    - Tile text from metaobject `metaobjects.translations_shop_all.*` (store data, works as a dynamic source).
    - Horizon `sections/main-collection.liquid:46-77` renders only the static `filters` and `_product-card` blocks.
    - List layout: `mobile_layout` setting + CSS v3:70-105, 247; only `collection.shop-all-split-b.context.us.json` sets `mobile_layout: "list"`.
    - Template settings: `products_per_page` 16/36, `image_ratio: adapt`, `show_rating` true (false on gift card), `quick_add: none`, `enable_filtering`/`enable_sorting: false`, `color_swatch_label: ""` everywhere.
    - Gift-card collection hides prices with custom CSS `.price{display:none}`; on Horizon, remove the `price` block instead.

## Collection banners and supporting sections

**What it does today.** The default collection page has a plain title and description banner. Shop All has a photo banner with a separate cropped image for mobile. Below the grid sit a row of four trust badges (Shop All only), an SEO text block and an Okendo reviews carousel.

**On Horizon.** The plain banner becomes a section with text blocks linked to the collection. The photo banner becomes Horizon's hero, which supports a separate mobile image; the mobile crop needs re-tuning because Horizon switches to mobile at 750px instead of 990px. Trust badges become a section of four groups (a 2×2 phone grid may need a CSS tweak). The reviews carousel is the Okendo app block, re-added.

**Verdict:** ✅ Built in (banners, badges, text), 🔌 App (reviews carousel). About 1 day together.

??? note "Technical details"
    - `main-collection-banner` (stock, 78 lines): collection + gift-card templates; template custom CSS centres and uppercases. Horizon: `section` + `text` blocks with `{{ closest.collection.title }}` as in horizon `templates/collection.json`.
    - `sections/manmade-main-collection-banner.liquid` (241 lines): `image_source: custom`, `custom_image`, `mobile_image` (<990px, l.97-107), `show_collection_description`; 3 custom-CSS mobile crop rules (object-position right bottom, 110–145% scale). Horizon: `hero` with `image_1` + `custom_mobile_media`/`image_1_mobile`.
    - `sections/manmade-trust-badges.liquid` (174 lines, schema name "Manmade - As Seen On") + `assets/section-manmade-trust-badges.css` (84 lines); text from metaobject `translations_shop_all`.
    - `rich-text` with metaobject heading/text; `apps` sections with Okendo `reviews-carousel` on all 4 collection templates.

## Product card

**What it does today.** The same card appears on collection pages, in product rows on the cart, 404 and article pages, and in related products on the product page. Besides title, price and sale/sold-out badges, it has four manmade-specific features driven by metafields (extra product data stored in Shopify admin):

1. a **support label** badge over the photo;
2. an optional **first-image override**;
3. **colour swatches** built from our own swatch data, including a "bundle links" mode that links to separate colour products (e.g. 2-Pack Pant);
4. the **Okendo star rating**.

**On Horizon.** Horizon's card covers the basics, plus an image carousel and swatches that switch the card photo, which we'll accept. The support label is a small custom card block. The image override needs a small change to Horizon's card gallery, or we drop it if no product uses it. The rating works natively if Okendo writes Shopify's standard review fields or its app block works inside a card; otherwise a few lines of custom code. Because this card is shared, **building it once fixes every product row on the site.**

**Swatches are the biggest card decision.** If we move swatch data to **Shopify's native swatches** and **Combined Listings** (Shopify's way of showing separate products as one product with options), Horizon handles them with almost no code. If we keep our own swatch data, we need a custom swatch block (about 2 extra days). Either way the "Colours:" / "Colors:" label needs a tiny text block.

**Verdict:** 🧩 Small add-on (support label, image override, rating), 🧩 Small add-on or 🛠️ Custom build (swatches). 2–5 days in total depending on the swatch decision.

??? note "Technical details"
    - Card: `snippets/manmade-card-product-v3.liquid` (794 lines). Also rendered by `featured-collection` (cart, 404, article, five content pages) and `manmade-related-products` (product page).
    - Support label: metafield `descriptors.support-label`, `snippets/manmade-card-product-support.liquid` (40 lines), card v3:246-252. Horizon: custom `card-support-label` theme block (or `custom-liquid` + CSS) absolutely positioned over the gallery.
    - Image override: `descriptors.extended-media` (list with `pos`, `image`), card v3:205-211. Needs an override in `_product-card-gallery` / `card-gallery`.
    - Swatches: `snippets/manmade-card-swatches.liquid` (138 lines, also used by `ds-shop-card`) reading `descriptors.color-swatch` (metaobjects with `field-name`, `swatches` → `name`/`image`/`color`); modes `single` (`assets/manmade-card-swatch.js`, 41 lines, swaps a hidden variant image) and `bundle-links`. Native route: option values linked to `shopify.color-pattern` metaobjects; combined listings via `product_option_value.product_url` (horizon `snippets/variant-swatches.liquid:127-142`). Label keys `general.colors` / `general.colors_us`.
    - Rating: `card_product.metafields.okendo.StarRatingSnippet` (card v3:369). Horizon `review` block reads `reviews.rating` / `reviews.rating_count`; `_product-card` accepts `@app` and `custom-liquid`. Card CSS hides `.oke-sr-label-text` below 750px.
    - Price: `snippets/manmade-price.liquid` (134 lines) → Horizon `price` block (minor formatting differences accepted). Sale/sold-out badges: card v3:721-737 → Horizon gallery badges.
    - Borders: 0.5px #dadada, radius 4, uppercase 22px title (template `custom_css` + v3 `<style>` l.30-66). Horizon border minimum is 1px.
    - Secondary image on hover isn't passed by the grid; `card-product.liquid` (stock card, 3-line change) not needed.

## Filters, sorting and quick add

**What it does today.** Filters and sorting are off on every collection page and on for search. Quick add is off and its code is already deleted.

**On Horizon.** Horizon's filters block covers this; we switch it on wherever wanted. Horizon's quick add is **on by default**, so we must decide to keep it (likely an improvement) or turn it off.

**Verdict:** ✅ Built in, ½ day. Decision needed on quick add.

## Search

**What it does today.** A stock search results page (four columns, filters and sorting on, no ratings) and a predictive search dropdown.

**On Horizon.** Horizon's search page and search modal replace both, and also show collections, pages and articles in results. This is an improvement we'll accept.

**Verdict:** ✅ Built in, ½ day.

??? note "Technical details"
    - `main-search` (stock) + `snippets/facets.liquid` (swaps in `component-manmade-swatch.css`), `price-facet`, `swatch-input`, `assets/facets.js`.
    - `sections/predictive-search.liquid` (only an `alt | escape` change), `assets/predictive-search.js`, `search-form.js`; `predictive_search_enabled: true`, vendor/price off.
    - Horizon: `search-header` + `search-results` + `filters` + `predictive-search`.

## Cart

**What it does today.** The cart page is stock (items, subtotal, checkout buttons, a "featured collection" row). The theme is set to a cart drawer, but **the drawer shoppers actually see is the Upcart app's**. Theme code listens to Upcart to refresh the cart count in the header, and refreshes Upcart after the PowerX app updates cart attributes on page load. The theme's own cart popup is never shown.

**On Horizon.** The cart page maps to Horizon's cart section plus a product list. **We replace Upcart with Horizon's own cart drawer** and build the two things we used Upcart for, upsells and a free-shipping bar, as blocks in the drawer and on the cart page. Horizon's cart count updates by itself, so the Upcart glue code goes away. Full estimate on [Apps: build or buy](apps.md#cart).

**Verdict:** ✅ Built in (cart page and drawer basics), 🛠️ Custom build (upsells and free-shipping bar, 6–10 days, counted on the Apps page), 🗑️ Remove (Dawn's drawer and popup). About ½–1 day here for search and the cart page.

??? note "Technical details"
    - Cart page: `main-cart-items` + `main-cart-footer` (stock), `assets/cart.js`; cart note off. Horizon: `main-cart` (`_cart-title`, `_cart-products`, `_cart-summary`) + `product-list`. `cart.context.ca.json` is empty.
    - `cart_type = drawer`; theme still renders `snippets/cart-drawer.liquid` (`layout/theme.liquid:392`).
    - Upcart app embed `upcart-cart-drawer/app-embed` enabled in `config/settings_data.json` `current.blocks`.
    - `window.upcartSubscribeCartUpdated` in `sections/manmade-header.liquid:913-939` (refresh via Section Rendering API — the way the theme fetches a fresh piece of a page — `?section_id=cart-icon-bubble`). Horizon uses the `cart-bubble` snippet and `cart:update` events instead.
    - PowerX `safeUpdateCartAttributes()` → `upcartRefreshCart()` on DOMContentLoaded (`layout/theme.liquid:470-486`).
    - Retire: `cart-notification` snippet/sections/JS, `cart-drawer.js`. `sections/cart-icon-bubble.liquid` markup belongs to [Global](global.md).
    - Horizon drawer: `cart-drawer` (horizon `theme.liquid:153`); our upsell and free-shipping blocks go inside it (see [Apps](apps.md#cart)).

## Customer accounts

**What it does today.** Seven classic account pages (login, register, account, orders, addresses, etc.), all stock Dawn with no customisation. The header account icon opens Rivo's account pop-up, which we're dropping (see [Apps](apps.md#accounts)).

**On Horizon.** Horizon has **no classic account pages**; it supports only Shopify's new customer accounts. Nothing custom is lost. If the store is still on classic accounts, switching in Shopify admin is a prerequisite. We must check that AfterShip works with new accounts. The account icon opens our own account panel instead of Rivo.

**Verdict:** 🗑️ Remove the classic pages, plus an admin switch. ½ day.

??? note "Technical details"
    - `templates/customers/*.json` + `main-account`, `main-activate-account`, `main-addresses`, `main-login`, `main-order`, `main-register`, `main-reset-password` (all stock, no blocks).
    - Horizon header uses `<shopify-account>` (horizon `snippets/header-actions.liquid:85`).
    - Rivo: account icon `href="#rivo"` (`manmade-header.liquid:524,555`); owned by [Global](global.md). Can't tell from the repo which account type the store uses.

## Blog and articles

**What it does today.** A blog index with tag filter pills (with French tag names), and three article templates: standard, BFCM (with a featured product) and one with a product row. All articles have a share button.

**On Horizon.** Horizon's blog and article sections cover the basics with a different layout, which we accept. Tag pills become a small custom block. Horizon has **no share block**, so we build a small one or drop it. The BFCM featured product is covered in [Product page](product-page.md).

**Verdict:** ✅ Built in, plus 🧩 Small add-on for tags and share. About 1 day.

??? note "Technical details"
    - `main-blog` (stock + `{% render 'manmade-blog-tags' %}`), `snippets/manmade-blog-tags.liquid`, metafield `blog.metafields.descriptors.tags` (JSON `{lang:{tag:label}}`). Horizon `main-blog` accepts `@theme` blocks.
    - `main-article` (stock): featured image off, title + date, content, share (`share-button.js`). Horizon: `main-blog-post`.
    - Templates: `article.json`, `article.bfcm.json` (+ `manmade-featured-product`), `article.blog-featured-collection.json` (+ `featured-collection` → Horizon `product-list`).
    - `featured-blog` is unused → remove (Horizon `featured-blog-posts` exists if needed).

## All-collections page

**What it does today.** The /collections page lists collections alphabetically, 30 per page, and hides any collection flagged "skip".

**On Horizon.** Horizon's version shows at most 20 collections, with no paging and no hiding. We'd write a thin fork, or replace it with a hand-picked collection list.

**Verdict:** 🧩 Small add-on, ½–1 day.

??? note "Technical details"
    - `sections/manmade-main-list-collections.liquid` (150 lines = stock + skip filter on `collection.metafields.descriptors.title.value.skip`, l.32-49); alphabetical, square.
    - Horizon `main-collection-list`: `assign max_items = 20`, no pagination, no sort, no filter.

## 404, password and gift card pages

**What it does today.** The 404 page is a text block with a "Contact us" button, a divider and a product row. The password page is a stock email signup. The gift card page is stock.

**On Horizon.** Horizon's own 404 (text, button, divider blocks plus a product list), password and gift card pages cover these.

**Verdict:** ✅ Built in, ½ day.

??? note "Technical details"
    - `404.json`: `main-404` disabled; `rich-text`, `custom-liquid` (`<hr>`), `featured-collection` (everyday-essentials, metaobject swatch label).
    - `password.json`: `email-signup-banner`; `layout/password.liquid` is stock + Shoplift snippet → Horizon `password` section + `email-signup` block.
    - `templates/gift_card.liquid`: stock.

## Market overrides

US and Canada have their own versions of some templates. In the US, both Shop All templates reorder the tiles; the split-test template also uses the mobile list layout, changes a tile's content and adds custom CSS. The Canada overrides do nothing. Market overrides keep working on Horizon, but **must be recreated against the new section and block names**. We include this in the 1.5–2 days of multi-market testing.

??? note "Technical details"
    - `collection.shop-all.context.us.json`: tile order. `collection.shop-all-split-b.context.us.json`: `mobile_layout: "list"`, tile 1 image-above + heading "Comfort and fit guarantee", tile reorder, 4 custom CSS rules.
    - `collection*.context.ca.json`: `color_swatch_label: ""` (no-op). `cart.context.ca.json`: empty.

## Effort summary

| Work | Effort |
|---|---|
| Grid fork, Quality Tiles, list layout | 4–5 days |
| Product card blocks and swatches | 2–5 days |
| Banners, trust badges, text, app blocks | 1 day |
| Search and cart page | ½–1 day |
| Blog tags, share, articles | 1 day |
| All-collections page | ½–1 day |
| 404, password, gift card | ½ day |
| Market overrides and multi-market testing | 1.5–2 days |
| **Total** | **about 10–16 days** |

Moving swatches to native swatches and Combined Listings saves about 2 days.

## Horizon improvements we'll accept

- The product card **image carousel**, and swatches that switch the card photo.
- **Predictive search** and search results that include collections, pages and articles.
- **Infinite scroll** on collection and search pages, where there are no Quality Tiles (unless the grid fork handles paging).
- Horizon's badge styling, cart page, blog grid and article layouts.
- Horizon's **filters block**, if we ever switch filters on for collections.
- Approximate column counts instead of our exact breakpoints.

## Decisions needed

1. **Swatches: native or custom?** Moving to native swatches and Combined Listings means less code and fits Horizon, but needs product data work. Keeping our own swatch data costs about 2 extra development days.
2. **Quick add: on or off?** Horizon turns it on by default; today it's off. It changes how shoppers add to cart from collection pages, and must work with the cart drawer.
3. **Quality Tiles on every page or page 1 only?** This decides whether we can use infinite scroll on Shop All.
4. **Keep the mobile list layout and split-test template?** Only worth porting if the Shoplift test is still running; dropping them saves about 1 day.
5. **Blog tag pills and article share: keep or drop?** Each is a small build; dropping them saves about 1 day.
6. **Gift-card collection prices:** remove the price from that template's card instead of hiding it with CSS (simpler, nothing to maintain).

## Open questions

1. How many products use the "bundle links" swatch mode (e.g. 2-Pack Pant)?
2. Does any product still use the card first-image override? If not, we drop it.
3. Does Okendo write Shopify's standard review fields, and does its star-rating app block render inside a Horizon card?
4. What does Upcart do for us besides upsells and the free-shipping bar? (See [Apps](apps.md#cart).)
5. Is the store already on new customer accounts? Does AfterShip need changes?
6. Is the Shoplift Shop All split test still running?
7. How many collections must /collections show (Horizon's limit is 20), and is the page linked anywhere?

See the [overview](../index.md) for totals across all areas, the [section matrix](section-matrix.md) for every section in one table, and [decisions](decisions.md) for the consolidated decision log.

??? info "Full technical inventory"
    **Templates.** `collection.json`, `collection.gift-card-collection.json`, `collection.shop-all.json`, `collection.shop-all-split-b.json` (Shoplift variant B), `search.json`, `cart.json`, `list-collections.json`, `blog.json`, `article.json`, `article.bfcm.json`, `article.blog-featured-collection.json`, `404.json`, `password.json`, `customers/*.json` (7), `gift_card.liquid`. `featured-collection` is used on 8 templates: 404, cart, one article, five content pages.

    | Snippet / JS / CSS | Needed on Horizon? | Verdict |
    |---|---|---|
    | `manmade-card-product-v3` (794) | Rebuilt as `_product-card` config + 2–3 small blocks | 🧩 / 🛠️ |
    | `manmade-card-swatches` (138), `manmade-card-swatch.js` (41) | Only if the custom swatch model is kept | 🛠️ or 🗑️ |
    | `manmade-card-product-support` (40) | Yes, as a theme block | 🧩 |
    | `manmade-price` (134) | Not for cards (Horizon `price`); still used by menu + product page | ✅ |
    | `manmade-quality-tile` (442), `verified.svg` | Yes, as a `quality-tile` block | 🛠️ |
    | `manmade-card-product` (v1) | Still used by `related-products` ([Product page](product-page.md)) | — |
    | `card-product`, `facets`, `price-facet`, `swatch-input`, `facets.js`, `component-facets.css`, `component-manmade-swatch.css` (24), `pagination` | No | ✅ |
    | `quick-order-list.*`, `quantity-popover.*`, `product-form.js` (quick-add files already deleted) | No | 🗑️ |
    | `manmade-blog-tags` | Yes, as a theme block | 🧩 |
    | `cart-drawer`, `cart-drawer.js`, `cart.js`, `component-cart*.css` | No (Horizon cart) | 🗑️ / ✅ |
    | `cart-notification`, `cart-notification.js` | No | 🗑️ |
    | `predictive-search.js`, `search-form.js`, `component-predictive-search.css` | No | ✅ |
    | `template-collection.css`, `component-card.css`, `component-price.css`, `component-collection-hero.css`, `section-manmade-trust-badges.css` | No | ✅ |
    | Locale keys `general.colors`, `general.colors_us`, `general.quality_tile.*`, `general.shop_now` (all locales incl. fr) | Copy into Horizon locales | 🧩 |

    **Data dependencies.**

    - Product metafields `descriptors.color-swatch`, `descriptors.extended-media`, `descriptors.support-label`; `okendo.StarRatingSnippet`.
    - Collection metafield `descriptors.title` (metaobject with `skip`); blog metafield `descriptors.tags`.
    - Metaobjects `translations_shop_all.translations.*`, `translatable_content_single_line_text.colour` (dynamic sources in template JSON; re-bind in Horizon templates).
    - Apps: Upcart (embed + JS API), PowerX (`powerx-functions` embed), Okendo (card rating, `reviews-carousel` blocks, settings embed), Rivo (embed), Shoplift (`snippets/shoplift.liquid` in theme and password layouts).
    - Section Rendering API calls today: `cart-icon-bubble`, `cart-drawer`, `main-cart-items`, `predictive-search`, `pickup-availability`, `ds-recently-viewed-card`, facets. All but `ds-recently-viewed-card` are replaced by Horizon's own; only the Upcart bubble glue must be rewritten.
