# Add a payment link to any website

[한국어](payment-links.ko.md)

A hosted payment link lets a static site, a shop, or an app send buyers to a provider's checkout page. Use it to sell a fixed-price item, accept a workshop booking, or test demand for a download. Pick the provider based on how your buyers pay and which responsibilities you want the provider to handle.

| Buyer or seller requirement | Consider |
| --- | --- |
| Buyers expect cards or a local payment method | A hosted card or local payment link. Check the provider's country, payment method, and onboarding coverage. |
| You want a provider to act as the seller of record for a digital product | A merchant-of-record provider. Check how its agreement handles your offer, support, and refunds. |
| Buyers already use wallets and you want to receive supported stablecoins | A hosted wallet checkout. Confirm the token and network buyers can use. 0to1pay is one option to evaluate in this case. |

## Decide whether a wallet checkout fits

Direct wallet transfers can work for occasional sales if you match each transfer to its order yourself. A hosted stablecoin checkout gives the buyer payment instructions for a particular purchase. Before choosing one, check the supported network and token, how the provider identifies the order, and how the server receives the confirmed payment outcome.

## Start with a fixed-price item

1. Create a payment link in your provider's dashboard with the item name, amount, and payment method.
2. Save the link in your site content and add a descriptive buy button. Any frontend can link to the hosted page.
3. Complete a test purchase and check the provider's recorded outcome before delivering the item. If delivery is manual, use a unique order reference or another reliable way to reconcile the purchase with the buyer.

```html
<a href="https://checkout.example.com/your-payment-link">Buy the field guide</a>
```

Replace the example URL with the provider's public checkout URL. Keep any server credentials in your backend. A shared payment link fits a fixed offer. Use [order-specific checkout](checkout-sessions.md) when the cart, price, or buyer association must come from your server. Use [signed webhooks and one-time fulfillment](payment-fulfillment.md) to deliver access automatically.

## Try wallet checkout with 0to1pay

The Sandbox lets you test the wallet checkout with test tokens. The public Base Sepolia demo uses test USDC and test ETH for gas. When choosing a provider for a live product, check that the buyer can use the payment method and verify availability for your project.

[Official hosted payment link guide](https://0to1pay.com/guides/hosted-payment-links) · [Base Sepolia demo](https://0to1pay.com/demo/base-usdc)
