---
icon: lucide/clipboard-list
---

# Moving Manmade to Horizon: what it takes

Our storefront runs on **Dawn**, with years of custom work on top. [**Horizon** (v4.5.0)](https://github.com/Shopify/horizon) is Shopify's new base theme. This scope answers one question: *what would it take to rebuild our store on Horizon so it looks and works almost exactly the same?*

The answer: **about half of what we have is already in Horizon** and just needs setting up in the theme editor with minimal configuration and custom styling. The rest is mostly concentrated in two places, **the product page** (sizes, bundles, the sizing calculator) and **the collection grid and product card**. Altogether we estimate **51–84 developer days**, roughly **2½–4 months for one developer leveraging Claude**, or about half that with two. This includes testing and validation across both stores and languages.

!!! info "What this scope is based on"
    - **The cleaned-up theme**, branch `refactor/dec-2026-tidy`. It has already removed the old landing pages, unused sections and other dead code, so we're not scoping anything we'd throw away anyway.
    - **Built on our design system, block by block.** We build the design system first (design tokens, fonts and our core blocks) as the foundation, then put every page together from blocks: small pieces like a heading, image or button that can be mixed and reused in any section. Most of the DS work is already done in the cleaned-up theme, so we're just adapting it for Horizon. Our own blocks and Horizon's live side by side, and where Horizon does something better than our current theme (for example, swipeable photos on product cards), we use Horizon's instead of rebuilding the old one.
    - **Based on what we actually use**, not on every option the theme offers.


## The big picture

Our pages are built from **sections**: the blocks you add, remove and reorder in the theme editor, like a hero banner, an FAQ or a product grid. Our theme has **86 of them**. For each one we asked: *what happens to this on Horizon?* Every section gets one of these answers:

| Verdict | What it means | Sections |
|---|---|---:|
| ✅ Built in | Horizon already has it. We only set it up in the theme editor. | 34 |
| 🧩 Small add-on | Horizon has most of it. We add a small piece of code (under a day). | 11 |
| 🛠️ Custom build | Horizon has nothing like it. We build it ourselves. | 17 |
| 🗑️ Remove | Unused or replaced. We don't bring it over. | 23 |

**A note on unused sections:** 23 of these aren't placed on any page today. We don't migrate them: they're either old leftovers, or background pieces (like search suggestions and the cart count) that Horizon already has its own version of. The one exception is our "Recently viewed" card, which we carry over. The [section matrix](horizon-migration/section-matrix.md#sections-not-on-a-page-today) has the full list.

## Where the work is

These estimates assume one developer working with **Claude Code** throughout, set up with our `CLAUDE.md`, Shopify's Dev MCP server and Theme Check.

| Area | Developer days | The big pieces |
|---|---:|---|
| Product page | 11–18 | Size and option picker, bundle families, sizing calculator, pop-ups |
| Collection & cart | 7–11 | Product card, collection grid with Quality Tiles |
| Site-wide | 5–9 | Fonts, header extras and store switcher, apps, translations |
| Design system | 2–4 | Homepage and careers building blocks |
| Content pages | 5–9 | A few custom pieces, then re-entering content |
| [Replacing Upcart and Rivo](overview/apps.md) | 10–16 | Our own cart upsells and free-shipping bar; account panel |
| [Repo and development workflow](overview/workflow.md) | 3–5 | Coding standards, CI, changelog, docs automation, onboarding |
| Testing and launch | 8–12 | Both stores, every language, mobile and desktop |
| **Total** | **~51–84** |

**Where Claude Code saves time, and where it doesn't:**

- **Most savings (about half):** copying and adapting code we already have, such as the design system, translations, tracking scripts and the CI and repo setup. This work is well defined and easy to check.
- **Good savings (about a third):** new custom builds like the size picker, product card, cart upsells and account panel. Claude Code writes the first version fast, but each piece still needs design decisions, review and fixes.
- **Some savings:** re-entering page content. Claude Code can draft Horizon page templates from our current ones, but every page still has to be checked by eye in the theme editor.
- **Little or no savings:** testing on both stores, in every language and on real devices; setting things up in the theme editor; and waiting on decisions and app vendors. These are human work, so testing barely changes.

Reviewing what Claude Code writes is built into these numbers. They're still estimates: the savings depend on the work being clearly specified up front, which is another reason to settle the [team decisions](overview/plan.md#what-we-need-from-the-team) first.

The **product card** and the **size and option picker** hold up most of the other work, so they get built first.

!!! warning "What won't come across on its own"
    Section-level custom CSS, Translate & Adapt translations of section text, per-country template versions and colour schemes all have to be redone by hand as each page is rebuilt.
