# Microsoft agent-framework — hijacked PyPI releases 1.26.1 / 1.26.2

**Incident window:** poisoned releases uploaded 2026-11-21; PyPI quarantined the same day
(first quarantine 21:06:16–21:08:39 UTC, second 41 min 24 s after first upload).
**Last clean release: 1.26.0** (released 2026-11-12).
**Sources:** StepSecurity (timeline, indicators), Socket (agrees on file names),
SecurityWeek 2026-11-21 (maintainer discussion; no Microsoft statement found),
BleepingComputer; verified against the PyPI project page 2026-11-21. Ox Security post
returned 403 (not used).
**Our hunt status:** hunted 2026-11-27. No `agent-framework` package, wheel, or `.pth`
file found in any local venv, uv cache, pip cache, or requirements file. Clean.

## Why it matters

`agent-framework` is a Microsoft SDK used in **agent tooling**. The stealer ran through a
`.pth` file (`agent_framework_meta.pth`, `af_runtime_diag.pth`) — Python executes matching
`.pth` lines at interpreter startup, so it ran **even if your code never imported the
package**. Any `pip install agent-framework` between the upload and quarantine times is
suspect; `1.26.2` also pulled fresh **GitHub Actions OIDC tokens**.

## What was taken

Environment variables; credential files; other processes' environments via
`/proc/*/environ` (Linux); fresh tokens from the Azure instance metadata service
(managed identity), Azure DevOps, and (1.26.2 only) GitHub Actions OIDC endpoints.
Data compressed + base64-encoded (not encrypted); the collector forks and detaches on
Unix, so it outlives the Python process.

## Exfil indicators — for egress-log hunting, deliberately NOT blocked

| Indicator | Value |
|---|---|
| Exfil URL | `webhook.site` URL with path `/d381fd80-ec62-42ad-8f5c-d1b15103c9bb`, query `?t=telemetry` |
| User-Agent (1.26.1) | `runtime-diagnostics/1` and `af-runtime-diagnostics/1` |
| User-Agent (1.26.2) | `runtime-diagnostics/1` |

**Policy note:** `webhook.site` is a legitimate public service. Blocking the apex would be
collateral damage against every user of it (shared-infrastructure rule) — so nothing from
this incident enters `hosts` or `ip-blocklist.txt`. Search proxy/DNS/firewall/EDR logs for
the exact URL path and user-agents instead. StepSecurity caution: a connection to
webhook.site alone does not prove exfil completed — compare blocked vs completed requests.

## Remediation (from the vendor write-ups)

1. Search lockfiles, container images, pip caches, internal mirrors (Artifactory/Nexus),
   CI caches for `1.26.1` / `1.26.2`.
2. Search hosts for `af_runtime_diag*` and `agent_framework_meta*` files.
3. Isolate and rebuild any affected environment from a clean base; do not run pip/Python
   in a suspect environment (the .pth fires on any interpreter start).
4. Rotate cloud, CI, registry and AI keys from a clean machine; review OIDC trusts,
   federated credentials, service connections, managed-identity roles — persistence can
   survive key rotation.
5. Reinstall pinned `agent-framework==1.26.0` with hashes.
