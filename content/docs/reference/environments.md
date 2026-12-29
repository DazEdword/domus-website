---
title: "Environment profiles"
date: 2026-10-19
draft: false
weight: 50
summary: "The dev, homelab, and production profiles side by side."
tags: ["environments", "config", "reference"]
aliases: ["/docs/environments/"]
showTableOfContents: true
showBreadcrumbs: true
---

Domus ships three deployment profiles: **development**, **homelab**,
and **production**. They are defined side by side in `project.yaml` and
selected with `-e <env>` on every command (`domus env activate` sets the
default for this checkout; the flag always overrides). A project hosts
its family cloud in **one** place: `dev` plus exactly one hosting model
([why: choose-hosting](/docs/how-to/choose-hosting/)).

## Profile comparison

| Feature | Development | Homelab | Production |
| ------- | ----------- | ------- | ---------- |
| **Purpose** | Local testing | Your own hardware, real domain | Live family cloud |
| **Domain** | `*.dev.home` | `*.<domain>` → private LAN IP | `*.<domain>` → VPS IP |
| **TLS** | Self-signed (`tls internal`) | deSEC **DNS-01** wildcard; works behind CGNAT, no open ports needed | Let's Encrypt **HTTP-01**; requires ports 80/443 |
| **Auth posture** | One factor | One-factor by default: the network is yours (HTTPS anyway) | **Two-factor enforced** + 12-char passwords |
| **Mail** | Mailpit (no credentials) | Real relay | Real relay |
| **Backups** | Disabled | Off-site **plus local copy** on a mounted disk (NFS) | Off-site only; daily 03:00 in `app_timezone` |
| **Logging** | Debug | Info | Warn; error-level hunting |
| **Resource limits** | Capped per container | Sized by user-count tier; uses the hardware | Small-tier caps; `deploy up` preflights the host's RAM+swap |
| **Caddy admin API** | Exposed (2019) | Enabled | Disabled: immutable admin |
| **Immich ML** | On by default; flip `immich_machine_learning: false` on tight machines | On | On (worker counts tuned down) |
| **Restart policy** | Manual; crashes stay visible | Automatic | Automatic |
| **Observability** | On demand | On demand | On demand |
| **Protected environment** | No | **Yes** | **Yes** |

## What "protected" means

`prod` and `homelab` are **protected environments**: `deploy up|down|
restart|bootstrap`, `secrets edit|decrypt` confirm before acting, and
first-time plaintext exposure asks. The automation flags differ by
surface: `--force` skips a verb's protected confirmation, while
`--yes` in onboarding accepts proposals but **never skips a
confirmation**. Full
table: [CLI: confirmations and automation flags](/docs/reference/cli/#confirmations-and-automation-flags).

`deploy destroy` asks for a typed confirmation **everywhere, including
dev**: the volumes are deleted, permanently.

## Per-profile behavior

### Development

- A complete local environment, created automatically regardless of
  hosting choice, with self-signed TLS, Mailpit, and seeded test users.
- Hostnames must resolve: router DNS or a hosts entry for
  `auth.dev.home calendar.dev.home contacts.dev.home photos.dev.home
  drive.dev.home wiki.dev.home accounting.dev.home shopping.dev.home
  passwords.dev.home`.
- Services reachable **without auth** on their container ports for quick
  checks: Radicale `:5232`, Immich `:2283`, Seafile `:8000`
  (`seafile_http_port`).
- The dev profile runs the full app family locally, so treat your
  control node like a small host. Idle containers are modest (~1–1.5 GB
  together), but the bursty work — Immich ingest, ML inference, Postgres
  migrations — is where memory actually lives. The caps come from the
  same tier table as the hosting environments
  ([sizing](/docs/how-to/choose-hosting/#sizing-the-host)).
- Crashed containers **do not auto-restart**. That's intentional, so you
  notice.

### Homelab

- Real certificates with **nothing listening publicly**: Caddy completes
  DNS-01 challenges through the deSEC API and creates TXT records using
  `DESEC_TOKEN`; public DNS records point at the box's private IP;
  off-LAN devices join over WireGuard. The full path:
  [set up deSEC](/docs/how-to/set-up-desec/) and
  [prepare the homelab network](/docs/how-to/prepare-homelab-network/).
- Provisioning keeps SSH on port 22 (behind your router) and adds the
  NFS mount for `backup.local_copy`. It deliberately skips UFW,
  Fail2Ban, ClamAV, and a port move.

### Production

- The live family cloud: strict limits, DST-safe backup window at 03:00
  (`app_timezone`), aggressive retention, SSH moved to a custom port by
  the playbook ([after-provision steps](/docs/how-to/provision-a-host/#after-provisioning-the-port-change)).
- DNS for the apex **and every service subdomain** must point at the
  server before the first deploy, because HTTP-01 has no fallback
  ([prepare a domain](/docs/how-to/prepare-a-domain/)).

## Moving between environments

**Do not copy data between profiles**: dev databases are unoptimized
and dev passwords are test-grade. The sanctioned path from dev to a
hosting environment:

1. Deploy a fresh environment (`domus deploy up -e prod`)
2. Create real users in LLDAP ([invite your family](/docs/how-to/invite-your-family/))
3. Family members upload/sync through the clients
4. Verify each service responds (`curl -I https://auth.yourdomain.com`)

The **one** sanctioned cross-environment data path is verifying a
hosting backup into dev's disposable volumes: `domus restore verify
--from prod` ([restore data](/docs/how-to/restore-data/)).

Switching the hosting model itself (home → VPS or back) is a re-run of
`domus init` choosing the other profile; the project wizard pre-fills from the
matching environment.

## Adding a new environment

A fourth profile (say `stage`) is a configuration exercise, not a code
change: add a block under `environments:` in `project.yaml`, generate it
(`domus env generate --all`), scaffold its secrets and age key
(`domus deploy setup -e stage`), and deploy. The templating and secrets
machinery treat every environment identically.
