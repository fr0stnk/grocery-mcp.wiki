Grocery MCP exposes one MCP endpoint for Shufersal and Rami Levy. The shared server compares products and baskets and exposes store-specific tools for the underlying adapters.

## Product components

Grocery associates passkey sign-in with a Grocery profile. Email confirmation is part of registration. Store permissions determine which retailer accounts and cart operations are available after sign-in.

| Component | Responsibility |
| --- | --- |
| MCP client | Signs in, discovers tools available to its Grocery profile, and calls the server. |
| Grocery MCP | Applies access rules, resolves the chosen store account, compares products and records preferences and price observations. |
| Pocket ID | Verifies the passkey and provides the identity Grocery maps to a profile. |
| Retailer integrations | Supply catalog, cart and order-history capabilities for the authorized store account. |

## How a request moves through the system

1. The client initializes MCP and requests the tools it can use. In the authenticated setup, Grocery validates the token and maps the issuer and subject to a Grocery profile.
2. Grocery reads preferences and price history from its data store. For a catalog or cart operation, it resolves the requested store and the account that the caller can use.
3. Grocery obtains the retailer result and normalizes product fields when possible. It returns per-store status so the client can present partial results when a retailer is unavailable.

The browser account page has its own sign-in flow. The browser uses Pocket ID to prove which profile it belongs to. Retailer account changes still require the appropriate store grant. The public registration flow confirms the email and requires a fresh passkey sign-in before creating a new profile.

[Registration and sign-in](Registration-and-store-access)

## Identity and store access

A Grocery account establishes who is calling. Each retailer account has its own grants. Each Grocery profile can save a default account for each store. A fresh public registration creates a Grocery profile with zero store grants or selections. An owner may share a particular account with a shopper or viewer. Grocery checks those grants when routing later requests, including on an open MCP session.

Store carts remain shared among people using the same retailer account. If an owner revokes a grant, the next request must pass the updated permission check.

[Sharing and selecting an account](Registration-and-store-access#sharing-and-selecting-an-account)

## What Grocery stores

Grocery stores profiles, store permissions, preferences and price history. Grocery encrypts phone numbers, detailed address fields and stored retailer sessions. Names, email addresses, cities and streets are stored as ordinary profile fields.

| State | Scope and lifetime |
| --- | --- |
| Grocery identity and preferences | Per signed-in profile. Preferences can be used to build later baskets. |
| Store grant and selection | A grant lets a profile use one store account in a specific role. A selection says which allowed account to prefer for a store. |
| Retailer session and cart journal | Scoped to the authorized store account. Saved cart results can support safe recovery after an interrupted request. |
| Catalog cache | Temporary search results. The keys include store and query, as well as branch for Rami Levy. A cached result can be marked stale when the latest fetch fails. |
| Price observations | Stored independently of the in-memory cache. Price history is available for products Grocery has observed. |

[Search cache](https://github.com/fr0stnk/grocery-mcp/blob/main/server/README.md#search-cache)

## Cart results

Shufersal can read the retailer's cart. Rami Levy's read tool shows the adapter's local cart. [Comparing baskets and store carts](Comparing-baskets-and-store-carts) explains what each store can confirm and how to recover a cart result after an interruption.

If one retailer is unavailable, the combined comparison can still report offers from the other. Stored price history can remain available during a temporary catalog or retailer outage.

The Rami Levy cart journal tracks one logical operation per account and key when a key is supplied. After a response is lost, the journal can return the saved result of an already completed operation without sending a second write. Verification is separate. If the adapter cannot read the retailer cart independently, the saved result records that limitation even when the retailer returned a write acknowledgment.

## Integrating another retailer

The existing store adapters supply store-specific search and tool calls. The shared server needs a store definition and normalization of the product fields it compares, including product ID, price basis and availability evidence. To add a retailer, start with the repository checklist and coverage for its normalized search results.

For any cart capability, document what the adapter can confirm after a write. If a separate retailer cart read is available, check quantities and totals there. If it is unavailable, document what the write response proves and what the shopper must confirm with the retailer. Keep delivery estimates and account status consistent with the new adapter's source.

[Adding a store](https://github.com/fr0stnk/grocery-mcp/blob/main/server/README.md#adding-a-store)

[Self-hosting and verification](Self-hosting)
