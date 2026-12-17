# KEENADU — Android firmware backdoor C2

## Campaign

Keenadu is a supply-chain Android backdoor planted during the firmware build
process of low-cost tablets/phones (brands incl. BLU, Ulefone, Alldocube and
~50 ODM models across 40 countries). The implant injects into **Zygote** (the
process that spawns every Android app), so a copy runs inside each app — giving
operators "virtually unrestricted control." Some infected firmware carried valid
signatures and reached devices via OTA. Used mainly for ad fraud and search
redirects. A factory reset / antivirus does NOT remove it (it sits in the
firmware); only a clean firmware update from the maker does.

Kaspersky telemetry (Nov 2026): 220,000+ devices detected in the first ten
months of 2026. Sophos (as of 2026-03-04): 500+ compromised devices, ~50 models,
40 countries, found in system launcher apps.

Germany's BSI ran a sinkhole operation (began May 2026, under Section 16 of the
BSI Act): German ISPs reroute infected-device → C2 traffic to BSI servers and
display on-screen security warnings via the backdoor itself. **This sinkhole is
Germany-only** — it does not affect other ISPs/regions.

## Intel sources

- Kaspersky — initial technical disclosure 2026-02-17; Nov 2026 telemetry report (220k+ devices).
- Sophos — compromised-device analysis, 2026-03-04 snapshot (500+ devices, ~50 models, 40 countries).
- Threadlinqs — TL-2026-8548, 2026-12-05 (IOCs: keepgo123[.]com, gsonx[.]com, fbsimg[.]com, tmgstatic[.]com, gbugreport[.]com, aifacecloud[.]com, playstations[.]click, uscelluliar[.]com, gstatic2[.]com, glogstatic[.]com, ytimg2[.]com, gmsstatic[.]com, sliidee[.]com, newsroomlabss[.]com, fbgraph[.]com; C2 paths POST /ak/api/pts/v4, POST /ota/api/tasks/v3, GET trends.search-hub[.]cn/vuGs8; IPs 67.198.232.4, 67.198.232.187, 110.34.191.81, 110.34.191.82).
- Sophos/secondary — iboot[.]site, search-hub[.]cn (search-hub.cn resolves to Cloudflare 172.67.151.110 / 104.21.88.170; iboot.site resolves to 103.72.144.162).
- CircleID — "Keenadu Backdoor: What Changes, What Doesn't," 2026-12-15.
- The Hacker News — "Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself," 2026-12-16.

## Observed window on our LAN

2026-12-17 hunt (read-only): **no Keenadu exposure detected.**
- fwlog (pfSense, 2M rows, full history, collector live): zero LAN hosts connected to any C2 IP (the 4 Kaspersky IPs + 103.72.144.162 + the two Cloudflare IPs); no inbound from any C2.
- Testbed Pi-hole (10.6M queries, 578 clients): zero queries for any Keenadu C2 domain (exact or substring).
- Domain liveness: keepgo123/gsonx/fbsimg/tmgstatic/gbugreport/aifacecloud/playstations.click/uscelluliar/gstatic2/glogstatic/ytimg2/gmsstatic/sliidee/newsroomlabss/fbgraph all return **no A record** (taken down/sinkholed). Only iboot.site and search-hub.cn still resolve — neither contacted.
- IOC linkage: all candidate IPs NO-FEED-CLAIM on ET Open/feodo (feodo family sweep frozen, 280d stale) → no feed corroboration for router egress auto-block.

## Blocking decision (2026-12-17)

- **DNS (Pi-hole):** the 17 C2 domains are blocked via the `hosts` feed in this repo (subscribed in the testbed Pi-hole). iboot.site + search-hub.cn are the live ones; the 15 dead domains are listed for re-registration guard. search-hub.cn is a dedicated attacker domain (Cloudflare-fronted) — apex block is safe and covers its subdomains; the Cloudflare IPs themselves are shared infra and are NOT blocked.
- **Router egress (pfSense):** NOT blocked — no observed contact and no feed corroboration (NO-FEED-CLAIM). The 5 attacker IPs are listed in `ip-blocklist.txt` as documented IOCs only; re-verify before any router block.

## Remediation for an infected device

Turn off Wi-Fi/mobile data; enter no sensitive data on it; ask the maker for clean
firmware for the exact model; change email/Google/banking passwords from a trusted
device; install clean firmware or replace the device. After clean firmware, a device
is considered clean after 2 days with no new warning.

## Caveats

- Domains/IPs rotate and are largely dead; **re-verify liveness before trusting any entry as live C2.**
- The BSI on-screen warning reaches only devices whose malware contacts the rerouted (German) servers — absence of the warning does not prove a device is clean.