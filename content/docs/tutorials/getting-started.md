---
title: "Getting Started"
date: 2026-10-19
draft: false
weight: 10
summary: "Install the Domus CLI and run your first stack."
tags: ["setup", "cli", "tutorial"]
aliases: ["/docs/getting-started/"]
showTableOfContents: true
showBreadcrumbs: true
---

This tutorial takes you from an empty folder to a running, authenticated
family cloud on one machine. The `dev` environment is a complete stack
with self-signed TLS and Mailpit, and it behaves like production
([see HTTPS docs](/docs/explanation/why-https-everywhere/)). Most of the
setup is automated: `domus onboard` drives it, and you answer the wizard
and confirm the rest.

## What you need

- A Linux or macOS machine with more than 2 GB of free memory.
- `git`, plus Go 1.27+ if you prefer building the CLI from source.

## 1. Install the CLI

Operational commands run through `domus`. Install a release binary from
[GitHub Releases](https://github.com/DazEdword/domus/releases), or build
from source:

```bash
go install github.com/dazedword/domus/cmd/domus@latest
```

The CLI finds your project by searching upward from the current
directory for `project.yaml`, its manifest and source of truth. This
folder doesn't have one yet, so the next step creates it.

## 2. Create the project

Make an empty directory and run the project wizard:

```bash
mkdir -p ~/domus-demo && cd ~/domus-demo
domus init
```

The wizard covers the hosting model, domain, service hostnames,
outbound mail, family accounts, backups, and the remote server, and it
writes nothing until you accept the review screen (the full walkthrough
of the screens is in
[Start a project](/docs/how-to/start-a-project/)). For this tutorial:

- Pick any hosting model. It only decides which hosting environment is
  created next to `dev`; [choose properly later](/docs/how-to/choose-hosting/).
- Leave the backups repository empty when asked. Dev doesn't back up.
- Real answers for mail, the remote server, and the family roster can
  wait. You'll re-run the wizard on the way to production, and it
  pre-fills from the current values.

Dev itself is configured automatically in every project: local TLS,
Mailpit, and seeded test users.

## 3. Run the onboarding journey

```bash
domus onboard -e dev
```

`domus onboard` reads what already exists on disk and derives one
checklist row per stage. For dev it completes every automated stage:
`env generate`, then `deploy setup`, the secrets audit, `deploy up`, and
the automatable bootstrap steps, each behind a single confirmation. The
ordering is the walk's problem, not yours; the
[ordering dependencies](/docs/explanation/onboarding-journey/#the-ordering-dependencies)
are enforced by the tool instead of memorized by you. If you prefer to
drive, every stage keeps its own verb (`env generate --all`,
`domus deploy setup -e dev`, `domus secrets check -e dev`,
`domus deploy up -e dev`), and `domus status` shows the same checklist
at any time without changing anything.

A few dev-specific notes while you confirm:

- The secrets stage should close without edits: dev needs no
  human-minted secrets.
- `dev` uses Mailpit as its relay, so
  the checklist reports it done with nothing to configure. The relay
  requirement lands when you create a hosting environment
  ([prepare SMTP](/docs/how-to/prepare-smtp/)).
- `env generate` writes a `mise.toml` into the project. If `sops` or
  `age` aren't on this machine yet, the control-tools row says so, and
  `domus control install` realizes the pinned versions through mise
  ([the toolchain](/docs/explanation/mise-toolchain/)).
- The first image pull takes a few minutes. Watch with
  `domus deploy health -e dev` or `domus deploy logs -e dev`.

> {{< icon "triangle-exclamation" >}} The keys stage prints a backup
> warning, and you should act on it even here: key loss has no recovery
> path. [Back up your keys](/docs/how-to/back-up-your-keys/) is a
> production habit, and dev is a zero-stakes place to practice it.
> Dev's test data is disposable; the habit is the point.

## 4. Configure hostnames locally (once)

Two pieces of human setup, five minutes total, that turn running
containers into reachable services:

**Resolve `*.dev.home`**: if your router or local DNS doesn't already answer for it, add a hosts entry on this machine:

```bash
echo "127.0.0.1   auth.dev.home calendar.dev.home contacts.dev.home photos.dev.home drive.dev.home wiki.dev.home accounting.dev.home shopping.dev.home passwords.dev.home" | sudo tee -a /etc/hosts
```

**Trust Caddy's internal CA**: dev serves real HTTPS with a self-signed root, so trust `pki/authorities/local/root.crt` from `caddy_data` once per OS ([how and why](/docs/explanation/why-https-everywhere/#trusting-caddys-internal-ca)). Without it, every browser warns and Authelia's session cookies won't settle.

## 5. First startup, then log in

The walk's final stage runs the bootstrap; if you skipped it, run it
now:

```bash
domus deploy bootstrap -e dev
```

It seeds the directory (the wizard's dev test users become real accounts), gives Immich its first admin, and lists the guidance rows that still need a human. Then sign in at `https://auth.dev.home` with a dev account and look around:

| Service | URL |
| ------- | --- |
| Auth Portal (SSO + 2FA) | `https://auth.dev.home` |
| Calendar / Contacts | `https://calendar.dev.home` / `https://contacts.dev.home` |
| Photos | `https://photos.dev.home` |
| Drive | `https://drive.dev.home` |
| Wiki | `https://wiki.dev.home` |
| Accounting | `https://accounting.dev.home` |
| Shopping | `https://shopping.dev.home` |
| Passwords | `https://passwords.dev.home` |
| Mail catcher (dev only) | `http://localhost:8025` (Mailpit); everything "sent" lands here |

One login at the portal reaches all of them, which is the whole point
of the setup ([how a request gets to your data](/docs/explanation/architecture/#request-lifecycle)).
You now have the same TLS and SSO shape production will have, running on
your laptop.

## Next steps

- Continue to your guided production deployment (`prod` or `homelab`) via `domus onboard`, or [do it manually](/docs/tutorials/first-production-deploy/) if so you prefer.
- [The onboarding journey](/docs/explanation/onboarding-journey/): what
  the walk automates, what stays human, and why.
- [Architecture](/docs/explanation/architecture/) for the moving parts,
  and the [CLI reference](/docs/reference/cli/) as a cheat sheet while
  you work.

> {{< icon "circle-info" >}} `prod` and `homelab` are protected
> environments: disruptive commands print the target and ask before
> acting, and `deploy destroy` makes you type the word everywhere,
> including dev, because the volumes go with it.
> [Full confirmation semantics](/docs/reference/cli/#confirmations-and-automation-flags).
