---
icon: lucide/merge
---

# One store or two?

Today Canada (`manmadebrand.com`) and the US (`us.manmadebrand.com`) are **separate Shopify stores**. We could fold the US store into the Canadian one as a **market**, so one store sells to both countries. It's a **business migration, not a theme change**: both stores already run from one shared theme repo with market-specific changes, and that stays the same either way.

| Pros | Cons |
|---|---|
| One catalogue and one admin to maintain | **ShipMonk** (our US 3PL) must fulfil only US orders from a shared store: needs confirming with ShipMonk |
| No custom CA↔US switcher or redirect: Shopify detects the country | **Past US orders** can't move: refunds and returns on them stay in the old US store, which stays open for a while |
| Better SEO: one domain with country versions | **Payments, tax and accounting** change, especially if the US store belongs to a separate company |
| One set of apps and subscriptions | Every app (Okendo, Klaviyo, Gorgias…) needs merging or re-setup |
| One customer list and combined reporting | Customers, gift cards and history are moved manually; Shopify has no merge button |

**First questions:** does a separate US company own the US store (ask our accountant), and can ShipMonk fulfil only the orders routed to its location (ask ShipMonk)?
