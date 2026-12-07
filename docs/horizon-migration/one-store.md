---
icon: lucide/merge
---

# One store or two?

## In short

Today we run **two Shopify stores**: Canada at `manmadebrand.com` (English and French, CAD) and the US at `us.manmadebrand.com` (English and Spanish, USD). The question is whether to **fold the US store into the Canadian one as a market**, using Shopify Markets, so we have one store selling to both countries.

It would simplify day-to-day work: one catalogue, one admin, one set of apps. But it's a **business migration, not a theme change**. Both stores already run from **one shared theme repo** with market-specific changes, and that doesn't change if we merge. The hard parts are outside the theme: **US fulfillment through ShipMonk**, **refunds on past US orders**, and **payments, tax and accounting**.

## Pros and cons

| Pros | Cons |
|---|---|
| **One admin to run.** Settings, shipping, discounts and theme publishing are done once instead of per store. | **ShipMonk has to work as one location** in a shared store, fulfilling only US orders (to confirm with ShipMonk). |
| **One catalogue and one place to edit content.** Products, pages, menus and translations are managed once. | **Past US orders stay in the old store.** Refunds, returns and exchanges on them must be done there, so the US store stays open for a while. |
| **No custom store switcher or redirect.** Shopify Markets detects the country and shows the right currency, language and prices. Saves 1–2 days of custom build and removes a fragile script. | **Payments and payouts change.** US sales would be paid out through the Canadian store's Shopify Payments account, with a fee if paid out in USD. |
| **Better SEO.** One domain with country versions that Shopify links up automatically (hreflang), instead of two separate sites competing. | **US sales tax and accounting change.** A Canadian store selling into the US, from a US warehouse, needs tax and accounting advice. If the US store belongs to a separate company, this may be the deciding factor. |
| **One set of apps.** Fewer subscriptions and one setup each for Okendo, Klaviyo, Gorgias and the rest. | **Every app needs merging or re-setup.** Reviews, email lists, help desk, tracking and A/B tests each have their own move. |
| **One customer list and one view of reporting** across both countries. | **Data migration is manual.** Shopify has no "merge stores" button: customers, gift cards and history are moved with export/import tools, and imported orders are history only. |
| **Shared inventory and promotions** run once, with market-specific prices where needed. | **More risk if done at the same time as Horizon.** Two big changes at once are harder to test and roll back. |

## What would be involved

### 1. US fulfillment (ShipMonk), the main blocker

In one store, ShipMonk becomes **one of our inventory locations**. Shopify's order routing then sends US orders to the ShipMonk location and Canadian orders to our Canadian fulfillment. Shopify supports this once a store has two or more locations, including rules based on the shipping country.

What has to be true:

- **ShipMonk's Shopify app must accept orders for its location only.** ShipMonk advertises "location enabled" support, but we need them to confirm it only picks up orders routed to its location, and only syncs stock for that location.
- **Stock has to be at the right location.** In a shared store, a product with no stock at ShipMonk can show as sold out to US shoppers even if Canada has plenty. Products sold only in one country are set per market.
- **Returns for US orders** need a US return address and a process at ShipMonk, the same as today.

### 2. Past orders and refunds

Orders can't be moved between stores with their payments attached. Migration apps can copy past orders across **for history and reporting**, but they can't be refunded or fulfilled from the new store.

- **Keep the US store open on a paid plan** until the return window (and any warranty or chargeback window) has passed for its last orders. Check with Shopify whether a paused plan still lets us issue refunds.
- **Customer service** needs to know which store an order came from. A cut-off date ("orders before X are in the US store") keeps it simple.
- **Gift cards and store credit** sold in the US store don't move by themselves. We reissue balances in the merged store or keep honouring them in the old one.

### 3. Payments, tax and accounting

- **Shopify Payments.** The merged store's Shopify Payments account is Canadian. It can take payments in USD and pay out in USD to a USD bank account, but Shopify charges a multi-currency payout fee (1.25% on Plus). Converting to CAD avoids that fee but adds exchange rates.
- **US sales tax.** Whatever state registrations and tax settings the US store has today need moving to the Canadian store. ShipMonk's warehouse also creates a tax obligation in its state.
- **Which company sells.** If the US store is run by a separate US company, merging changes who sells to US customers, with knock-on effects for banking, tax filings and contracts. **This needs our accountant before anything else.**
- **Prices.** US prices are set as fixed USD prices for the US market (not converted from CAD), so they stay the same as today.

