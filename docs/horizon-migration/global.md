---
icon: lucide/globe
---

# Global: layout, header, footer, settings & apps

## In short

This page covers the parts of the site that appear on every page: the header and announcement bar, the footer, fonts and colours, tracking scripts, apps, and translations. Horizon handles most of the basics in the theme editor: the logo, desktop menu, sticky header, rotating announcements, footer columns, social and payment icons. We need custom work for four things Horizon doesn't have: the CA↔US store switcher with its automatic redirect, the mobile menu's product cards, the announcement countdown, and a bridge that makes Horizon use our own fonts and design tokens. Apps mostly just need switching back on. Expect **about 10–15 developer days** for this area, not counting the page templates, product page and collection page.

!!! info "Branch and market scope"
    This page is based on the **`refactor/dec-2026-tidy`** branch. That branch has already deleted 30 unused sections, 21 page templates (all landing pages, the old Wonderment order tracking and careers pages), their 14 market override files and their assets. **UK and EU markets are out of scope.** We only cover the CA store (English/French) and the US store (English/Spanish). UK/EU override files and behaviour are dropped, not ported.

    See the [overview](../index.md) for totals and the [section matrix](section-matrix.md) for every section in one table.

| What | On Horizon | Verdict | Effort |
|---|---|---|---|
| Tracking scripts and app glue in the layout | Copy our snippets into Horizon's layout | 🧩 Small add-on | 1–2 days |
| Fonts (Acumin, Apercu) and design tokens | Horizon ignores our fonts unless we bridge them | 🧩 Small add-on | 2–3 days (with settings) |
| Colour schemes | Gone; each section picks its own colours | 🧩 Small add-on | Per template rebuild |
| Header layout, desktop menu, sticky header | Built-in settings | ✅ Built in | ½ day |
| Mobile menu with product cards | Horizon's menu can't show our product cards | 🛠️ Custom build | 1–2 days |
| CA↔US store switcher and redirect | No equivalent | 🛠️ Custom build | 1–2 days |
| Account icon opens Rivo's account pop-up | Rivo dropped; the icon opens our own account panel (see [Apps](apps.md#accounts)) | 🛠️ Custom build | Counted on Apps |
| Cart count | Horizon's own cart count; no Upcart listener needed | ✅ Built in | – |
| Rotating announcement messages | Built-in announcement bar | ✅ Built in | ½ day |
| Announcement countdown timer | No timer in Horizon | 🛠️ Custom build | 1–2 days |
| Footer | Built-in blocks plus a thin style file | ✅ Built in + 🧩 | About 1 day |
| Apps (Okendo, Klaviyo, Gorgias…) | Re-enable and re-add; Upcart and Rivo replaced (see [Apps](apps.md)) | 🔌 App | ½ day |
| Checkout and account wording, custom translations | Copy our keys into Horizon's language files | 🧩 Small add-on | About 1 day |
| Per-country overrides | Same platform feature; re-enter per template | ✅ Built in | Per template rebuild |
| Old Dawn files and leftovers | Replaced by Horizon | 🗑️ Remove | – |

**Effort breakdown (about 9–14 days):** header, mobile menu, switcher and redirect about 3–4 days; announcement bar and countdown about 1½ days; fonts, tokens and settings 2–3 days; layout, tracking scripts and app glue 1–2 days; footer about 1 day; translations and metaobjects about 1 day; cross-store testing 1–2 days.

## The five big risks

