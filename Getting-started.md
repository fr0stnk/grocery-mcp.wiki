This guide covers a first shopping trip with the hosted Grocery service in ChatGPT. You can compare prices, prepare a cart, and review it in the retailer's app or website.

## What you need

| What you use | What it does |
| --- | --- |
| Grocery profile | Holds your personal details, delivery address, preferences, and the store accounts you can access. |
| Pocket ID passkey | Signs that profile into the Grocery website and your MCP connector. |
| Retailer account or shared access | Lets Grocery use that store's session and cart. Each store has its own connection. |

You can register before connecting either store. If someone already manages the retailer account you want to use, ask them to share it with your Grocery sign-in email. Choose viewer access for reading the shared cart or shopper access when you need to change it.

## 1. Create your Grocery profile

1. Open [Grocery registration](https://grocery.fr0stnk.com/account/register), enter your email, and complete the anti-bot check.
2. Confirm your email using the link or the code in the message.
3. Create a Pocket ID passkey and select **Use passkey** to return to Grocery. Keep the passkey available on the device you will use to sign in.

If you already have a profile, open [your Grocery account](https://grocery.fr0stnk.com/account) and sign in. The account page also has separate forms for your profile and delivery address. Use the sign-in email shown there when someone shares store access with you.

## 2. Connect Grocery in ChatGPT

Use the hosted MCP server URL `https://grocery.fr0stnk.com/mcp` to add the connector, then sign in with your Grocery passkey when Pocket ID opens. Use that same Grocery profile when signing in on the web.

Ask ChatGPT to use Grocery and list the store accounts you can access. An empty list is normal for a new profile. For personal Shufersal access, use **Connect Shufersal** in the account page when available. For shared access, ask the store account owner to invite your Grocery sign-in email. If you have more than one account at a store, select the one you want to use.

Try these read-only requests before preparing a shopping list.

1. “Use Grocery to show the store accounts I can access and the account selected for each store.”
2. “Check the connection status for Shufersal and Rami Levy. Show the sign-in link if a store needs me to reconnect.”
3. “Find a 1 L carton of 3% milk. Show the product name and price at each available store.”

If the first request finds your account and the second reports that its login has expired, renew that store connection and run the second request again. Reconnecting ChatGPT to Pocket ID signs you back into Grocery. Renewing a retailer connection happens on the Grocery account page.

[Registration, store connections, and sharing](Registration-and-store-access)

## 3. Compare a shopping list

> Compare two 1 L cartons of 3% milk, one 12-pack of size M eggs, and 0.5 kg of carrots in Shufersal and Rami Levy. Show items with no exact match and compare the totals with delivery if the fees are available. Leave both carts as they are.

A comparison may cover fewer items than you requested. Look at the missing items, package sizes and delivery minimum before picking a store. You can ask Grocery to show the like-for-like result separately if some prices were estimated.

For the milk, two cartons means two units of the 1 L product. For eggs, a 12-pack means one pack containing 12 eggs. For carrots sold by weight, 0.5 means half a kilogram. Ask Grocery to show the number of packs it would add if a store sells the equivalent produce in packages. Some weights and amounts remain estimates until the retailer confirms them.

If Shufersal has the milk and eggs and Rami Levy has only the milk, compare milk prices on the shared portion. Use the store results to decide whether to accept a substitution, skip the missing item, or shop elsewhere. Ask for the full single-store total only once the final list is clear.

## 4. Preview, add, and confirm

1. Pick a store and review the exact products and quantities. If the connector offers a cart write for your account, ask Grocery to preview it.
2. Ask Grocery to add the reviewed products after you are satisfied with the preview. Check the per-item results for any line that needs attention.
3. For Shufersal, compare the retailer cart with the result. For Rami Levy, open the retailer's app or website to verify quantities and availability. Review the total and complete checkout directly with the retailer.

For example, “Preview adding the three agreed products to Shufersal. Show the package quantities and any rejected items” is a preview request. Once the preview shows the intended products, a separate request to add them updates the selected retailer cart. Review any existing cart items before adding more. An addition can increase the quantity of something already there.

If ChatGPT loses the response during a Rami Levy write, first ask it to recover the result of the original request. If Grocery cannot determine the outcome, check the retailer cart before starting another addition. The detailed basket guide explains which status and totals to use.

[More shopping examples](Shopping-examples) · [Reading comparisons and cart results](Comparing-baskets-and-store-carts) · [Troubleshooting](Troubleshooting)
