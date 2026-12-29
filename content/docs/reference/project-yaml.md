---
title: "project.yaml"
date: 2026-11-24
draft: false
weight: 20
summary: "Every key of the source of truth, what it controls, and how it flows into generated files."
tags: ["config", "reference"]
showTableOfContents: true
showBreadcrumbs: true
---

`project.yaml` is the **source of truth** for a Domus project. Every environment-specific deployed value is generated from it. The file also **marks a directory as a Domus project**: the CLI searches upward from wherever you run it to find the nearest one (override with `--dir`,
`DOMUS_DIR`, or `project_dir` in the user config).

It contains two top-level blocks: `shared` holds values identical across environments; `environments` holds per-environment overrides.

## `shared`

| Key | Purpose |
| --- | ------- |
| `branding.project_name` | User-facing project name |
| `branding.project_slug` | Machine slug: names `/opt/<slug>`, the compose project, every volume, and the `<slug>-edge` network |
| `subdomains` | Hostname label per service: `auth`, `calendar`, `contacts`, `drive`, `photos`, `wiki`, `accounting`, `shopping`, `passwords` |
| `services` | Optional per-service toggles, sparse by design: only deviations get a key (`shopping: false` drops that service; absent means the shipped default, currently all-on). `passwords: false` drops the Vaultwarden vault |
| `images` | Pinned image tags for every component (Caddy, both plain and the `-desec` variant, Authelia, Radicale, Immich server + ML, Postgres with VectorChord, Valkey, Seafile + MariaDB, AFFiNE, LLDAP, Firefly III, KitchenOwl web + backend, Vaultwarden, restic, alpine, Mailpit) |
| `timezone` | `TZ=` on infrastructure containers (logs only). Keep `Etc/UTC`; databases take no TZ at all |
| `app_timezone` | `TZ=` on user-facing apps and their schedulers, plus Seafile's `TIME_ZONE`: your wall clock |
| `postgres` | Port, superuser, database name |
| `authelia` | Internal URL, portal theme |
| `redis` | Valkey host/port and cache provider |
| `seafile` | Protocol, MySQL port, the three database names, service URL, stdout logging |
| `backup` | Retention: `keep_daily` (7), `keep_weekly` (4), `keep_monthly` (6) |

Image pins also live in the CLI's built-in defaults
(`onboard.DefaultBase`); a pinned image moved here without its twin fails
the drift test. A missing `images` entry is not an error: generation falls
back to the built-in pin, and `domus upgrade` fills the block in.

## `environments.<name>`

### Identity and network

