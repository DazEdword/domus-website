---
title: "Connect devices"
date: 2026-10-19
draft: false
weight: 150
summary: "Phones, laptops, calendar clients: every service speaks a standard protocol."
tags: ["clients", "devices", "apps"]
aliases: ["/docs/clients/"]
showTableOfContents: true
showBreadcrumbs: true
---

Every service in Domus Cloud speaks a standard protocol, so the apps
you already use (Apple's own Calendar, Thunderbird, DAVx5, Immich,
Seafile, AFFiNE, KitchenOwl) connect directly. Replace
`yourdomain.com` with your own domain throughout.

> {{< icon "circle-info" >}} All of these connections go through the SSO portal the
> first time: sign in at `https://auth.yourdomain.com`, approve the
> device, and the client keeps its own session. With 2FA enabled,
> calendar and contacts clients use an **app-specific password**.

## Calendar & Contacts (CalDAV / CardDAV)

One pair of addresses works on every platform:

- **Calendar:** `https://calendar.yourdomain.com/`
- **Contacts:** `https://contacts.yourdomain.com/`
- Username: your directory username · Password: your account password
  (or an app password when 2FA is on)

{{< tabs >}}
  {{< tab label="iPhone / iPad / Mac" >}}
    **Calendar** → Settings → Accounts → Add Account → *Other* →
    *Add CalDAV Account*. **Contacts** → *Add CardDAV Account*.

    - Server: `calendar.yourdomain.com` (Contacts: `contacts.yourdomain.com`)
    - Account name: your username; password: your password

    Events and contacts then sync into the native Apple apps, including
    Reminders on iOS.
  {{< /tab >}}
  {{< tab label="Android" >}}
    Install **DAVx5** (the standard CalDAV/CardDAV sync adapter):

    1. Add an account → *Login with URL and username*
    2. Base URL: `https://calendar.yourdomain.com/` (and a second entry for
       `https://contacts.yourdomain.com/`)
    3. Enter your credentials. DAVx5 syncs into Android's built-in
       calendar and contacts apps
  {{< /tab >}}
  {{< tab label="Thunderbird" >}}
    In Thunderbird, add a **CalDAV** calendar with
    `https://calendar.yourdomain.com/` and a **CardDAV** address book with
    `https://contacts.yourdomain.com/`, both under *Manage Calendars* /
    *Address Book → Directory Sources*. No add-ons needed in current
    versions.
  {{< /tab >}}
{{< /tabs >}}

Then prove it the hard way: one calendar, one contact, confirmed on a
second device ([the sign-off proof rows](/docs/how-to/sign-off-the-stack/#verify-services)).

## Photos (Immich mobile apps)

The app that sells self-hosting to the rest of the family:

1. Install **Immich** from the App Store or Play Store
2. Server URL: `https://photos.yourdomain.com`
3. Sign in through the SSO portal
4. Enable **Backup** and grant photo access: camera roll upload starts
   immediately (photos *and* videos)

Shared albums and search (faces, places, things) work exactly like the
big-cloud equivalents because the ML runs on your own server.

## Files (Seafile desktop & mobile)

### Desktop clients

Seafile ships sync clients for Windows, macOS, and Linux:

1. Download the client from [seafile.com](https://www.seafile.com/en/download/)
2. Server: `https://drive.yourdomain.com`
3. Sign in, then pick which libraries to sync and where they live locally

The web UI at `https://drive.yourdomain.com` handles browsing, sharing,
and version history; the client keeps selected libraries mirrored on
disk.

> {{< icon "circle-info" >}} In `dev` (self-signed certificates), the embedded
> browser in the desktop client needs certificate verification relaxed
> (`--ignore-certificate-errors` on the SSO sign-in window): the whole
> story in [Why HTTPS everywhere](/docs/explanation/why-https-everywhere/).
> Production certificates from Let's Encrypt need nothing special.

### Mobile

The Seafile app (iOS/Android) points at the same server URL for
on-the-go access and offline copies of libraries.

## Wiki (AFFiNE desktop & mobile)

After the one-time OIDC setup described in
[sign-off](/docs/how-to/sign-off-the-stack/#applications):

1. Download **AFFiNE Desktop** from [affine.pro/download](https://affine.pro/download)
   (or the mobile app)
2. Open the workspace list → **Add Self-hosted Server**
3. Server URL: `https://wiki.yourdomain.com`
4. Sign in. Your account is provisioned automatically on first login (JIT)

## Groceries (KitchenOwl)

1. Install **KitchenOwl** (F-Droid or the app stores), or open the web
   UI at `https://shopping.yourdomain.com`
2. Sign in through SSO: the first sign-in silently creates the account
3. The family is created once during
   [first startup](/docs/how-to/sign-off-the-stack/#applications); everyone
   else joins from an **invite link or QR code** the family owner
   generates

## Finance (Firefly III)

Firefly III is web-only: open `https://accounting.yourdomain.com`, sign
in through the portal, and run the initial setup wizard (accounts,
budgets, transaction rules). On mobile, use the web UI in a browser
tab, or install it as a home-screen app via PWA on Android.

## Passwords (Vaultwarden)

The vault lives at `https://passwords.yourdomain.com`; SSO is the only
sign-in path, on every device. The first sign-in creates the vault
account, and you set a master password then — it is the vault's only
encryption key, and neither SSO nor an admin can recover a lost one.
Shared logins come from the family organization: the admin creates it
during [first startup](/docs/how-to/sign-off-the-stack/#applications),
members accept by email invite.

## Homelab off-LAN devices

On the homelab path, phones and laptops outside the house need the
WireGuard profile **before** any of the above works; connect first,
then everything resolves as if at home. Profiles and the DNS gotcha:
[prepare the homelab network](/docs/how-to/prepare-homelab-network/#3-wireguard-server-on-the-box-profiles-for-devices).

## Verification & troubleshooting

Confirm each service responds before debugging clients:

```bash
curl -I https://auth.yourdomain.com
curl -I https://photos.yourdomain.com
curl -I https://drive.yourdomain.com
```

Common client-side issues:

| Symptom | Likely cause |
| ------- | ------------ |
| Login loops back to the portal | Client cookies blocked, or system clock skewed (breaks TOTP) |
| "Certificate not trusted" (dev) | Caddy's internal CA not trusted on the device |
| CalDAV 401 despite correct password | 2FA is on: generate an app-specific password |
| Immich backup stalls | Background app permission or battery saver restrictions |
| Everything fails off-LAN (homelab) | WireGuard not connected, or tunnel DNS giving public answers |

More in [Troubleshooting](/docs/how-to/troubleshoot/).
