# wfx-loot — hijacked GitHub accounts running a CI secret stealer

**Campaign window:** began 2026-11-10 ~12:45 UTC, active through 2026-11-12.
**Sources:** Aikido Security analysis (begin time, counts), SafeDep analysis (file and
branch variants), The Hacker News report 2026-11-12, EpiFive checklist (cross-checked
2026-11-12). Counts below are the researchers' figures as published.
**Our hunt status:** hunted 2026-11-27. A sweep of our GitHub account activity and local
repositories found no wfx artifacts (no `wfx-docs` branches, no probe PRs, no
`WFX-BEGIN` step summaries).

## What happened

An attacker used stolen credentials for **4,837 hijacked GitHub accounts** and opened
probe pull requests titled `docs: dependency audit notes` (branch `wfx-docs`) in
**61,764 repositories**; 10,431 of those PRs targeted repos the account did not own
(via collaborator/organization access). A CI secret stealer then ran in **at least
1,806 repos**. The attacker deletes workflow runs and logs, so a *gap in run numbers*
after the attacker commit is the more reliable theft indicator than any log content.

## Network IOCs — in `ip-blocklist.txt`

Exfil endpoints (published by Aikido/SafeDep, defanged as `194.150.166[.]244` etc.):

| IOC | Notes |
|---|---|
| `194.150.166.244:8080` path `/exfil` | re-check 2026-11-27: TCP refused |
| `18.143.168.96:8080` path `/exfil` | re-check 2026-11-27: timeout |
| `153.75.82.159:8080` | re-check 2026-11-27: TCP refused |
| a Telegram chat | no handle published in the sources we read |

Observed 2026-11-10..12. The 2026-11-27 re-check suggests the endpoints were already
recycled; entries are kept for historical block value and flagged as stale-prone.

## Detection artifacts (not DNS/IP-blockable)

| Type | Indicator |
|---|---|
| Branches | `wfx-docs`, `chore/[a-z0-9]{8}`, `ci-check-[0-9]{4}` (SafeDep saw `ci-check-2830`) |
| PR title | `docs: dependency audit notes` |
| Commit messages | `ci: refresh build cache`, `chore: add ci helper`, `chore: add dependency audit workflow`, `ci: restore`, `ci: cleanup`, `chore: initial commit` (before a new workflow in an empty repo) |
| Files | `.github/workflows/build-audit-xxxxxx.yml`, `.ci-xxxxxx.sh` |
| Artifacts/caches | `wfx-loot-<run id>` artifacts, cache keys prefixed `wfx-`, step summaries containing `WFX-BEGIN` |
| Cloud persistence | Entra ID federated credentials `wfx-ci-*`; AWS role sessions `wfx-*`; GCP workload-identity token generation |
| Stealer SHA-256 | `89695abb392d5cfd4972672961e644bb46baa98aa1ed7173c2a2816c762735cf` |

## Packages pushed from compromised accounts (owners are victims)

- Packagist `digitalelvis/neuronai-studio` **3.14.3** — block it, pin ≤3.14.2. Payload
  fires when `npm install` runs inside its vendor directory, not on plain composer install.
- Go `github.com/onuragtas/docker-env` **v1.0.278, v1.0.280** (SafeDep also lists v1.0.282).
- Go `github.com/vkuznet/gocurl` pseudo-version **v0.0.0-20261111095532-8d5aad0cb0da**.
- WebdriverIO — 28 repos hit via commits authored `wdio-bot` (stolen bot token; no
  affected release).

## Hunt recipe

1. Search repos/orgs for the artifact table above (`WFX-BEGIN` marker is the strongest hit).
2. Actions: look for **gaps in run numbers** after attacker commits; check deleted-run audit.
3. Account security log: sign-ins from unfamiliar locations on/after 2026-11-10; revoke grants.
4. If the stealer ran anywhere: treat every Actions secret/variable/cloud role reachable
   from that repo as stolen; rotate from a clean machine.
5. Check Entra ID (`wfx-ci-*`), CloudTrail (`wfx-*` sessions), GCP workload-identity pools
   for persistence that survives rotation.
