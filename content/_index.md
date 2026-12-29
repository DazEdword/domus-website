---
title: "Your family data, on your own terms."
description: "Your family data, on your own terms."
heroCaption: "Domus Cloud"
heroLead: "Domus Cloud gives you private infrastructure for your own cloud. Self-host your photos, files, calendar, wiki and more, securely and privately. Free and open source, forever."
heroButtons:
  - label: "Get started"
    url: "/docs/tutorials/getting-started/"
  - label: "Read the docs"
    url: "/docs/"
    style: "outline"
  - label: "Star on GitHub"
    url: "https://github.com/DazEdword/domus"
    style: "outline"
    github: "DazEdword/domus"
---

> [!note] Pre-release
> Domus Cloud is soft launching!
> We're still working on the first major release. Things may change quickly, stay tuned.
> Feel free to raise any issues or feature requests [on GitHub](https://github.com/DazEdword/domus/issues).

## One platform. Your services, your hardware, your rules

{{< feature-grid columns="4" >}}
{{< feature icon="image" title="Photos" >}}
Photo and video management with on-device search,
faces, and places. Powered by Immich.
{{< /feature >}}
{{< feature icon="file-lines" title="Files & Drive" >}}
Dropbox-style sync with libraries for the whole family, version history,
and share links. Powered by Seafile.
{{< /feature >}}
{{< feature icon="bell" title="Calendar & Contacts" >}}
CalDAV and CardDAV for iPhone, Android, Mac, Thunderbird, & more. Powered by Radicale.
{{< /feature >}}
{{< feature icon="pencil" title="Wiki & Notes" >}}
Docs, whiteboards, notes that the whole family can edit together.
Powered by AFFiNE.
{{< /feature >}}
{{< feature icon="scale-balanced" title="Finances" >}}
Income, expenses, budgets, and recurring rules for the household.
Powered by Firefly III.
{{< /feature >}}
{{< feature icon="list" title="Groceries & Recipes" >}}
Shopping list, pantry view, and recipes everyone can manage. Powered by KitchenOwl.
{{< /feature >}}
{{< feature icon="key" title="Passwords" >}}
A Bitwarden-compatible family vault. SSO sign-in only; the master password stays yours.
Powered by Vaultwarden.
{{< /feature >}}
{{< feature icon="lock" title="One Login" >}}
Single sign-on with TOTP two-factor across every service, backed by a
central user directory. Powered by Authelia + LLDAP.
{{< /feature >}}
{{< feature icon="shield" title="Encrypted Backups" >}}
Daily, restic-encrypted snapshots of every volume to Backblaze B2, with
point-in-time restore built in.
{{< /feature >}}
{{< feature icon="pgpkey" title="Private by Design" >}}
No ads, no telemetry, no scanning, no vendor lock-in. Free and open source (GPLv3).
{{< /feature >}}
{{< feature icon="cloud" title="Self-Hosted" url="/docs/how-to/choose-hosting/" label="Compare hosting models" >}}
Deploy to a home server behind your NAT with DNS-01 certificates and WireGuard, or to a VPS.
{{< /feature >}}
{{< /feature-grid >}}

## How it works

A Domus deployment is a single, fully-declarative stack: one server runs a
Docker Compose stack. Caddy acts as a reverse proxy putting all services
behind an authentication portal. You manage it with `domus`, a simple to use CLI.

1. **Describe your environment once** in a single manifest, the `project.yaml`:
set up your domain, environments, timezone, and other configuration. The CLI guides you with `domus onboard`, and manages updates too.
2. **Deploy with one command**: `domus deploy up` pulls the images, wires up the services, and verifies they're healthy.
3. **Point your devices at it**: access your services from any device: native apps for phones, desktops and laptops.

The full service topology is diagrammed on the
[architecture page](/docs/explanation/architecture/).

## Ready to run your own cloud?

**Assisted onboarding.** Head to the
[Getting Started](/docs/tutorials/getting-started/): install the CLI, and use `domus init` and `domus onboard` to get from empty folder to a working local cloud in a few minutes.

**Prefer to drive?** The
[first-production-deploy tutorial](/docs/tutorials/first-production-deploy/) is the manual version of the onboarding journey.

The rest of the [documentation](/docs/) covers architecture, security,
backups, and operations.
