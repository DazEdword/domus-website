---
title: "Invite your family"
date: 2026-11-24
draft: false
weight: 140
summary: "Rollout in the order that stays secure: your 2FA first, then temporary passwords, then everyone else."
tags: ["users", "lldap", "2fa", "family"]
showTableOfContents: true
showBreadcrumbs: true
---

Accounts live in **LLDAP**, not in any app and not in scattered YAML.
The directory has two groups by default: `admin` (full access) and
`family` (shared services), and the portal checks it for every login.
Rollout is a short human ritual; the order is what keeps the system
secure while it's still one person's project.

## Before anyone else: lock your own account

1. Finish the `lldap-admin` seed and sign in at `auth.<domain>`;
   see [the portal row](/docs/how-to/sign-off-the-stack/#identity).
2. **Register a passkey or TOTP for at least one account before adding
   the family.** On prod this stops being optional for everyone (2FA
   enforced, 12-char passwords), and the last thing you want is your
   first 2FA enrollment being a panic at 23:00 with your spouse waiting
   on the sofa.

## The rollout loop (per member)

{{< steps >}}
{{< step title="Add the account" number="1" >}}
Prefer the declarative roster: add the person under `lldap.users` in
`project.yaml` (`id`, `email`, `display_name`, `groups`, and an initial
`password` if you're seeding one). Then regenerate, deploy, and seed:

```bash
domus env generate --all
domus deploy up -e <env>
domus deploy bootstrap -e <env> --step lldap-admin
```

The seed is additive: creates what's missing, never touches existing
users' passwords. (For one-off interactive work, the LLDAP UI over an
SSH tunnel: `ssh -L 17170:localhost:17170 <remote_user>@<remote_host>`
→ `http://localhost:17170`, admin password via
`domus secrets decrypt … | grep LLDAP_ADMIN_PASSWORD`.)
{{< /step >}}
{{< step title="Share the temporary password out of band" number="2" >}}
Not email, not chat through the stack you're setting up. Use a messenger
with its own secrecy, or a sticky note. They'll change it on first
login.
{{< /step >}}
{{< step title="They log in, change the password, register 2FA" number="3" >}}
One portal visit does all three; walk them through the passkey/TOTP
enrollment. With 2FA enforced, DAV clients will later need
[app-specific passwords](/docs/how-to/connect-devices/#calendar--contacts-caldav--carddav).
{{< /step >}}
{{< step title="Connect their devices" number="4" >}}
Immich, Seafile, KitchenOwl invites, vault organization invite,
calendar accounts. See [connect devices](/docs/how-to/connect-devices/).
{{< /step >}}
{{< /steps >}}

## Password resets

Mail is a required step, so the intended state is: **SMTP is live** and
members reset their own passwords by email from the portal. Until you
get there (a deferred relay, or someone with no working email), the
manual admin reset (tunnel to LLDAP, write the password) is documented
end to end in
[reset a password without email (break-glass)](/docs/how-to/reset-a-password-break-glass/).
The full password model, including the service `admin` account, is in
[manage users](/docs/how-to/manage-users/). Once mail works, triggering
one real reset per member during rollout is also the proof that outbound
mail arrives end to end
([smtp-proof](/docs/how-to/sign-off-the-stack/#verify-services)) —
distinct from the automatic handshake check that already proved the
configuration
([prepare SMTP](/docs/how-to/prepare-smtp/#confirm-it-works-without-sending-an-email)).

## Removing access

Remove/deactivate in LLDAP (UI, or drop from `lldap.users` and let the
seed's create-if-not-exists leave it; deactivation is the honest
answer for real people). Their sessions die at the portal's policy; app
accounts created JIT from SSO stop being able to sign in. Seafile's
internal profile cleanup is [troubleshooting's admin
note](/docs/how-to/troubleshoot/#seafile-admin).

## What the directory never is

Not public. LLDAP has **no subdomain by design**: there is no
`ldap.<domain>` on the internet, and admin access is SSH-tunnel only.
If a family member asks why they can't "log into the user site",
that's the answer: the only site is `auth.<domain>`.

Continue to [connect devices](/docs/how-to/connect-devices/) for the
per-platform walkthroughs.
