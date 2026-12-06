Start with the step that failed. Grocery sign-in, a store login and a particular cart operation have separate checks.

## Find the failing step

1. If Grocery is missing from the conversation, confirm the connector is connected and selected in your client.
2. If the connector opens a sign-in page, finish Pocket ID sign-in with the intended Grocery profile. Use the Grocery account page separately to confirm the same sign-in email is shown there.
3. If Grocery opens and reports no store accounts, check grants first. If an account is listed, run its status check to see whether its retailer session needs renewal.
4. If search works and a cart write fails, record the store, affected product lines and error. The search result covers the catalog. The cart result covers the write and any verification.

## Registration and store access

| Symptom | What to check |
| --- | --- |
| The verification email is missing | Check spam or junk. Wait 15 minutes from the original request before asking for another message. |
| The confirmation link opens a page and waits | Select **Confirm email**, or return to registration and enter the manual code. Use the latest unexpired message. |
| ChatGPT connects but shows zero store accounts | Check that ChatGPT signed in with the intended Grocery profile. New profiles start with no access. Connect a store where available, or have the owner share it with your Grocery sign-in email. |
| A shared account is visible but cart changes are unavailable | Check that you have shopper access or own that account. A viewer can read the shared cart. |
| A previously selected account stopped working | Ask Grocery for the connection status. If access was revoked, select another account you can use. If the shared login expired, ask its owner to renew it. |
| One store is missing from a comparison | Look at the per-store status and missing items. The other store can still return results when a session or catalog check fails. |

[Registration and store access](Registration-and-store-access) · [Store status codes](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#selected-account-status)

### Email arrives, but setup stops after the passkey is created

Return to the in-progress registration in the same tab and choose **Use passkey**. Creating a passkey saves a credential. Using it completes the sign-in that sends you back to Grocery. If the flow displays an error after this step, capture its exact plain-text message and the approximate time. Keep the one-time code and the link out of screenshots and reports. The account page is the place to confirm whether the profile exists before starting again.

### Connection is healthy, but product search looks wrong

Try a more specific query such as product kind, fat percentage and package size in Hebrew. If the comparison is marked stale, look at its recorded fetch time. Stale results may help estimate a list while a store recovers. Verify the current retailer offer before relying on its price or availability.

## Cart results and interrupted requests

- **A product was rejected.** Read the product line before retrying. Check its current store listing, pack size, quantity basis and stock. Refresh the comparison if the price or product variant has changed.
- **Rami Levy reports an unverified result.** Open the retailer cart and compare the products, quantities and availability. A local cart read or write acknowledgment cannot confirm checkout.
- **A keyed Rami Levy request timed out.** Recover with the original operation, store account, arguments and key. For `CART_SYNC_IN_PROGRESS`, wait for the in-flight write before retrying. For `CART_SYNC_UNKNOWN`, inspect the retailer's cart before deciding what remains to be added.
- **The store shows a different total.** Compare item subtotal, discounts and delivery separately. Prices for weighed items may be estimates. Use the retailer's cart summary to check the latest amount.

[Cart verification and retries](Comparing-baskets-and-store-carts)

### Common tool results

| Result | Next check |
| --- | --- |
| `PRODUCT_NOT_VERIFIED` | Search for the item again in that store. Use the product ID from the current result. |
| `INVALID_QUANTITY` | Check whether a line expects whole packages or kilograms. Review the store's allowed increments. |
| `ACCOUNT_ID_REQUIRED` | For a scoped store write, include the selected account's allowed ID when the tool requires it. |
| `ACCOUNT_SELECTION_CHANGED` | Check which store account was selected for the original operation before deciding how to continue. |
| `FORBIDDEN` | Confirm access to the chosen account and that the granted role allows the operation. |

### A response took much longer than the tool call

Record the time from the chat request until the final answer and compare it with Grocery's request timings. If the chat took 30 seconds and a recorded tool call took 2 seconds, the 28-second difference is outside that individual server interval. There may have been other tool calls, time waiting for the client to dispatch a call, or time before the client presented an answer. One request log cannot identify which of those occurred.

For operators, look up the request ID and read the timestamps for all Grocery calls in the interaction before comparing them with client timings. A transport-level HTTP 200 can still contain a tool error. Check `outcome` or the returned error along with the time.

## Report a problem

Include the approximate time and time zone, store, operation, what you expected, and the observed result. If your connector exposes them, include the Grocery version and commit from `server_info`, the `x-grocery-request-id`, and the error or verification status. Keep account identifiers, credentials, codes and personal information out of public reports.

[Request diagnostics for self-hosting](Self-hosting#monitor-requests) · [GitHub Issues](https://github.com/fr0stnk/grocery-mcp/issues) · [Private vulnerability reporting](https://github.com/fr0stnk/grocery-mcp/blob/main/SECURITY.md)
