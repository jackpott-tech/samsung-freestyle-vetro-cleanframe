# Samsung The Freestyle (1st gen) – Vetro + CleanFrame setup guide

A practical, tested guide to turning the **Samsung The Freestyle 1st gen** projector (model `SP-LSP3BLAXXE`, platform `22_KANTSU2E_PJT_FHD`, Tizen 6.5) into a clean, root-capable, travel-friendly smart TV:

- **Vetro** for root, app management and debloating
- **TizenTube** instead of the stock YouTube app
- **Jellyfin over Tailscale** (works outside the home network too)
- **CleanFrame** as a photo-background home screen, with **ARD Mediathek, ZDF and ARTE** alongside your own apps
- Stock bloat (TV Plus, Gaming Hub, Alexa, Google Assistant) switched off — reversibly

> **Tested baseline:** `SP-LSP3BLAXXE`, Tizen 6.5.0, firmware `T-KSU2EPWWC-1722.0`, Vetro 0.7.9 + Root Companion 2.12.32, CleanFrame 0.9.0, TizenTube 2.1.1, tailscale-tizen 1.0 (Tizen 6.5 build). Other firmware versions — especially newer ones — may behave differently.

This is an unofficial community guide. All apps belong to their respective authors (see [Credits](#credits)). You need a PC on the same network and some comfort with a terminal/API. Nothing here bypasses DRM or modifies firmware.

## What you get

| Piece | What it does |
|---|---|
| [Vetro](https://github.com/andrearicci93/vetro) | Dashboard/API on `http://<TV_IP>:8099`, app manager, quick debloat groups, launcher modes |
| Vetro Root Companion | Gives root on firmware `...-1722.x` via the `physmap` backend, survives cold boots |
| [TizenTube](https://github.com/reisxd/TizenTube) | Ad-free YouTube TV client (standalone Cobalt package) |
| [tailscale-tizen (Tizen 6.5 build)](https://github.com/Berwiin/tailscale-tizen) | Tailscale in userspace with local port forwards (`127.0.0.1:8096` → Jellyfin peer) |
| [Jellyfin for Tizen](https://github.com/jellyfin/jellyfin-tizen) | Jellyfin client, pointed at the local Tailscale forward |
| [CleanFrame](https://github.com/nthnclrk/CleanFrame) | Photo + clock home screen with up to 9 app tiles, used as the Home app via Vetro's *custom launcher* mode |
| Samsung App Store | ARD Mediathek, ZDF, ARTE (Samsung-signed store apps, installed once via the TV UI) |

## Guide

1. [Prerequisites & tools](docs/01-prerequisites.md) — developer mode, Apps2Samsung CLI, signing model
2. [Vetro + root on firmware 1722](docs/02-vetro-root.md) — Root Companion (`physmap`) and cold-boot persistence
3. [Tailscale + Jellyfin](docs/03-tailscale-jellyfin.md) — TPK install, QR login, port forward, SMACK rule and how to persist it
4. [TizenTube](docs/04-tizentube.md) — standalone package with proxy mode; why TizenBrew wasn't used
5. [Debloat](docs/05-debloat.md) — Vetro quick-settings groups (TV Plus, Gaming Hub, Alexa, Google off)
6. [CleanFrame as Home](docs/06-cleanframe-launcher.md) — update, Vetro custom launcher mode, app row, Mediatheken
7. [Troubleshooting](docs/07-troubleshooting.md) — the pitfalls that cost the most time

### Kurzfassung (Deutsch)

Getesteter Aufbau für den **Samsung The Freestyle (1. Gen., `SP-LSP3BLAXXE`)**: Vetro 0.7.9 + Root Companion (Physmap) für Root, Tailscale-Tizen-6.5-Build mit lokalem Port-Forward auf Jellyfin (plus SMACK-Regel als Vetro-Shard für dauerhaften Zugriff auf `127.0.0.1:8096`), **TizenTube 2.1.1** als eigenständige App im Proxy-Modus, Debloat über Vetro Quick Settings (TV Plus, Gaming Hub, Alexa, Google aus), **CleanFrame 0.9.0** als Home-Launcher über Vetros „Custom Launcher“-Modus, plus ARD Mediathek, ZDF und ARTE aus dem Samsung App Store. Alle Befehle, Stolperfallen und Verifikationsschritte stehen in den Docs oben. Keine Firmware-Änderung, keine DRM-Umgehung, alles über dokumentierte App-APIs.

## Credits

This guide only strings together excellent work by others:

- **Vetro** and the Vetro Root Companion — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT)
- **CleanFrame** — [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) (MIT)
- **TizenTube** — [reisxd/TizenTube](https://github.com/reisxd/TizenTube) (GPL-3.0)
- **TizenBrew** — [reisxd/TizenBrew](https://github.com/reisxd/TizenBrew) (GPL-3.0) (tested, not part of the final setup)
- **Tailscale for Tizen 6.5** — [Berwiin/tailscale-tizen](https://github.com/Berwiin/tailscale-tizen) (BSD-3-Clause), based on [PatrickSt1991/tailscale-tizen](https://github.com/PatrickSt1991/tailscale-tizen) and Tailscale's Tizen experiment
- **Jellyfin** — [jellyfin/jellyfin-tizen](https://github.com/jellyfin/jellyfin-tizen) · [jellyfin.org](https://jellyfin.org)
- **Apps2Samsung CLI** — [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) · [apps2samsung.com](https://apps2samsung.com)
- **Tai** — [tailscale.com](https://tailscale.com)
- ARD Mediathek, ZDF, ARTE — apps published by the broadcasters in Samsung's TV App Store

No affiliation with Samsung, the app authors or broadcasters. Use at your own risk.
