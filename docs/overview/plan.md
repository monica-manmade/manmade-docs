---
icon: lucide/list-checks
---

# Plan and next steps

## Phases

Everything is built on an **unpublished Horizon theme**, so the live store isn't touched until launch. 

| Phase | What happens | Done when | Days |
|---|---|---|---:|
| **1. Decide** | Settle the team decisions below; get answers from Upcart and our other vendors | Decisions recorded and scope signed off | — |
| **2. Set up the repo** | Coding standards, CI checks, preview themes, changelog, docs automation, updated `CLAUDE.md` ([details](workflow.md)) | A pull request can only merge after passing the checks and a review, and gets its own preview link | 3–5 |
| **3. Foundations** | Design system first (tokens, fonts, core blocks), then theme settings, header with the store switcher, footer, announcement bar, and switching our kept apps back on | Any page can be built from our blocks and Horizon's, and the header, footer and apps work on both stores | 7–13 |
| **4. Shopping** | Product card, product page (size picker, bundles, sizing calculator, pop-ups), collection pages, search, our cart upsells and free-shipping bar, account panel | A customer can browse, pick a size, add to cart, sign in and check out on both stores | 28–45 |
| **5. Content** | Homepage, content and seasonal pages, per-country versions, translations | Every live page has a Horizon version in all three languages | 5–9 |
| **6. Test and launch** | Full check on both stores, every language, mobile and desktop; SEO redirects and speed against today's theme; launch with the old theme kept as a fallback | Live on both stores, with a way to switch back | 8–12 |
| | | **Total** | **51–84** |

The **product card** and the **size and option picker** hold up most of phase 4, so they're built first.

## What we need from the team

Most of these decisions make the project smaller; redesigns would make it bigger.

1. **How close to a 1:1 copy?** The scope assumes the new site looks and works almost exactly like today's. Are there sections we want to redesign right away, such as the homepage, product page or product card? It's cheaper to redesign a section while we're rebuilding it than to rebuild it twice, but each redesign adds design and build time, so we need a short list before the build starts.
2. **Build or buy apps:** replace Upcart with our own cart features, and drop Rivo's account pop-up for Shopify's new customer accounts and our own panel?
3. **Nice-to-haves:** pre-selecting a size, Horizon's standard mobile menu, no countdown timer and seasonal pages only when needed would save about 3–6 days.
4. **One store or two?** Merge the US store into the Canadian one as a market? A separate business decision; see [One store or two?](one-store.md).
5. **Technical review with IT:** meet with the IT team to go through the theme foundations before the build starts: the [repo and workflow](workflow.md) setup, who gets access to the stores and GitHub, the third-party apps and scripts we load, and our security and performance goals. Is there anything we're missing from a technical point of view?

The overall estimate and where the time goes are on the [overview](../index.md#where-the-work-is).
