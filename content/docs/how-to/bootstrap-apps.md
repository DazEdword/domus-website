---
title: "Finish first startup (bootstrap)"
date: 2026-11-24
draft: false
weight: 130
summary: "What `domus deploy bootstrap` automates and how the checklist verifies it."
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
`deploy bootstrap` or the final stages of onboarding (`domus onboard`);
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
| `photos-admin` | Creates the first Immich admin (the manifest's admin-group account) via the setup-only API. It asks for a temporary password and creates the account, only once as the API confirms signup is open: never while immich is cold, never when an admin already exists. Never stored. SSO logins go through Authelia afterwards. (Wrong person administered? Promote from Administration → Users → Make Admin.) |
| `backup-init` | `restic init` inside `restic-scheduler` (idempotent). **Must precede any `domus backup run`**: there is no repository until this exists. Proof it worked: `domus backup list -e <env>`. |
| `vaultwarden-sso` | Verifies the vault can reach its SSO authority: probes the OIDC discovery document from *inside* the vault container (Vaultwarden logs nobody in until that fetch works, over TLS). Under `tls: internal` the dev overlay imports the Caddy root into the vault's trust store at container start, so the step restarts the service and re-runs the import once Caddy has minted the root. |

(Backup rows appear only when restic is enabled; with no readable
config they show as *unverified* rather than vanishing.)

## What the probes never do

Status probes check live state, they never change it. The Seafile row is
called `seafile-restart` because the *remedy* is a restart, but the
probe is a read-only `grep` for the OAuth fragment inside the running
container; the restart happens only in a `deploy bootstrap` run you
confirm. Nothing in `domus status` restarts, re-seeds, or signs anyone
up.

## What the checklist says

The **bootstrap** row in `domus status` judges only the automatable
steps above, each verified against the live stack: `done` when they all
answer complete, `missing` listing the open ones, `unverified` when a
probe cannot answer (rotated admin password, unreachable host). Human
work is not counted, so a fully set-up environment reads green. The
guidance rows are not a status row either: when the walk finishes,
`domus onboard` points to [the sign-off guide](/docs/how-to/sign-off-the-stack/),
and `domus deploy bootstrap -e <env> --check` prints them on demand.

## After this

The instance administrator next steps live in
[Sign off the stack](/docs/how-to/sign-off-the-stack/).
