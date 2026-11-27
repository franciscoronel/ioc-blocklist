# IOC Blocklist — curated, source-attributed indicators in plain text

Blocklists for active threat campaigns, built for the two places IOCs actually get
blocked. Every entry is traceable to a named public report with a date. No scraped
noise, no mystery sources, no ads mixed in.

| File | Format | For |
|---|---|---|
| [`hosts`](hosts) | StevenBlack/hosts format (`0.0.0.0 <domain>`) | Pi-hole, AdGuard Home, Unbound, `/etc/hosts` |
| [`ip-blocklist.txt`](ip-blocklist.txt) | bare IPv4, one per line (`#` comments allowed) | router/firewall blocklists — pfSense/OPNsense aliases, iptables/nft sets |
| [`sources/`](sources) | one dossier per campaign | provenance, observed windows, detection greps, full IOC sets |

Why two files: a DNS resolver cannot block a bare IP that has no domain — and a hosts
file cannot carry one. Splitting them keeps each file directly loadable by the tools
that use it instead of making you pre-filter a mixed feed.

## Subscribe

```
https://raw.githubusercontent.com/franciscoronel/ioc-blocklist/main/hosts
https://raw.githubusercontent.com/franciscoronel/ioc-blocklist/main/ip-blocklist.txt
```

Pi-hole: *Blocklists → Add Blocklist → From URL*. pfSense/OPNsense: import the IP file
into an alias (type *Single*, *Networks or hosts*) and reference the alias from one
outbound block rule — one rule covering all members beats per-IP rule sprawl.

## Sections

| Campaign | Domains | IPs | Primary sources | Added |
|---|---:|---:|---|---|
| [PolinRider](sources/polinrider.md) — DPRK GitHub/npm supply-chain | 8 | 6 | OpenSourceMalware · SafeDep · The Hacker News · Sonatype | 2026-11-27 |

## Curation policy

1. **Named public reporting only.** Every section cites the research teams, advisories
   and dates behind it. Nothing enters from paste sites or unattributed feeds.
2. **Exact names, never shared infrastructure.** Only attacker-registered hosts are
   listed. `vscode-*.vercel.app` appears because those are the attacker's own subdomains;
   the `vercel.app` apex never will — blocking shared hosting is collateral damage, not defense.
3. **Every section has a provenance file** in `sources/`: observed time windows, full IOC
   sets (including non-blockable on-chain indicators), detection greps, and YARA pointers.
4. **Staleness is explicit.** IP infrastructure gets recycled. Windows are recorded so you
   can decide whether a stale entry still belongs in your ruleset. Entries are retired in
   documented commits — history is never silently edited.
5. **CDN blast radius is refused, not hidden.** If a C2 sits behind shared cloudfronting,
   the domain is not added; the dossier says so and gives the non-DNS indicators instead.
6. **Cadence.** A scheduled curation pass reviews new supply-chain/C2 reporting at least
   weekly; actively-payload-delivering campaigns get entries the same day. Every change is
   a commit you can diff.
7. **Plain text, MIT.** No telemetry, no clever syntax, nothing that breaks a parser.

## False positives

Open an issue with the entry and what it collided with. A false positive is treated as a
bug in the list, fixed in the open, and the fix is reflected in the campaign dossier.

## Related

- [`franciscoronel/adblocklist`](https://github.com/franciscoronel/adblocklist) — measured
  ad/mediation hosts from real APK analysis (same hosts format; ads only, threat intel lives here).

## License

MIT — use, copy, fork, ship it in your product. Attribution appreciated, verification required.
