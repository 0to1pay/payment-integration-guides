# Grant paid downloads, access, or credits once after a signed payment webhook

[한국어](payment-fulfillment.ko.md)

Payment providers can deliver events more than once and in a different order from the updates they describe. For a digital product or an AI credit balance, identify the purchase in your own database and make the delivery operation safe to retry. The same approach works when a server receives a payment webhook while the buyer is away from the app.

## Verify, save, and reconcile

1. **Verify the original request.** Read the raw payload bytes before a framework parses or rewrites the body. Use the provider's verification method, signing key, and timestamp policy. Confirm that the event belongs to the project and environment handling your order.
2. **Save the verified event before acknowledging it.** Persist the event ID and body in an inbox with a unique constraint on the provider, project, environment, and event ID. Return a successful response after persistence. A durable worker can resume processing after a restart.
3. **Resolve the order and current payment decision.** Match the payment to your stored order, account, and expected terms. For older or out-of-order events, consult the provider's current server-side payment state before granting an entitlement. Leave held or unresolved orders pending and handle subsequent adjustments according to your refund or access policy.
4. **Store the grant and the entitlement in one transaction.** Place a unique constraint on the business action, such as `(order_id, action)`, so a second event about the same purchase cannot grant more credits or create another entitlement. When delivery requires a separate service, persist an outbox job in that transaction and pass the same business action key when retrying it.

```text
payment = get_current_payment(saved_order.payment_id)
if payment_matches_order(payment, saved_order) and payment_is_eligible(payment):
    begin transaction
    if insert_grant_once(saved_order.id, "add_credits"):
        record_credit_entry(saved_order.account_id, saved_order.credit_amount)
    commit transaction
```

The sample is pseudocode. Back `insert_grant_once` with a database unique constraint and an insert that returns whether a row was added. A read followed by an unconditional insert can let concurrent webhook handlers both pass the check. Commit the credit entry with the grant. Use a separate fulfillment action key for each distinct line item if one order grants multiple items.

## Exercise the retry path

Create a synthetic order for 10 credits and prepare an eligible payment event in a local test fixture. Deliver the event twice, then deliver an older event for the same order. The ledger should contain one 10-credit entry. Try a payload with an invalid signature and a payment belonging to another project. Both should leave the balance unchanged. For digital downloads, assert that the entitlement belongs to the original purchasing account. Keep the file in private storage and check the signed-in buyer’s stored entitlement before issuing a short-lived download URL. Test the same request from a different buyer.

For 0to1pay, try the public flow with a **Sandbox test project**. Checkout sessions leave the delivery of your digital item or credit balance to your application. Consult the public OpenAPI reference for the payment decision, webhook event fields, and signature requirements. [0to1pay OpenAPI reference](https://api.0to1pay.com/openapi.json) · [Checkout sessions and payment status](checkout-sessions.md)

[Payment reconciliation for hosted checkout](payment-reconciliation.md) · [Prepaid credit ledger replay example](prepaid-credits.md)
