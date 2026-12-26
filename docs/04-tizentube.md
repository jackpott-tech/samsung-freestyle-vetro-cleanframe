# 04 · TizenTube (standalone) instead of stock YouTube

Tested package: **TizenTube 2.1.1**, asset `TizenTubeCobalt.wgt` from [reisxd/TizenTube releases](https://github.com/reisxd/TizenTube/releases), installed as app `xvvl3S1TT1.TizenTubeStandalone`.

## Install

```bash
apps2samsung-cli install ./TizenTubeCobalt.wgt --tv <TV_IP> --tizen-cert public --yes
```

- The TV accepts the `Tizen - Public` signature. (A Tizen SDK *partner* certificate is rejected with `Invalid certificate chain`; upstream asks for a Samsung-account Partner certificate, which this route avoids.)
- Open **TizenTube** once. The first start takes a few seconds: its service generates a CA (`/home/owner/share/tizentube-ca.crt`) and prepares `/home/owner/share/tizentube-content`.
- The app launches its own service when opened; no reboot is needed.

## How it runs: proxy mode

TizenTube picks its transport at runtime:

- If the TV's own SDB daemon is reachable on loopback (i.e. **Host PC IP = 127.0.0.1**), it can use the debugger-injection mode.
- Otherwise — the default when Host PC IP points at your PC — it uses **proxy mode**: the service listens on `127.0.0.1:8100` (web UI/DIAL) and `0.0.0.0:8101` (HTTP proxy), and the app's web view loads the YouTube TV page through that local proxy, with the TizenTube script (ad removal, SponsorBlock, etc.) served from it.

So **no `127.0.0.1` host IP change is required** for TizenTube. You can check the listeners from a root shell via `/proc/net/tcp` (8100 = `1FA4`, 8101 = `1FA5`).

## Replace the stock YouTube app

Disable the Samsung YouTube app with Vetro's quick group (reversible):

```bash
curl -s -X POST http://<TV_IP>:8099/quick -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"id":"app-youtube","off":true}'
# verify: GET /apps?refresh=1 -> 9Ur5IzDKqV.TizenYouTube disabled=true
```

Then put `TizenTube` (or its app id `xvvl3S1TT1.TizenTubeStandalone`) on your launcher (see [CleanFrame](06-cleanframe-launcher.md)).

## Why not TizenBrew?

[TizenBrew](https://github.com/reisxd/TizenBrew) (`TizenBrewStandalone-Old.wgt` v2.0.5 for Tizen 6.5) also installs with the Public certificate, but on this TV it has two hard requirements/pitfalls:

1. Its service talks to the TV's own `sdbd` at `127.0.0.1:26101` to enable the web inspector and inject the userscript — that only works with **Host PC IP = 127.0.0.1** (and a reboot). Otherwise it shows: *"Could not connect to the SDB Daemon. Are you sure you changed the Host PC IP to 127.0.0.1?"*
2. Its service binds `127.0.0.1:8081`, which collides with the **Tailscale app's log server on `0.0.0.0:8081`**. Node then fails to bind, the UI stays "service not connected" and no module ever launches. Patching the TizenBrew WGT (replace `app.listen(8081`, `127.0.0.1:8081/module/` and `ws://localhost:8081` with a free port such as 8092 in the service dist/bundles and UI bundles, drop the signature files, install with the same app id/Public cert) makes its UI/service connect, and `autoLaunchModule: "npm/@foxreis/tizentube"` in `/opt/usr/home/owner/share/tizenbrewConfig.json` auto-opens the module.

Because the standalone package works without any of that, the final setup uses standalone TizenTube and removes TizenBrew again (`Vetro POST /components/action {"appId":"xvvl3S1bvH.TizenBrewStandalone","action":"uninstall"}`).