### 4. Customers and marketing

- **Customer accounts.** Customers are exported and imported. With Shopify's new customer accounts (sign-in by email code), nobody needs a password reset.
- **Marketing consent.** Email and SMS consent must be carried over correctly for every customer, or we lose the right to email them.
- **Klaviyo.** Two accounts or lists to combine, plus flows that check which store a customer is from.

### 5. Apps

| App | What changes |
|---|---|
| **Okendo** | Merge US reviews into one account so products keep all their reviews |
| **Klaviyo** | Combine lists and flows; keep consent |
| **Gorgias** | Connect one store; keep past tickets linked to the old store |
| **AfterShip** | One tracking page instead of two (today the theme picks the account by store) |
| **PowerX, Back in Stock** | Set up once for both markets |
| **Shoplift** | Re-create tests in the merged store |

### 6. Domain, SEO and ads

- `us.manmadebrand.com` becomes the US version of the main site, for example `manmadebrand.com/en-us`. Every old US address needs a redirect.
- Google Merchant Center, Meta and other ad catalogues are reconnected to the merged store, with a feed per country.

### 7. The theme

Little changes here. We already run one theme repo across both stores and make market-specific changes, and we'd keep doing that in a merged store. The differences are small:

- **No CA↔US switcher or geo-redirect to build.** Horizon's own country and language picker handles it, saving 1–2 days.
- **Store-specific code becomes market-specific.** A few places check which store they're on (for example the AfterShip account); those check the market instead.
- **Translations**: one store with English, French and Spanish, each turned on for the right market.

## When to do it

Because the theme works the same either way, the merge doesn't have to be tied to the Horizon timeline. The main question is risk:

- **Separately (before or after Horizon).** Recommended. Each change can be tested and rolled back on its own.
- **With Horizon.** One cutover instead of two, but two large changes tested together and harder to untangle if something goes wrong.

We haven't estimated the full merge: most of the work is operations, finance and data, not development. On the theme side, merging saves the store switcher (1–2 days); otherwise the theme work is about the same.

## Questions to settle

1. **Is the US store owned by a separate US company?** (Accountant.)
2. **Can ShipMonk's Shopify app fulfil only orders routed to its location**, and sync stock only for that location? (ShipMonk.)
3. **Who fulfils Canadian orders today**, and how would they connect to the merged store?
4. **How long must the US store stay open** for refunds, returns and chargebacks? Can a paused plan still issue refunds? (Shopify.)
5. **Are both stores on Shopify Plus**, and what would we save on plans and app subscriptions?
6. **How many products are sold in only one country**, and do prices differ beyond currency?
7. **Outstanding US gift card balances**: how many, and do we reissue or honour them in the old store?

??? note "Sources and technical details"
    - Domains in the theme: `manmadebrand.com` (CA) and `us.manmadebrand.com` (US). AfterShip account chosen by `shop.permanent_domain` in `manmade-order-tracking-hero-aftership.liquid`; US-specific translations such as `colors_us` in `locales/`.
    - [Shopify: understanding order routing](https://help.shopify.com/en/manual/fulfillment/setup/order-routing/understanding-order-routing) · [Setting up order routing](https://help.shopify.com/en/manual/fulfillment/setup/order-routing/setting-up-order-routing)
    - [Shopify Payments: payouts in multiple currencies](https://help.shopify.com/en/manual/payments/shopify-payments/store-currency/payouts-in-multiple-currencies) · [Payouts in Canada](https://help.shopify.com/en/manual/payments/shopify-payments/supported-countries/canada/payouts)
    - [Shopify: US tax liability](https://help.shopify.com/en/manual/taxes/us/us-tax-liability)
    - [ShipMonk + Shopify](https://shipmonk.com/partners/shopping-carts/shopify) (lists "location enabled"; no detail on location-only routing)
    - Merging guidance (third-party, unverified): [Orbe: consolidating Shopify stores](https://orbe.app/blogs/blog/consolidating-shopify-stores) · [Shopify Community: merging US and CA stores](https://community.shopify.com/t/merging-2-shopify-stores-for-us-and-ca-into-1-shopify-store-with-2-markets/358036)
