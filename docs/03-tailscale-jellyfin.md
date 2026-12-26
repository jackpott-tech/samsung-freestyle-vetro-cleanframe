# 03 · Tailscale + Jellyfin (works outside home too)

## 1. Which Tailscale build?

- The Tailscale package in the Apps2Samsung catalog targets **Tizen 8** and requires a partner certificate — it will not install/run on the 2022 Freestyle (Tizen 6.5, 32-bit arm).
- Use the community **Tizen 6.5** build: [Berwiin/tailscale-tizen](https://github.com/Berwiin/tailscale-tizen), release v1.0 asset `Tailscale-tizen65-arm.tpk` (manifest version 0.1.1). (Tizen 8+ sets use [PatrickSt1991/tailscale-tizen](https://github.com/PatrickSt1991/tailscale-tizen).)

Install it as a local file (Apps2Samsung re-signs with `Tizen - Public`):

```bash
apps2samsung-cli install ./Tailscale-tizen65-arm.tpk --tv <TV_IP> --tizen-cert public --yes
```

Do **not** run `apps2samsung-cli update --all` afterwards — the catalog would offer the Tizen 8 build.

## 2. Login and forwards

- Launch **Tailscale** on the TV; it shows a QR code → log in from your phone (never share the login URL/auth key).
- The app's diagnostic log is at `http://<TV_IP>:8081/` (LAN). Healthy state: `ipn State=Running (6)`, `loggedIn=true`, `forwarder: listening 127.0.0.1:8096 -> <jellyfin-peer>:8096`.
- Press **Find Jellyfin on my tailnet** in the app (or the equivalent in the log). It probes ports 8096/30013 on your online peers and configures a local forward.
- `tailscaled` runs in userspace (`--tun=userspace-networking --socks5-server=localhost:1055`): there is **no system-wide VPN**. Apps reach the tailnet through the local forward `http://127.0.0.1:8096`.
- After a power cut / cold boot, **open the Tailscale app once** — its service has no on-boot flag (auto-start would need a Samsung partner certificate).

## 3. Jellyfin app

Install Jellyfin for Tizen (Apps2Samsung catalog: **Jellyfin**, package `AprZAARz4r`) with `--tizen-cert public`, then point it at `http://127.0.0.1:8096`.

The app will initially say it cannot reach the server. That is the Tizen **SMACK** sandbox: one app may not connect to another app's `127.0.0.1:<port>` listener (Jellyfin gets `No route to host`).

## 4. SMACK rule between Jellyfin and Tailscale

Two rules, both directions (apps have labels `User::Pkg::<packageId>`):

```text
User::Pkg::AprZAARz4r User::Pkg::com.tailscale.tailscale rw
User::Pkg::com.tailscale.tailscale User::Pkg::AprZAARz4r rw
```

Apply from a root shell (Vetro `POST /exec` `{"cmd":"…"}`; the service runs as `uid=0` with label `_`):

```sh
cat > /tmp/ts-jf.rule <<'EOF'
User::Pkg::AprZAARz4r User::Pkg::com.tailscale.tailscale rw
User::Pkg::com.tailscale.tailscale User::Pkg::AprZAARz4r rw
EOF
/usr/bin/smackload /tmp/ts-jf.rule && echo loaded
grep 'User::Pkg::AprZAARz4r User::Pkg::com.tailscale.tailscale' /sys/fs/smackfs/load2
```

Test it *as the app's label* (before the rule: `TCP_FAIL` / "No route to host"; after: `HTTP/1.1 200 OK` with Jellyfin's `/System/Info/Public` JSON):

```sh
bash -c 'printf User::Pkg::AprZAARz4r > /proc/self/attr/current; \
  if exec 3<>/dev/tcp/127.0.0.1/8096; then echo TCP_OK; \
    printf "GET /System/Info/Public HTTP/1.0\r\nHost: x\r\n\r\n" >&3; read -t 4 -r line <&3; echo "$line"; \
  else echo TCP_FAIL; fi'
```

The rule is kernel state and disappears on reboot.

## Persist the rule with a Vetro Shard

Do **not** append your commands to `/opt/etc/parseinfo.sh` (see [02](02-vetro-root.md#notes)). Vetro plugins ("Shards") live in `/opt/usr/home/owner/share/vetro-plugins/<id>/` and are started by the Vetro service, which auto-starts at boot.

1. Turn on plugin developer mode:
   ```bash
   curl -s -X POST http://<TV_IP>:8099/plugins/developer -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d '{"on":true}'
   ```
2. Install a bundle (JSON with `manifest` + files). Manifest for `smack-jellyfin`:

   ```json
   {
     "id": "smack-jellyfin",
     "apiVersion": 1,
     "name": "SMACK rule Jellyfin - Tailscale",
     "version": "1.0.0",
     "description": "Re-applies the SMACK rule that lets Jellyfin reach the Tailscale forward on 127.0.0.1:8096",
     "permissions": ["exec"],
     "main": "index.js"
   }
   ```

   `smack.rule`:
   ```text
   User::Pkg::AprZAARz4r User::Pkg::com.tailscale.tailscale rw
   User::Pkg::com.tailscale.tailscale User::Pkg::AprZAARz4r rw
   ```

   `index.js` (ES5; the root agent may connect a moment after the plugin starts, so retry):

   ```js
   'use strict';
   var RULE = '/opt/usr/home/owner/share/vetro-plugins/smack-jellyfin/smack.rule';
   var CMD = '/usr/bin/smackload ' + RULE + ' && echo RULE_OK';
   module.exports = function (ctx) {
       var timer = null, tries = 0, done = false, last = 'not started';
       function apply() {
           tries += 1;
           ctx.execute(CMD, 10000).then(function (r) {
               last = String(r && (r.stdout !== undefined ? r.stdout : r));
               if (/RULE_OK/.test(last)) { done = true; if (timer) { clearInterval(timer); timer = null; } }
           }, function (e) { last = 'error: ' + (e && e.message || e); });
       }
       return {
           start: function () {
               apply();
               if (timer) clearInterval(timer);
               timer = setInterval(function () {
                   if (!done && tries < 15) apply(); else if (timer) { clearInterval(timer); timer = null; }
               }, 20000);
               if (timer && timer.unref) timer.unref();
           },
           stop: function () { if (timer) { clearInterval(timer); timer = null; } },
           status: function () { return { applied: done, tries: tries, detail: last.slice(0, 200) }; }
       };
   };
   ```

3. POST the bundle:
   `POST http://<TV_IP>:8099/plugins/install` with body `{"format":"vetro-plugin","version":1,"manifest":{…},"files":{"index.js":"…","smack.rule":"…"}}`.
4. Enable it: `POST /plugins/smack-jellyfin/enable` `{}`; poll `GET /plugins/smack-jellyfin` until `detail` reports `RULE_OK`.
5. Switch developer mode off again: `POST /plugins/developer {"on":false}`.

After the next cold boot, open Tailscale once, then Jellyfin → the server should appear. (Vetro's service must have started; it does so at boot.)
