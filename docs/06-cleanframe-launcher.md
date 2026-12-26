# 06 · CleanFrame as home screen (with Mediatheken)

[CleanFrame](https://github.com/nthnclrk/CleanFrame) is a Tizen web launcher: a photo background, a simple clock and a row of up to **9** app tiles. Tested: **CleanFrame 0.9.0** (adds more wallpapers, idle/hide controls, "Horizon" layout, inset frames).

## 1. Update / install CleanFrame with your own identity

CleanFrame release assets are **unsigned** and carry the maintainer's source identity — never install a widget signed by someone else. Give it *your* package/app id and sign it with your own `Tizen - Public` profile so future updates are in-place updates that keep your settings.

Simplest route from the official release asset:

1. Download `CleanFrame-0.9.0-public-unsigned.wgt` from the [CleanFrame releases](https://github.com/nthnclrk/CleanFrame/releases) (verify it against `SHA256SUMS`).
2. In `config.xml` inside the zip, change only the identity to your own SDK-generated 10-character package id, e.g.:

   ```xml
   <!-- before: <tizen:application id="nClrkHome1.FrameHome" package="nClrkHome1" required_version="5.0"/> -->
   <tizen:application id="Ab12Cd34Ef.CleanHome" package="Ab12Cd34Ef" required_version="5.0"/>
   ```

   (Any own 10-char alphanumeric package id works; the app id must start with it. Keep these ids for every future CleanFrame update.)
3. Install with Apps2Samsung; it re-signs the WGT with your `Tizen - Public` certificate:

   ```bash
   apps2samsung-cli install ./CleanFrame-0.9.0-ownid.wgt --tv <TV_IP> --tizen-cert public --yes
   ```

Later updates: repeat with the newer release asset and the same ids. The web-app data (`/opt/usr/home/owner/apps_rw/<pkg>/data`, including Local Storage) is kept, so wallpapers, layout and app list survive. First launch needs ~10 s until it is visible.

(Advanced: building from source with `scripts/font_assets.write_widget_archive(..., include_private=False, identity={...})` is the maintainer's recommended way for forks — see the CleanFrame docs.)

## 2. Make CleanFrame the Home app via Vetro's custom launcher

Vetro 0.7.9 has two launcher modes that exclude each other: its own launcher (`enabled`) and **custom launcher** (`customApp`), which hands Home to an app you installed. In custom mode Vetro runs its native dock headless, **claims the Home key at the compositor**, launches the custom app (`--home-launch <appId>`), kills Samsung Home and turns Autorun Smart Hub off.

```bash
# turn the Vetro launcher off first (if it was on)
curl -s -X POST http://<TV_IP>:8099/dock -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' -d '{"action":"disable"}'
# wait until GET /dock shows busy:false
# then enable CleanFrame as custom launcher
curl -s -X POST http://<TV_IP>:8099/dock -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"action":"enableCustom","appId":"Ab12Cd34Ef.CleanHome"}'
```

Verify with `GET /dock`: `mode: "custom"`, `customApp: "Ab12Cd34Ef.CleanHome"`, `running: true`, `error: null`. The dock log is `/home/owner/tvlauncher.log`.

- The custom app must be a user-installed app with a launcher entry, enabled.
- **Physical Home key** is the test that matters: from another app, pressing Home on the remote should show CleanFrame. (A named `XF86Home` sent through Vetro `/control` only logs `command Toggle` in custom mode — it does not prove the Home key path.)
- Rollback: `POST /dock {"action":"disableCustom"}` re-enables Samsung Home. Vetro's own launcher row (stored separately) stays available by enabling it again.

## 3. Set up the CleanFrame home screen

Open CleanFrame → **Settings**:

- **Background / Wallpaper**: pick one of the bundled photos/artworks (0.9.0 has 30) or a plain light/dark background.
- **Layout**: Dock, Horizon or List; typography, focus style, inset frame; clock; "Hide controls" when idle.
- **Apps**: add/reorder your home apps — CleanFrame lists installed TV apps.

A tested home row for this projector: **Netflix · TizenTube · Jellyfin · Spotify · ARD Mediathek · ZDF · ARTE** (7 of 9).

## 4. ARD Mediathek, ZDF and ARTE

These are **Samsung Store apps** (DRM-protected, Samsung-signed) — they are not in the Apps2Samsung catalog and must be installed once from the TV's own App Store:

- Search & install **ARD Mediathek** (app `SrAoJxGQUf.ARD`), **ZDF** (`yPSlpvfeTf.ZDFmediathek`), **ARTE** (`aLlph042JZ.arte`).
- Then add them in CleanFrame under Settings → Apps.
- If the store app refuses to open from the launcher, it can be started from a root shell with `app_launcher -s org.volt.apps` (the CLI's `launch com.samsung.tv.store` may answer 400).

## Advanced: editing CleanFrame's app list directly

CleanFrame stores everything in Chromium Local Storage. To change the home list from a script (e.g. bulk-adding apps right after installing them):

- File on the TV: `/opt/usr/home/owner/apps_rw/<pkg>/data/Local Storage/leveldb/000003.log`
- Key `_file://\x00\x01cleanframe.home.v1`, value `\x01` + UTF-8 JSON: `home` (array of app ids — primary ids like `netflix`, or raw app ids like `SrAoJxGQUf.ARD`), `recent`, `appRecords[{id,appId,name,brand,icon}]`, `look`/`wallpaper` etc. (max 9 home entries).
- Safe procedure: stop CleanFrame (`app_launcher -k <appId>`), back up the `Local Storage` folder, append a new LevelDB write batch record with the next sequence number (CRC32C-masked log record), then launch CleanFrame — it reads the newest value and refreshes names/icons from the TV registry.
- This is optional; the Settings UI does the same cleanly. Prefer the UI unless you are automating.
