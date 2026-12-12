---
title: "Sign off the stack (manual kickoff)"
date: 2026-12-12
draft: false
weight: 131
summary: "The post-deployment human checklist: the first-startup rows domus cannot do for you, and the acceptance proofs that turn 'deployed' into 'ours'."
tags: ["bootstrap", "first-startup", "sign-off", "apps"]
showTableOfContents: true
showBreadcrumbs: true
---

Bootstrap automates what a probe can verify: seed the directory, init
the repository, sign up the first admin
([finish first startup](/docs/how-to/bootstrap-apps/)). The rest is the
sign-off: first-startup steps and acceptance proofs that need a person
at a browser or a second device.

Sign-off is deliberately not a checklist row: `domus status` reports
only what a probe can answer, and no probe can prove a person was
satisfied. A permanently open row would read as failure on a healthy
stack, a permanently green one as a lie. So when the machine work
finishes, `domus onboard` closes the journey by handing you this guide:

```
✓ bootstrap homelab   all 4 automatable steps verified on the live stack

Domus has proven everything it can. What remains it can neither do nor
verify — the human half, your sign-off: … The guide walks every step:
https://domuscloud.cc/docs/how-to/sign-off-the-stack/
The same table, any time: domus deploy bootstrap -e homelab --check
```

`domus deploy bootstrap -e <env> --check` prints the full table,
guidance rows and all; every section below is the longer version of its
guidance text.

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

Three checks turn "deployed" into "reliable":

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

## After sign-off

Once the rows you care about are done, start the rollout phase:
[invite your family](/docs/how-to/invite-your-family/) and
[connect devices](/docs/how-to/connect-devices/).
When a step gains a probe in a later release, its row moves from this
page to the automated half and `bootstrap` starts verifying it on every
status pass.
