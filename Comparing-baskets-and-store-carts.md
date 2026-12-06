Use `compare_basket` to compare products and estimated basket prices in Shufersal and Rami Levy. Include requirements such as package size, unit count, and egg grade in the request. Review missing items and proposed alternatives before choosing a store.

## Example comparison request

The following input asks for two cartons of milk, one pack of twelve eggs and half a kilogram of carrots. The number in each `quantity` field applies to the product basis in the corresponding line.

```json
{
  "items": [
    { "query": "חלב 3% 1 ליטר", "quantity": 2 },
    { "query": "ביצים M 12", "quantity": 1 },
    { "query": "גזר", "quantity": 0.5 }
  ],
  "stores": ["shufersal", "rami-levy"]
}
```

In the response, check the offers for each item before choosing a store.

- If `identical` is true, the matched product shares a barcode and the offers can be priced. The price can still differ by retailer.
- If an item appears as missing, open any `nearest` suggestion to see how its size or count differs. A suggestion can help you choose an alternative, but its cost was excluded from the comparison.
- If an offer is marked `fit: "unverified"`, Grocery could not confirm a requested attribute such as size or egg grade. Inspect the product name or listing before accepting it.
- If an offer is excluded for `INCOMPATIBLE_QUANTITY_BASIS`, adjust the plan to a whole unit or pack or use a product sold on the requested basis. The original offer remains outside the totals.

## Read the comparison

| Result | What it tells you |
| --- | --- |
| Store totals | The prices of items found at that store. Check the missing and excluded lines before comparing the two totals. |
| Like-for-like total | The items Grocery could compare on the same basis in both stores. An exact shared barcode identifies the same product. |
| Overall comparison | May include estimates based on a common quantity when package sizes or counts differ. Inspect the estimated lines if they change the cheaper-store result. |
| Split basket | The cost if eligible products are bought where cheapest. Check the delivery fee and minimum for each order. |

Ask for the delivery-inclusive total when the fee is known. A low subtotal may fall below the retailer's minimum. If the fee is unknown, the product subtotal is still available and the delivery-inclusive comparison is unavailable.

For example, suppose the subtotal is ₪44 at one store and ₪48 at the other. If both stores cover the same items, the first is ₪4 cheaper for products. With illustrative delivery fees of ₪25 and ₪10 respectively, the delivered totals become ₪69 and ₪58. If the first store were also below its order minimum, its ₪69 figure would still describe a basket that needs to change before it can be ordered. The example uses hypothetical prices and fees.

| Fee source | How to interpret it |
| --- | --- |
| `live` | Read from the retailer's delivery options for the configured account and address. |
| `configured` | Supplied by the operator for this deployment. |
| `site` | Based on published retailer figures recorded by Grocery. |
| `unknown` | Grocery lacks a fee estimate. Check with the retailer. |

Use kilograms for weighed items and whole numbers for packs or units. A 0.5 kg request and a half-package request represent different purchase quantities. For packaged produce, review the number of packs in the selected offer before adding it. Alternatives shown as nearest matches are outside the comparison until you choose to use them.

[Basket matching and totals](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#compare_basket) · [Shopping examples](Shopping-examples)

## Preview and add

`add_basket_to_cart` accepts products for one store at a time. Use `dry_run: true` to preview product and quantity checks. A real cart write requires access to the selected store account. Check each line's result alongside the summary.

Build the request from the chosen store's offers. A Shufersal product ID and the ID of an equivalent Rami Levy product identify different retailer listings. For Shufersal produce with a `packs` value, use that whole pack count when adding it. For a per-kilogram product, pass the desired weight in kilograms. Check the preview for a quantity error, an unavailable product or a product Grocery could not verify again.

A preview describes what the current checks allow. Store availability and prices can change before you apply it. When a Shufersal item sold by unit or pack is already in the cart, an addition can increase its quantity. If a Shufersal product sold by weight is already in the cart, use the retailer's app to change its weight when Grocery reports `ALREADY_IN_CART`.

## Confirm the retailer's cart

| Store | What you can confirm |
|---|---|
| Shufersal | `shufersal_view_cart` reads the retailer's cart. Use it to compare products, quantities, and the store's reported subtotal and savings. |
| Rami Levy | `rami_levy_view_cart` reads the adapter's local cart. Open the retailer's app or website to check actual quantities, availability, and the checkout total. |

The hosted service runs Grocery 0.30.1. Rami Levy cart writes report their verification status and separate estimates, write-reported subtotals, and verified totals. With the current adapter, standard Rami Levy writes are reported as unverified. In v0.19.3, `serverTotal` represented the amount reported by the write response. Check `server_info` if you connect to another deployment.

The requested-items estimate covers the priced items you asked to add. The write-reported subtotal covers the cart as reported by the write response. Verified subtotals and checkout totals require an independent store read and are empty when that evidence is unavailable.

| Cart outcome | How to read it |
| --- | --- |
| `verified` | An independent store read agreed with the requested quantities in the same cart. |
| `partial` | An independent read was possible and showed an incomplete or inconsistent result. Check the affected quantities before acting. |
| `unverified` | Grocery could not establish the storefront outcome independently. A retailer write acknowledgment may still be present. |

Use the retailer cart to reconcile checkout amounts. A subtotal can change with promotions and weighed items. Delivery and service charges may be added separately. Existing cart products can appear in the retailer's whole-cart subtotal even if your latest request added only a few items.

## Recover after an interruption

For a Rami Levy cart addition with an `idempotency_key`, keep the original key and arguments when recovering its result. If the original request completed, repeating it can return its saved result. If Grocery returns `CART_SYNC_UNKNOWN`, inspect the retailer's cart before starting another addition.

If `CART_SYNC_IN_PROGRESS` is returned, wait for the in-flight write and retry the same request. If `IDEMPOTENCY_KEY_CONFLICT` is returned, confirm that you are using the original operation and quantities. A new key identifies another intentional change. For an explicitly selected store account, keep the same account ID for the retry. If access or the account selection has changed, verify what happened before preparing a new request.

## Past orders and delivery

With an active store connection, `compare_basket` can use a past Shufersal or Rami Levy order as the shopping list and price it at today's catalog prices. The paid total on the original order reflects its actual weights and any delivery charge.

The Shufersal tools can list available delivery windows and select a window. For Rami Levy, check delivery windows with the retailer. Place and pay for orders directly with the retailer.

[Published v0.19.3 cart contract](https://github.com/fr0stnk/grocery-mcp/blob/v0.19.3/server/README.md#add_basket_to_cart) · [Cart contract in 0.30.1](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#rami-levy-cart-retries-and-journal) · [Pricing a past order](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#pricing-a-past-order)