1. **The CA↔US switcher and geo-redirect.** Horizon's language/country picker only switches markets inside one store. Ours jumps between two separate stores. We have to rebuild this.
2. **The cart.** The cart drawer people actually see is the Upcart app, and our theme has hand-written glue for it (cart count, cart refresh, PowerX cart tags). We're replacing Upcart with our own features in Horizon's cart drawer (see [Apps](apps.md#cart)); the PowerX refresh must point at Horizon's cart instead.
3. **Fonts and colours.** Today our design-system fonts quietly override Dawn's everywhere. On Horizon **that stops happening**, because Horizon names its font settings differently. We must connect them on purpose. Dawn's colour schemes don't exist on Horizon, so every section that uses one (38 places on the tidy branch) gets re-coloured by hand.
4. **Text sizes.** Dawn shrinks the browser's base text size so that `1rem` equals 10px. Horizon doesn't, so `1rem` is 16px. Any old Dawn-era CSS copied across would render **1.6× too big**. Our design-system CSS uses pixels and is safe (with one small exception).
5. **Content stored against the Dawn theme.** 155 section-level custom CSS rules (in 78 live sections), plus any French/Spanish translations of section settings done in the Translate & Adapt app, belong to Dawn's sections and won't carry over. We've already moved most translatable copy into shop-level metaobjects (store-wide content records), which reduces this risk. The Horizon build must keep reading them.

**One codebase, two stores.** The same theme code runs on both the CA store (manmadebrand.com) and the US store (us.manmadebrand.com). The Horizon build has to be deployed to and tested on both.

??? note "Technical details"
    - CA store: `0fbadf-2` (en/fr). US store: `7b122d-64` (en/es). Evidence: `snippets/manmade-converge.liquid:15-21`, `snippets/manmade-kingstarmedia.liquid:1,14`, `snippets/manmade-hreflang.liquid:1,33` branch on `shop.permanent_domain`. `*.context.us.json` files can only apply on the US store.
    - Dawn base is commit `51205de2` (Dawn 15.0.0); Horizon reference is stock Horizon 4.5.0. Tidy branch commit `c88419d6`.
    - Root size: Horizon `base.css` has no root font-size override. 177 manmade files contain `rem` (base.css additions, inline header/announcement styles, `platform_customizations.custom_css`). DS exception: `assets/ds-split-hero.css:165` (`2rem`).
    - Dawn scheme references in live templates on the tidy branch: scheme-1 ×24, scheme-2 ×11, scheme-4 ×2, scheme-3 ×1.
    - Metaobjects carrying translatable copy: `translations_home_page`, `translations_pdp`, `translations_shop_all`, `translations_global`.

## Layout: scripts, pixels and site-wide code

**What it does today.** The main layout file loads our fonts, the design-token file, and a set of hand-added scripts: the Shoplift A/B testing loader, Microsoft Clarity, Converge, Amazon Ads (via KingStar Media) on CA, Cannella Media on US, AppLovin, Mapbox on the store-locator page, and cross-store hreflang tags (which tell Google about the CA and US versions of each page). It also runs two small PowerX/Upcart cart scripts on every page. The password page also loads Shoplift.

**On Horizon.** Each snippet is copied across and rendered from Horizon's layout. Most of them don't depend on the theme at all. Some pixels could move to Shopify's Customer Events (Shopify's built-in place for tracking pixels) instead. Dawn's old cart-drawer files, header scripts and helper strings are dropped. Product-page scripts move into the product sections.

**Verdict:** 🧩 Small add-on, 1–2 days in total. Running Shoplift tests are tied to the theme, so they must be re-created on the new theme.

??? note "Technical details"
    - `layout/theme.liquid` is 490 lines, +183 vs Dawn.
    - **Copy as-is (🧩, ½ day or less each):**
        - Shoplift `{% render 'shoplift' %}` (theme.liquid:5-7, `snippets/shoplift.liquid`, reads `shop.metafields.shoplift.snippet/1/2`). Render first in Horizon's `<head>`, before `view-transition-opt-in`. Also add it to `layout/password.liquid` (password.liquid:4-6 is the only change from Dawn there).
        - Microsoft Clarity tag `f5huh7cw9e` (theme.liquid:355-370), or use the Clarity app / Customer Events.
        - Converge (`snippets/manmade-converge.liquid`, theme.liquid:375-377): `window.__cvg_shopify_info` with product, variant, collection incl. `collection.products | json` (heavy on collection pages) and customer data. Converge also offers a Customer Events pixel.
        - KingStar Media (`snippets/manmade-kingstarmedia.liquid`, theme.liquid:379-381): CA = Amazon Ads pixel, US = Cannella Media.
        - AppLovin Axon (`snippets/manmade-applovin.liquid`, theme.liquid:383-385).
        - hreflang (`snippets/manmade-hreflang.liquid`, theme.liquid:77): CA adds en-US/es-US; US adds x-default/en/fr/en-US/es-US. Reads metaobject `hreflang.ignore-list.misc`.
        - PowerX `_powerx_site` cart attribute POST (theme.liquid:67-75); better as a run-once module.
        - `forceRefreshCart()` on DOMContentLoaded (theme.liquid:471-487): PowerX `safeUpdateCartAttributes`, then `window.upcartRefreshCart`.
        - `ds-recently-viewed.js` on product templates (theme.liquid:49-52), same guarded tag. Horizon's own `assets/recently-viewed-products.js` is a possible reuse; the DS section is ported in [Content and pages](content-and-pages.md).
    - **Move elsewhere:** Mapbox CSS/JS on `page.handle == 'visit-our-store'` (theme.liquid:38-41) → load inside `sections/manmade-map-with-text.liquid`. `manmade-custom-option.js/.css` (theme.liquid:62-65) → product section ([Product page](product-page.md)). `window.variantStrings.soon`, `window.sizeValues` (theme.liquid:428, 453-460) → PDP/sizing sections (Horizon has no `window.variantStrings`).
    - **Keep only if needed:** `Shopify.money_format` (theme.liquid:53-56); no reader found (`manmade-shopify-money.js` is unreferenced).
    - **Drop (🗑️):** global `details-disclosure.js`, `details-modal.js`, `search-form.js` (theme.liquid:46-48); cart CSS ×6, `cart-drawer.js` and `{% render 'cart-drawer' %}` (theme.liquid:311-319, 391-393, 466-468) — superseded by Upcart; set Horizon `cart_type` per Upcart's instructions.
    - **Accept Horizon (✅):** `meta-tags` (stock Dawn); Horizon `sections/password.liquid` / `password-footer.liquid` replace Dawn's password header/footer (only `color_scheme: scheme-1` was set).
    - Fonts and tokens in the layout are covered under [Fonts, colours and theme settings](#fonts).

## Header {#header}

**What it does today.** A navy header with the logo on the left, a centred desktop mega menu (text links, three levels), account and cart icons, and no search box. It sticks to the top on its own while the announcement bar scrolls away, and the logo shrinks slightly once you scroll. On mobile, a menu drawer opens from the right. It shows **product cards** (description, colours, label and Okendo stars) pulled from a navigation metaobject, then collection links, a secondary menu and the account link. The account icon opens the **Rivo loyalty widget** instead of the account page. A flag button lets shoppers jump between the CA and US stores, and first-time visitors are **automatically redirected** to their country's store.

**On Horizon.** Logo position, centred menu, full-width layout, no search and a sticky header are all editor settings. Horizon has no logo-shrink option; we accept that (five lines of CSS if we want it back). Horizon's mobile drawer shows the menu and, optionally, featured products or collections from the menu's own links. It can't read our metaobject, so there are no per-product descriptions, labels, colours or stars. Horizon's country picker only lists the current store's markets and has no redirect.

| Feature | Verdict | Effort |
|---|---|---|
| Logo, centred desktop menu, full width | ✅ Built in | ½ day |
| Desktop mega menu (could use Horizon's collection-image or featured-product styles as an improvement) | ✅ Built in | ½ day |
| Sticky header (logo shrink dropped) | ✅ Built in | ½ day |
| Mobile drawer with metaobject product cards | 🛠️ Custom build | 1–2 days |
| CA↔US switcher plus geo-redirect | 🛠️ Custom build | 1–2 days |
| Account icon opens our own account panel (Rivo dropped; see [Apps](apps.md#accounts)) | 🛠️ Custom build | Counted on Apps |
| Cart count bubble (Horizon's own; no Upcart sync) | ✅ Built in | – |
| Navy colours, DS bottom border, menu type sizes | 🧩 Small add-on | ½ day |
| Organization/WebSite structured data (check it includes social links) | ✅ Built in / 🧩 | ½ day |
| Search off, logo as page heading on the homepage | ✅ Built in | – |

The geo-redirect **skips Googlebot on purpose**: prices differ between the stores, and redirecting Google's crawler caused Merchant Center price problems. Any rebuild must keep that.

**Decision needed:** keep the mobile drawer's product cards, or accept Horizon's simpler drawer (see decisions below).

??? note "Technical details"
    - `sections/header-group.json`: `announcement_bar_yfH6cM` (announcement-bar), then `header` (type `manmade-header`). The modified Dawn `sections/header.liquid` (657 lines) is not used.
    - Settings: `logo_position: middle-left`, `mobile_logo_position: left`, `mobile_nav_position: right`, menu `main-menu`, `menu_secondary: true` (linklist `menu-secondary`), `sticky_header_type: reduce-logo-size`, `enable_header_search: false`, `color_scheme: scheme-2`, customer avatar off, padding 12/8.
    - Layout: `manmade-header.liquid:~150-170` ("NAV CENTER"); full-bleed with `--space-4` / `--space-9` gutters. Horizon: `logo_position: left`, `menu_position: center`, `section_width` full, `_header-logo` / `_header-menu` static blocks.
    - Mega menu: `snippets/manmade-header-mega-menu.liquid` (Dawn 3-level `<details>`, no images) → `_header-menu` `menu_style: text` (or `collection_images` / `featured_products`).
    - Sticky: StickyHeader `manmade-header.liquid:619-734`, logo 85% (lines 27-30), `--border-brand` border (~line 130). Horizon `enable_sticky_header: always` or `scroll-up`.
    - Drawer: `snippets/manmade-header-drawer.liquid` (515 lines), metaobject `navigation-menu[menu_handle]` (`.products` with product/description/colors/label; `.collections` titled from `collection.metafields.descriptors.title`), lines 10-11. `manmade-menu-item.liquid:27-29` adds `data-oke-star-rating`. Inline CSS uses `font-family: acumin` and rem sizes. Port as a snippet hooked into Horizon `snippets/header-drawer.liquid`; `component-manmade-menu-drawer.css` / `component-mega-menu.css` to be rewritten in px.
    - Switcher: `manmade-header.liquid:345-380, 486-520`, `snippets/manmade-localization-form.liquid`, `assets/localization-form-variant.js:48-70` (cross-domain links with a `g-helper` token; replaces stock `localization-form.js`, theme.liquid:337). Also hides itself on UK/EU markets — not ported.
    - Geo-redirect: `manmade-header.liquid:737-909`, uses `browsing_context_suggestions.json` and sessionStorage; skips Googlebot and `/fr`. The `/en-uk`, `/fr-eu` exclusions are dropped. Port verbatim as e.g. `assets/manmade-geo-redirect.js`, loaded from the layout.
    - Rivo: `href="#rivo"` at `manmade-header.liquid:524, 556` → patch Horizon `snippets/header-actions.liquid`.
    - Cart bubble: re-rendered via `section_id=cart-icon-bubble` on `window.upcartSubscribeCartUpdated` (`manmade-header.liquid:912-940`; `sections/cart-icon-bubble.liquid` modified). Horizon uses `<cart-icon>` (`snippets/header-actions.liquid:17-38`) and listens to its own cart events → add a listener that dispatches Horizon's cart update event or re-fetches `header-actions`.
    - JSON-LD: `manmade-header.liquid:944-982`; Horizon's header also outputs ld+json — verify `sameAs` (Horizon has no global social settings).
    - Logo `<h1>` on index: `manmade-header.liquid:401-424`; check `_header-logo` behaviour (DS hero sections own their own h1).
    - Styling: scheme-2 navy, 2.1rem menu items (base.css:3701 → `_header-menu` `type_font_primary_size`), Apercu 12px secondary menu (platform custom_css). Horizon: `background_color_top`, `text_color_top`.
    - Dawn cart notification is unused (`cart_type` is `drawer`) → 🗑️.

## Announcement bar

**What it does today.** A red bar that rotates messages every 5 seconds. CA shows one message; the US store adds a second ("Ships from Pennsylvania · No Surprise Fees"). The text comes from translation keys, with a mobile-only "Shop now" link. A **countdown timer** exists for sales like BFCM, with targeting by product or page, two layouts and an end message. It is currently switched off (last set to end 2026-11-30). A BFCM message block is also disabled.

**On Horizon.** Rotation and speed are built in. Messages become plain text blocks with a link (the whole message becomes clickable), with a US market override file (a per-country version of a template) for the second message and Translate & Adapt or a metaobject for French and Spanish. Horizon has **no countdown**, and its announcement bar only accepts its own private message blocks, so a timer means a custom block or a small custom section in the header group.

**Verdict:** ✅ Built in for messages (½ day); 🛠️ Custom build for the countdown (1–2 days); 🧩 a one-line fix for the holiday-deadlines page that relies on the bar's height (½ day).

**Decision needed:** do we still need the countdown, and if only for BFCM, would a simpler custom-code block do?

??? note "Technical details"
    - Settings: `scheme-3` (red), `auto_rotate`, `change_slides_speed: 5`. Live block `announcement_HHw6Pd` (Liquid, `'general.announcement_bar_text' | t` plus a `large-up-hide` "Shop now" link). Disabled block `announcement_k6gUrc` (BFCM). Timer: `enable_timer: false`, `end_date` 2026-11-30, `timer_label` from `translations_global.offer_ends_in`.
    - `header-group.context.us.json` adds `announcement_LBitX` (`general.announcement_bar_text_us`). `header-group.context.united-kingdom.json` is a dead override and out of scope — dropped.
    - Horizon: `header-announcements` section (`speed` setting) with `_announcement` blocks (`text` inline_richtext, `link`).
    - `.announcement-bar__cta` pill (base.css:3661-3686, uses DS tokens) — no live markup uses it. Accept the clickable message or add a CTA setting.
    - Countdown: `snippets/manmade-countdown.liquid` (137 lines), `assets/manmade-countdown.js` (108 lines), `component-countdown.css`, `announcement-bar.liquid:36-100, 288-357`; fires `countdown:complete`. Port as a custom `_announcement-countdown` block added to the `header-announcements` schema, or a small custom section in the header group.
    - `--announcement-bar-height` ResizeObserver (`announcement-bar.liquid:338-356`). Consumers: mobile localization disclosure offset (base.css:2482, goes away with the header) and `section-manmade-holiday-shipping-deadlines.css` scroll-margin → point at Horizon's `--header-group-height`.

## Footer

**What it does today.** Our design-system footer: navy, four link columns (Shop, About us, Support, Account) that become an accordion on phones with the first one open, a Klaviyo newsletter form, social icons, payment icons, and policy links. CA uses a different Klaviyo form and adds a "Proudly Canadian" seal.

**On Horizon.** Horizon's footer has blocks for all of this: menus with a mobile accordion, social links, payment icons, policies and copyright, images, and app blocks. Klaviyo becomes its app block. The CA form and seal move to a CA override file. Two small differences: Horizon's footer accordion can't open the first group by default, and social links are typed into the block rather than set once globally. A thin stylesheet carries the DS look.

**Verdict:** ✅ Built in, plus 🧩 a small DS stylesheet. About 1 day. The alternative, porting our footer as a custom section (🛠️, 1–2 days), is only worth it if exact DS parity, including the first-open accordion, is required.

??? note "Technical details"
    - `sections/footer-group.json` → `footer` of type `manmade-footer` (490 lines). Stock `sections/footer.liquid` is unused.
    - Columns: `footer-shop-menu`, `footer-aboutus`, `footer-support`, `footer-account`; `default_expanded: first`; accordion below 900px (`ds-accordion.css`). Horizon `blocks/menu.liquid:19-46` `show_as_accordion`; first-open only exists in `_header-menu` (`drawer_accordion_expand_first`).
    - Klaviyo: `<div class="klaviyo-form-UX4EuG">` (`manmade-footer.liquid:127-137`); CA uses `SEJmkN` via `footer-group.context.ca.json`, which also adds image block "proudly-canadian-light.png" (96px). Horizon: Klaviyo `form-embed-block` app block, or `custom-liquid` in a `group`.
    - Social (`manmade-footer.liquid:230-245`) → `social-links` block; payments (`shop.enabled_payment_types`) → `payment-icons`; policies/legal → `footer-utilities` with `footer-policy-list` and `footer-copyright`.
    - Legacy block types `@app` / `text` / `brand_information` / `link` exist for CA context compatibility; none are live except Klaviyo and image. Horizon has `text` / `button` / `@app`.
    - DS look: port the relevant `ds-footer.css` / `ds-text-link.css` rules onto Horizon's footer classes.

## Fonts, colours and theme settings {#fonts}

**What it does today.** We self-host two fonts, Acumin (headings) and Apercu (body), and switch off Dawn's own font pickers. Our design-token file (the shared design-system values for colours, spacing, type and more) loads on every page and, because it uses the same names as Dawn, silently overrides Dawn's typography everywhere. Colours come from six Dawn colour schemes (navy, red, off-white, white, light blue, sky blue). A handful of Dawn-only CSS rules restyle buttons and headings.

**On Horizon.** Horizon only offers fonts from the Shopify font library and uses different variable names, so our fonts won't apply unless we add a small **font bridge** that points Horizon's four font slots and heading sizes at our tokens. The font files live in the store's Files, so they're shared by any theme. Horizon has no colour schemes: there's one colour palette for the theme, and each section picks its own background and text. We load the palette with our 8 DS colours, set the buttons to red, and choose colours per section as each template is rebuilt. Most other settings (buttons, inputs, badges, cards, currency code) map directly. Horizon's page widths (1440/1920/2400px) don't include our 1200px, but DS sections set their own width anyway. The old Dawn custom CSS must be **rewritten, not pasted**.

**Verdict:** 🧩 Small add-on, 2–3 days including settings. Re-colouring sections is carried by each template rebuild.

??? note "Technical details"
    - **Font loading:** Dawn's preconnect/`font_face`/preload are suppressed when `settings.custom_typography` is on (theme.liquid:19-23, 87-94, 321-333). Horizon always runs `font_face` for its 4 pickers (`snippets/theme-styles-variables.liquid:45-100`) — set them to a system stack or accept a small unused download.
    - `assets/fonts.css.liquid` (theme.liquid:308): `@font-face` Apercu 400/500, Acumin 600/700/900 from `file_url` woff2. Copy as-is; add `<link rel=preload>` for Apercu 400 and Acumin 700 (improvement).
    - **Font bridge** (e.g. `snippets/manmade-font-bridge.liquid`, replacing theme.liquid:141-158, rendered after `theme-styles-variables`): `--font-body--family: var(--font-body-family)`, `--font-heading--family: var(--font-heading-family)`, accent → Acumin 900 (`--font-heading-black-weight`), subheading → Apercu 500, plus weights; map `--font-hN--size` to the DS ramp (52/30/17/15/13px aren't offered by `type_size_h1..h6`). Also add `text-size-adjust` and `text-decoration-skip-ink: none` (base.css:3630-3635).
    - **ds-tokens.css** (162 custom properties; theme.liquid:309): load globally on Horizon (e.g. `snippets/stylesheets.liquid`) **before** `color-palette`. Only Horizon collision: `--shadow-popover` (ds-tokens.css:149 vs `snippets/color-palette.liquid:230`); no DS CSS uses it, Horizon does (sorting, hotspots, cart tooltip), so Horizon's value must win (or rename in the DS build). Dawn collisions (`--duration-*` ×8, `--ease-out-slow`, `--font-body/heading-family/weight`) disappear on Horizon.
    - **Custom settings** in `settings_schema.json`: `custom_typography*` (+103 lines; defaults Acumin 700 / Apercu 400) → replaced by the bridge, 🗑️; `card_support_label_color_scheme` (scheme-3, `snippets/manmade-card-product-support.liquid:38`) → colour setting on the custom card ([Collection and cart](collection-and-cart.md)); `display_social_header_drawer` (off) → 🗑️.
    - **Settings mapping (Dawn → Horizon):**

        | Dawn | Horizon |
        |---|---|
        | `logo`, `logo_width: 180` | `logo`, `logo_height` / `logo_height_mobile` |
        | `favicon` (brand square logo) | `favicon` image picker |
        | `type_*_font = assistant_n4` (ignored) | system stack + bridge |
        | `heading_scale` / `body_scale: 100` | `type_size_paragraph`, `type_size_h1..h6` + bridge |
        | `page_width: 1200` | `narrow` (1440px) or override `--narrow-page-width` |
        | `spacing_sections: 0`, grid 8/8 | per-section padding |
        | reveal on scroll off, hover none | `page_transition_enabled`, `card_hover_effect` off |
        | Buttons radius 4, border 1, Acumin 700 uppercase 27px | `button_border_radius_*: 4`, `primary_button_border_width: 1`, `button_text_case_primary: uppercase`; `type_font_button_primary` only offers body/accent (accent = Acumin 900) or CSS. DS buttons unaffected |
        | Variant pills radius 12, border 55% | `variant_button_radius: 12`, `variant_button_border_width`, `palette_variant_*` |
        | Inputs radius 0, border 1 / 55% | `inputs_border_radius: 0`, `input_border_width: 1`, `palette_input_border` |
        | Product/collection/blog cards | card block settings; custom cards in [Collection and cart](collection-and-cart.md) |
        | Popups/drawers borders and shadows (mostly 0) | `popover_*`, `drawer_*` |
        | Badges bottom left, radius 40, sale scheme-5, sold-out scheme-3 | `badge_position`, `badge_corner_radius: 40`, `badge_sale_*`, `badge_sold_out_*` |
        | Social links (global) | footer `social-links` block (no global settings) |
        | `predictive_search_enabled`, `currency_code_enabled: false` | search modal always on; `currency_code_enabled_*` ×4 off |
        | `cart_type: drawer`, no note | `cart_type`, `show_cart_note` per Upcart's instructions |

    - **`platform_customizations.custom_css`** (8 rules: `.button` Acumin 27px uppercase; `.list-menu--secondary` Apercu 12px; `.h0`/`.h1`/`.h2` uppercase and rem sizes; drawer/totals/policy titles uppercase) → use `type_case_h1..h6: uppercase` and font settings; rewrite the rest in px.
    - **Colour schemes** (Horizon 4.5: one `color_palette` setting, no `color_scheme` settings):

        | Scheme | bg / text / button / label | DS token | Uses |
        |---|---|---|---|
        | scheme-1 | #f5f5f5 / #04273f / #d02018 / #fff | `--neutral-off-white`, `--brand-navy`, `--brand-red-600` | 98 |
        | scheme-2 | #04273f / #fff / #D02018 / #fff | `--surface-brand` | 99 (header) |
        | scheme-3 | #d02018 / #fff / #fff / #000 | `--surface-announcement` | 3 (+announcement, sold-out badge) |
        | scheme-4 | #fff / #04273f / #d02018 / #fff | `--surface-primary` | 2 |
        | scheme-5 | #cee5ff / #001d32 / #fff / #334fb4 | none (sale badge) | 2 |
        | scheme-a03c… | #96e6ff / #04273f / #d02018 / #fff | `--accent-blue` | 0 |

    - Palette: navy, red-600, red-700, off-white, white, accent-blue, #cee5ff, black. Buttons red-600 / white, border red.
    - `base.css:3623-3628` defines `--manmade-red: 239,65,54` (#ef4136, DS `--brand-red`) while schemes use #d02018 (`--brand-red-600`); `--manmade-blue/-blue-accent/-red` are used by `manmade-main-product`, `manmade-quality-tile`, `component-manmade-inline-popup.css`, `section-manmade-holiday-shipping-deadlines.css` → replace with DS tokens in those ports.
    - **Other `base.css` additions** (+158 lines): Okendo tweaks `.oke-sr-label-text`, `html[lang=fr] .oke-sr-total-text` (3706-3713) → copy (🧩); announcement type (3661-3699) → `_announcement` settings; Klaviyo homepage band `.klaviyo-form-THAhLk/SG3H33/VHmySJ` (3715-3720, ids possibly from `translations_home_page.klaviyo_embedded_form_id`) → section colour/padding; header grid, cart bubble, `hr.divider` (unused), input z-index, `.price-item`, button span optical fix, `.product__info-wrapper` → 🗑️.
    - **Modified stock JS** (`global.js` view-transition guards, ModalDialog, DeferredMedia resume-play, announcement slider; `cart-drawer.js`; `predictive-search.js`; `component-localization-form.css`) → 🗑️; check video resume-play when porting video sections.

## Apps and tracking scripts {#apps}

**What it does today.** Seven apps are switched on as app embeds (an app's site-wide script, switched on in theme settings): Okendo reviews, Klaviyo, Back in Stock, Gorgias chat, PowerX, Upcart (the real cart drawer) and Rivo (the account pop-up). App blocks place Okendo reviews and stars, Klaviyo forms and a leftover Hulk form (app already uninstalled) on pages. Some app touches are hard-coded: Okendo stars in our product cards and menu, Rivo on the account icon, Upcart and PowerX cart scripts, and the Gorgias contact-form loader. Google, Meta and TikTok pixels are **not** in the theme; they're presumably handled by apps or Customer Events.

**On Horizon.** App embeds and blocks work on any modern Shopify theme, so we **switch them back on and re-add the blocks** (🔌 App, ½ day). The hard-coded pieces are copied or patched (🧩, small). For card stars we can keep Okendo's snippet or use Horizon's built-in review block, if Okendo writes Shopify's standard rating fields (to confirm). **Upcart and Rivo are not coming across**: we replace Upcart with our own cart features and drop Rivo for Shopify's new customer accounts (see [Apps: build or buy](apps.md)).

**Verdict:** 🔌 App for the apps we keep, plus 🧩 small add-ons for the hard-coded glue, included in the layout and header estimates above. Upcart and Rivo replacements are estimated on the [Apps](apps.md) page.

??? note "Technical details"

    | App | Integration | On Horizon | Verdict |
    |---|---|---|---|
    | Okendo | Embed (`show_preview_data: true`); blocks `reviews-carousel` ×5, `star-rating` ×5, `reviews-widget` ×5; `{{ product.metafields.okendo.StarRatingSnippet }}` in `ds-shop-card.liquid:253`, `manmade-card-product(-v2,-v3)`; `data-oke-star-rating` in `manmade-menu-item.liquid:29` | Re-enable, re-add (`product-information`, `_blocks` accept `@app`). Native `review` block reads `reviews.rating` / `reviews.rating_count`; the 40 `reviews.rating` refs are Dawn stock code, so confirm in admin ([Collection and cart](collection-and-cart.md), open question 3) | 🔌 + 🧩 |
    | Klaviyo | Embed `klaviyo-onsite-embed`; `form-embed-block` ×2 (index.json, `page.email-sign-up.context.us.json`); footer div | Re-enable; app block in footer | 🔌 |
    | Back in Stock | Embed; `#BIS_trigger` in `section-main-product.css:370` | Re-enable; re-check button on the Horizon PDP | 🔌 |
    | Gorgias | Embed; loader script `sections/manmade-contact-form.liquid:19` (`page.contact.json`) | Embed + `custom-liquid` block ([Content and pages](content-and-pages.md)) | 🔌 / 🧩 |
    | PowerX | Embed (`powerx_attr`, 5 h expiry); `_powerx_site` (theme.liquid:67-75), `forceRefreshCart` (471-487) | Re-enable, copy scripts | 🔌 + 🧩 |
    | Upcart | Embed; `upcartSubscribeCartUpdated` (`manmade-header.liquid:912-940`), `upcartRefreshCart` (theme.liquid:483) | Replace with our own cart features ([Apps](apps.md#cart)); drop the glue | 🛠️ |
    | Rivo | Embed; `href="#rivo"` (`manmade-header.liquid:524, 556`) | Drop; new customer accounts plus our account panel ([Apps](apps.md#accounts)) | 🗑️ + 🛠️ |
    | Hulk Form Builder | `form-block` ×1 left in page.community-reqs (+ CA `form_uuid`); app already uninstalled | Don't port; remove the empty Apps section | 🗑️ |
    | Shoplift | Snippet reading `shoplift.snippet/1/2`; test template `page.sl-D749977F.json` | Copy; re-create tests. Live tests can create/rewrite templates and reference "unused" sections | 🧩 |
    | Clarity, Converge, KingStar/Cannella, AppLovin, Mapbox | Hard-coded (see Layout) | Copy / move | 🧩 |
    | AfterShip | `manmade-order-tracking-hero-aftership.liquid:723-778` (`page.order-tracking-aftership.json`) | Port the section or use AfterShip's app block ([Content and pages](content-and-pages.md)) | 🛠️ / 🔌 |
    | Stamped.io | Flag images hotlinked from `cdn.stamped.io` (`manmade-highlight-review.liquid:120`) | Re-host the flags when porting | 🧩 |
    | Affirm | Content only (Shop Pay Installments) | n/a | ✅ |
    | Malomo, Videowise, Trustpilot | Sections/snippets | Deleted on tidy branch | 🗑️ |
    | Wonderment | `wonderment-faq` used → Horizon `accordion` ([Content and pages](content-and-pages.md)); other 8 deleted | | 🗑️ |
    | Tolstoy, Rebuy, Fairing, KNO, Loop | Leftover CSS/names only (`product.socks.json` custom_css, `sections.product.tolstoy`) | | 🗑️ |

## Markets and translations

**What it does today.** Per-country override files change content, images and form IDs for the US and CA markets (for example the US announcement message, the CA footer seal, and different contact and Klaviyo forms). Our custom wording lives in the English, French and Spanish language files. Some of those keys **reword checkout and customer accounts** (for example "Redeem gift card", "Return policy", "Email me with order updates"). Shared copy and images live in shop-level metaobjects, and many sections read product and collection metafields (extra data fields on products and collections).

**On Horizon.** Override files are a platform feature and work the same way, but they point at section IDs, so each one (20 in scope) must be **re-entered by hand** against the new Horizon sections. That cost sits with each template rebuild. Our custom language keys must be merged into Horizon's en/fr/es files **before publishing**, or checkout wording silently reverts to Shopify's defaults. Metaobjects and metafields are store data and survive the switch; the ported sections just need to keep reading them.

**Verdict:** ✅ Built in for overrides (effort per template); 🧩 Small add-on for language keys, about 1 day including French and Spanish.

??? note "Technical details"
    - **Override files on the tidy branch:** 22, of which 20 are in scope (the 2 `united-kingdom` files are dropped).
        - `us`: header-group (`announcement_LBitX`); `index`; `product`, `product.gift-card-product`, `product.short-productpage`, `product.socks` (disable `f50fb899…` = `manmade-as-seen-on`, US icons; `product.context.us.json` adds a disabled `custom-liquid`); `collection.shop-all(-split-b)` (quality tiles, mobile layout); `page.email-sign-up` (Klaviyo block); `page.care-instructions`, `page.contact` (form_id), `page.returnsexchanges` (button link).
        - `ca`: footer-group (Klaviyo `SEJmkN` + seal); `cart` (empty); `collection`, `collection.shop-all` (`color_swatch_label`); `page.care-instructions`, `page.community-reqs` (Hulk `form_uuid`), `page.contact` (empty), `page.returnsexchanges`.
    - **Locales:** 52 files, 9 changed vs Dawn. Custom changes only in `en.default.json` (+127 keys), `fr.json` (+129), `es.json` (+67), `en.default.schema.json` / `fr.schema.json` (+11). `de.json`, `pt-BR/pt-PT/sv.schema.json` changes are Shopify's own updates.
    - Of 127 en keys, 101 are referenced. Likely unused: `general.free_shipping`, `general.ups_banner`, `products.product.bundle_and_save/select_size/model_size`, `templates.holiday_bundle.*`, `sections.product.tolstoy`, `sections.wonderment-featured-collection.*`, `sizing-survey.sizes-values.na`, `tracking.status.delivery_attempted` (may be built dynamically).
    - Key families: `general.*` (announcement texts, `shop_now`, `shop_all`, `colors(_us)`, `footer_message`, `digital_gift_card_*_line`, `quality_tile.*`…); `countdown.*` (9); `sizing-survey.*` (~45); `tracking.*` (15); `shipping-deadlines.*` (5); `products.product.*` (7); `countries.usa`, `accessibility.back`, `sections.related-products/manmade-as-seen-on/manmade-product-faq.title`.
    - **Checkout/accounts:** `shopify.checkout.*` (10) and `customer_accounts.order_details.*` (3) — discount field "Gift Card" / "Redeem gift card", refund policy → "Return policy", marketing checkbox → "Email me with order updates", recurring-shipments title blanked. Read from the published theme's locales.
    - **Shop metaobjects:** `translations_global.translations` (`announcement_bar_bfcm`, `offer_ends_in`); `translations_home_page.translations` (33 keys incl. `klaviyo_embedded_form_id`, `dragon_s_den_image`, `christmas_gift_set_image`); `translations_shop_all.translations` (16); `translations_pdp.translations` (20; product*.json ×6); `translatable_content_single_line_text.colour` (`label`); `navigation-menu[menu_handle]` (mobile drawer); `hreflang.ignore-list` (`misc.value.ignore`); `product-faq-group[handle]` (`manmade-product-faq.liquid:33`, `main-page-with-accordion.liquid:33`); `jobs-listing.jobs-listing-iwec2rdd` (`manmade-career-listing.liquid:48`); `province` (`manmade-holiday-shipping-deadlines.liquid:46,72`); `product-size-spec[name]` (`manmade-product-variant-options.liquid:53`); `custom-product-options[handle]` (`manmade-product-variant-picker.liquid:42`).
    - **Resource metafields:** `reviews.rating` (40 uses), `rating_count`; `okendo.StarRatingSnippet`; `descriptors.*` (`subtitle` ×18, `material`, `misc`, `description`, `sizing_guidance`, `pages`, `video`, `title`, `tags`, `why-we-made-it`, `support-label`, `color-swatch`, `extended-media`, `product-pack`, `product-faq-group`, `sock-sizes`, `show_sizing_calculator`, `product-group`, `featured-pdp-image`, `size-spec`, `product-description`, `has-cfg`, `boxer-brief-sizes`, `sock-style-option-name`); `custom.*` (`care-guide`, `hide_spi_banner`, `new_color_badge`, `feature_callout`, dynamic `[key]`); `video-section.*` (`source`, `heading`, `description`); shop `shoplift.snippet/1/2`.
    - Metaobject values are used as dynamic values inside JSON template settings (e.g. `"image": "{{ metaobjects.translations_pdp.translations.as_seen_on_image_1.value }}"`). Horizon accepts this for text/image settings; not verified for every setting type.

## What we can delete

**Today.** The tidy branch has already removed most dead code: 30 sections including the Wonderment design packs, Videowise, Malomo, the old product grids, banner variants, Dawn's main product section and quick add. What's left is mostly stock Dawn files that Horizon replaces, a few unused snippets and assets (including leftovers from an old loyalty app), and Dawn-only settings and CSS.

**On Horizon.** None of these are ported. A few look unused but **must be kept**: the recently-viewed card section (fetched by script), the 30 `ds-feature-*` icons (referenced by a dynamic name), and the `wonderment-faq` section (used, becomes Horizon's accordion).

**Verdict:** 🗑️ Remove. One item needs the owner: `ds-split-hero` is not on the homepage today, but our project notes describe it as the homepage hero.

??? note "Technical details"
    - "Unused" = not referenced by any `templates/**/*.json` or `sections/*-group*.json` (incl. context files), and not referenced by name anywhere else (`grep -F` across assets/snippets/sections/blocks/layout/templates/config), which covers `section_id=` / `sections=` Section Rendering API (the way the theme fetches a fresh piece of a page) calls, `{% section %}` tags and JS fetches.
    - **Drop:** `sections/header.liquid` (modified Dawn), `sections/footer.liquid`; `collage`, `multirow`, `newsletter`, `featured-blog`, `collection-list`, `contact-form`, `page`, `image-banner`, `slideshow`, `quick-order-list` (unused); `collapsible-content` (only disabled instances); `cart-notification-button`, `cart-notification-product` (only rendered when `cart_type == "notification"`; ours is `drawer`); `main-404` (disabled in `404.json`; Horizon has its own).
    - **Not dead on Dawn but replaced by Horizon:** `cart-drawer`, `cart-icon-bubble`, `cart-live-region-text`, `predictive-search`, `pickup-availability` (Section Rendering targets: `cart.js:91`, `cart.js:129-135`, `manmade-header.liquid:917`, `predictive-search.js:179`, `pickup-availability.js:22`). Horizon equivalents: `cart-drawer-section`, `snippets/cart-bubble.liquid`, `sections/predictive-search.liquid`, buy-buttons block pickup (`assets/local-pickup.js`).
    - **Already deleted on tidy branch:** `wonderment-*` ×8 (not `wonderment-faq`), `videowise-image-with-text`, `malomo_order_tracking`, `manmade-main-collection-product-grid` v1/v2, `manmade-image-banner-boxer-brief`, `-boxer-socks-bundle`, `manmade-custom-liquid`, `manmade-paper-grid`, `main-product` (2,256 lines); snippets `manmade-kingstarmedia-sportsnet`, `manmade-sizing-calculator` (v1), `manmade-trustpilot`, `quick-order-product-row`, `shoplift.checkout`.
    - **Still to drop:** snippet `icon-gift`; assets `loy_83896664377.js`, `loy_86636527923.js`, `manmade-shopify-money.js`, `manmade-variant-select.js`, `flag-ca.svg`, `flag-us.svg`, `localization-form.js`, `component-progress-bar.css`, `component-swatch.css`, `template-giftcard.css`; settings `display_social_header_drawer`, `custom_typography_*`; the UK header override; `platform_customizations.custom_css` (rewrite, don't port).
    - **Keep:** `ds-recently-viewed-card` (`ds-recently-viewed.js:14`), `ds-feature-*.svg` ×30 (`snippets/ds-product-feature-row.liquid:26`).
    - **Owner decision:** `ds-split-hero` ([Content and pages](content-and-pages.md)).

## Horizon improvements we'll accept

- Horizon's sticky header without the logo shrink.
- Horizon's footer accordion, without "first group open" on phones.
- Horizon's announcement bar, where the whole message is the link.
- Preloading our two main font files (Apercu 400, Acumin 700) for faster text rendering.
- Optionally, collection images or featured products in the desktop mega menu.
- Horizon's native review stars on cards, if Okendo writes Shopify's standard rating fields.

## Decisions needed

See also [decisions](decisions.md).

1. **One theme or two?** Settled: one shared repo serves both stores, with market-specific changes. Still worth checking whether the two store instances' theme editor content has drifted apart.
2. **Upcart or our own cart?** We recommend building upsells and a free-shipping bar into Horizon's cart drawer (see [Apps](apps.md#cart)). Check whether Upcart's rewards or other features are in use.
3. **Geo-redirect approach.** Keep the current browser-side CA↔US redirect, or switch to Shopify's Geolocation app banner or a server-side approach? It matters for SEO and Merchant Center, because prices differ between stores.
4. **Mobile menu product cards.** Rebuild them (1–2 days), or accept Horizon's simpler drawer with featured products?
5. **Countdown timer.** Still needed? If only for BFCM, a simpler custom-code block may be enough.
6. **Account icon.** With Rivo dropped, the icon opens our own account panel. What should it show? (See [Apps](apps.md#accounts).)
7. **Footer.** Native Horizon footer plus a thin stylesheet, or a custom port for exact DS parity?

## Open questions

1. Does PowerX still need our two cart scripts, or does its app embed now do this itself?
2. Do the Acumin and Apercu licences cover self-hosting on a new theme? Are we fine having no Shopify-library fallback fonts in the pickers?
3. Are there French or Spanish translations stored in Translate & Adapt against Dawn's section settings (not in metaobjects)? They won't migrate automatically, and the repo can't tell us.
4. Does Converge's Customer Events pixel replace our hard-coded snippet?
5. Does Okendo write Shopify's standard `reviews.rating` fields, so Horizon's own star block can be used?
6. Market list confirmation: CA store market `ca` (en/fr) and US store market `us` (en/es) only. UK/EU selector-hiding and redirect exclusions are not ported.
