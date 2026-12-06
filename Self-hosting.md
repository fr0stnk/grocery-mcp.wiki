This guide covers a local Grocery installation you run for your own MCP client. Use the repository instructions for the source revision you install. If you want to use the hosted Grocery service, see [Getting started](Getting-started).

## Run Grocery locally

From a new checkout, initialize the included retailer integrations and create the environment from the template.

```sh
git clone --recurse-submodules https://github.com/fr0stnk/grocery-mcp
cd grocery-mcp
cp .env.example .env
chmod 600 .env
```

Configure the store sessions privately using the repository's credential instructions. Enable only the stores you intend to use. The combined image and the separate retailer images are built for both amd64 and arm64. Use the same intended source revision for the Compose files and images.

```sh
docker compose config -q
docker compose pull
docker compose run --rm -T grocery
```

The last command starts the stdio process. Use it as the launch command in a compatible MCP client, which will send the protocol messages and stop the process when the client disconnects. Use `GROCERY_READ_ONLY=1` for an installation that should expose read tools only.

[Store credentials and environment](https://github.com/fr0stnk/grocery-mcp/blob/main/README.md#credentials) · [Combined server configuration](https://github.com/fr0stnk/grocery-mcp/blob/main/server/README.md#configuration)

## Verify before serving client traffic

1. Start the intended revision and confirm the commit from `server_info`, or from `/health` when you run the HTTP mode.
2. Initialize an MCP session and run `search_all_stores` and a small `compare_basket`. Check the status of each store separately.
3. For authenticated access, use separate test profiles to exercise owner, shopper and viewer permissions. Confirm a fresh registration starts with zero grants and that revoked access takes effect on the next call.
4. For cart writes, use an isolated or dedicated test cart. Confirm write and retry results, then restore and verify the initial contents.

If you enable registration in your installation, verify the form, message delivery and both email confirmation options with a disposable profile. Confirm it can sign in with a passkey, connect through MCP and see zero store grants at first use. Check an existing profile separately.

[Registration behavior](Registration-and-store-access)

## Keep data recoverable

Keep the named volumes between restarts and updates. Preserve the Grocery master key used to read encrypted fields. When running encrypted SQLite backups, also keep a separate recovery copy of the archive key in a trusted location. Rehearse restore on a separate volume before relying on the backup.

If your own installation manages user identities, preserve the identity records and Grocery data from a consistent recovery point. Verify restored identities and a passkey sign-in in the isolated environment.

| Recovery rehearsal | What to verify |
| --- | --- |
| Database archive | Confirm the archive checksum and that authenticated decryption succeeds with the designated recovery key. |
| SQLite data | Restore into a separate volume. Check integrity and foreign keys, verify migrations, and compare selected records or a known price-history query with the snapshot. |
| Public identities | Restore the coordinated identity state and check that a known synthetic profile maps to the expected Pocket ID identity and can sign in. |
| Cart and permissions | Verify the expected account roles and selected accounts. For a live recovery plan, preserve any cart or enrollment changes recorded after the backup before considering a restore. |

Image rollback and data rollback have different effects. If an older image cannot read the current database schema, prove a compatible rollback on a separate copy before the upgrade. Once live writes begin, recovering by switching to an old volume can discard those writes. Follow the repository's migration and recovery guidance for the installed version.

## Monitor requests

Structured MCP diagnostics are on by default. They record version, request ID, outcome and timings. Use `GROCERY_MCP_REQUEST_LOG=0` to turn them off in your installation. Use the documented safe fields when sharing diagnostic evidence.

Keep a record of the running commit, image revision and the outcomes of your smoke checks. For a cart incident, correlate the request ID before analyzing durations or repeating a write. For a restore drill, record the archive reference and outcome in your private records.

[Troubleshooting](Troubleshooting) · [Contribution and release workflow](Contribution-and-releases)
