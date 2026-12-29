---
title: "Sign off the stack"
date: 2026-12-12
draft: false
weight: 131
summary: "Post-deployment checklist and administrator handover."
tags: ["bootstrap", "first-startup", "sign-off", "apps"]
showTableOfContents: true
showBreadcrumbs: true
---

Bootstrap automates automated checks as described in
([finish first startup](/docs/how-to/bootstrap-apps/)). Beyond this point, it's your responsibility as the instance administrator to operate it.

`domus deploy bootstrap -e <env> --check` prints the guidance,
covered in detail by this documentation.

## Identity

- **Confirm the SSO portal** (`auth-portal`): sign in at
  `https://auth.<domain>` *after* the seed. **Register a passkey or
  TOTP for at least one account before adding the family**: prod
  enforces 2FA and 12-character passwords.

## Applications

- **Seafile admin** (`drive-admin`): sign in at the drive URL with
  `SEAFILE_ADMIN_EMAIL` / `SEAFILE_ADMIN_PASSWORD` from the vault,
  create the first family library.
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
- **Vault organization** (`passwords`): the first SSO sign-in at the
  passwords URL creates and attaches the vault account. Sign in as the
  admin and create the shared organization — only admin emails may
  create orgs; members then accept an invitation by email (needs the
  mail relay working, see below). Everyone sets their own master
  password, which SSO **cannot** recover: the vault's backup, not a
  password reset, is the restore path.

## Verify services

- **CalDAV/CardDAV round trips** (`calendar-check`, `contacts-check`):
  create one calendar and one contact and **confirm them on a second
  device**.
- **Outbound mail** (`smtp-proof`): the **mail** checklist is verified,
  ([what it proves](/docs/how-to/prepare-smtp/#confirm-it-works-without-sending-an-email));
  this is the remaining end-to-end fact. Trigger a password reset from
  the portal; check inbox **and spam** (on dev it appears in the Mailpit
  UI). SPF/DKIM decide this, not the SMTP handshake
  ([prepare SMTP](/docs/how-to/prepare-smtp/#deliverability-spf-dkim-and-a-little-dmarc)).
- **Backup and local verify** (`restore-proof`): *"a backup that was never restored
  is a hope, not a plan."*
  
  Run yout first backup:
  `domus backup run -e <env>`
  
  After the first snapshot exists:
  `domus restore verify --from <env>` into dev's disposable volumes,
  inspect, `domus restore verify destroy`
  ([restore data](/docs/how-to/restore-data/)).

## Observability

- **Grafana datasources** (`observability-datasources`): start the
  telemetry stack (`domus deploy otel up -e prod`), tunnel to Grafana
  (`ssh -L 3000:localhost:3000 cloud-admin@<host>`), sign in with
  `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`, and confirm the
  Prometheus + Loki datasources return data
  ([full guide](/docs/how-to/set-up-observability/)).

## After sign-off

Once the rows you care about are done, start the rollout phase:
[invite your family](/docs/how-to/invite-your-family/) and
[connect devices](/docs/how-to/connect-devices/).