| Key | Purpose |
| --- | ------- |
| `domain` | Everything becomes `<subdomain>.<domain>` (`dev.home` for dev, your real domain elsewhere) |
| `tls` | `internal` (self-signed), `acme` (Let's Encrypt HTTP-01), or `desec` (DNS-01 via the deSEC API) |
| `acme_email` | **ACME registration email: use a real one; Let's Encrypt expiry notices go there** |
| `realm` | The name shown on Authelia login pages |
| `admin_email` | Directory / notification admin |
| `access_note` | Free-text reminder rendered into the deployment notes (e.g. which DNS must resolve) |

### Remote host (deploy targets)

| Key | Purpose |
| --- | ------- |
| `remote_host` / `remote_user` / `remote_port` / `remote_dir` | SSH-deploy coordinates; presence of `remote_host` switches transport to control-node mode |
| `provision.host_alias` / `provision.group_alias` | How the generated Ansible inventory names this box |

`remote_port` must match `~/.ssh/config` and must be updated after the
VPS playbook moves SSH (see [Provision the host](/docs/how-to/provision-a-host/)).

### Mail

`smtp.host/port/user/from/insecure` (dev defaults to the built-in
Mailpit), plus `authelia.notifier.*` (SMTP address, sender,
`password: '{{ env "SMTP_PASSWORD" }}'`) and per-app mail keys
(`firefly.mail_from`, `affine.smtp_*`). A real relay is **required** for
hosting environments: the onboarding **mail** stage stays open until the
block exists, `SMTP_PASSWORD` is set, and the handshake verifies
([prepare SMTP](/docs/how-to/prepare-smtp/#confirm-it-works-without-sending-an-email)).

### Accounts

`lldap.groups` (typically `[admin, family]`) and `lldap.users`, the
declarative roster: `id`, `email`, `display_name`, `groups`, optional
initial `password`. On every `env generate` these render into
`deploy/configs/lldap/bootstrap/<env>/` JSON; the directory is then
seeded by the `lldap-admin` bootstrap step. Growing the roster later is
[Invite your family](/docs/how-to/invite-your-family/).

### Authentication posture

| Key | Meaning |
| --- | ------- |
| `authelia.app_policy` | `one_factor` or `two_factor` |
| `authelia.password_policy` | `min_length`, uppercase/lowercase/special requirements |
| `authelia.totp_algorithm` | `sha1` (dev) or `sha256` |
| `authelia.drive_api_bypass` | Seafile API paths bypassing the portal |
| `authelia.family_subject_groups` | Groups granted family access (prod) |

### Backups

`restic.enabled` and `restic.repository` (e.g. `b2:example-domus-backups`;
a `b2:` URL makes the B2 credential keys required), plus
`backup.daily_schedule` / `backup.weekly_schedule` (cron, in
`app_timezone`) and `backup.local_copy` (homelab: mirror each snapshot to
the mounted disk).

### Services and limits

`log_level`, `caddy_admin_enabled`, `debug_features`, `immich_workers`,
`immich_machine_learning`, `seafile_http_port`, `seafile_debug`, and the
`compose` block: per-container `resources` (memory/CPU limits, sized by
your expected user-count tier: `small`/`medium`/`large`),
`caddy_desec` (the DNS-01 Caddy variant, also the switch that makes
`DESEC_TOKEN` required), `mailpit`, `avatars`, `local_backup` +
`local_backup_mount`, Postgres `shared_buffers`, `valkey_memory`,
`immich_node_options`, `seafile_smtp_override` and friends, `postgres_user`,
`lldap_url`.

### `external_services`

Apps you run yourself, outside this compose project (own repo, own
compose), attached to the shared `<slug>-edge` network:

```yaml
external_services:
  my-app:
    subdomain: app          # becomes app.<domain>
    upstream: my-app:8080   # resolvable over the edge network
    description: My self-managed app (own repo, own compose)
```

Your external services are NOT covered by Authelia or LLDAP, and as such you are in charge of securing and managing them.

## The generation workflow

Everything environment-specific under `deploy/` is **generated** from
`project.yaml` by the embedded templates:

- `.env` files per environment; compose files + per-environment overrides
- The Caddyfile (HTTP-01, DNS-01, and internal-TLS variants)
- Authelia, AFFiNE, and Immich configs; restic crontabs; LLDAP bootstrap JSON
- Ansible trees + inventories under `deploy/provision/<target>/`

Generated files carry a `GENERATED — do not edit` header, and the payload sync treats hand-edits as conflicts. The loop for changing anything deployed:

```bash
$EDITOR project.yaml
domus env generate --all      # re-render deploy/
git diff && git commit        # review, then record
```

```bash
domus env generate --check --all   # render in memory, fail on drift
```

Local edits to managed files are kept unless you ask
otherwise: `--force` overwrites them, `--adopt` records them as the new baseline. Secrets never enter templates; they stay in SOPS and are referenced as `${VAR}` / `__PLACEHOLDER__` at render time
([Secrets vocabulary](/docs/reference/secrets/)).

## Mapping project wizard answers to keys

`domus init` collects every value above interactively. The correspondence
(each screen of the wizard):

| Wizard screen | Keys it writes |
| ------------- | -------------- |
| Your project | `shared.branding.project_name`, `shared.branding.project_slug` (slug generated from the name, editable) |
| Hosting model ("Where will this family cloud live?") | which hosting environment exists besides `dev`; one home per project |
| Identity and network | `domain`, `realm`, `admin_email`, `acme_email`, `app_timezone` |
| Service hostnames | `shared.subdomains` (standard set or custom per service) |
| Outbound mail | the `smtp` block — **required**; deferral keeps the mail stage open |
| Family accounts | `lldap.users` / `lldap.groups` per member (login id, display name, email, admin?) |
| Backups | `restic.repository` (empty disables) and the schedules |
| Remote server | `remote_host` / `remote_user` / `remote_port` / `remote_dir` |
| Review | **nothing is written until you accept this screen** |

Re-running `domus init` is safe and idempotent: it pre-fills from the matching environment's current values (a different hosting choice pre-fills from that environment instead) and validates each answer on the spot.
