# 07 · Troubleshooting & gotchas

## Root / Vetro

- **`/status` returns 401 "Pair this device first"** — the service is running; pair your browser or use a token ([01](01-prerequisites.md)). Not a fault.
- **Vetro service stops but boot ID is unchanged** (e.g. after heavy app-store use) — relaunch the app: `curl -X POST http://<TV_IP>:8001/api/v2/applications/vetrotvapp.app` (Samsung device API, returns `true`) and check `:8099/status` again.
- **`/update/check` 404** — the updater is driven by the dashboard (it fetches `update-index.json` from the `updates` branch and POSTs the bundle). `GET /update` shows the updater status (last result, pending, rollback available). `/update/check` expects a POST with the bundle JSON — a bare GET answered 404 on the tested TV. To verify "is an update needed" read-only: compare `GET /status` `app.version`/`sourceRevision` and hash the files in `/opt/usr/apps/vetrotvapp/res/wgt` against the bundle manifest.
- **Root blocks**: don't use the old `vddebugmenu`/`sdb-archive` methods on firmware 1722 — the `physmap` companion is the working route.

## Tailscale / Jellyfin

- **Jellyfin: "cannot connect to server" / `No route to host`** — SMACK loopback rule missing (after reboot) or Tailscale app not opened/not logged in. Load the rule, test with the `/dev/tcp` snippet as the Jellyfin label.
- **Quiet Tailscale log during the Jellyfin attempt** — the app never dialed `127.0.0.1:8096`; the request was blocked before reaching Tailscale.
- **`tailscaled` userspace only** — Tizen apps cannot open `100.x` addresses; always use the local forward URL.
- **Tailscale log port 8081** is also what TizenBrew wants; see next section.

## TizenTube / TizenBrew

- **TizenTube black/blank for a few seconds** on first launch — the service is starting/generating its CA; the page reloads until `127.0.0.1:8100` answers.
- **TizenBrew: "Could not connect to the SDB Daemon…"** — TizenBrew needs Host PC IP `127.0.0.1` and a cold boot (its CDP injection talks to the TV's own `sdbd`).
- **TizenBrew UI never loads / no module starts** — its port 8081 is taken by the Tailscale log server (`0.0.0.0:8081`). Patch TizenBrew to a free port (see [04](04-tizentube.md#why-not-tizenbrew)) or use standalone TizenTube.
- **`--tizen-cert partner` install fails with `Invalid certificate chain`** — the TV doesn't trust the SDK partner chain; Public works for the packages in this guide.
- **Partner-only apps** (e.g. official TizenTube Cobalt docs) — either use the Public-cert workaround above for TizenTube, or create a Samsung Partner certificate through Apps2Samsung with your Samsung account.

## CleanFrame / Home key

- **Home key does nothing / shows Samsung Home** — check `GET /dock` has `mode: "custom"` and `customApp` set; the headless dock must be running. Don't trust `/control` `XF86Home` for this test; use the physical remote.
- **Custom app list empty or app not selectable** — only user-installed, enabled apps with a launcher entry qualify.
- **CleanFrame shows a tile but the app fails** — e.g. stock YouTube is disabled; add TizenTube instead.
- **CleanFrame update lost settings** — it didn't: same package/app id + same author certificate keeps `/opt/usr/home/owner/apps_rw/<pkg>/data`. Different id or certificate starts fresh.

## General Tizen notes

- `sdb shell` on this TV returned no output; use Vetro's root `/exec` (or its dashboard) for shell access.
- Tizen's busybox has `curl` but no `wget`, `timeout`, `nc`. Use bash `read -t` and `/dev/tcp` for timeouts/network tests.
- A cold boot clears `/tmp`; persist anything you need at boot as a Vetro plugin or inside the app that needs it.
- Keep `Host PC IP` at your PC while installing with Apps2Samsung. Switching it to `127.0.0.1` (needed only by TizenBrew) stops PC-side SDB installs until you switch back.
