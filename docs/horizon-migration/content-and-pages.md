---
icon: lucide/file-text
---

# Content sections & pages

## In short

This page covers the store's content pages (20 page templates), the homepage sections that aren't part of the design system, and two kinds of hand-added code: custom-liquid (a section where code/HTML is pasted directly into a page) and Custom CSS (styling rules typed into a single section in the theme editor). **Almost all of it is built into Horizon** and only needs setting up in the theme editor. Six features need a small add-on, and two need a custom build: the sizing calculator (shared with the [product page](product-page.md)) and the seasonal holiday shipping deadlines page. We expect **about 5–8 dev days** for the custom builds and add-ons, plus **about 3–5 days** to re-enter the page and homepage content.

!!! note "Which branch this describes"
    Everything here reflects branch `refactor/dec-2026-tidy`, which already deleted all the landing pages and the sections only they used. What's left is 20 page templates plus the homepage: 91 live sections and 217 blocks. See the [overview](../index.md) for totals and the [section matrix](section-matrix.md) for every section in one table.

## At a glance

| What | On Horizon | Verdict | Effort |
|---|---|---|---|
| Homepage hero (text below image on mobile) | Hero overlays text only; needs a tweak or another section | 🧩 Small add-on | ½ day–2 days |
| Homepage review highlight | Pull quote with star icons | ✅ Built in | ½ day |
| Homepage "Our story" image with text | Image with text | ✅ Built in | ½ day |
| Image banners with overlay text (2 pages) | Hero with text blocks | ✅ Built in | ½ day each |
| Desktop/mobile image (deadlines page) | Hero with custom mobile image | ✅ Built in | ½ day |
| BFCM article "order form" | Featured product, once the product page is ported | 🧩 Small add-on (or 🗑️ Remove) | 1–2 days |
| Featured product (2 pages) | Featured product | ✅ Built in | ½ day |
| "You'll also love" product grid | Product list | ✅ Built in | ½ day |
| Rich text (28 uses) | Rich text with divider and icon blocks | ✅ Built in | ½ day–2 days |
| Image with text, multicolumn | Image with text, multicolumn | ✅ Built in | ½ day |
| Press logo strip | Section with linked image blocks | ✅ Built in | ½ day |
| FAQ accordions | FAQ section; SEO markup is an add-on | ✅ Built in (+🧩 for SEO) | ½ day (+½ day) |
| Videos | Video section / block | ✅ Built in | ½ day |
| Care instructions accordion | Accordion with text and image | ✅ Built in | ½ day |
| Basic pages (title + content) | Main page | ✅ Built in | ½ day |
| FAQ page built from stored FAQ groups | Main page + FAQ-groups block | 🧩 Small add-on | ½ day |
| Contact form (Gorgias) | Small embed section | 🧩 Small add-on | ½ day |
| Order tracking (AfterShip) | Hero + embed block | 🧩 Small add-on | ½ day |
| Store map (Mapbox) | Image with text + map block | 🧩 Small add-on | ½ day |
| Sizing calculator page | Same block as the product page | 🛠️ Custom build (shared) | ½ day here |
| Holiday shipping deadlines | Nothing equivalent | 🛠️ Custom build | 1–2 days |
| App sections (Okendo, Klaviyo) | Any section accepts app blocks | 🔌 App | ½ day |
| AI-generated store-page carousel | Slideshow | ✅ Built in (🗑️ Remove the block) | ½ day |
| Custom-liquid on pages | Divider section, main page, text blocks | ✅ Built in | ½ day |
| Per-section Custom CSS | Theme-wide typography and button presets | 🗑️ Remove | — |

## Homepage

**What it does today.** The non-design-system part of the homepage is an art-directed hero, a single customer review, an Okendo reviews carousel, an "Our story" image with text, a "Stay in the know" rich text and a Klaviyo sign-up form. Its copy comes from a metaobject (structured content stored in Shopify admin). The design-system sections are covered in [Design system](design-system.md).

**On Horizon.** Everything except the hero is built in. The review becomes a Pull quote with five star icons; a custom block isn't worth it for one placement. The two apps are re-added as app blocks.

The hero is the one catch. Today the heading and button sit **below the image on mobile**. Horizon's hero can only place text on top of the image. We have three options:

