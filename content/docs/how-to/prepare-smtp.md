---
title: "Prepare SMTP credentials"
date: 2026-12-14
draft: false
weight: 40
summary: "The relay that sends password resets and alerts is a required part of every hosting environment: provider endpoints, app-password quirks, and the SPF/DKIM that decide whether it arrives."
tags: ["smtp", "mail", "deliverability"]
showTableOfContents: true
showBreadcrumbs: true
---

Outbound mail is required: it sends password resets, family invites,
and alerts. Without a working relay, onboarding stalls. The credentials come from outside Domus: pick a
relay, note four values, and prove the handshake.

The wizard's **Outbound mail** screen is required and defaults to
configuring it. You may defer (like backups, nobody is blocked
mid-setup), but every environment then keeps an open **mail** stage in
`domus status` and `domus onboard`, and while that stage is open the only
way to reset a password is the manual
[break-glass route](/docs/how-to/reset-a-password-break-glass/).

(The `dev` profile is exempt: it ships Mailpit, a local capture box, so
`domus status` reports dev's mail stage green without any relay or
credentials. This page matters when you create your first hosting
environment.)

## Provider quick start

Any relay that speaks authenticated SMTP works. Endpoints and docs for
the common picks (check the provider's page; several changed auth rules
recently, and none accept a normal account password):

