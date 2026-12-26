# Design decisions

The main design decisions and why. Back to the [README](../README.md).

- **Row-Level Security as the boundary between restaurants.** A filter in the app can be skipped by calling the API directly, so the boundary is in the database. The [security review](security-audit.md) showed that function execute grants and column write permissions needed the same care, because the row policies did not cover those paths.
- **One codebase, many stores.** A store is a row and its settings. There is no branch or copy per restaurant, so a fix is made once.
- **Prices are recalculated on the server.** The payment function reads the menu again, applies options, coupons and delivery fee itself, and refuses a total from the browser that is lower than its own.
- **Direct charges with Stripe Connect.** The charge is created on the restaurant's own Stripe account with a platform fee. Signed webhooks record the result, and redelivered events are handled once.
- **A demo that creates no order or account.** The demo checkout runs in the browser and passes the order to the Ownly demo through local storage. Only the demo store does this, and it stores items and totals, never a name, phone or address.
- **AI output is reviewed before it is saved.** Menu translations are drafts the owner approves. The sales suggestions are read-only.
- **Security hardening as its own pass.** A pentest-style review moved the Content-Security-Policy to enforce mode and restricted anonymous access to owner-only tables.
