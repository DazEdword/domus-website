---
title: "Reset a password without email (break-glass)"
date: 2026-12-14
draft: false
weight: 136
summary: "The manual last resort when SMTP is not standing: tunnel to LLDAP, write the password by hand, hand it over out-of-band. Configuring the relay is the recommended route."
tags: ["lldap", "password", "recovery", "break-glass", "smtp"]
showTableOfContents: true
showBreadcrumbs: true
---

The supported way family members reset their passwords is the portal's
*forgot password* flow, which sends through your SMTP relay. If you are
here because mail is not configured yet:
[prepare SMTP](/docs/how-to/prepare-smtp/) is a required step of every
hosting environment, and the **mail** stage in `domus status` stays open
until the relay is configured and verified.

What the relay route gives you that this page cannot: members self-serve
forever, no admin round-trip, no password crossing a chat window. Use
this page to survive the gap (an emergency, a locked-out admin, a
member with no working email), not as the everyday procedure.

## Before you start

| Need | Where it comes from |
| ---- | ------------------- |
| SSH access to the stack's host | Your deploy identity ([prepare SSH](/docs/how-to/prepare-ssh/)) |
| The LLDAP admin account | `LLDAP_ADMIN_USERNAME` (default `admin`) and the `LLDAP_ADMIN_PASSWORD` from the vault: `domus secrets edit -e <env>` |
| The member's username | Their LLDAP id (what they type at the portal), not necessarily their display name |

The LLDAP admin is a directory account, separate from portal (SSO)
accounts: even when an admin's own portal password is the one that is
lost, the LLDAP admin can reset it, which is why this works at all
without email.

## Step 1: tunnel to the directory

LLDAP is deliberately never publicly exposed: no subdomain, no proxy
route. SSH port-forward to it on the host:

```bash
ssh -L 17170:localhost:17170 <remote_user>@<remote_host> -N
```

Use the same identity `domus` deploys with (your `~/.ssh/config` block
from [prepare SSH](/docs/how-to/prepare-ssh/) can keep the
`-L` flag permanently). With the tunnel up, open http://localhost:17170
and sign in as the LLDAP admin.

## Step 2: write the new password

In the LLDAP admin UI:

1. Find the user in the list (search by their login id).
2. Open their **settings** (gear) → **Update password**.
3. Type the replacement password. Tick the option to require a
   password update on next login: it is LLDAP's own documented
   mechanism, and it forces the member to set their own secret the
   moment they get in. (The same switch exists at the deployment level as
   `LLDAP_FORCE_LDAP_USER_PASS_RESET`; the per-user form is the
   surgical one. See
   [manage users](/docs/how-to/manage-users/#changing-the-admin-password)
   for the deployment-level variant and its caveats.)
4. Optionally use the UI's "logout all sessions" action for that user to
   evict anything active.

LLDAP stores hashes only; what you typed is what they authenticate with
until they change it. Upstream reference: the
[LLDAP README](https://github.com/lldap/lldap#readme) covers the admin
UI and the `LLDAP_*` configuration it reads.

## Step 3: hand it over, then close the door

- Give the password to the person through a channel you both control
  (in person, a call, an encrypted messenger). Never a broadcast.
- Tell them the first portal sign-in will demand a new password (you
  ticked the box). Enforce the stack's policy: prod passwords are
  12-character minimum, and 2FA enrollment after the reset is part of
  the recovery, not optional
  ([sign-off checklist](/docs/how-to/sign-off-the-stack/#identity)).
- If you used a channel with any chance of exposure, treat the password
  as burned and rotate it again once they are in.

## What this does not fix

- The apps that cache identity. SSO sign-ins are JIT-created in
  each application; the new password flows through Authelia + LLDAP for
  portal logins, but an app session that is already valid survives
  until its own expiry. That is normal; email resets behave the same.
- Seafile's local profile copy. If the locked-out member has
  drive-specific state, [manage users](/docs/how-to/manage-users/#removing-someone)'s
  cleanup notes apply.
- The next forgotten password. Nothing here scales to a household;
  email resets do.

## If the vault itself is gone

Then there is no `LLDAP_ADMIN_PASSWORD` to log in with, and this page no
longer applies: that is a
[lost age key recovery](/docs/how-to/recover-a-lost-age-key/), a much
larger operation.

Back to the supported path: [prepare SMTP](/docs/how-to/prepare-smtp/).
