---
title: "Recover from a lost age key"
date: 2026-12-01
draft: false
weight: 180
aliases: ["/docs/how-to/recover-a-lost-key/"]
summary: "Cases A, B, and C for a vault that no longer opens, depending on live data."
tags: ["recovery", "age", "lost-key"]
showTableOfContents: true
showBreadcrumbs: true
---

This page is about the **age identity key** (`.sops/<env>/keys.txt`)
that decrypts the secrets vault. Losing it strands the vault: the
running stack is untouched, but nothing new can be deployed and
nothing can be re-sealed. If what is gone instead is the **restic
password** (`RESTIC_PASSWORD`) that decrypts your snapshots, that is
a different problem with different steps:
[Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/).

A vault sealed to a stale key is the usual result of regenerating
`keys.txt`. The tooling reports this state: `domus status`,
`domus onboard`, and the stage checklist report the keys row as
*"sealed to a different age key"*, and `domus deploy setup -e <env>`
repairs what it can. If the identity file on this machine can still
open the vault, the command re-keys it in place
(`sops --rotate --add-age`, non-destructive). When nothing on the
machine can open it, pick a case below.

Which case you're in comes down to one question: does the environment
have live data?

## Case A: the age key backup exists (any environment)

The designed happy path, and the entire reason setup nags "Back up
this key now":

1. Restore `.sops/<env>/keys.txt` from your
   [out-of-band bundle](/docs/how-to/back-up-your-keys/).
2. `domus deploy setup -e <env>`: it re-keys the vault in place.

Values, volumes, and the running stack are untouched.

## Case B: age key lost, environment is scratch (fresh dev/demo)

The data is worth less than the time to rotate, so destroy and rebuild:

```bash
# 1. New age identity (or let `deploy setup` do it); `.sops.yaml`
#    recipient is registered the same way by setup.
mkdir -p .sops/prod
age-keygen -o .sops/prod/keys.txt              # prints the new public key

# 2. Bootstrap a brand-new encrypted vault (fresh random values):
rm deploy/env/secrets.prod.enc.yaml
domus deploy setup -e prod                     # re-seals the vault

# 3. Fill in the non-guessable values you still control at the source:
domus secrets edit -e prod                     # SMTP, B2 pair, ACME/admin emails…

# 4. The old volumes were initialized with the LOST secrets — wipe and rebuild:
domus deploy destroy -e prod                   # typed-word confirmation
domus deploy up -e prod
```

Then re-run [bootstrap](/docs/how-to/bootstrap-apps/) as if it were a
first deploy, because it now is.

## Case C: age key lost, environment has live data (prod/homelab)

> {{< icon "triangle-exclamation" >}} **Never run `deploy destroy` to
> make a fresh vault match.** The database passwords are stored *in the
> volumes* (the init script applies them only when it first creates
> each role), so a new vault silently mismatches the running stack:
> `postgres-init` fails with `password authentication failed`. The fix
> is rotating secrets **at their source**, in place:

1. **Re-seal the vault as in Case B steps 1 and 2** (values are
   placeholders for now), then `domus secrets edit -e prod` and
   *choose* the new value for each secret before applying it below.
2. **Postgres-bound values** (`POSTGRES_PASSWORD`, `AUTHELIA_DB_PASSWORD`,
   `IMMICH_DB_PASSWORD`, `LLDAP_DB_PASSWORD`, `AFFINE_DB_PASSWORD`,
   `FIREFLY_DB_PASSWORD`, `KITCHENOWL_DB_PASSWORD`,
   `VAULTWARDEN_DB_PASSWORD`): local socket auth
   still works without the old password.

   ```bash
   docker exec postgres psql -U postgres \
     -c "ALTER USER postgres WITH PASSWORD '…'"
   # and likewise: ALTER USER authelia|immich|lldap|affine|firefly|kitchenowl|vaultwarden …
   ```

   The vault and the volumes now agree; `domus deploy up -e prod`
   recreates the services onto the new values.
3. **Seafile's MariaDB** (`SEAFILE_DB_ROOT_PASSWORD`): reset via
   `unix_socket` auth (`docker exec seafile-db mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED VIA unix_socket OR PASSWORD '…'"`);
   worst case, a one-off `--skip-grant-tables` restart. No data loss.
4. **Boot-time-only values** (`REDIS_PASSWORD`, JWT/session/storage
   secrets, OIDC client secrets, SMTP/B2/DESEC credentials): the new
   vault value is authoritative the moment containers recreate. Cost
   is churn, not data: users re-login, issued tokens die. Two
   exceptions:
   - `AUTHELIA_JWT_SECRET` forces everyone to re-authenticate.
   - `RESTIC_PASSWORD` costs *data*, not churn: old snapshots stay
     sealed with the old password. If it isn't in your bundle, finish
     here and switch to
     [Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/)
     for the repository steps.
5. Rotate the credentials whose *other* side you also lost with the
   vault (B2 account key, SMTP app password): re-issue them at the
   provider, set them with `domus secrets edit -e prod`, then
   `domus deploy up -e prod`.

Then [re-prove recovery](/docs/how-to/restore-data/#verify-a-backup-without-touching-anything)
within days. The restore test is what proves the recovery worked.

## What each case costs

Case A is five minutes. Case B is an afternoon and some data. Case C
is a day, and its length depends on whether the
[restore proof](/docs/how-to/restore-data/) was part of your routine
before the disaster. The
[back-up-your-keys habit](/docs/how-to/back-up-your-keys/) is what
keeps you in Case A.

A vault loss can strand the snapshots with it, since
`RESTIC_PASSWORD` lived inside. That follow-up has its own page:
[Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/).
