---
title: "Manage users"
date: 2026-12-11
draft: false
weight: 135
summary: "Password management, resets, and rotation. Service admin, family admins, and other users."
tags: ["users", "lldap", "authelia", "passwords", "seed"]
showTableOfContents: true
showBreadcrumbs: true
---

Accounts live in **LLDAP**, the portal (**Authelia**) authenticates
against it, and the roster lives in `project.yaml`. Three kinds of
account move through that stack, each with its own way of getting a
password. [Invite your family](/docs/how-to/invite-your-family/)
covers the rollout process for family users, whereas this page covers the mechanics and delves into user types.

## Who holds which password

| Account | Who uses it | Where its password comes from | How it changes |
| ------- | ----------- | ----------------------------- | -------------- |
| LLDAP `admin` (built-in) | Machines: Authelia's LDAP bind, the seed login, the LLDAP UI | Random, in the vault as `LLDAP_ADMIN_PASSWORD`. LLDAP creates the account at first boot from that env var, not from the seed. | By design, it doesn't. See [changing the admin password](#changing-the-admin-password). |
| Family admin(s) | You and whoever else has family admin privileges | Seeded without a password in production. The first one arrives via a reset link (requires SMTP config), or an admin writes one in the UI ([break-glass](/docs/how-to/reset-a-password-break-glass/)). | Platform settings. |
| Family | Everyone else | Same as human admins. | Same, plus email self-service once SMTP works. |

## The user roster

Your family admins and members live under `lldap.users` in `project.yaml` (`id`, `email`,
`display_name`, `groups`, optional `password`)

Although the passwords are optional, we recommend not adding them except in the dev environment, and instead rely on the password reset workflow through Authelia.

Once updated, the new user config can be regenerated with:

```bash
domus env generate --all
```

Each env renders into
`deploy/configs/lldap/bootstrap/<env>/user-configs/` and
`group-configs/` JSON ([reference](/docs/reference/project-yaml/#accounts)).
Prod convention: leave `password` out. The wizard strips it on the
way in, the template omits it when empty, and initial access comes
from the reset flow instead of a committed plaintext. Dev keeps a
fixed password so the stack is testable without a password reset or mailbox.

## What the seed does

The bootstrap step contained in onboarding runs the `lldap-admin` step: the upstream
`/app/bootstrap.sh` inside the lldap container, authenticating as the
`admin` account. It will:

- create users and groups that are missing, and update existing
  users' email, display name, and group memberships to match the
  roster;
- leave everything else alone. Nothing is deleted
  (`DO_CLEANUP=false`), so dropping someone from the roster does not
  remove them from the directory ([removing someone](#removing-someone));
- write a password only when present in the JSON manifest.

## Setting the first password

Prod users are bootstrapped without password (LLDAP flags them "needs a password"),
so their first visit is a setup. Pick the path by whether SMTP works
yet:

1. **SMTP is live.** They click *forgot password* at
   `auth.<domain>`, follow the link, and choose their own password.
   Nothing secret needs exchanging. This is also the
   [smtp-proof](/docs/how-to/sign-off-the-stack/#verify-services).
2. **SMTP is not live**, or the person has no email. You write an
   initial password in the LLDAP UI over the tunnel, hand it out out
   of band, and they change it on first login — the full manual
   procedure is
   [reset a password without email (break-glass)](/docs/how-to/reset-a-password-break-glass/).
   Step 2 of the
   [rollout loop](/docs/how-to/invite-your-family/#the-rollout-loop-per-member)
   rides on the same mechanism. **Mail is a required part of the
   stack** ([prepare SMTP](/docs/how-to/prepare-smtp/)); do not settle
   into path 2.

On that first portal visit they also register a passkey or TOTP:
prod enforces 2FA and the 12-character policy
(`authelia.password_policy`). Enroll your own account before anyone
else's
([lock your own account first](/docs/how-to/invite-your-family/#before-anyone-else-lock-your-own-account)).
After 2FA, DAV clients need
[app-specific passwords](/docs/how-to/connect-devices/#calendar--contacts-caldav--carddav),
not the login password.

For the rest of the account's life, password changes happen in the
portal settings and email reset is the fallback
([password resets](/docs/how-to/invite-your-family/#password-resets)).
A broken or lost 2FA device is a
[troubleshooting](/docs/how-to/troubleshoot/#cant-log-in) matter.

## Changing the admin password

The vault value is read once. LLDAP uses `LLDAP_ADMIN_PASSWORD` when
it creates the `admin` account at first boot; after that, the stored
hash wins. Editing the vault value later does not change the account,
it quietly splits the two, and both consumers break together:
Authelia's LDAP bind fails, so the whole portal refuses logins, and
the seed probe can't authenticate, so the `lldap-admin` row goes
*unverifiable, not unseeded*
([bootstrap reference](/docs/how-to/bootstrap-apps/#the-automated-rows)).
That is why the key is absent from the
[rotation table](/docs/how-to/manage-secrets/#rotating-a-secret): in
normal operation you never touch it, in the UI or in the vault.

When you truly must rotate:

```bash
# 1. set the new value in the vault, then add for one recreate:
#    LLDAP_FORCE_LDAP_USER_PASS_RESET=true on the lldap service
domus deploy up -e <env>
# 2. sign in at auth.<domain> to confirm bind and portal
# 3. remove the env override and redeploy
domus deploy bootstrap -e <env> --step lldap-admin   # probe passes again
```

(The reset switch is LLDAP's own documented break-glass — the per-user
form of it is covered in
[reset a password without email](/docs/how-to/reset-a-password-break-glass/).) If the
vault itself is gone, this stops being a user-management task: see
[recover from a lost age key](/docs/how-to/recover-a-lost-age-key/).

## Removing someone

Deactivate (or delete) them in the LLDAP UI over the tunnel. Dropping
them from the roster alone does nothing, because the seed never
cleans up. Sessions expire under the portal's policy, and app
accounts created JIT from SSO stop being able to sign in. Seafile's
internal profile cleanup and the rest are in
[invite your family](/docs/how-to/invite-your-family/#removing-access).

## Where else to look

| Question | Page |
| -------- | ---- |
| The per-person rollout ritual | [Invite your family](/docs/how-to/invite-your-family/) |
| What bootstrap automates | [Finish first startup](/docs/how-to/bootstrap-apps/) |
| Roster and policy keys | [project.yaml reference](/docs/reference/project-yaml/#accounts) |
| The vault itself | [Manage secrets](/docs/how-to/manage-secrets/) |
| Device clients after 2FA | [Connect devices](/docs/how-to/connect-devices/) |
| Login failures | [Troubleshooting](/docs/how-to/troubleshoot/#cant-log-in) |
