---
title: "Finish first startup (bootstrap)"
date: 2026-11-24
draft: false
weight: 130
summary: "What `domus deploy bootstrap` automates, and the human first-startup table it hands you afterwards."
tags: ["bootstrap", "first-startup", "apps"]
showTableOfContents: true
showBreadcrumbs: true
---

A *started* stack is not a *usable* one: the directory is empty, the
backup repository doesn't exist, apps need their first admin.
`domus deploy bootstrap` closes that gap with a **registry** of
first-startup steps, each either automated (with a probe that verifies
the effect) or guidance (the human table). It runs **after** `deploy
up` (`setup` is before the stack, `bootstrap` is after), and only from
`deploy bootstrap` or the final stage of onboarding (`domus onboard`);
never as a hidden hook of `deploy up`.

```bash
domus deploy bootstrap -e prod                 # the table; confirms each open automatable step
domus deploy bootstrap -e prod --check         # print the table only (CI-safe — guidance never fails)
domus deploy bootstrap -e prod --step photos-admin   # one step
domus deploy bootstrap -e prod --yes           # run every open automated step (confirmations stay interactive)
```

Everything is **create-if-not-exists** and probes check live stack
state, so re-running converges instead of duplicating.

## The automated rows

| Step | What it does |
| ---- | ------------ |
| `lldap-admin` | Seeds users + groups from the bootstrap JSON (`/app/bootstrap.sh` in the container). Passwords seeded once (prod users are seeded passwordless; the reset flow sets the first password — see [manage users](/docs/how-to/manage-users/)); **must run before the first SSO sign-in**, because the portal checks against an empty directory otherwise. A rotated admin password makes the row *unverifiable*, not unseeded. |
| `seafile-restart` | One restart, only when needed: Seafile's first boot overwrites the OAuth settings fragment; the probe sees it missing and domus restarts. |
| `photos-admin` | Creates the first Immich admin (the manifest's admin-group account) via the setup-only API. Asks that account's local password **once**; never stored. SSO logins go through Authelia afterwards. (Wrong person administered? Promote from Administration → Users → Make Admin.) |
| `backup-init` | `restic init` inside `restic-scheduler` (idempotent). **Must precede any `domus backup run`**: there is no repository until this exists. Proof it worked: `domus backup list -e <env>`. |

(Backup rows appear only when restic is enabled; with no readable
config they show as *unverified* rather than vanishing.)

## Identity

- **Confirm the SSO portal** (`auth-portal`): sign in at
  `https://auth.<domain>` *after* the seed. **Register a passkey or
  TOTP for at least one account before adding the family**: prod
  enforces 2FA and 12-character passwords; you want the enrollment
  story to be "works" before it is "mandatory for seven people".

## Applications

- **Seafile admin** (`drive-admin`): sign in at the drive URL with
  `SEAFILE_ADMIN_EMAIL` / `SEAFILE_ADMIN_PASSWORD` from the vault,
  create the first team library, and **change the admin password
  immediately** (it was generated into a file that git has always
  held in encrypted form; make it yours).
- **AFFiNE workspace** (`wiki-workspace`): create the first admin
  through its web UI (it cannot be preseeded), then wire OIDC once,
  in Admin → Settings → OAuth: Client ID `affine`, secret
  `AFFINE_OIDC_SECRET` from the vault. One-time and env-blind by the
  app's design; after that everyone signs in via SSO and accounts are
  created JIT. Create the shared workspace, confirm the profile import
  worked, then invite.
- **Firefly III** (`accounting-setup`): run its setup at the accounting
  URL; when asked for the app key, it's `FIREFLY_APP_KEY` from the
  vault. Connect the first bank feed or CSV import afterwards.
- **KitchenOwl** (`shopping-family`): the first OIDC sign-in at the
  shopping URL silently creates the account; create the family: the
  rest of the household joins by invite link/QR.

## Proofs

The three that convert "deployed" into "reliable":

- **CalDAV/CardDAV round trips** (`calendar-check`, `contacts-check`):
  create one calendar and one contact and **confirm them on a second
  device**. An app that loads is not a protocol that syncs.
- **Outbound mail** (`smtp-proof`): trigger a password reset from the
  portal; check inbox **and spam** (on dev it appears in the Mailpit
  UI). SPF/DKIM decide this, not the SMTP handshake
  ([prepare SMTP](/docs/how-to/prepare-smtp/#deliverability-spf-dkim-and-a-little-dmarc)).
- **One restore** (`restore-proof`): *"a backup that was never restored
  is a hope, not a plan."* After the first snapshot exists:
  `domus restore verify --from prod` into dev's disposable volumes,
  inspect, `domus restore verify destroy`
  ([restore data](/docs/how-to/restore-data/)).

## Observability

- **Grafana datasources** (`observability-datasources`): start the
  telemetry stack (`domus deploy otel up -e prod`), tunnel to Grafana
  (`ssh -L 3000:localhost:3000 cloud-admin@<host>`), sign in with
  `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`, and confirm the
  Prometheus + Loki datasources return data
  ([full guide](/docs/how-to/set-up-observability/)).

## After the table

Once the rows you care about read `done`, start the rollout phase:
[invite your family](/docs/how-to/invite-your-family/) and
[connect devices](/docs/how-to/connect-devices/).
Onboarding shows this same table as its final stage, and
`domus deploy bootstrap --check` re-derives the whole verdict list
any time you doubt it.
