# What a security review found, and fixed

Back to the [README](../README.md).

A security review I ran against the deployed system (adversarial testing against the actual database grants and API behaviour, not just a code read-through) turned up real bugs. Three worth naming:

## A session could join any restaurant

- **What was open:** a signed-in session could edit its own profile row, including which store it pointed to. The anonymous session a customer gets when opening a menu counts as signed in. Several server functions treated that field as proof that the caller worked at the store, including the counter payment function.
- **Why:** the table allowed writes on every column, and the trigger meant to stop self-promotion checked the role but never the store.
- **Fix:** browsers lost write access to the table, and the trigger now refuses a store the user is not a member of.
- **Proof:** a test repeats the attack and expects it to be refused.

## Another restaurant's stock could be changed

A stock-adjustment function was meant to run only as an internal database trigger, but Postgres's default grants left it callable over the REST API with no ownership check. Any signed-in session, including an anonymous checkout session, could call it with any store's ID. **Fix:** direct execute access was revoked. The trigger does not need that grant to keep firing.

## A store could pick a cheaper price for itself

Row-Level Security limited writes to a store's own row, but nothing restricted which columns. An owner could change their own `billing_plan`, and checkout trusted it. **Fix:** the blanket write grant was revoked, `UPDATE` was granted again only on the columns a store edits, and billing and Stripe fields were taken out of client reach.

## A process bug: the database and git disagreed

Some earlier fixes had been applied straight to the database and never committed as migrations, so the schema in git no longer matched the deployed one. I wrote the missing migrations so the repository describes what is running.
