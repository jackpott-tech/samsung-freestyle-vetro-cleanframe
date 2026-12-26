# 05 · Debloat with Vetro quick settings

Vetro's quick-settings groups disable whole features through Tizen's package manager, clear the on-boot flags and drop "do not start" marker files where a systemd unit would otherwise restart forever. Everything is tracked by Vetro and reversible by switching the group back on.

## Recommended: groups to switch off

| Group id | What it disables |
|---|---|
| `tvplus` | Samsung TV Plus app, deeplinker, `w2VwCK465D.OTApp`, `org.tizen.bms-service` (+ vconf autorun) |
| `gaming-hub` | Gaming Hub (`gaminghub`, `gamehome`, `home.game`), `ghdaemon`, `ghservice` |
| `alexa` | `alexa-client`, `alexa-fullscreen-app`, `wakeup-engine-alexa` |
| `google` | `google-assistant`, `google-fullscreen-app` |
| `app-youtube` | stock YouTube app `9Ur5IzDKqV.TizenYouTube` (after TizenTube works) |

Optionally `tracking-all` / individual ad & ACR services if they are still on (read `GET /debloat` first).

## Leave these alone (fixed keep list)

AirPlay (`com.samsung.tv.airplay-*`), SmartThings, Apps store + Security Center (developer menu), Bixby and the whole `voice` stack (kept for voice search), Jellyfin, Spotify, Netflix, Vetro + Root Companion, Tailscale, CleanFrame, and the dozens of hidden hotel/factory/demo components (`role: unused` — little to gain, more risk).

## API

```bash
# list current state
curl -s -H "Authorization: Bearer <TOKEN>" http://<TV_IP>:8099/debloat
curl -s -H "Authorization: Bearer <TOKEN>" 'http://<TV_IP>:8099/apps?refresh=1'

# switch one group off (repeat per group, a few seconds apart)
curl -s -X POST http://<TV_IP>:8099/quick -H "Authorization: Bearer <TOKEN>" -H 'Content-Type: application/json' \
  -d '{"id":"tvplus","off":true}'
# -> {"ok":true,"verified":true,"id":"tvplus","off":true,"changed":[…],"flagsCleared":[…]}
```

On the tested Freestyle this disabled 14 extra components (4 TV Plus, 5 Gaming Hub, 3 Alexa, 2 Google Assistant) and cleared the on-boot flags of `ghdaemon`, `wakeup-engine-alexa` and `google-assistant`.

## Verify

- `GET /apps?refresh=1`: the target app ids show `disabled: true`.
- `GET /monitor?scope=full`: none of the target processes are in `processes[]` any more.
- Keep list unchanged: voice/Bixby processes still running, AirPlay & SmartThings still present.
- TV Plus disappears from the Samsung start screen; Gaming Hub no longer shows up.

## Rollback

Switch the same group back on: `POST /quick {"id":"gaming-hub","off":false}` — Vetro restores the disabled flags and cleared flags from its ledger.
