# 02 · Vetro + root on firmware 1722

Firmware `T-KSU2EPWWC-1722.0` on the Freestyle closes the old root routes (`sdb-archive` via debug menu / `vddebugmenu`). Vetro 0.7.7+ detects the firmware in `/etc/prd_info.ini` and selects the **`physmap`** backend: it expects the companion package **`org.vetro.physmap`** ("Vetro Root Companion") listening on `127.0.0.1:26202`.

## 1. Install Vetro

```bash
apps2samsung-cli install Vetro --tv <TV_IP> --tizen-cert public --yes
```

Open the app once on the TV: it starts the service on port 8099. Pair your browser (code on TV) or create a script token (see [01](01-prerequisites.md)).

## 2. Install the Root Companion as a local file

Get `VetroPhysmapPersist.tpk` (Root Companion, version 2.12.32 at the time of testing) from the Vetro catalog/releases. Install it as a **local file** so Vetro keeps its "Main app (WGT)" selection for later updates:

```bash
apps2samsung-cli install ./VetroPhysmapPersist.tpk --tv <TV_IP> --tizen-cert public --allow-root --yes
```

## 3. Run it once, then cold-boot

1. On the TV, launch **Vetro Root Companion** (`org.vetro.physmap`).
2. Open its local report page (LAN reachable): `http://<TV_IP>:8899/vetro-physmap-persist.txt`
   Look for: `ROOT=YES`, `UEP=OFF (0x00000001 -> 0)`, `DAEMON=INSTALLED sha=…`, `persist result: HOOK=INSTALLED (backup saved: vendor)`, `NET … p=26202`.
3. When the companion says **COLD REBOOT REQUIRED**, unplug the TV for ~10 s (standby is not enough) and power it on again.
4. Reopen Vetro.

## 4. Verify persistence

After the cold boot:

- `http://<TV_IP>:8899/vetro-persist-boot.txt` shows a boot marker like `PERSIST_BOOT_OK uid=[0 0 0 0] gid=[0 0 0 0] uptime=… boot=<uuid> hook=2.12.32`.
- `GET http://<TV_IP>:8099/status` shows the root agent connected (`uid: 0`, `cap_eff: 0000003fffffffff`); on the physmap route `ROOT_SOURCE=BOOT-HOOK`.

Root comes from a boot hook installed at `/opt/etc/parseinfo.sh` (vendor original kept as `parseinfo.sh.physmap-orig`).

## Notes

- **Do not hand-edit `/opt/etc/parseinfo.sh`** — the companion rewrites and byte-verifies it. Put your own boot-time root work in a **Vetro plugin** instead (see [03](03-tailscale-jellyfin.md#persist-the-rule-with-a-vetro-shard)).
- `Host PC IP 127.0.0.1` is *not* needed for this root route; leaving it at your PC IP keeps `apps2samsung-cli install` working.
- A cold boot wipes anything stored in `/tmp`. Kernel state such as SMACK rules must be re-applied by a plugin (next chapter).
