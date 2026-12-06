Grocery has a profile for each signed-in person. It uses Pocket ID for passkey sign-in and checks store permissions independently.

## Registering

[Create a Grocery account](https://grocery.fr0stnk.com/account/register) on the hosted service.

On the hosted service or a self-hosted deployment with open registration:

1. Enter your email address, complete the anti-bot check, and request a verification email.
2. Open the link in the email and select **Confirm email**, or enter the code from the email manually.
3. In Pocket ID, create a passkey, then select **Use passkey** to return to your Grocery account.

If the email does not arrive, check your spam folder. Wait 15 minutes from your request before asking for another code.

The message offers two ways to confirm the same email. Opening the link shows a confirmation page. The confirmation happens when you select **Confirm email**. Using a valid code manually also completes confirmation. After either method succeeds, continue in the same tab to create and use your passkey. An email confirmation by itself does not finish creating the profile.

When a deployment closes new registration, people with existing profiles can keep signing in with their existing permissions.

## Connecting Grocery in ChatGPT

1. Add Grocery as an MCP connector. For the hosted service, use the server URL `https://grocery.fr0stnk.com/mcp`.
2. When Pocket ID opens, sign in with the passkey for your Grocery profile.
3. Ask Grocery to list the store accounts you can access. A new profile starts with an empty list. Connect a store or ask a store account owner to share access.

## Editing your profile and delivery address

Open the Grocery account page with the same passkey you use for the connector. **Profile** lets you set your name and phone number. The verified sign-in email is shown separately from the editable fields. It is the address a store account owner uses when sharing access with you.

Use **Delivery address** to save city, street, house number and apartment. Floor, entrance and courier notes are optional. City and street can be in Hebrew. Save the profile and the delivery address separately. Delivery estimates can also depend on the retailer account and its default address, so confirm the destination and fee with the retailer before checking out.

## Connecting a store

Open the account page for your deployment ([Grocery account](https://grocery.fr0stnk.com/account) on the hosted service). If personal Shufersal connections are available to your profile, choose **Connect Shufersal** and follow the retailer sign-in instructions. If Rami Levy self-service is unavailable, ask your Grocery administrator about access.

For a first Shufersal connection, open the connection page, continue to the retailer credential form and submit the login there. Grocery checks that it can read from the new session before saving it. After verification, the new account is available to its owner. Grocery selects it if the owner has no existing Shufersal selection.

To renew a personal Shufersal login, use **Log in again** for the same account. A failed renewal leaves the existing session as it was. **Disconnect Shufersal** removes the saved retailer session. To give someone access to your existing cart, use **Manage access** instead of sharing retailer credentials.

## Sharing and selecting an account

| Store role | What it allows |
| --- | --- |
| Owner | Use the account and manage its login and sharing. |
| Shopper | Read and change the shared cart. |
| Viewer | Read the shared cart. |

1. As the store account owner, open **Store accounts** and choose **Manage access** on the relevant account.
2. Enter the recipient's verified Grocery sign-in email, choose shopper or viewer, and save access. The recipient needs an active Grocery profile.
3. The recipient can then choose that account in **Store accounts** or ask the Grocery connector to select it. Receiving a grant leaves the previous selection in place until the recipient changes it.

Everyone using the same store account sees its shared retailer cart. Your Grocery profile and saved preferences belong to you. The store account owner can change a grant or revoke it. Revocation applies on the next Grocery call, including calls from an existing session. If the revoked account was selected, choose another available account.

For example, two people can keep separate Grocery preferences and use one Shufersal cart. If the owner gives the second person shopper access, either person can add their list to that cart. If the owner grants viewer access, the recipient can inspect the cart and send a suggested list for the owner to add. The Rami Levy selection and its permissions are managed separately.

## Checking a connection in ChatGPT

Ask “Grocery, check whether my Shufersal account is connected. If it needs attention, show me how to reconnect.” You can ask the same for Rami Levy. If the check reports an unknown state, try again when the service is reachable.

Use **View connection** on an existing store account to check its session. Grocery may also return a direct link to start a first Shufersal connection when that option is available. If a shared connection expires, its owner reconnects it.

| Connection result | What to do |
| --- | --- |
| Connected | Continue with the selected account. A live status result with `loggedIn: true` confirms the session check succeeded. |
| Expiring | Ask the account owner to renew before the displayed expiry. The warning appears within seven days. |
| Reconnect required | The session is missing, expired or rejected. The account owner follows the renewal flow for that store. |
| Status unavailable | The check could not establish the session's state. Retry the status check when the service is reachable. |
| Access revoked | Select another account you can access, or ask the owner to confirm the grant. |

A catalog lookup can return connection metadata without a live login check. Ask specifically for a connection status check if you need to decide whether to renew a session.

[First shopping trip](Getting-started) · [Troubleshooting](Troubleshooting)

[Account status in 0.30.1](https://github.com/fr0stnk/grocery-mcp/blob/7877102ad186d703e4a2d5bb60e077f110d7139c/server/README.md#selected-account-status)