1. A small change to Horizon's hero adding "content below media on mobile". This forks one Horizon file.
2. Use Horizon's media-with-content section or the Image with text preset instead.
3. Use the design-system split hero built for the homepage (reverted from the homepage on 2026-11-24).

**Verdict:** 🧩 Small add-on for the hero, ½ day–2 days; ✅ Built in for the rest. The hero's Custom CSS only nudges the current Christmas artwork, so we drop it.

??? note "Technical details"
    - Hero: `manmade-image-banner` with `show_text_below: true`. Horizon `hero`'s `stack_media_on_mobile` stacks two media items, not media and content.
    - Hero Custom CSS to drop: `picture{width:92%;left:82px}`, `img{height:103%;margin-top:-8px}`.
    - Option 3 is `ds-split-hero`; it is not on `index.json` on this branch.
    - Review: `manmade-highlight-review`; the country flag is hot-linked from `cdn.stamped.io` and should be re-hosted.
    - Copy comes from the `translations_home_page` metaobject, including the Klaviyo `formId`. Dynamic sources work unchanged in Horizon block settings.
    - Homepage has a US market override file.

## Pages that need a small add-on

Each of these is a stock Horizon page plus one small custom piece, about ½ day each.

- **FAQ page built from stored FAQ groups.** The page lists FAQ groups that are stored as metaobjects and picked on the page. We build one "FAQ groups" block and reuse it for the product page FAQ, which uses the same data.
- **Contact form.** The contact page loads a Gorgias form. Horizon's own contact form would bypass Gorgias, so we keep the embed. The US store uses its own form ID.
- **Order tracking.** A hero plus an embedded AfterShip tracker, which picks the Canadian or US AfterShip account depending on the store. This is now the only tracking page; everything else on it is built in.
- **Store map.** The visit-our-store page shows an interactive Mapbox map beside text. We build a small map block that loads Mapbox only where it's used, or swap in a static map image.
- **FAQ search markup (optional).** The FAQ section today adds FAQ structured data for search engines. Horizon doesn't, so it's an extra ½ day if SEO wants it.

??? note "Technical details"
    - FAQ groups: `main-page-with-accordion` loops `page.metafields.descriptors.misc.value.faqs_list` (handles), looks up `metaobjects['product-faq-group'][handle]`, renders a `<details>` per FAQ (answer via `metafield_tag`); the first opens by default. Used on `page.accordion`.
    - Contact: `manmade-contact-form` loads the Gorgias loader by `form_id`. US ID set in `page.contact.context.us.json`; the CA override is empty. Horizon option: `custom-liquid` per market or a ~40-line section with a `form_id` setting.
    - Tracking: `manmade-order-tracking-hero-aftership` builds an iframe from the `?query=` parameter; account chosen by `shop.permanent_domain` (`0fbadf-2` CA / `7b122d-64` US, hard-coded). Keep the conditional or move it to a market override. Reproduce with a `custom-liquid` block in a `hero` or `section`.
    - Map: `manmade-map-with-text`, `<div id="map">` with Mapbox GL, custom `mmmarker.png` marker, scroll-zoom disabled, public token in the section. Mapbox is loaded globally by page handle in `layout/theme.liquid:38-41`.
    - FAQ JSON-LD: emitted by `wonderment-faq` (FAQPage); used on affirm-page, order-tracking-aftership and store.

## Seasonal pages

Three pages only matter at certain times of year.

**Holiday shipping deadlines.** Shoppers pick a province from a list or a clickable map of Canada and see that province's delivery deadlines. Horizon has nothing like it. It's self-contained, so we'd port it as one custom section. **Verdict:** 🛠️ Custom build, 1–2 days, **only if we want the page again.**

**Easter egg page.** A banner, rich text, a featured product, a product grid, a confetti effect and a translated "1 pair per order" note. All built in; the confetti script stays as custom-liquid. **Verdict:** ✅ Built in.

**BFCM article.** The old landing-page "order form" now has one use, on the BFCM blog article. It reuses the product page's variant picker and buy buttons. Once the [product page](product-page.md) is ported, Horizon's featured product section covers it. **Verdict:** 🧩 Small add-on, 1–2 days, or 🗑️ Remove with the article.

