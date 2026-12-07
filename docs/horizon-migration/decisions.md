---
icon: lucide/messages-square
---

# Decisions and open questions

## In short

The theme code can't tell us everything. Some choices belong to the team, and some answers live in Shopify admin, with our app vendors, or with marketing. **Most of the decisions below make the project smaller**, so it's worth settling them before development starts (Phase 1 in the [plan](../overview/plan.md)).

## Decisions for the team

### Bigger decisions

**1. Bundles and colour swatches: keep our custom setup, or move to Shopify's?**
Today our bundle options and colour swatches run on custom product data. Shopify now offers **Combined Listings** (several products shown as one product with options) and **native colour swatches**. Switching saves about **5–9 developer days** of theme work, but needs product-data work and touches fulfilment (see [Bundles](../bundles.md)). Combined Listings needs Shopify Plus, as far as we know.
→ [Product page](product-page.md#bundles), [Collection & cart](collection-and-cart.md)

**2. Apps: build or buy?**
We recommend **replacing Upcart** with our own upsells and free-shipping bar inside Horizon's cart drawer (6–10 days), and **dropping Rivo** for Shopify's new customer accounts plus our own account panel (2–4 days). Both apps load scripts on every page, so this helps security and performance.
→ [Apps: build or buy](apps.md)

**3. "Select your size": keep it, or let Horizon pre-select?**
We currently make shoppers choose a size before adding to cart. Horizon always pre-selects the first available size. Keeping our behaviour takes **1–2 days** of custom work and affects the sticky add-to-cart bar.
→ [Product page](product-page.md)

**4. Customer accounts**
Horizon only supports Shopify's **new customer accounts**. If we're still on classic accounts, switching is a prerequisite, and we need to check AfterShip (tracking) still works. Rivo goes away under decision 2.
→ [Collection & cart](collection-and-cart.md)

**5. Canada ↔ US store switcher and automatic redirect**
Our header has a flag switcher that jumps between the Canadian and US stores, and visitors are redirected to the right store on their first visit. Horizon can't do either. We can rebuild them (**1–2 days**), use Shopify's own geolocation banner, or drop them. If we rebuild, we must keep the rule that stops Google being redirected.
→ [Global](global.md#header)

**6. One theme for both stores?** ✅
Settled: both stores already run from **one shared theme repo**, with market-specific changes, and the Horizon theme works the same way. A separate, bigger question is whether to **merge the two stores into one** with the US as a market. That's a business decision and doesn't change the theme setup.
→ [Global](global.md), [One store or two?](one-store.md)

### Smaller decisions

| Decision | Options | Effect |
|---|---|---|
| **Design system blocks or Horizon's blocks?** | Keep our design system as the brand layer · switch to Horizon's · a mix | Editor experience and long-term upkeep. See [Design system](design-system.md#two-sets-of-blocks) |
| **Seasonal pages** (Easter, holiday shipping, Black Friday article) | Rebuild for launch · rebuild when the season comes · drop | Deferring saves 2–4 days |
| **Homepage hero: text below the image on mobile?** | Small Horizon change · different section · design system hero | ½–2 days |
| **Product cards in the mobile menu** | Rebuild · accept Horizon's standard mobile menu | 1–2 days |
| **Countdown timer in the announcement bar** | Rebuild · paste in per campaign · drop | 1–2 days |
| **Quick add on product cards** (off today, on by default in Horizon) | Use it · turn it off | No cost either way |
| **Quality Tiles on page 2 and beyond** | Repeat on every page (today) · page 1 only | Page 1 only is simpler and allows endless scrolling |
| **Build now or wait for the next Horizon?** | See [Horizon Migration](../horizon-plan.md#context) | Same work, different code style |

## Risks

| Risk | How likely | How bad | What we do about it |
|---|---|---|---|
| **Our own cart converts worse than Upcart** | Medium | Medium: fewer upsell sales | Export Upcart's upsell numbers first; set up complementary products; track upsell views and adds from day one |
| **The size and option picker takes longer than planned** | Medium | High: every product page depends on it | Decide on bundles and "Select your size" first; build it once and reuse it |
| **Mistakes re-entering content** (189 sections, 2 stores, 3 languages, 20 per-country templates) | Medium | Medium | Defer seasonal pages; check every page against a list |
| **Lost translations** from Translate & Adapt | High | Medium | List them before we start; keep copy in shared content entries (metaobjects) |
| **A tracking script gets missed** (Shoplift, Clarity, Converge, Amazon/Cannella, AppLovin, PowerX, Mapbox, hreflang) | Low | Medium: broken analytics or SEO | Use the checklist on the [Global](global.md#apps) page; compare what fires on both themes before launch |
| **SEO slips** (FAQ structured data, hreflang, retired page URLs) | Medium | Medium | Re-add structured data; redirect removed URLs; crawl before and after |
| **Sizing calculator can't be tested before launch** (it only works on our live domain) | Certain | Low–medium | Allow preview themes on the sizing API, or add a test mode |
| **The two stores drift apart** (US-only changes can only be tested on the US store) | Medium | Medium | Test both stores in every language |
| **Font licences** don't cover the new theme | Low | Low | Check the Acumin and Apercu licences early |

## Already settled by the tidy-up branch

- **Landing pages are gone.** All the old `lp-` pages, Father's Day, split-test and Shoplift test pages were deleted, so we don't rebuild them.
- **Order tracking uses AfterShip.** The Wonderment tracking page was deleted.
- **Careers uses the new design system page.** The old careers page and job listing were deleted.
- **Dead code is gone**: unused app sections (Wonderment, Videowise, Malomo, Trustpilot), old product grids and cards, quick add and the old sizing calculator.
- **UK and EU markets** are out of scope.

## Open questions

### For whoever runs Shopify admin

1. Are we on **Shopify Plus**? (Needed for Combined Listings, decision 1.)
2. Are we already on **new customer accounts**? (Decision 4.)
3. **Which products use which product template**, and which product data is actually filled in? Bundle order, pack pricing, size specs, extra images, featured image, colour swatches, "New colour" badge and title badges are all optional. Anything nobody uses, we don't need to rebuild.
4. Does **Okendo fill in Shopify's standard rating fields** (`reviews.rating`)? If so, Horizon's built-in star ratings replace our custom ones.
5. Is the FAQ group field on pages a **text handle or a link to a metaobject**?
6. How many collections should the **/collections page** show? (Horizon's version shows 20 without paging.) Is the page linked anywhere?
7. Do we have **Translate & Adapt translations of theme content** (not of metaobjects)? Those won't move across.
8. Confirm each store's **markets**: Canada (`ca`, English/French) and US (`us`, English/Spanish).
9. Is the same **GitHub branch connected to both stores' themes**? (Decision 6.)

### For marketing and merchandising

10. Do we need the **seasonal pages** (Easter, holiday shipping deadlines, Black Friday article) for launch? Are the **upselling** and **video** pages still used?
11. Is the **Shoplift test on Shop All** (US mobile list layout) still running?
12. Are the **"Coming soon" products** (the two 3XL T-shirt SKUs) still coming soon?
13. Do we want **FAQ rich results** in Google on the FAQ pages?
14. Can we re-host the **country flag** on the homepage review? (It's currently loaded from Stamped.io.)
15. Do we need **blog tag filters** (with French labels) and the **share button** on articles?
16. Should the **homepage hero** be the current Christmas banner or the design-system hero?

### For our app vendors

17. **Upcart**: can we export our upsell performance before we switch off? (Decision 2.)
18. **PowerX**: are our custom cart-attribute scripts still needed, or does your app handle them now?
19. **Okendo**: does your star-rating block work inside Horizon product cards and featured-product sections?
20. **Rivo**: nothing needed; we only use the account pop-up, which our own panel replaces. (Decision 2.)

### For the developers

21. Can the **sizing calculator API** accept requests from preview themes, so we can test it before launch?
22. When a shopper switches products inside a **bundle family**, the rest of the page still shows the previous product. Is that intended?
23. Is any **bundle-family product using the short product template**? Its options would appear but not work. This looks like an existing bug.
24. Should product **videos** really fall back to a hard-coded YouTube video when a product has none?
