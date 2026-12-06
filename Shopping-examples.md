Use these prompts as starting points in a chat with Grocery. Quantities are examples. Prices, delivery and stock depend on the stores and the account in use.

## Compare a single product

> Find 1 L cartons of 3% milk in Shufersal and Rami Levy. Match the same barcode where possible. Show price per carton and per litre, and flag products that differ.

An exact barcode helps distinguish the same product from a similar one. For a specific brand, pack size or grade, name it in the request. You can write the prompt in your own language and ask Grocery to use Hebrew catalog queries.

This is the equivalent product-search input for an MCP client calling `search_all_stores`.

```json
{
  "query": "חלב 3% 1 ליטר",
  "limit": 5,
  "sortBy": "unitPrice",
  "stores": ["shufersal", "rami-levy"]
}
```

Look at the same-barcode offers to compare an exact product. If those offers are empty, the surrounding results can still show comparable alternatives. Check their brand, pack and unit before drawing a conclusion. If you have an exact barcode from an earlier result, ask for that product explicitly when you build the basket.

## Compare ingredients for a meal

| Meal | Example shopping request |
| --- | --- |
| Olivier salad | Compare potatoes, carrots, 0.5 kg of chicken breast, 12 size M eggs, canned green peas, salted pickles and mayonnaise. Show missing items and the requested quantity for each ingredient. |
| Mexican tacos | Compare corn tortillas for wrapping, black beans, tomatoes and limes. Count only soft corn tortillas. List any chips or other alternatives separately. |
| Greek salad | Compare cucumbers, tomatoes, red onions, olives and feta. Keep other cheeses outside the comparable total. |
| Thai green curry | Compare green curry paste, coconut milk, rice and chicken. List ready-made curry sauce separately if a store has no paste. |
| Chickpea salad | Compare canned chickpeas, cucumbers, tomatoes, lemon and parsley. Keep dried chickpeas and prepared hummus separate. |

When exact sizes, weights or ingredient forms matter, ask for a like-for-like total, and ask which lines were excluded. For example, 1 L of milk and a 2 L carton can have a useful per-litre comparison while still costing different amounts at the cart.

### Walkthrough for Greek salad

1. Give quantities and constraints. For example, request 0.5 kg of tomatoes, 0.5 kg of cucumbers, one suitable pack of feta and one jar of olives.
2. Ask for three numbers per store when available. Request the priced product subtotal, the comparable portion and the total with delivery. Ask for a list of any missing products and any estimate that changes the cheaper-store recommendation.
3. Suppose one store only has a different cheese. Keep that item outside the like-for-like total and decide whether you will accept the alternative before adding it. If one store sells tomatoes in packs, review the actual pack count and estimated weight.
4. Choose a store and request a dry run. Compare its preview with the agreed items before making the real addition.

### Stay within a budget

> Compare a grocery list for one week with a budget of ₪250 including delivery. Keep 1 L milk, 12 M eggs and plain rice fixed. Suggest optional changes separately. If a delivery fee or minimum is unknown, show what the budget comparison still leaves open.

Compare the delivered total for a complete basket before splitting the list. Splitting can make items individually cheaper while adding a second delivery fee. If an order falls below the retailer's minimum, ask which existing items or agreed additions would make it eligible.

[How Grocery matches ingredients and reads quantities](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#compare_basket)

## Plan from a previous purchase

> Price the items from my latest Shufersal order in both stores at today's prices. Identify replacements and show delivery separately.

This uses the order as a product list when the connected account can read past orders. The amount paid on the original order reflects its actual weights and charges. Treat today's basket as a fresh estimate.

For a tool client, the corresponding input is `{"source":{"store":"shufersal","order":"latest"}}` to `compare_basket`. If a store cannot find a past-order barcode, the tool can match by name. Review those lines as candidates because a name match can have a different size or brand. Add agreed items as a separate step, using the current store's product references and quantities.

## Reuse a regular shopping list

> Save my usual 1 L milk as a preference with the exact barcode we selected. Next time, include it in my usual basket and show its recent price history.

Preferences are scoped to the signed-in person in the hosted service. Price history is available only for observations collected by the deployment. When no observations exist yet, the current catalog price can still be useful.

You can build one basket using preferences and one-off items together. For example, add your saved milk preference and a query for size M eggs. If the preference pins a barcode, review any missing result before moving to another product. Compare the latest observed price with the item's usual price at the same store when deciding if a promotion is worthwhile.

[Pricing past orders](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#pricing-a-past-order) · [Preferences](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#household-preferences) · [Price history](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#price_history)