??? note "Technical details"
    - Deadlines: `manmade-holiday-shipping-deadlines` reads the `province` metaobject (value, label, flag image, deadline rows); `<details>` radio picker; inline SVG `snippets/map-canada.liquid` (561 lines); `assets/section-manmade-holiday-shipping-deadlines.js` (368 lines) highlights provinces; per-province tables; visually hidden `h1`.
    - Its CSS uses `--announcement-bar-height` for `scroll-margin-top`; re-base it on Horizon's header-height variable.
    - Easter egg: confetti is `canvas-confetti@1.6.0` from jsDelivr; the banner is `manmade-image-banner-custom` with `[lang=fr]` switching, replaced by Translate & Adapt.
    - BFCM: `manmade-featured-product` on `article.bfcm` → `featured-product-information` + the product page blocks.

## Custom code pasted into pages (custom-liquid)

**What it does today.** There are 11 custom-liquid sections on pages and the homepage, plus one on the 404 page. Seven are divider lines. Two rebuild a page title and content by hand on the video page. Two are on the Easter egg page (confetti and a note).

**On Horizon.** None needs custom code. Divider lines become Horizon's divider section, or disappear where section spacing already separates bands. The video page uses the normal page title and content. **Verdict:** ✅ Built in.

The custom-liquid on product pages (mobile "Add to cart" jump links and the socks description) is covered on the [product page](product-page.md); Horizon's sticky add-to-cart bar replaces the jump links.

??? note "Technical details"
    - Dividers (8 incl. 404): `<hr>`, a 1px navy `<div>`, a 3px white `<hr class="full-width divider">`. On affirm-page ×4, order-tracking-aftership ×2, shipping-deadlines ×1, 404 ×1.
    - Video page replicas use Dawn classes `main-page-title page-title h0`, `rte`, `scroll-trigger`.
    - 20 custom-liquid instances in total across all templates; 9 are on product templates.

## Per-section Custom CSS

**What it does today.** 49 sections on pages and the homepage carry 108 hand-typed style rules. They set uppercase headings and text colours on navy bands, button widths, edge-to-edge tricks, hero image offsets and FAQ fonts.

**On Horizon.** They're written against Dawn's class names, so **none of them will work on Horizon**. Instead we set typography, a navy band colour treatment and one or two button styles once, theme-wide. Most of these rules then have no reason to exist. **Verdict:** 🗑️ Remove.

??? note "Technical details"
    - Across all templates (incl. product and collection): 78 instances, 155 rules.
    - Fonts: Acumin/Apercu. Targets include `.rich-text__*`, `.banner__*`, `.multicolumn-card__info`, `.button`, `.WS__faq-simple`; gutter hacks like `.page-width{padding:0}` and negative margins.

## Page by page

| Page | What's on it | Rebuild | Notes |
|---|---|---|---|
| Homepage (non-design-system part) | Hero, review, Okendo carousel, "Our story", sign-up | 🧩 Small add-on (hero) · 🔌 App | Live; US override; design-system sections separate |
| Careers | Design-system sections only | See [Design system](design-system.md) | Live |
| FAQ (accordion) | FAQ groups, rich text | 🧩 Small add-on | Live |
| Affirm | Image with text, 5 rich texts, multicolumn, FAQ, 4 dividers | ✅ Built in | Live |
| Care instructions | Rich text, video, care accordion, product grid | ✅ Built in | Live; CA and US overrides |
| CF guarantee | Page content, rich text | ✅ Built in | Live |
| Community requests | Page content, rich text (the Hulk form app is uninstalled; its leftover block is dropped) | ✅ Built in | Live; needs a new way to submit requests? |
| Contact | Rich texts, Gorgias form, page content | 🧩 Small add-on | Live; US form override |
| Easter egg | Confetti, banner, rich texts, note, featured product, grid | ✅ Built in | Seasonal (Easter) |
| Email sign-up | Page content, Klaviyo form | ✅ Built in · 🔌 App | Live; US form override |
| Default page | Page content | ✅ Built in | Default |
| Okendo reviews | Page content | ✅ Built in | Live |
| Order tracking | Hero + AfterShip, FAQ, 2 dividers, rich text, grid | 🧩 Small add-on | Live; only tracking page |
| Plain | Content without a title | ✅ Built in | Live |
| Returns & exchanges | Page content, rich text | ✅ Built in | Live; CA and US overrides |
| Shipping deadlines | Image, deadlines picker, 2 rich texts, divider, grid | 🛠️ Custom build | Seasonal (holiday) |
| Sizing calculator | Page content, calculator, product grid | 🛠️ Custom build (shared) | Live; built with the product page |
| Social responsibility | Page content, banner, 2 rich texts, 21 logos | ✅ Built in | Live |
| Visit our store | Rich text with pin, carousel, map, FAQ | 🧩 Small add-on (map) | Live |
| Upselling | Page content, rich text, featured product | ✅ Built in | Unknown if used |
| Video | Title and content (custom-liquid), video | ✅ Built in | Unknown if used |

