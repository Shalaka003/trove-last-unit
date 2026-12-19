# Last unit hold · Trove Brands

**Keep two carts from promising the last bottle.** A shopper sees an accurate next step when another storefront reserves the same item. The inventory service owns the final hold.

[Open the interactive concept](https://shalaka003.github.io/trove-last-unit/) · [One-page proposal](brief.pdf) · [Product reference](https://trovebrands.com/)

![Interactive preview of Last unit hold](preview.png)

## Try both paths

Start in **Storefront · 24 oz insulated bottle**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Reserve one | The stock service accepted the hold. Checkout can continue until the hold expires. |
| Preview stock alert | The last bottle is reserved elsewhere. Keep the color and size for an optional back-in-stock alert. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

I’d write one acceptance test with Fulfillment. When two buyers request the last unit at once, only the first confirmed reservation gets a promise. The second sees a stock alert. Repeating the same request ID must return the original outcome.

## Pilot and rollback

**Primary measure** · Oversold units per simultaneous checkout

Shadow a single product across two storefronts for seven days. Measure oversold lines per confirmed order line and alert opt-ins. Compare against matched launch hours. Disable promises if the stock feed is stale or any duplicate reservation appears.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Trove Brands. No production connections, transactions or live writes.
