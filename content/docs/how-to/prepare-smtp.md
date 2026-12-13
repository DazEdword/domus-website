---
title: "Prepare SMTP credentials"
date: 2026-11-24
draft: false
weight: 40
summary: "The relay that sends password resets and alerts, plus the app-password quirks and the SPF/DKIM that decide whether it arrives."
tags: ["smtp", "mail", "deliverability"]
showTableOfContents: true
showBreadcrumbs: true
---

Outbound mail is how password resets happen, how alerts arrive, and how
the Authelia notifier proves itself. The credentials come from outside
Domus: pick a relay, note four values, make sure delivery actually
works. (The `dev` profile ships Mailpit, so you can skip this page
until your first hosting environment.)

## What you need to record

The project wizard's **Outbound mail** screen and the vault eventually want:

| Value | Example |
| ----- | ------- |
| Host | your relay's SMTP endpoint, e.g. `smtp.<provider>.com` |
| Port | `587` (STARTTLS) or `465` (TLS/SSL) |
| User | the account that signs the mail |
| From | often the same; must match the relay's permission |
| Password | usually an **app password**, not the account login (see below) |

Any relay that speaks SMTP works: a transactional provider (Mailgun,
Postmark, et al.), a mailbox provider that issues app passwords, your
ISP, or a self-hosted one. Domus wires it into Authelia, AFFiNE,
Firefly III, and Seafile from these values.

## App passwords and 2FA quirks

Most consumer mailbox providers block "plain" SMTP login with the
normal account password; the real credential is an **app password**
minted per service. Nothing in your relay config is wrong when the
regular password is rejected.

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

## Deliverability: SPF, DKIM (and a little DMARC)

A relay that accepts your submission and a mailbox that **accepts your
message** are different facts. Without these DNS records, password
resets from `hello@yourdomain.com` are increasingly likely to land in
spam. The docs' old advice to "check the spam folder" only treats the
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

- Wizard screen **Outbound mail**, or later in `project.yaml`'s
  `smtp:` block; both are rendered into every service's mail config.
- The password never touches `project.yaml`. It is one of the
  three human-minted vault keys: `SMTP_PASSWORD`
  ([manage secrets](/docs/how-to/manage-secrets/#fill-the-human-minted-keys)).
- Requiredness is derived: with a real relay it's mandatory, with
  dev's Mailpit it's not required at all. `domus secrets check`
  knows which environment you mean.

## If you use your own server as the relay

Not recommended for a first setup: residential IP ranges carry spam
history that follows you everywhere. A real provider relaying for your
domain, with SPF/DKIM pointing at them, is the boring working answer.

Next: [Create the B2 bucket](/docs/how-to/prepare-backblaze-b2/).
