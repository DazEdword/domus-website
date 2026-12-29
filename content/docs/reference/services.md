---
title: "Services"
date: 2026-10-19
draft: false
weight: 40
summary: "Every component in the stack: what it does, where it lives, and the operational quirks."
tags: ["services", "apps", "reference"]
aliases: ["/docs/services/"]
showTableOfContents: true
showBreadcrumbs: true
---

Every Domus Cloud deployment ships the same set of services, each chosen
because it is mature, open source, and does one job well. The *why* of
the composition is in [Architecture](/docs/explanation/architecture/);
the first-run ritual for each app is in
[Finish first startup](/docs/how-to/bootstrap-apps/).

## The family apps

| App | Replaces | URL | Protocol / clients |
| --- | -------- | --- | ------------------ |
| **Radicale**: calendar & contacts | Google Calendar & Contacts | `https://calendar.yourdomain.com`, `https://contacts.yourdomain.com` | CalDAV / CardDAV: native Apple, DAVx5 (Android), Thunderbird, GNOME |
| **Immich**: photos | Google Photos | `https://photos.yourdomain.com` | First-class iOS/Android apps with background backup; ML face/place search on your own server (VectorChord index) |
| **Seafile**: files & drive | Google Drive / Dropbox | `https://drive.yourdomain.com` | Per-device sync clients (Win/macOS/Linux + mobile); team + personal libraries, version history, share links |
| **AFFiNE**: wiki & notes | Notion / Google Docs | `https://wiki.yourdomain.com` | Collaborative docs, kanban, whiteboards; desktop + mobile apps |
| **Firefly III**: finances | Mint / spreadsheet budgets | `https://accounting.yourdomain.com` | Web only (PWA-able); multi-account, rules, budgets, reports in your `app_timezone` day boundaries |
| **KitchenOwl**: groceries & recipes | Shared lists in group chat | `https://shopping.yourdomain.com` | Web + mobile apps; one shared family list, pantry, recipes; members join by invite link/QR |
| **Vaultwarden**: passwords | 1Password / Google Password Manager | `https://passwords.yourdomain.com` | Bitwarden-compatible web vault; SSO sign-in only; shared family organization by email invite |

## Identity and access

| Component | Role | Operational notes |
| --------- | ---- | ----------------- |
| **Authelia** | SSO portal (`https://auth.yourdomain.com`), TOTP/passkey 2FA, OIDC provider, forward-auth policy point | Hard-rejects HTTP ([why](/docs/explanation/why-https-everywhere/)). Password policy and `one_factor`/`two_factor` per environment ([profiles](/docs/reference/environments/)). |
| **LLDAP** | The directory of record: users, groups (`admin`, `family`), email password resets | **Never publicly exposed**: no subdomain by design. Admin UI over an SSH tunnel: `ssh -L 17170:localhost:17170 <remote_user>@<remote_host>` → `http://localhost:17170` (this is also the [break-glass reset route](/docs/how-to/reset-a-password-break-glass/) while SMTP is unconfigured). Users are declared in `project.yaml` (`lldap.users`) and seeded by the `lldap-admin` bootstrap step. |

## Edge and support components

| Component | Role | Notes |
| --------- | ---- | ----- |
| **Caddy** | Reverse proxy, TLS termination, one virtual host per subdomain, `forward_auth` | Image is `caddy` normally, `caddy-desec` when `tls: desec` (DNS-01 issuer). Caddy admin API exposed on dev only (`caddy_admin_enabled`). |
| **PostgreSQL + VectorChord** | Shared application database (Authelia, LLDAP, Immich, AFFiNE, Firefly III, Vaultwarden) with vector search for Immich | Runs in UTC; no TZ configured. |
| **Valkey** | Cache and job queue (Immich, Seafile, AFFiNE, Firefly III) | Memory cap via `valkey_memory`. |
| **MariaDB** | Seafile's dedicated database | The one deliberate exception to the single-database rule (Seafile ships no first-party Postgres support). |
| **Restic scheduler** | Daily encrypted snapshots of every volume to `RESTIC_REPOSITORY` | Runs only when `restic.enabled` (off in dev). [Backup strategy](/docs/explanation/backup-strategy/). |
| **Mailpit** (dev only) | Local SMTP catcher: everything sent lands in its UI | Dev's `smtp` block points here, so no credentials are needed to test flows end to end. |
| **OTel stack** | Collector → Prometheus / Loki / Tempo → Grafana | Not started by `deploy up` in any profile: `domus deploy otel up -e <env>`. [Guide](/docs/how-to/set-up-observability/). |
| **`<slug>-edge` network** | Shared Docker network for `external_services` stacks | Created **manually, once per host** by design. [Provision guide](/docs/how-to/provision-a-host/). |

## Authentication integration per app

Services never manage their own accounts:

| App | Mechanism |
| --- | --------- |
| Immich, Seafile, AFFiNE, KitchenOwl | OIDC via Authelia (client secrets injected on both sides automatically) |
| Vaultwarden | OIDC via Authelia, **SSO-only**: the app's own password login is disabled; the first SSO sign-in attaches the directory account to its vault |
| Firefly III | Trusted header: the portal passes the authenticated user's email |
| Radicale | HTTP basic auth (app-specific password when 2FA is enforced) |

## Quirks worth knowing before you hit them

- **Immich:** the first account owns the instance. The `photos-admin`
  bootstrap step signs up the manifest's admin-group user through the
  setup-only API, asking its local password once; afterwards SSO logins
  go through Authelia. Wrong admin? Promote from **Administration → Users →
  Make Admin**. The ML worker is the memory-hungry part; `immich_workers`
  and `immich_machine_learning` in `project.yaml` tune it for small hosts.
- **Seafile:** SSO-created users get an internal username shaped like
  `<uuid>@auth.local` (≥ 11 behavior, expected; the real email is in
  `contact_email`). System admin is at `https://drive.yourdomain.com/sys/`
  and requires a staff user; the bootstrap `seafile-restart` step exists
  because Seafile's first boot overwrites the OAuth settings fragment.
- **AFFiNE:** cannot be preseeded; the first admin is created through
  its web UI, then the OIDC provider is wired once by hand (Admin →
  Settings → OAuth, Client ID `affine`, secret `AFFINE_OIDC_SECRET`).
  After that, directory accounts are created JIT on first SSO login.
- **KitchenOwl:** the first OIDC sign-in silently creates the account;
  you then create the family and invite the rest by link/QR.
- **Vaultwarden:** SSO is the only login path. The master password set
  at first sign-in is the vault's only encryption key — neither SSO nor
  an admin can recover a lost one, so the vault's restic backup is the
  restore path. One admin creates the shared organization (only emails
  in `VAULTWARDEN_ORG_CREATION_USERS` may create orgs); everyone else
  joins by email invite. The server `/admin` panel runs tokenless: the
  gateway's admin-group rule is its only gate, and the container
  publishes no port. Opt out with `services.passwords: false`.
- **Firefly III:** its setup wizard asks for a personal access key;
  that is `FIREFLY_APP_KEY` from the vault.

## Adding your own services

The stack is plain Docker Compose generated from `project.yaml`. Adding
a media server or home automation means extending the
compose template and one virtual host block; the same forward-auth
pattern protects it with SSO for free. Apps you want to keep entirely
separate (own repo, own compose) belong in `external_services` behind
the edge network. [project.yaml reference](/docs/reference/project-yaml/).
