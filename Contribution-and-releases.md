Start changes on a branch based on `origin/main` and open a pull request. Run the checks that apply to the changed files, attach the verification results, and merge through GitHub after review. Workflows with path filters may skip documentation-only changes. Any check made mandatory by repository rules needs to report a result on every relevant pull request.

## From a report to a pull request

1. Reproduce the behavior on a known revision. Record the expected result, observed result and affected store or role. For client reports, capture the tool result separately from what the chat displayed.
2. Decide whether the change belongs in the shared server, a retailer adapter or a deployment configuration. Adapter changes can need a separate upstream pull request and a Grocery pull request to update the submodule pin.
3. Keep the implementation and its verification in the same review. Explain any tool, permission, schema or value-semantics changes and update the applicable repository README files.
4. Open the PR from the feature branch. If GitHub blocks it, inspect the merge conditions on the PR and resolve the indicated check, review or branch update there.

For example, a comparison that confuses tortilla chips with soft tortillas is a matching problem. A store cart that omits an item after a successful HTTP request needs both checkout evidence and a test of the adapter's business-level result. A reported total can be mathematically correct for the requested list and still fail to describe the retailer cart.

## What to verify

| Change | Evidence to attach |
| --- | --- |
| Catalog, matching or cart behavior | A reproducible fixture with expected tool output. For cart tests, verify quantities and restore the initial cart after the test. |
| An account or permissions change | A check of the affected roles with separate fixtures, including an explicit denied case. |
| A user-facing page | Tested browser sizes, relevant states and screenshots using synthetic data. |
| A deploy or migration | The exact revision and image, service readiness, and the documented recovery path for persistent data. |

[Local checks and test fixtures](https://github.com/fr0stnk/grocery-mcp/blob/main/CONTRIBUTING.md#checks)

### Choose the verification environment

Use the isolated fixtures for catalog selection, cart writes, registration and permission changes. They allow controlled stock, timeouts and roles. Before testing a live retailer cart, record its state, use a dedicated or disposable cart where possible, and verify that the contents are restored at the end. Order placement and payment happen at the retailer.

For a signed-in browser change, cover the new and returning profile states on desktop and phone. For a database migration, test the exact previous schema and confirm which image can read the migrated volume. For a permission change, check both the allowed role and the denied role on an open session where the grant has changed.

Record the Git commit used for a test. If testing uses an image, record the digest as well. If a later revision changes the behavior being tested, rerun the affected checks against that revision.

## Publishing and verifying a release

Include a version bump in a change or release pull request where needed. After it merges, verify the landed commit and its CI result. Create the annotated version tag on that commit and push the tag.

After deploying, check the version and commit reported by `server_info` or `/health`. GitHub Releases identifies published builds. The runtime response identifies the build serving a specific endpoint. Use the matching revision's tool documentation when investigating behavior.

| Milestone | Evidence | What it establishes |
| --- | --- | --- |
| PR reviewed | Exact PR revision and applicable check results | The proposed change was reviewed and tested. |
| Merged on `main` | Landed commit and post-merge CI | The code is in the default branch. |
| Image or tag published | Registry digest or release page | The build or version tag is available for deployment. |
| Running at an endpoint | `server_info` or `/health` plus functional smoke checks | That service is running the intended build and the tested paths work there. |

Use a smoke check that matches the change. A successful health response is the first check. For cart behavior, inspect a read on the selected account. For registration, check the public form and an existing account sign-in, and use an agreed test profile for the complete new-user path.

## Updating the Wiki

Keep the Wiki in sync with the public repository when a change affects product behavior, sign-in, store access or the release process. Link to the relevant public contract and update the status after verification.

Use the Wiki for user walkthroughs, product behavior and independently usable self-hosting examples. Use synthetic values in examples and screenshots. Keep hosted operations details, recovery locations, secrets and personal data in private records. After publishing, open the affected Wiki pages and check the new content and links.

[Contributing guide](https://github.com/fr0stnk/grocery-mcp/blob/main/CONTRIBUTING.md) · [Releases](https://github.com/fr0stnk/grocery-mcp/releases)