**Market override files** (a per-country version of a template) are tied to specific sections, so **every rebuilt template must recreate its overrides.** The ones that matter: the Gorgias, Klaviyo and Hulk form IDs, the US/CA care-instruction rows, the US returns button link, and the US homepage changes.

## Horizon improvements we'll accept

- Typography and buttons from theme-wide presets, not per-section Custom CSS.
- Translations through Shopify's Translate & Adapt app instead of language-switching CSS in banners and notes.
- Horizon's divider section instead of hand-styled divider lines.
- Horizon's FAQ (section + accordion) instead of the Wonderment FAQ; FAQ search markup only if SEO wants it.
- The slideshow instead of the AI-generated carousel, and the hero's custom mobile image instead of the art-directed image sections.
- Care instructions lose their separate mobile image.

## Decisions needed

1. **Homepage hero layout:** hero tweak, media-with-content, or the design-system split hero. This decides whether we fork a Horizon file.
2. **Seasonal pages in the first release:** keep or defer the holiday deadlines page (1–2 days) and the BFCM order form (1–2 days). Deferring saves up to 4 days.
3. **Store map:** interactive Mapbox block or a static image. The static image saves the Mapbox script and token.
4. **Custom CSS:** confirm we discard all of it and rely on theme-wide presets. Otherwise each rule needs rewriting.

## Open questions