| Provider | Host | Port | What you need |
| -------- | ---- | ---- | ------------- |
| Fastmail | `smtp.fastmail.com` | `465` (SSL) or `587` (STARTTLS) | An [app password](https://www.fastmail.help/hc/en-us/articles/360058752854-App-passwords) per device; [server names and ports](https://www.fastmail.help/hc/en-us/articles/1500000278342-Server-names-and-ports) |
| Gmail | `smtp.gmail.com` | `587` (STARTTLS) or `465` (SSL) | [App password](https://support.google.com/accounts/answer/185833), which requires 2-Step Verification; [Gmail's SMTP reference](https://developers.google.com/workspace/gmail/imap/imap-smtp). Plain account passwords no longer authenticate |
| Proton | `smtp.protonmail.ch` | `587` (STARTTLS) | An [SMTP token](https://proton.me/support/smtp-submission) from Settings → All settings → IMAP/SMTP (paid plans, custom-domain addresses). Alternatives: [Proton Mail Bridge](https://proton.me/support/protonmail-bridge-install) running on the stack's host (it exposes a local SMTP), or pick another relay |
| Zoho Mail | `smtp.zoho.com` | `587` (TLS) or `465` (SSL) | [SMTP settings](https://www.zoho.com/mail/help/zoho-smtp.html); an [application-specific password](https://www.zoho.com/mail/help/adminconsole/two-factor-authentication.html) if 2FA is on |
| Mailgun / Postmark / other transactional | per provider | usually `587` | The SMTP credentials their setup wizard issues; one TXT record for SPF and one for DKIM as part of domain verification |
| Self-hosted relay | your box | `25`/`587` | Not recommended for a first setup; see [below](#if-you-use-your-own-server-as-the-relay) |

Record for the wizard: the **host**, the **port**, the **user** (the
address or username the provider's SMTP docs name) and the **from**
address it permits you to send as. The **password** is vault-only and
comes later ([manage secrets](/docs/how-to/manage-secrets/#fill-the-human-minted-keys)).

## App passwords and 2FA quirks

Most consumer mailbox providers block "plain" SMTP login with the
normal account password; the real credential is an **app password**
(or SMTP token, Proton's word for the same idea) minted per service.
Nothing in your relay config is wrong when the regular password is
rejected.

Many of them also hide the feature behind 2FA: until two-step
verification is enrolled, the app-passwords screen simply **does not
exist**, and it is easy to mistake for a disabled feature. Order of
operations:

1. Enable 2-Step Verification on the account first, if the provider
   offers it.
2. Then create an app password, labeled for this stack (often 16
   characters, spaces irrelevant; paste it as one string).
3. That string is your `SMTP_PASSWORD`; `SMTP_USER` is the address, or
   whatever username the provider's SMTP docs name.

## Confirm it works without sending an email

Once the relay is in `project.yaml` and `SMTP_PASSWORD` is in the vault,
Domus verifies the configuration on its own. The **mail** stage in
`domus status` and `domus onboard` completes a full SMTP handshake:
resolve, connect, TLS (STARTTLS or the 465 implicit mode), EHLO
capability check, credential authentication, graceful quit. It never
writes an envelope. The walk offers the check on every hosting
environment; the table it prints names the exact rung that broke:

| Rung | What a failure means | Fix |
| ---- | -------------------- | --- |
| resolve | The hostname answers to nothing | Typo in the SMTP host (`domus init`) |
| connect | Nothing listens on that port, or your network blocks it | Switch `587`/`465`; ISPs often block `25` |
| secure | The relay won't negotiate TLS | Use the provider's submission port, not `25` |
| capabilities | EHLO rejected; the host is an endpoint, not a relay | Re-check the host |
| authenticate | The relay refused the credentials | Rotate the app password at the provider, then `domus secrets edit` |

The limits of a handshake: it proves this configuration talks to this
relay as this user, dialled from the control node. An unusual relay
that allow-lists only the server's IP may refuse the laptop and accept
the stack. Whether a message survives SPF/DKIM and lands in an inbox is
a different fact; that is
[the smtp-proof check](/docs/how-to/sign-off-the-stack/#verify-services),
and it needs one real send.

## Deliverability: SPF, DKIM (and a little DMARC)

A relay that accepts your submission and a mailbox that **accepts your
message** are different facts. Without these DNS records, password
resets from `hello@yourdomain.com` are increasingly likely to land in
spam. The old advice to "check the spam folder" only treats the
symptom:

- **SPF**: publish that the relay may send for your domain. Your
  provider documents the exact `include:` mechanism to add alongside
  any other senders; most transactional providers (Mailgun et al.)
  give you a one-line TXT to paste.
- **DKIM**: the sending service gives you a public key TXT record
  (e.g. from the provider's setup wizard); mail is signed and
  receivers verify it matches.
- **DMARC** (`_dmarc.yourdomain.com TXT`): a `p=none` start is fine.
  You begin receiving reports about what the internet thinks of your
  mail before you commit to rejecting anything.

Verify cheaply: send yourself a message through the portal's
password-reset flow and inspect the received copy's full headers (the
"show original" / "view source" view in any webmail). SPF/DKIM "PASS"
is the goal of
[the smtp-proof step](/docs/how-to/sign-off-the-stack/#verify-services).

## Where the values end up

- Wizard screen **Outbound mail** (required; deferral keeps a mail stage
  open until verified), or later in `project.yaml`'s `smtp:` block;
  both are rendered into every service's mail config. The wizard records
  the relay coordinates only; it does not ask for the password.
- The password never touches `project.yaml`. The wizard's mail screen
  hands it off to the encrypted vault: you fill `SMTP_PASSWORD` with
  `domus secrets edit -e <env>` (the onboarding secrets stage does this
  for you). It is one of the three human-minted vault keys
  ([manage secrets](/docs/how-to/manage-secrets/#fill-the-human-minted-keys)).
- Requiredness is derived, then enforced in two places: with a real
  relay `SMTP_PASSWORD` is a required vault key (`domus secrets check`
  refuses to call the vault complete without it), and the **mail**
  stage on the checklist stays open until the handshake passes. Dev's
  Mailpit short-circuits both.
- While mail is unconfigured, resetting a password means
  [the break-glass procedure](/docs/how-to/reset-a-password-break-glass/):
  tunnel to LLDAP and write the password by hand.

## If you use your own server as the relay

Not recommended for a first setup: residential IP ranges carry spam
history that follows you everywhere. A real provider relaying for your
domain, with SPF/DKIM pointing at them, is the boring working answer.

Next: [Create the B2 bucket](/docs/how-to/prepare-backblaze-b2/).
