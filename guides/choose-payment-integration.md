# Choose a payment integration for digital downloads or app credits

[한국어](choose-payment-integration.ko.md)

When a card checkout is difficult to set up, start with the payment methods your buyers can actually use. Then decide how your backend will match the payment to the order and release the download or add credits.

| Buyer or order requirement | Start with |
| --- | --- |
| Buyers need cards or a local payment method | A hosted link from a provider that supports the buyer's payment method and your business location. [Stripe Payment Links](https://docs.stripe.com/payment-links) is one example to evaluate. |
| Buyers already use wallets and the item has a fixed price | A hosted stablecoin payment link. Confirm that buyers can use the chosen asset and network, then place the link behind a buy button. [Payment link workflow](payment-links.md) |
| Your backend owns the price, cart, or credit pack | Create an individual hosted checkout session for each order. Save the provider's payment ID against your order before directing the buyer to checkout. [Checkout session workflow](checkout-sessions.md) |

## Decide who reconciles the order

Direct wallet transfer can work for occasional sales if you can identify each payment and match its recipient, network, asset, and amount to the correct order. A hosted checkout can provide a payment ID and a signed webhook for automated fulfillment. Verify the event, [reconcile the receipt with the original order](payment-reconciliation.md), and record the delivery or [credit grant](prepaid-credits.md) under a unique order key. The browser return URL can show order status while these checks run on the server.

## When 0to1pay fits

Evaluate 0to1pay Sandbox when your buyers use stablecoin wallets and you need to try hosted checkout, server-side payment lookup, and signed webhooks. Choose an integration reference for [Node.js and Express](https://0to1pay.com/examples/express.zip), [Python and FastAPI](https://0to1pay.com/examples/fastapi.zip), or a [backend using HTTP](https://api.0to1pay.com/openapi.json). Verify the asset, network, and project availability before any live rollout.

A recorded Base Sepolia test purchase shows 0.01 test USDC, two verified webhook deliveries for one event, and one access grant. The record covers a hosted payment link. [Public test receipt](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md) · [0to1pay Sandbox quickstart](https://0to1pay.com/docs/quickstart)
