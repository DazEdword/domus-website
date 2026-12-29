---
title: "About"
date: 2026-10-19
draft: false
summary: "Learn about the Domus Cloud project."
---

{{< figure src="/images/branding/light-mode-domus-cloud-main-logo.svg" alt="Domus Cloud logo" nozoom="true" figureClass="flex justify-center dark:hidden" class="h-auto w-full" >}}
{{< figure src="/images/branding/dark-mode-domus-cloud-main-logo.svg" alt="Domus Cloud logo" nozoom="true" figureClass="flex justify-center hidden dark:flex" class="h-auto w-full" >}}

Domus Cloud is a platform for self-hosters wanting to use Google-like services
without depending on public cloud providers. It started from a simple
frustration: the most personal data a family has (our photos, calendar,
contacts, accounting...) lives in datacenters managed by hyperscalers, scanned for
advertising value, and subject to policy changes nobody asked about.

Domus is our answer: **a complete, free and open source self-hosted family
cloud** built from mature open-source software, orchestrated within a single
repository, and operated through one command-line tool.

## What it replaces

If you map Domus against the services most families already depend on, it
looks like this:

| You currently use | Domus gives you |
| ----------------- | --------------- |
| Google Photos | Immich |
| Google Drive | Seafile |
| Google Calendar / Contacts | Radicale |
| Google Docs or Notion | AFFiNE |
| Google Sheets or Mint | Firefly III |
| Google Keep | KitchenOwl |
| Google Password Manager / 1Password | Vaultwarden |
| Google SSO | Authelia + LLDAP |

Every service in the stack is a well-maintained open-source project.
And Domus is the layer that makes them work **together**, simply and reliably.

## Principles

- **Own your data.** Storage, processing, and access control happen on
  hardware you control. Nothing is mined for ads.
- **Declarative.** `project.yaml` is the single source
  of truth; every deployed file is generated from it and drift is caught in
  CI.
- **Secure by default.** HTTPS everywhere, TOTP/passkey
  2FA on the portal, encrypted off-site backups, and secrets sealed in SOPS
  files that are safe to keep in git.
- **Resilient.** A cheap VPS or a mini PC under the TV is more than enough.
  Scheduled backups and point-in-time restores are part of the design.
- **No lock-in.** GNU GPL v3, standard protocols (CalDAV, CardDAV, OIDC,
  LDAP), and Docker Compose that you can read. If Domus disappeared
  tomorrow, your data would still be in formats you own.

## Philosophy

The source code and issue tracker live on
[GitHub](https://github.com/DazEdword); contributions, bug reports, and
feedback are welcome there.

Domus Cloud is provided as-is for personal and family use, under the GNU
GPL v3. Self-hosting means *you* are the operations team. Keep your backups
tested, your keys stored out-of-band, and your software patched!
