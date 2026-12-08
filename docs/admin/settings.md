# Admin settings

**Admin → Extensions → Server Suite**.

![Pterodactyl admin settings](../assets/screenshots/pterodactyl/admin-settings.png){ .shot }

## Mods and updates

- Turn **Modrinth**, **CurseForge** and **Hangar** on or off. CurseForge needs an API key.
- **Update checks**: how often installed mods are checked, and whether updates are applied
  automatically (with a backup first).
- **Automatic upgrades**: how long a Minecraft release must have been out before servers that
  opted in upgrade to it (7 days by default).

## Backups

- Turn scheduled backups on or off panel-wide, with the default schedule and retention.
- **Backup timezone**, used in backup names and for the "time of day" setting.

## Subdomains

- **Domains** servers can claim names on: each is a Cloudflare zone with its own API token.
  Create the token in Cloudflare with **Zone → DNS → Edit** for that zone only (never the Global
  API Key). The token is checked with Cloudflare when added and stored encrypted. Disable a domain
  to stop new claims while existing names keep working.
- **Allowances**: how many subdomains each server may hold (default 0). To sell them, take
  payment outside the panel (or use the [Billing API](billing-api.md)) and raise the allowance.
- **Status cards**: `SERVERSUITE_STATUS_CARDS=false` in `.env` turns off every public status
  page. `SERVERSUITE_STATUS_CARD_CACHE` sets the ping cache in seconds (default 30). The pages are
  limited to 120 requests a minute per IP and can be cached by a CDN.

### Edge mode (mc-router)

Under **Subdomains → Edge mode (mc-router)**: Java Minecraft subdomains join through one public
port on a hostname router instead of each server's own port.

- **Use the edge for new Java Minecraft subdomains**, the **edge address** the DNS records point
  at, and the **router API URL(s)**: internal addresses only, one per line for several routers
  behind one edge address.
- **Router API key**: the same key as mc-router's `-api-key` (1.57 and later). Stored encrypted.
  Without a key the router's API has no authentication, so keep it on an internal address and
  firewall it.
- **Default backend**: where names without a route go (a lobby or holding server). Optional.
- **Node addresses**: only needed when a node's allocations use IPs the routers can't reach.
- **Test the router** checks the URL and key before you save.
- The panel puts back missing routes every 10 minutes. Subdomains made before edge mode stay
  direct until you move them with `php artisan serversuite:edge-convert edge` (`--dry-run`
  first; `direct` moves them back).

Run mc-router with `-routes-config` so routes survive a restart, and raise its
`-connection-rate-limit` (default 1 connection a second for the whole router). The full setup,
with a compose file, is in `INSTALL.md` in the backend zip.

## Notifications

**Default notifications**: Discord webhooks and ntfy topics, and which events go out, for
servers that haven't set up their own.

## Games

Which game each egg runs. Rust and Valheim are found by the Steam app id in the egg's
`SRCDS_APPID`, Minecraft by the egg's tag, name, image or startup command. Pick the game for an
egg here if detection gets it wrong. See [Rust & Valheim](../features/games.md).

## Eggs

The **Egg Manager** imports eggs from the community catalogue (any game) or a URL, and keeps
installed eggs up to date.
