# Tracker-sourced C2 IPs — QakBot (Feodo Tracker) and Cobalt Strike (ET Open)

These entries come from maintained live C2 trackers rather than a single incident
report. That is why each carries an exact **fetch timestamp**: trackers rotate hourly
to weekly, and a snapshot ages.

## QakBot — abuse.ch Feodo Tracker

- Snapshot fetched by our gateway **2026-11-27** (`feodo_json` source; upstream
  `Last-Modified: 2026-06-30`).
- Entries: `162.243.103.246`, `178.62.3.223`, `27.133.154.218`, `34.204.119.63`,
  `50.16.16.211`.
- Re-check 2026-11-27 from a clean network: **all five accepted TCP:80**.
- Operational history: `50.16.16.211` was already sinkholed by the LAN's pfBlockerNG
  feed table (`pfB_PRI1_v4`) during a containment drill on 2026-11-20 — the tracker
  entry matched what local blocklists already carried.
- Before long-term blocking: re-pull the tracker and diff; do not keep a rotated IP.

## Cobalt Strike — Proofpoint ET Open `threatview_CS_c2.rules`

- Feed of Cobalt Strike C2 destinations (752 entries in the 2026-11-26 ruleset),
  sourced from threatview.io.
- Curated entry: `1.117.154.185` — seen in the ruleset 2026-11-20 and 2026-11-26, and
  blocked in our router quarantine alias since 2026-11-21 (containment drill: a beacon
  simulation to this IP was blocked end to end).
- We curate **single confirmed entries**, not the whole 752-IP feed — blanket-importing
  a rotating ruleset into a static blocklist guarantees stale blocks. Re-verify any
  entry against the current ruleset before import.

## Maintenance rule

Tracker-sourced sections get re-verified (or retired in a documented commit) on every
curation pass — they never linger silently.
