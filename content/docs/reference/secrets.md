---
title: "Secrets vocabulary"
date: 2026-11-24
draft: false
weight: 30
summary: "Every key in the encrypted vault, what it protects, and whether the CLI minted it or you must."
tags: ["secrets", "reference"]
showTableOfContents: true
showBreadcrumbs: true
---

All credentials for an environment live in **one SOPS-encrypted file**,
`deploy/env/secrets.<env>.enc.yaml`, committed to the repository. The
`domus` CLI reads and writes it directly, decrypting into your `$EDITOR`
and re-encrypting on save (`domus secrets edit`).

Requiredness is **derived from your configuration, never from the
environment's name**: `DESEC_TOKEN` is required only when the Caddy-deSEC
TLS mode is on, `SMTP_PASSWORD` only when a real relay is configured
(dev's Mailpit needs none), the B2 keys only when `RESTIC_REPOSITORY` is
a `b2:` URL. `domus secrets check` audits exactly this.

## How each key is seeded

| Kind | Meaning |
| ---- | ------- |
| **Random** | `domus deploy setup` mints a fresh random value. Nothing to do, but the value is now authoritative and lives nowhere else. |
| **Long random** | 32-byte random: OIDC client secrets. Same deal, plus the URL-safe rule below. |
| **RSA key** | `AUTHELIA_OIDC_KEY`: a generated multiline PEM. |
| **Default** | Fixed value (`GRAFANA_ADMIN_USER` = `admin`). |
| **Yours** | Starts empty; **only a human can fill it**: the three keys at the end of this page. |

### URL-safe OIDC secrets

Some clients mangle `+`, `/`, and `=` in form posts. When minting or
replacing any OIDC client secret by hand:

```bash
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
```

Never pre-hash OIDC client secrets: Authelia hashes internally.

## The vocabulary

### Infrastructure

| Key | Seed | Purpose |
| --- | ---- | ------- |
| `POSTGRES_PASSWORD` | random | Postgres superuser |
| `REDIS_PASSWORD` | random | Valkey AUTH |
| `MARIA_DB_ROOT_PASSWORD` | random | Seafile's MariaDB root |
| `RESTIC_ENABLE` / `RESTIC_REPOSITORY` | from config | Generated switch and target (`b2:<bucket>`) |
| `RESTIC_PASSWORD` | random | Client-side encryption of every snapshot; **out-of-band backup mandatory** |
| `B2_ACCOUNT_ID` | **yours** | Backblaze keyID for the bucket named in `RESTIC_REPOSITORY` |
| `B2_ACCOUNT_KEY` | **yours** | Matching application key; must allow **list and delete** (restic prune needs both) |

### Identity

| Key | Seed | Purpose |
| --- | ---- | ------- |
| `AUTHELIA_JWT_SECRET` | random | Token signing; rotating forces everyone to re-login |
| `AUTHELIA_SESSION_SECRET` | random | Session cookie signing |
| `AUTHELIA_STORAGE_KEY` | random | Authelia storage encryption |
| `AUTHELIA_OIDC_KEY` | RSA key | OIDC issuer signing key (JWKS) |
| `LLDAP_ADMIN_PASSWORD` | random | Directory admin; used by the LLDAP UI (over SSH tunnel) and the bootstrap seed |
| `LLDAP_JWT_SECRET` | random | LLDAP token signing |
| `LLDAP_DB_PASSWORD` | random | LLDAP → Postgres |
| `SEAFILE_DB_ROOT_PASSWORD` / `SEAFILE_DB_PASSWORD` | random | MariaDB root / Seafile role |
| `SEAFILE_ADMIN_EMAIL` / `SEAFILE_ADMIN_PASSWORD` | random (email from config) | The staff account the `drive-admin` guidance row has you sign in with |
| `SEAFILE_JWT_KEY` | random | Seafile internal tokens |

### OIDC client secrets (long random)

One per relying app: `IMMICH_OIDC_SECRET`, `SEAFILE_OIDC_SECRET`,
`AFFINE_OIDC_SECRET`, `KITCHENOWL_OIDC_SECRET`,
`VAULTWARDEN_OIDC_SECRET`. Fully automated in one
direction: the same plaintext lives once in the vault and is injected
into **both** Authelia and the app at deploy time. One exception:
AFFiNE's paste into its admin UI is one-time, env-blind by the app's
design ([see bootstrap](/docs/how-to/bootstrap-apps/)).

### Applications

| Key | Seed | Purpose |
| --- | ---- | ------- |
| `IMMICH_DB_PASSWORD` | random | Immich → Postgres |
| `IMMICH_JWT_SECRET` | random | Immich tokens |
| `AFFINE_DB_PASSWORD` | random | AFFiNE → Postgres |
| `FIREFLY_DB_PASSWORD` | random | Firefly III → Postgres |
| `FIREFLY_APP_KEY` | random | The personal access key Firefly's setup wizard asks for |
| `FIREFLY_CRON_TOKEN` | random | Firefly cron auth |
| `KITCHENOWL_DB_PASSWORD` | random | KitchenOwl database |
| `KITCHENOWL_JWT_SECRET` | random | KitchenOwl tokens |
| `VAULTWARDEN_DB_PASSWORD` | random | Passwords → Postgres |

### Mail and DNS

| Key | Seed | Purpose |
| --- | ---- | ------- |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_FROM` / `SMTP_INSECURE` | from config | The relay (host, port, sender) |
| `SMTP_PASSWORD` | **yours** | Relay password for `SMTP_USER`; only with a real relay (Mailpit environments need none) |
| `DESEC_TOKEN` | **yours** | deSEC API token with DNS update scope: mint at my.desec.io → Account → API tokens ([set up deSEC](/docs/how-to/set-up-desec/)). Only with DNS-01 (`tls: desec`). |

### Observability

| Key | Seed | Purpose |
| --- | ---- | ------- |
| `GRAFANA_ADMIN_USER` | default `admin` | Grafana login |
| `GRAFANA_ADMIN_PASSWORD` | random | Grafana login ([observability guide](/docs/how-to/set-up-observability/)) |

## The three human-minted keys, in one place

Everything else is generated. You must supply:

1. `DESEC_TOKEN`: homelab path only. Shown **once** when created.
2. `SMTP_PASSWORD`: only with a real relay ([prepare SMTP](/docs/how-to/prepare-smtp/)).
3. `B2_ACCOUNT_ID` + `B2_ACCOUNT_KEY`: only with a `b2:` repository ([prepare B2](/docs/how-to/prepare-backblaze-b2/)).

Fill them with `domus secrets edit -e <env>`, then close the loop with
`domus secrets check -e <env>` until every row is set. Protected
environments pass a plaintext-exposure confirmation first
([confirmations and automation flags](/docs/reference/cli/#confirmations-and-automation-flags)).
