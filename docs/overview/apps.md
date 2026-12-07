---
icon: lucide/blocks
---

# Apps: build or buy

For each app the question is **build or buy**: keep paying for it, or build the feature into our own theme. We keep the apps that run a real service behind the scenes, and **build our own replacements for Upcart and Rivo**. Both load their own scripts on every page, so replacing them is better for **security** and **performance**.

| App | Recommendation | What we do on Horizon |
|---|---|---|
| **Okendo** (reviews), **Klaviyo** (email/SMS), **Back in Stock**, **Gorgias** (chat), **PowerX** (pricing), **AfterShip** (tracking) | **Buy** (keep) | Switch back on and re-add their blocks |
| **Upcart** (side cart with upsells and a free-shipping bar) | **Build** | Our own upsells and free-shipping bar inside Horizon's cart drawer: **6–10 days** |
| **Rivo** (the account pop-up; we don't use its loyalty features) | **Drop** | Shopify's new customer accounts plus our own account panel: **4–6 days** |

!!! warning "Risk: our cart could convert worse than Upcart"
    Upcart's upsells and free-shipping bar are tuned for conversion, and our first version may not match them straight away. To keep that risk small:

    - **Export Upcart's numbers before switching it off** (upsell views, adds and revenue, and average order value), so we have a baseline.
    - **Pick complementary products in Shopify's Search & Discovery app** for our main products, so the upsell row is never empty.
    - **Track upsell views and adds from day one** and compare them with the baseline in the first weeks after launch.
    - **Keep Upcart's plan active until the numbers hold up**, so we can switch back if they drop.

Tracking and testing scripts (Shoplift, Clarity and others) are copied across. Hulk Form Builder is already uninstalled and isn't brought over. One of our 86 sections simply holds app blocks (Okendo and Klaviyo), which is why the verdict table on the [summary](../index.md#the-big-picture) adds up to 85.
