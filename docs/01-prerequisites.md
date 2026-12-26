# 01 · Prerequisites & tools

## Hardware / baseline

- Samsung **The Freestyle, 1st gen**: model `SP-LSP3BLAXXE`, platform `22_KANTSU2E_PJT_FHD`, Tizen 6.5.0, firmware tested: `T-KSU2EPWWC-1722.0`.
- A Windows/macOS/Linux PC on the same LAN as the projector.
- A Jellyfin server and a Tailscale account with the server already reachable in your tailnet (for the Jellyfin step).

## Developer mode on the TV

For sideloading via SDB/Apps2Samsung:

- Apps → `12345` → Developer mode **On**; **Host PC IP** = your PC's LAN IP.
- Keep it at the PC IP while you still install packages. Only change it to `127.0.0.1` if a specific app requires it (TizenBrew does — see [TizenTube](04-tizentube.md)); revert to the PC IP when you want to install again.

## Tools

### Apps2Samsung CLI

Download from [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung). It installs `.wgt`/`.tpk` packages, re-signs local files with your own **Tizen - Public** certificate, and lists the TV inventory.

```bash
# find the projector and confirm readiness
apps2samsung-cli scan
apps2samsung-cli tv <TV_IP>
# list apps and catalog versions
apps2samsung-cli installed --tv <TV_IP>
apps2samsung-cli catalog Vetro
# install a catalog app
apps2samsung-cli install Vetro --tv <TV_IP> --tizen-cert public --yes
# install a local package file
apps2samsung-cli install ./SomeApp.wgt --tv <TV_IP> --tizen-cert public --yes
```

### Signing model (what works on a Tizen 6.5 Freestyle)

- Local packages signed with the locally generated **`Tizen - Public`** profile are accepted (this is used for Vetro, the root companion, TizenTube, CleanFrame and the Tailscale community build).
- A **Tizen SDK "partner"** certificate is rejected by this TV (`Invalid certificate chain`).
- Samsung-issued **Partner** certificates (created by signing in with a Samsung account in Apps2Samsung) are what upstream docs of some apps ask for; the steps in this guide avoid needing one.
- Store apps (Netflix, ARD Mediathek, …) are Samsung-signed and can only be installed through the TV's own App Store — never sideload those.

### Vetro API

Vetro 0.7.9 runs a web dashboard and a JSON API on `http://<TV_IP>:8099`. The first browser visit asks for a pairing code shown on the TV. For scripts there is a token route:

```bash
# 1) request a pairing; the TV shows a 6-digit code
curl -s -X POST http://<TV_IP>:8099/auth/pair -H 'Content-Type: application/json' -d '{"name":"scripts"}'
# 2) confirm with the code read from the TV screen -> returns {"token":"<64 hex>"}
curl -s -X POST http://<TV_IP>:8099/auth/confirm -H 'Content-Type: application/json' -d '{"id":"<id>","code":"<code>"}'
# 3) use it as Bearer token
curl -s -H "Authorization: Bearer <TOKEN>" http://<TV_IP>:8099/status
```

The examples in this guide assume a paired browser cookie or a Bearer token; add either to every request.

## Order of operations that worked

1. Install **Vetro** (catalog app) → open it once so the service starts.
2. Install the **Vetro Root Companion** and get root (see [02](02-vetro-root.md)).
3. Debloat via Vetro quick groups ([05](05-debloat.md)) — optional but recommended before the rest.
4. Install **Tailscale** (local TPK) + **Jellyfin**, add the SMACK rule/persist shard ([03](03-tailscale-jellyfin.md)).
5. Install **TizenTube** and disable stock YouTube ([04](04-tizentube.md)).
6. Install/update **CleanFrame**, switch Vetro to custom-launcher mode, add your apps and the Mediatheken ([06](06-cleanframe-launcher.md)).