1. Is "text below image on mobile" a must for the homepage hero?
2. Do we want FAQ structured data on the three FAQ pages?
3. Do we keep the seasonal pages (Easter egg, holiday deadlines, BFCM article) for launch, or rebuild them when the season comes?
4. Are the upselling and video pages still used?
5. Can we re-host the Stamped flag image on the homepage review (it's hot-linked today)?

??? info "Full technical inventory"
    **Section mapping (live uses on this branch)**

    | Section | Lines | Live uses | Horizon equivalent | Verdict / effort |
    |---|---:|---|---|---|
    | `manmade-image-banner` | 935 | index (+1 off: store) | `hero` (custom mobile media) | 🧩 · ½ day–2 days |
    | `manmade-image-banner-custom` | 528 | easter-egg, social-responsibility | `hero` + `text` + T&A | ✅ · ½ day each |
    | `manmade-image-responsive` | 488 | shipping-deadlines | `hero`, no blocks | ✅ · ½ day |
    | `manmade-featured-product` | 1,617 | article.bfcm | `featured-product-information` + PDP blocks | 🧩 after PDP · 1–2 days |
    | `featured-product` (Dawn, 18 lines changed) | 1,501 | easter-egg, upselling-page (+1 off) | `featured-product` | ✅ · ½ day |
    | `featured-collection` (Dawn, modified) | 573 | 5 on pages (8 incl. 404, cart, article) | `product-list` | ✅ · ½ day; needs card port |
    | `rich-text` (Dawn, 133 lines changed) | 481 | 28 (pages, index, collections, 404) | `section` Rich text + `_divider` + `icon` | ✅ · ½ day–2 days |
    | `image-with-text` (Dawn) | 509 | index | Image with text preset | ✅ · ½ day |
    | `manmade-image-with-text` | 514 | affirm-page | Image with text preset | ✅ · ½ day |
    | `multicolumn` (Dawn) | 457 | affirm-page, social-responsibility | Multicolumn / Icons with text | ✅ · ½ day |
    | `manmade-highlight-review` | 278 | index | Pull quote + 5 `icon` + `text` | ✅ · ½ day |
    | `manmade-as-seen-on` | 164 | 6 product templates (+1 off: index) | `section` + row `group` of `image` | ✅ · ½ day; heading is a hard-coded translation key |
    | `wonderment-faq` | 625 | affirm-page, order-tracking-aftership, store | FAQ preset | ✅ (+🧩 JSON-LD) · ½ day (+½ day) |
    | `video` (Dawn, stock) | 253 | video-template | Video preset / block | ✅ · ½ day |
    | `manmade-video` | 292 | care-instructions (+4 PDP) | `video` block | ✅ · ½ day |
    | `manmade-product-care-images` | 648 | care-instructions (+CA/US) | `accordion` + text + image | ✅ · ½ day |
    | `main-page` (Dawn, stock) | 58 | 10 | `main-page` | ✅ · ½ day |
    | `manmade-plain-page` | 11 | plain | `main-page`, content only | ✅ · ½ day |
    | `main-page-with-accordion` | 98 | accordion | `main-page` + FAQ-groups block | 🧩 · ½ day |
    | `manmade-contact-form` | 44 | contact (+US) | `custom-liquid` / small section | 🧩 · ½ day |
    | `manmade-order-tracking-hero-aftership` | 962 | order-tracking-aftership | `hero` + `custom-liquid` | 🧩 · ½ day |
    | `manmade-map-with-text` | 499 | store | Image with text + `map` block | 🧩 · ½ day |
    | `manmade-sizing-calculator` | 109 | sizing-calculator | PDP block in `main-page` | 🛠️ shared · ½ day here |
    | `manmade-holiday-shipping-deadlines` | 235 | shipping-deadlines | none | 🛠️ · 1–2 days |
    | `custom-liquid` (Dawn, stock) | 69 | 11 on pages/index (20 total) | `divider` / `custom-liquid` / `main-page` | ✅ · ½ day |
    | `apps` (Dawn, stock) | 31 | 16 total | `@app` in any section | 🔌 · ½ day |
    | `_blocks` + `ai_gen_block_9431b68` | 873 | store | `slideshow` | ✅ (block 🗑️) · ½ day |

    Unused on this branch (🗑️ Remove): `image-banner`, `slideshow`, `collage`, `collection-list`, `multirow`, `newsletter`, `page`, `featured-blog` (all stock Dawn).

    **Snippets, JS and CSS**

    - `snippets/button-label.liquid` — translated button labels; only for `ds-button` (see [Design system](design-system.md)), otherwise translate in T&A.
    - `snippets/manmade-divider-line.liquid`, `snippets/icon-star.liquid`, `assets/section-manmade-as-seen-on.css`, Dawn section CSS (`video-section.css`, `section-image-banner.css`, `section-rich-text.css`, `component-image-with-text.css`, `section-multicolumn.css`, `section-main-page.css`), `blocks/ai_gen_block_9431b68.liquid` — 🗑️ Remove.
    - `snippets/map-canada.liquid` (561), `assets/section-manmade-holiday-shipping-deadlines.{js,css}` — 🛠️ only with the deadlines page.
    - `snippets/manmade-sizing-calculator-v2.liquid` (447) — 🛠️ via the [product page](product-page.md) port.
    - `snippets/manmade-card-product-v3.liquid` — via the [product card](collection-and-cart.md) port (🧩/🛠️).
    - Mapbox GL (`layout/theme.liquid:38-41`), Gorgias loader, AfterShip iframe — 🧩; move Mapbox into the map block.
    - canvas-confetti (jsDelivr) — keep in `custom-liquid`, only with the Easter page.

    **Data dependencies**

    - Metaobject `translations_home_page` — homepage copy and Klaviyo `formId`.
    - Metaobject `product-faq-group` + page metafield `descriptors.misc` (`faqs_list`) — `page.accordion`; needs the FAQ-groups block.
    - Metaobject `province` — holiday deadlines only.
    - Metaobject `translatable_content_single_line_text` — featured-collection `color_swatch_label`; part of the card port.
    - Page metafield `descriptors.video` — `page.video-template`; Horizon's video block takes the dynamic source.
    - Files images (`mmmarker.png`, flags, asterisk SVG) — re-pick in image settings.
    - App blocks (Okendo carousel, Klaviyo form) — re-add via `@app`. Hulk form block in `page.community-reqs` (+ CA override) is orphaned (app uninstalled) — don't port.
    - External: AfterShip, Gorgias, Mapbox, Stamped flag CDN.

    Repo reference: branch `refactor/dec-2026-tidy`, commit `c88419d6`; Dawn 15.0.0 base `51205de2`; stock Horizon 4.5.0.
