# PolinRider — DPRK-linked GitHub/npm supply-chain campaign

**Added:** 2026-11-27 · **Confidence:** high (multi-source, independent)

## Sources
- OpenSourceMalware — PolinRider dossier: <https://github.com/OpenSourceMalware/PolinRider>
  (compromised-repo CSVs 2026-04-11 and 2026-07-10, C2 section, YARA rules both JS variants, scanner)
- SafeDep — Python-loader report, 2026-11-24 (C2 server set + Ethereum dead-drop analysis)
- The Hacker News — "North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories", 2026-11-26
- Sonatype advisory sonatype-2026-010515, published 2026-11-04 (hijacked npm releases)

## What it is
A DPRK-linked cluster (Lazarus-adjacent; overlaps Contagious Interview / TasksJacker tooling) that
poisons GitHub repositories and npm packages. Delivery vectors:
1. **Config-file JS injection** — an obfuscated payload appended after ~5,000 whitespace characters
   in `postcss.config.*`, `tailwind.config.*`, `eslint.config.*`, `next.config.*`, `babel/jest.config.js`;
   executed by a `node api.js &&` prefix injected into package.json scripts (no npm lifecycle hooks).
2. **`.vscode/tasks.json` curl-to-shell** — `runOn: folderOpen` task fetching
   `https://<sub>.vercel.app/settings/(mac|linux|win)?flag=<N>` from the servers listed in `hosts`.
3. **Python loader (Nov 2026 wave)** — 58 stdlib-only lines in a `utils` package or `conftest.py`
   (a conftest import fires automatically under pytest): reads the newest transaction of an attacker
   Ethereum wallet, decodes JavaScript from the calldata (NullReceiver dead-drop), runs it via
   detached `node -i` with XOR decoding in memory.
4. **Fake take-home interview lures** (AccuraSoftHire, HuntRole, ShoeVista StakingGame) shipping
   poisoned templates and hijacked npm releases.

## Indicators
**Domains** → `hosts` (8 entries): six Vercel bootstrap subdomains + `accurasofthire.com`, `huntrole.org`.
**IPs** → `ip-blocklist.txt` (6 entries) with observed windows: 95.135.181.84 and 95.135.181.151
(16 Oct – 12 Nov 2026), 103.179.143.219 (14–16 Oct), 23.27.13.72 (1 heartbeat), 166.88.134.75
(4–12 Sep), 103.179.142.155 (per THN). Payload paths on these hosts: `/0x/cls`, `/0x/ls` (XOR-encoded JS).
**Ethereum (monitor, not blockable):** loader wallet `0x3b1574417524c11a7403c4b232CAcBb320CceBC6`,
C2 wallet `0x1eEf0849EDa15d87f64e51C73C8442Cf3c8bCEF3`, funding wallet `0x6e82b409a357be8d8e88e7d4fcb588ded3de104f`,
plus `0xa322E5f3D311D3080e6f0121063e9aDC2490Ef1a` (THN). Secondary dead-drops per the OSM dossier:
TRON `TMfKQEd7TJJa5xNZJZ2Lep838vrzrs7mAP` / `TXfxHUet9pJVU1BgVkBAbrES4YUc1nGzcG`,
Aptos hashes `0xbe037400670fbf1c32364f762975908dc43eeb38759263e7dfcdabc76380811e` /
`0x3f0e5781d0855fb460661ac63257376db1941b2bb522499e4757ecb3ebd5dce3`.
**Hijacked npm releases** (malicious at *import* time): `@adminide-stack/client-redux` 0.0.16–18,
`@adminide-stack/health-api-server` 0.0.18-alpha.465, `@adminide-stack/user-activity-browser`
1.1.3-alpha.114, `@adminide-stack/utils` 0.0.16-129/130, `server-hemera-mongo` 0.0.15-16,
`cdeops` 13.5.31, `@adminide-stack/forms-core` 5.1.9-alpha.3, `@adminide-stack/yantra-help-browser`
12.0.194, `@cdmbase/wiki-browser` 12.0.18-alpha.53, `@pubngo-stack/help-browser` 12.0.23-alpha.3;
fake packages `tailwindcss-style-animate` ^1.1.6 (ShoeVista) and the AccuraSoftHire pair
(removed 2026-11-12/13); VS Code extension `huntrole.assessment-tool`.

## Detection greps (Python-loader wave)
```bash
grep -rniE '0x3b1574417524c11a7403c4b232cacbb320ccebc6|getAddressTransactions|eth_getTransactionByHash' --include='*.py' .
grep -rnE '^import utils\.(net|clients|http_session|transport|session)\b' --include='*.py' .
find . -name conftest.py -exec grep -l 'NamedTemporaryFile' {} +
git log --all --oneline -S 0x3b1574417524c11a7403c4b232CAcBb320CceBC6
```
JS variants: `rmcej%otb%` (seeds 2857687/2667686) and `Cot%3t=shtP` (seeds 1111436/3896884);
campaign commit markers `A9-10502`, `8-8113`, `8-1978`; `temp_auto_push.bat` (local commit amend +
force-push tool); fake fonts `fa-solid-400.woff2`, `fa-solid-500.woff2`, `fa-solid-300.llf`;
infected config files land around 5 kB (clean ones are 80–200 bytes — payload after ~5,000 spaces).
