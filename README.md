# Payment integration guides

[한국어](README.ko.md)

Use payment links, hosted checkout sessions, and signed payment webhooks to sell downloads, memberships, or prepaid app credits. The integration paths work with a static website, a Node.js or Python backend, or any server that can call an HTTP API.

**Evaluating stablecoin checkout?** These guides show where **USDC and USDT payment links** fit when buyers already use wallets. Start with the button and link for a fixed price. Use the checkout API when each purchase has its own order. Read payment status from your server before delivering the product.

| If you need to | Start here |
| --- | --- |
| Add a buy button to a static site, store, or app | [Add a payment link to any website](guides/payment-links.md) |
| Create a hosted checkout for each order and check its status | [Create and track a checkout from any backend](guides/checkout-sessions.md) |
| Match a hosted checkout payment to the original order and review mismatches | [Payment reconciliation for hosted checkout](guides/payment-reconciliation.md) |
| Implement idempotent fulfillment for digital downloads | [Fulfill digital orders after a signed webhook](guides/payment-fulfillment.md) |
| Sell prepaid credits and record a single grant after a signed webhook | [Prepaid credits with a hosted checkout](guides/prepaid-credits.md) |

These guides are maintained by 0to1pay. They include general payment integration patterns and examples using the **0to1pay Sandbox**, where buyers use a wallet and test tokens. Check how your buyers want to pay before choosing a provider. A card link is a better fit when buyers require card or local payment methods.

A public Base Sepolia example recorded a **0.01 test USDC payment, two verified deliveries of one webhook event, and one access grant**. This receipt documents the payment-link flow. The [hosted checkout API guide](guides/checkout-sessions.md) covers the separate order-specific HTTP flow.

[Example receipt and replay evidence](https://github.com/0to1pay/nextjs-usdc-access-pass/blob/main/docs/hosted-payment-link-receipt.md)

[Official quickstart](https://0to1pay.com/docs/quickstart) · [API reference](https://0to1pay.com/docs/api-reference) · [Base Sepolia demo](https://0to1pay.com/demo/base-usdc)
