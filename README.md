# Samsung The Freestyle (1st gen) – Vetro + CleanFrame setup guide

A tested setup guide for the **Samsung The Freestyle 1st gen** projector (`SP-LSP3BLAXXE`, Tizen 6.5, firmware `T-KSU2EPWWC-1722.0`): root with **Vetro**, ad-free YouTube with **TizenTube**, **Jellyfin over Tailscale**, and a clean photo-background home screen with **CleanFrame** including ARD Mediathek, ZDF and ARTE.

The guide is split into four focused repositories:

| Guide | Covers |
|---|---|
| [samsung-freestyle-vetro](https://github.com/jackpott-tech/samsung-freestyle-vetro) | Vetro install, API pairing, root on firmware 1722 (Root Companion / physmap), reversible debloat |
| [samsung-freestyle-tailscale-jellyfin](https://github.com/jackpott-tech/samsung-freestyle-tailscale-jellyfin) | Tailscale for Tizen 6.5 (community TPK), QR login, local forward `127.0.0.1:8096`, Jellyfin app, SMACK rule persisted by a Vetro shard |
| [samsung-freestyle-tizentube](https://github.com/jackpott-tech/samsung-freestyle-tizentube) | TizenTube 2.1.1 as standalone package in proxy mode, replacing stock YouTube, TizenBrew pitfalls |
| [samsung-freestyle-cleanframe](https://github.com/jackpott-tech/samsung-freestyle-cleanframe) | CleanFrame 0.9.0 in-place updates with your own identity, Vetro custom-launcher mode for the Home key, home row & Mediatheken |

## Recommended order

1. [Vetro + root](https://github.com/jackpott-tech/samsung-freestyle-vetro) — prerequisite for everything else
2. [Tailscale + Jellyfin](https://github.com/jackpott-tech/samsung-freestyle-tailscale-jellyfin)
3. [TizenTube](https://github.com/jackpott-tech/samsung-freestyle-tizentube) (replaces the stock YouTube app)
4. [CleanFrame home screen](https://github.com/jackpott-tech/samsung-freestyle-cleanframe) (Home key + app row + ARD/ZDF/ARTE)

Result: CleanFrame as the Home screen (photo wallpaper, clock, app tiles **Netflix · TizenTube · Jellyfin · Spotify · ARD Mediathek · ZDF · ARTE**), stock bloat off (TV Plus, Gaming Hub, Alexa, Google Assistant), Tailscale + Jellyfin working also outside the home network, TizenTube playing instead of YouTube.

## Kurzfassung (Deutsch)

Getesteter Aufbau für den **Samsung The Freestyle (1. Gen., `SP-LSP3BLAXXE`)**, aufgeteilt in vier Anleitungen: **Vetro** (Root über Root Companion/physmap, API, Debloat), **Tailscale + Jellyfin** (Tizen-6.5-Build, lokaler Port-Forward, SMACK-Regel als Vetro-Shard), **TizenTube** (eigenständige App im Proxy-Modus, YouTube ersetzen) und **CleanFrame** (Startseite mit Hintergrundbild über Vetros Custom-Launcher-Modus inkl. ARD/ZDF/ARTE). Keine Firmware-Änderung, keine DRM-Umgehung, keine Zugangsdaten im Repo.

## Credits

All the real work is by others — see [CREDITS.md](CREDITS.md) for links and licenses:

- **Vetro** & Root Companion — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT)
- **CleanFrame** — [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) (MIT)
- **TizenTube** / **TizenBrew** — [reisxd](https://github.com/reisxd) (GPL-3.0)
- **Tailscale for Tizen 6.5** — [Berwiin/tailscale-tizen](https://github.com/Berwiin/tailscale-tizen) (BSD-3-Clause), based on [PatrickSt1991/tailscale-tizen](https://github.com/PatrickSt1991/tailscale-tizen)
- **Jellyfin** — [jellyfin/jellyfin-tizen](https://github.com/jellyfin/jellyfin-tizen) · [jellyfin.org](https://jellyfin.org)
- **Apps2Samsung CLI** — [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) · [apps2samsung.com](https://apps2samsung.com)

Unofficial community guide; no affiliation with Samsung, the app authors or broadcasters. Use at your own risk.
