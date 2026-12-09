# Create a hosted checkout for each order and check its payment status

[한국어](checkout-sessions.ko.md)

Use an order-specific hosted checkout when your app sets its own prices, tracks individual purchases, or grants access automatically. A reusable payment link can suit a fixed-price product with manual follow-up. For a cart or customer account, start with an order in your own database and attach the payment provider's identifier to it. The browser can open the hosted payment page while your backend retains control of order state.

## Create and track the checkout

1. **Resolve the order on your server.** Load the product and price from your catalog, check that the caller can act on the order, and choose the currency and payment network from your configuration. Give each purchase a unique order reference and save its checkout idempotency key before calling the provider.
2. **Create the payment session.** Use the server credential over HTTPS. Store the returned payment ID against your order and redirect the buyer to the returned checkout URL. When retrying an interrupted request, reuse the original request body and idempotency key.
3. **Confirm payment on your server.** A return URL brings the buyer back to your app. Look up the payment with the provider or process a verified webhook before changing the order or granting access. Keep an order pending while the outcome is unresolved and show a clear status if review is required.

## 0to1pay Sandbox example

This example uses a merchant test project with a verified Base Sepolia receiving address and a test server key with `payments:write` and `payments:read`. The buyer uses a wallet and test tokens. `10000` represents 0.01 test USDC on this network. Substitute your actual server-owned order reference for `sample-order-101`.

```sh
curl --fail-with-body https://api.0to1pay.com/v1/checkout-sessions \
  -H "Authorization: Bearer ${ZERO_TO_ONE_PAY_API_KEY}" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: checkout:sample-order-101' \
  --data '{"order_ref":"sample-order-101","title":"Sample field guide","network_id":"eip155:84532","amount_atomic":"10000"}'
```

Persist `payment_id` and send the buyer to `checkout_url`. After the buyer returns, fetch the saved payment ID from your server.

```sh
curl --fail-with-body "https://api.0to1pay.com/v1/payments/${PAYMENT_ID}" \
  -H "Authorization: Bearer ${ZERO_TO_ONE_PAY_API_KEY}"
```

Read `funding_status` and `decision.status` from the response. For an exact-amount Sandbox payment, first match the saved order and intended network and asset against the provider's payment and receipt. A funded payment with an eligible decision can proceed under your order policy. Keep other outcomes pending or route them to review as appropriate. Keep both HTTPS calls on your backend. These requests can also be implemented with an HTTP client in Go, Java, .NET, PHP, or another server environment.

[Payment lifecycle and receipt](https://0to1pay.com/docs/lifecycle) · [0to1pay OpenAPI reference](https://api.0to1pay.com/openapi.json) · [Python SDK](https://pypi.org/project/0to1pay/) · [Merchant Sandbox setup](https://0to1pay.com/merchant) · [Grant access or credits once after payment](payment-fulfillment.md)

[Express example (ZIP)](https://0to1pay.com/examples/express.zip) · [FastAPI example (ZIP)](https://0to1pay.com/examples/fastapi.zip)
