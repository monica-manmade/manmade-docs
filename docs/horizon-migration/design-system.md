---
icon: lucide/palette
---

# Design system sections and blocks

## In short

Our design system (the `ds-` sections and blocks behind the homepage, the careers page and part of the product page) is the **easiest part of the move**. It was deliberately built the way Horizon works, out of small reusable blocks, so it can largely be **copied across as it is**. Four small pieces still lean on the old theme and need replacing. Estimated effort: **2–4 developer days**, including testing.

## At a glance

| What | On Horizon | Verdict | Effort |
|---|---|---|---|
| Homepage and careers sections (hero, image-with-text, rich text, multicolumn, Shop the Range, Recently viewed) | Copy across as they are | 🛠️ Custom build (copy) | ½–1 day for all six |
| Testimonials carousel (careers) | Swap the old theme's slider for Horizon's | 🛠️ Custom build | ½–1 day |
| Shop the Range product card | Copy across with two shared card snippets | 🛠️ Custom build | ½–1 day |
| Product feature callout (product page) | Copy across, replace old-theme styling | 🛠️ Custom build | ½–1 day |
| Homepage split hero | Not in use right now; copy only if it returns | 🛠️ Custom build | A few hours |
| AI-generated carousel block (store page) | Not part of the design system; use Horizon's slideshow | 🗑️ Remove | — |

"Custom build" here mostly means *copy and test*: these are our own files, but they already fit Horizon.

## What's in it today

- **10 sections:** the careers hero, image-with-text (used three times on the homepage and four times on careers), rich text, testimonials, multicolumn (homepage trust badges), Shop the Range, Recently viewed, the product feature callout, and the homepage split hero (not currently used).
- **16 blocks:** the pieces merchants stack inside those sections, like heading, text, eyebrow, button, image, chip, stat, quote, group and shop card.
- **Styling:** one design-token file (all our colours, spacing and type values), one stylesheet per component, and three small scripts.

??? note "Technical details"
    - Sections: `ds-image-banner`, `ds-image-with-text`, `ds-rich-text`, `ds-testimonials`, `ds-multicolumn`, `ds-shop-the-range`, `ds-recently-viewed` (+ `ds-recently-viewed-card`, fetched by JavaScript), `ds-product-feature-callout`, `ds-split-hero`.
    - Blocks: `ds-group` (25 uses), `ds-heading`, `ds-text`, `ds-eyebrow`, `ds-button`, `ds-image`, `ds-chip`, `ds-stat`, `ds-stat-list`, `ds-imagegrid`, `ds-quote`, `ds-quote-carousel`, `ds-content-block`, `ds-icon-image`, `ds-shop-card`; plus `ai_gen_block_9431b68` (not DS, 873 lines, `page.store`).
    - Assets: 17 `ds-*.css` files incl. `ds-tokens.css`; scripts `ds-rail.js`, `ds-recently-viewed.js`, `ds-shop-card-swatch.js`.

## Why it moves easily

- **Same building method.** Horizon builds pages from nested blocks, exactly like our design system does.
- **Its own colour options.** Our sections use their own colour choices (white, off-white, navy, red), not the old theme's colour schemes, which Horizon doesn't have.
- **Its own names.** Everything is prefixed `ds-`, so nothing clashes with Horizon's built-in blocks.
- **Measurements in pixels.** Our sizes don't depend on the old theme's unusual base font size, so they render the same on Horizon.
- **Fewer clashes than today.** On the current theme our design tokens accidentally override the theme's font settings. On Horizon they don't. Only one token name overlaps with Horizon's (a popover shadow), and we can rename it.

??? note "Technical details"
    - DS sections use their own `color_scheme` select (`primary` / `secondary` / `brand` / `cta`) mapped to tokens, not Dawn's `color_scheme` setting type.
    - Horizon names font variables `--font-body--family` (double dash), so DS `--font-body-family` no longer overrides theme fonts.
    - Of 162 tokens in `ds-tokens.css`, only `--shadow-popover` is also used by Horizon (set in `snippets/color-palette.liquid` for popovers and the cart tooltip). Rename or scope it in the DS build.

## The four things to fix

**1. The testimonials carousel** on the careers page uses the old theme's slider. We switch it to Horizon's slider or a simple swipe track with our own arrow buttons. The alternating navy cards are plain styling and carry over. *½–1 day.*

**2. Button labels.** Our button uses a small helper for translated preset labels ("Shop now", "Buy now", "Shop all"). It's our own code, so we copy it. *A few hours.*

**3. The Shop the Range card** shares two snippets with the old product card: the support label and the colour swatches. We copy them, but first decide whether this card or Horizon's product card becomes *the* product card (see [Collection & cart](collection-and-cart.md)). Okendo star ratings work on any theme. *½–1 day.*

**4. Old-theme styling classes** in the product feature callout and a few hidden headings are swapped for Horizon's or our own. *A few hours.*

And outside the design system files themselves:

- **Load the design tokens on every page** in Horizon's main layout file. *A few hours.*
- **Keep the "recently viewed" tracker** on product pages (a one-line script tag). *A few hours.*
- **Our fonts** (Acumin and Apercu) are self-hosted, and Horizon's font picker only offers Shopify's font library. A small piece of code loads them (see [Global](global.md#fonts)). *A few hours.*

??? note "Technical details"
    - Carousel: Dawn `<slider-component>` + `global.js` in `ds-testimonials`, `ds-quote-carousel`, `ds-quote` (`assets/ds-quote.css`). Horizon equivalent: `<slideshow-component>` rendered by `snippets/slideshow.liquid`.
    - Button labels: `snippets/button-label.liquid` (28 lines).
    - Card snippets: `manmade-card-product-support`, `manmade-card-swatches`; Okendo via `product.metafields.okendo.StarRatingSnippet`.
    - Dawn classes: `title`, `inline-richtext`, `h1` in `ds-product-feature-callout`; `visually-hidden` exists in Horizon.
    - Layout: add `ds-tokens.css` before Horizon's CSS; `ds-recently-viewed.js` on product pages.

## Checklist

- [ ] Copy the `ds-` sections, blocks, snippets and styles into the Horizon project
- [ ] Load the design tokens and fonts in the layout
- [ ] Rename the one clashing token in the design system build
- [ ] Replace the testimonials slider
- [ ] Bring over the button-label and card snippets
- [ ] Replace old-theme classes in the feature callout
- [ ] Copy the homepage and careers page content across (the block setup is the same, so it transfers as-is)
- [ ] Check the homepage and careers page on phone, tablet, laptop and large screens

## Two sets of blocks {#two-sets-of-blocks}

Once we're on Horizon, merchants will see **two sets of blocks** in the theme editor: Horizon's (Group, Text, Button, Image…) and ours (DS Group, DS Heading, DS Text, DS Button…). That works, but the team should choose a direction:

| Option | Good | Not so good |
|---|---|---|
| **Keep the design system as our brand layer** (suggested to start) | No design drift; already built and tested; the design system stays the source of truth | Two sets of blocks in the editor; Horizon's own sections won't look "on brand" unless styled through settings |
| **Switch to Horizon's blocks**, styled with our tokens | One set of blocks; Horizon updates come for free | Horizon's settings can't express everything our design system does; we'd need styling overrides on Horizon's code |
| **A mix**: design system for brand moments, Horizon for shopping | The least custom code overall | Merchants need clear guidance on which to use where |

If we want to keep things tidy, a section can be limited to only certain blocks, so design system blocks only show up in design system sections.
