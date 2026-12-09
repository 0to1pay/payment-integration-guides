# Sell prepaid credits with a hosted checkout and a signed webhook

[한국어](prepaid-credits.ko.md)

Use one-time credit purchases when customers buy a defined number of app credits and spend them later. This pattern fits an AI tool or API that already keeps each customer's credit balance. If buyers use USDC or USDT wallets, a hosted stablecoin checkout is one way to take payment for the pack.

## Store the credit pack and payment together

1. Make a server-owned order that records the buyer, pack size, price, and expected asset and network. A repeated checkout request for that order should reuse the original idempotency key.
2. Create a [hosted checkout session](checkout-sessions.md), store its payment ID, and send the buyer to the hosted URL. Show the order state from your server on the return page.
3. Verify the signed webhook from the raw request body, save the delivery, and reconcile the confirmed payment with the stored order. Verify the project, environment, buyer association, amount, and asset. Wait or ask for review when the payment is unresolved.
4. Append one credit grant keyed by order ID. If you maintain a separate cached balance, update it in the same database transaction and only when the insert creates a new grant.

## Run a local replay example

This SQLite example starts after a synthetic payment has already been verified. Run the `INSERT` twice against the same database, then read the ledger. The result is **one grant for 10 credits**. A production handler should surface a mismatch if a repeated attempt conflicts with the original account or quantity.

```sql
CREATE TABLE credit_grants (
    order_id TEXT PRIMARY KEY NOT NULL,
    account_id TEXT NOT NULL,
    credits INTEGER NOT NULL CHECK (credits > 0)
);

INSERT INTO credit_grants (order_id, account_id, credits)
VALUES ('order-fixture-101', 'buyer-fixture-01', 10)
ON CONFLICT (order_id) DO NOTHING;

SELECT COUNT(*) AS grants, COALESCE(SUM(credits), 0) AS credits_granted
FROM credit_grants
WHERE account_id = 'buyer-fixture-01';
```

Exercise one verified payment, a duplicate delivery, a second event about the same order, and a payment with the wrong amount. Only the verified matching payment should add credits. Handle refunds or adjustments as separate ledger entries under your application policy, with their own keys.

0to1pay Sandbox can provide wallet checkout and payment events. The merchant app owns the credit ledger and credit issuance.

[0to1pay Sandbox quickstart](https://0to1pay.com/docs/quickstart) · [Signed webhooks and fulfillment](payment-fulfillment.md) · [Payment reconciliation](payment-reconciliation.md)

[Run the Python reconciliation and credit-grant fixture](replay-checkout-fixture.md)
