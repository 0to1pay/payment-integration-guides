# Payment reconciliation for hosted checkout

[한국어](payment-reconciliation.ko.md)

Reconcile a hosted checkout by matching the provider's payment and confirmed receipt to the order saved by your backend. Use this flow for both signed webhook deliveries and periodic status checks when a buyer leaves the page. A return URL shows the order status from your server.

## Match the payment to the original order

1. **Save the order and payment reference.** Persist your order reference, buyer account, expected amount, currency, and payment network before redirecting the buyer. Store the provider's payment ID against the order. Compare token amounts as integers in atomic units with the expected scale.
2. **Read current state on the server.** Verify and save a signed webhook before acknowledging it. Use the payment ID to load the original order and query the provider when you need its current status. Retry transient lookup failures with backoff. The order stays pending until its payment and receipt can be reconciled.
3. **Compare the decision and receipt.** Match the merchant, project, environment, payment ID, order reference, expected amount, and intended asset and network. A finalized deposit can be associated with an order without establishing the buyer's identity. Use the buyer account already attached to the order. Review mismatches, unexpected amounts, and conflicting snapshots before granting access.
4. **Apply the result once.** Store the latest processed version for the payment to protect against older or out-of-order events. A duplicate notification can trigger a fresh lookup, and the grant still uses the same order-level idempotency key. Send adjustments on an already-fulfilled order through your refund and access policy.

## 0to1pay Sandbox checks

With a scoped server key that has `payments:read`, read `GET /v1/payments/{payment_id}` for `funding_status`, `decision.status`, and `resource_version`. Read `GET /v1/payments/{payment_id}/receipt` for the current finalized funds. Check the receipt's `availability` and match `confirmed_received` using the exact asset, network, atomic amount, and scale. Confirmed adjustments can reduce the amount shown on the receipt.

For an exact-amount sale, an available matching receipt, `funding_status: funded`, and `decision.status: eligible` can proceed under the merchant's policy. Leave unavailable or still-pending results unresolved. Route inconsistent or held results to review.

## Exercise the cases locally

Use a synthetic Base Sepolia order for 0.01 test USDC (`10000` atomic units at scale 6). This table describes fixtures, with no payment request or transfer required.

| Fixture | Expected handling |
| --- | --- |
| Exact expected asset, network, and amount, and an eligible decision | Mark the original order ready and grant access once. |
| The same symbol or amount on another network, or a different token | Keep the expected order unresolved and review the mismatch. |
| Confirmed adjustment after the order was paid | Reconcile against the current receipt and apply the merchant's refund and access policy. A new grant is unnecessary. |
| Older or repeated webhook after the eligible order was fulfilled | Preserve the newer state and leave the grant count at one. |

[Public OpenAPI](https://api.0to1pay.com/openapi.json) · [Create a hosted checkout session](checkout-sessions.md) · [Verify a signed webhook and grant access once](payment-fulfillment.md)

[Run a synthetic Python replay with an order mismatch and a stale callback](replay-checkout-fixture.md)
