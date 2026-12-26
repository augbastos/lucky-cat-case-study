# Lucky Cat

Ordering and counter software for small restaurants and takeaways: customers order from their phone, and the shop runs the kitchen and the till from one screen.

<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.webp">
  <img src="assets/hero.webp" alt="The public Tillr and Ownly demo. On the Ownly shop dashboard, a delivery order from the Tillr demo waits under To start, with one order cooking and one ready. On wider screens, the Tillr menu sits beside it on a phone with two items in the basket.">
</picture>

*Sample data from the public demo.*

**The problem.** An ordering site, a stock spreadsheet and a staff rota that do not talk to each other.<br>
**What I built.** Two apps on one backend. Customers order in **Tillr**; the shop runs orders, menu, stock, rota and payroll in **Ownly**. I designed and built it as one developer, directing AI coding agents (Claude Code, Codex).<br>
**The decision that shapes it.** One database serves every restaurant, and the database itself keeps each one's data apart (Postgres Row-Level Security), not only the app code. My own security review found [three holes in the database permissions](#security), now closed.

**[Order in the Tillr demo](https://luckycat.ie/demo/tillr)** · **[See it arrive in the Ownly demo](https://luckycat.ie/demo/ownly)** · [Product page](https://luckycat.ie/restaurants) · [hello@augbastos.dev](mailto:hello@augbastos.dev)

Use the same browser for both demos and your order shows up on the shop's board. No account or card needed, and the demo order stays in your browser. The Ownly demo opens the dashboard, orders, menu and reports.

This is a case study. The source is private, because it is a commercial product, so there is no product code here.

## Status

> The system is deployed. Stripe is in live mode, and the card payment was tested end to
> end with a real €1 payment of my own. The architecture and the security review described
> here come from that deployed system.

## How it works

```mermaid
flowchart TD
    C["Customer's phone<br/>Tillr"]
    F["Edge Functions"]
    D[("Postgres<br/>Row-Level Security")]
    S["Stripe Connect"]
    O["Shop screen<br/>Ownly"]

    C -->|saves the order| D
    C -->|asks to pay| F
    F -->|prices it from the menu| D
    F -->|creates the charge| S
    S -->|signed webhook| F
    D <-->|live orders and status| O
```

- **A restaurant is data, not a fork.** A new store is a row and its settings. Store data carries a `store_id`, and database policies check it.
- **The server sets the price.** The browser's total is never trusted. The payment function prices every line again from the menu, rechecks coupons and refuses a total that is too low.
- **The charge sits on the restaurant's own account.** The payment function creates it there through Stripe Connect, with a platform fee to Lucky Cat, and signed webhooks mark the order paid. Automated tests cover the split.
- **AI suggests, people decide.** In Ownly, one button asks Claude for suggestions based on the last 30 days of sales. Another drafts menu description translations with Gemini, and the owner reviews them before saving. Neither changes the shop's data on its own.

<picture>
  <source media="(max-width: 600px)" srcset="assets/tillr-order-mobile.webp">
  <img src="assets/tillr-order.webp" alt="From the Tillr demo: the menu with photos and prices and, on wider screens, the order confirmation with a sample status from received to delivered.">
</picture>

*The customer's side: pick from the menu, then follow the order.*

<picture>
  <source media="(max-width: 600px)" srcset="assets/ownly-menu-mobile.webp">
  <img src="assets/ownly-menu.webp" alt="The Ownly menu screen listing dishes with category, price, VAT rate and an availability switch. Cheesecake is switched off.">
</picture>

*The shop's side: one switch takes a dish off sale.*

## Three things that broke

### A cancelled order could come back

- **What was wrong:** a payment arriving after the shop had cancelled an order would put it back in the kitchen queue and use up stock and loyalty points.
- **Why:** the payment webhook treated every successful payment as a live order.
- **What I changed:** the webhook now records the money and leaves the order cancelled. The shop is warned and chooses to refund or prepare it. "Prepare" checks Stripe for refunds before and after, and moves the order with one conditional update, so two taps count once. A declined card followed by a successful retry still returns to the queue.
- **How I proved it:** tests with a simulated Stripe and database cover the late payment, a redelivered event, a refund that lands halfway and two taps at once.

### Security tests that passed without running

- **What broke:** a CI step meant to run 17 access-control tests skipped all of them and showed green.
- **Why:** the step was given no credentials, and the suite skips itself when it has none. That is right on a laptop and wrong in CI.
- **What I changed:** the step now gets the credentials, and a missing one makes CI fail.
- **How I proved it:** I found it by reading the job log, not the job colour. A sentinel test now fails in CI whenever a credential is missing.

### A public demo that wrote to the production database

- **What broke:** finishing a demo order created an anonymous user and order rows in production. With writes blocked, the visitor got an error instead of a confirmation.
- **Why:** the demo went through the same checkout calls as a real order.
- **What I changed:** the demo checkout now runs entirely in the browser and hands the order to the Ownly demo through local storage.
- **How I proved it:** a test checks that the demo checkout module does not import the database client. A network log of a full demo order on the public site shows no order or account being written. Visit analytics are sent only if you allow them.

## Security

I reviewed the deployed system against its real database grants and API, not only the code. Three holes I closed:

- A session, even the anonymous one a customer gets by opening a menu, could attach itself to another restaurant.
- A signed-in session could change another restaurant's stock.
- A store owner could change their own billing plan.

[How each one worked and how it was fixed](docs/security-audit.md)

## Stack

| Part | Technology |
|---|---|
| Tillr (customer) | React, TypeScript, Vite |
| Ownly (shop) | HTML, CSS and JavaScript, installable, with a service worker |
| Backend | Supabase: Postgres with Row-Level Security, Edge Functions on Deno, Realtime |
| Payments | Stripe Connect |
| AI | Claude (Anthropic API), Gemini |
| Hosting | Cloudflare Pages |
| Tests | Deno, Vitest, Playwright |

More detail: [design decisions](docs/decisions.md) and the [security review](docs/security-audit.md). More of my work: [augbastos.dev](https://augbastos.dev)

## Licence

All rights reserved. No permission is granted to copy, modify, distribute or reuse any part of this repository without prior written permission from the copyright holder. See [LICENSE](LICENSE).
