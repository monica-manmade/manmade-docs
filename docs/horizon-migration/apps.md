---
icon: lucide/blocks
---

# Apps: build or buy

## In short

For every app on the store, the question is **build or buy**: keep paying for the app, or build the feature into our own theme. We recommend **keeping the apps that run a real back-end service** (reviews, email, chat, stock alerts, pricing functions) and **building our own replacements for Upcart and Rivo**. Those two inject their own scripts into every page, so replacing them improves **security** (fewer third parties with access to our storefront and cart) and **performance** (less JavaScript on every page).

| App | What it does for us | Recommendation | Effort on Horizon |
|---|---|---|---|
| **Okendo** | Reviews, star ratings, review carousels | **Buy** (keep) | Switch on, re-add blocks |
| **Klaviyo** | Email and SMS sign-up forms | **Buy** (keep) | Switch on, re-add two forms |
| **Back in Stock** | "Notify me" when a size is sold out | **Buy** (keep) | Switch on, check the button |
| **Gorgias** | Live chat and the contact form | **Buy** (keep) | Switch on, paste the form code |
| **PowerX** | Cart and pricing functions | **Buy** (keep) | Switch on, copy two small scripts |
| **AfterShip** | Order tracking page | **Buy** (keep) | Use AfterShip's block, or rebuild our page around it |
| **Upcart** | Side cart with upsells and a free-shipping bar | **Build**: our own cart on Horizon's | **6–10 days** |
| **Rivo** | The account pop-up from the header (we don't use its loyalty features) | **Drop**: Shopify's new customer accounts plus our own account panel | **2–4 days** |

**Hulk Form Builder** has already been uninstalled. Its form block is still in the Community Requests page template but no longer shows anything; we don't bring it over.

## Building our own cart (replacing Upcart) {#cart}

**What it does today.** Shoppers never see the theme's cart drawer: Upcart replaces it. We use Upcart for two things: **product upsells** inside the cart and a **free-shipping progress bar** ("You're $X away from free shipping"). Our theme also has a little glue code for it: the header cart count listens for Upcart's updates, and a PowerX script asks Upcart to refresh the cart after it updates cart details.

**On Horizon.** Horizon has its own cart drawer that already does the basics: line items, quantity, remove, subtotal, discount codes and the checkout button. It updates the header cart count by itself. It does **not** have upsells or a free-shipping bar, so we build those two as blocks inside Horizon's cart drawer and cart page.

| Piece | What it involves | Effort |
|---|---|---|
| **Free-shipping bar** | A progress bar and message that update as the cart changes. A separate threshold for each store (CAD for Canada, USD for the US) set in the theme editor, so marketing can change it. Messages in English, French and Spanish. Has to match the real free-shipping rule in Shopify's shipping settings. | 1–2 days |
| **Upsells in the cart** | A "Pairs well with" row under the cart items. Products come from Shopify's free **Search & Discovery** app, where we pick complementary products for each product, with a fallback collection when none are set. Our products come in sizes, so each upsell needs a quick size choice before it's added. | 2–4 days |
| **Same features on the cart page** | Reuse both blocks on the full cart page | ½–1 day |
| **PowerX connection** | Point PowerX's cart refresh at Horizon's cart instead of Upcart's | ½ day |
| **Tracking** | Fire analytics events when an upsell is shown and added, so we can compare against Upcart | ½ day |
| **Testing** | Both stores, three languages, mobile and desktop, discount codes, keyboard and screen reader | 1–2 days |
| **Total** | | **6–10 days** |

This replaces the 1–2 days we had planned for reconnecting Upcart, so the **net extra work is about 5–8 days**. In return we drop Upcart's subscription and its script on every page, and the cart becomes ours to change.

!!! warning "Before we commit"
    - **Check Upcart's settings in the Shopify admin.** This estimate assumes we only use the upsells and the free-shipping bar. If Upcart also runs anything else (tiered rewards, a free gift, a discount-code box, cart notes, express checkout buttons), each needs adding or dropping.
    - **Pull Upcart's upsell numbers** before switching it off, so we have a baseline to measure our own version against.
    - **Set up complementary products** in Search & Discovery. Shopify only fills "complementary" recommendations from what we pick by hand; with none set, the row would be empty (that's why we need a fallback collection).

??? note "Technical details"
    - Today: Upcart embed `upcart-cart-drawer/app-embed` (`config/settings_data.json`, `current.blocks`); `cart_type: drawer`; `window.upcartSubscribeCartUpdated` re-renders `cart-icon-bubble` (`manmade-header.liquid:912-940`); `forceRefreshCart()` → `safeUpdateCartAttributes()` (PowerX) → `window.upcartRefreshCart()` (`layout/theme.liquid:471-487`).
    - Horizon: `sections/cart-drawer-section.liquid` → `snippets/cart-drawer.liquid` (278 lines), `assets/cart-drawer.js`, `assets/component-cart-items.js`; cart count in `snippets/cart-bubble.liquid`. No free-shipping or recommendation logic in the drawer (checked v4.5.0).
    - Free-shipping bar: compare `cart.total_price` (in the presentment currency) to a per-market threshold chosen by `localization.market` / `localization.country`; don't rely on a single base-currency number. Re-render with Horizon's cart update events.
    - Upsells: Product Recommendations API `/{locale}/recommendations/products?product_id=…&intent=complementary&section_id=…`, seeded from the first cart item; complementary lists are curated in Search & Discovery. Recommendations already exclude products in the cart, out-of-stock products and gift cards. Fall back to a curated collection when the response is empty. Size choice: reuse Horizon's quick-add modal or a compact variant select.
    - PowerX: replace `window.upcartRefreshCart()` with Horizon's cart refresh after `safeUpdateCartAttributes()`.

## Dropping Rivo and moving to new customer accounts {#accounts}

**What it does today.** We use Rivo only for its **customer accounts widget**, not for loyalty. The account icon in the header doesn't go to an account page: it opens Rivo's pop-up (`#rivo`), where customers sign in and see their account. Rivo is switched on as an app embed, which loads its script on every page.

**On Horizon.** Horizon only supports Shopify's **new customer accounts**, so we're moving to them anyway (decision 4). New customer accounts already include the account features themselves, hosted by Shopify:

- **Sign-in** with a one-time email code (no passwords) or Shop
- **Orders**, order status and tracking
- **Profile and addresses**
- **Store credit**: Shopify's built-in balance that customers can spend at checkout
- **Space to add our own pages** later, through Shopify's account extensions

What it doesn't have is the **pop-up panel** that opens from the header. We build our own: a small panel in the theme that opens from the account icon.

| Piece | What it involves | Effort |
|---|---|---|
| **Account panel** | Opens from the header account icon. Signed out: sign-in button and a short line on why to sign in. Signed in: a greeting and links to orders, profile and addresses. Built as a block in our design system's style. | 1½–2½ days |
| **Store credit balance** *(optional)* | Show the customer's store credit in the panel, if we use store credit | ½ day |
| **Translations and testing** | Three languages, both stores, signed in and out, mobile and desktop | ½–1 day |
| **Total** | | **2–4 days** |

This replaces the ½ day we'd planned for pointing the account icon at Rivo, and Rivo's subscription and script go away. **Switching to new customer accounts** is a Shopify admin setting, already counted under [Collection & cart](collection-and-cart.md).

Because we only use Rivo for the account pop-up (not its loyalty program), **nothing is lost** for customers: there are no points or rewards to wind down.

!!! warning "Before we commit"
    - **Check what the pop-up shows today** (for example saved products), so the new panel covers anything customers actually use.

??? note "Technical details"
    - Today: Rivo embed `rivo-loyalty-rewards-referrals/app-embed` (`config/settings_data.json`); account icon `href="#rivo"` at `sections/manmade-header.liquid:524, 556`. No other Rivo code in the theme.
    - Panel: a block opened from Horizon's account icon (`snippets/header-actions.liquid`), using `routes.account_url`, `routes.account_login_url` and the `customer` object. Confirm on a test store which `customer` fields (for example orders and store credit) Liquid exposes with new customer accounts before promising them in the panel.
    - Store credit: native, multi-currency accounts; requires new customer accounts. Admin API `storeCreditAccountCredit` (scope `write_store_credit_account_transactions`); Flow can call it through "Send Admin API request".
    - Extra pages inside customer accounts would use a customer account UI extension (`customer-account.page.render`, full-page target), which needs an app. With two stores, that means a custom app installed on both. Not needed for the panel.
    - Sources: [Customer account UI extensions: full page](https://shopify.dev/docs/api/customer-account-ui-extensions/latest/targets/full-page) · [Store credit](https://help.shopify.com/en/manual/customers/store-credit) · [`storeCreditAccountCredit`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/storeCreditAccountCredit) · [Rivo Accounts](https://www.rivo.io/solutions/shopify-customer-accounts) · [Complementary recommendations](https://shopify.dev/docs/storefronts/themes/product-merchandising/recommendations/complementary-products)

## Questions to settle

1. What does Upcart do for us besides upsells and the free-shipping bar? (Check its admin settings.)
2. What are the free-shipping thresholds on each store, and do they ever change for campaigns?
3. What does Rivo's pop-up show customers today, and is any of it (such as saved products) used?
4. Are we already on new customer accounts? (Also [decision 4](decisions.md).)
