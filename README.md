# Trove Brands — Who gets the last bottle?

Work sample for **Product Owner** by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/)

Two storefronts show one bottle. Checkout needs a confirmed reservation before promising the shopper that item.

[Open the demo](https://shalaka003.github.io/trove-last-unit/)  •  [Read the brief](brief.pdf)  •  [Try the sandbox](https://shalaka003.github.io/trove-last-unit/sandbox.html)  •  [Product reference](https://trovebrands.com/)

## Try it

- **Reserve one** — The stock service accepted the hold. Checkout can continue until the hold expires.
- **Preview stock alert** — The last bottle is reserved elsewhere. Keep the color and size for an optional back-in-stock alert.

## Decision rule

Monitor one product across two stores for seven days. Track oversold lines per confirmed order line. Stop promising availability on stale stock or duplicate reservations.

---

Independent proposal with simulated examples. To run locally, open `index.html` in a browser.
