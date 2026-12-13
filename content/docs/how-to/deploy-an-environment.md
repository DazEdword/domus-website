---
title: "Deploy an environment"
date: 2026-11-24
draft: false
weight: 120
summary: "The proofs that must exist before the first deploy, the deploy itself, and the update loop forever after."
tags: ["deploy", "dns", "provisioning"]
aliases: ["/docs/deployment/"]
showTableOfContents: true
showBreadcrumbs: true
---

`domus deploy up` renders, syncs, and starts the stack, but only
what you've *proven beforehand* decides whether it comes up with
certificates and reachable services. This guide is the loop you run
forever: proofs → deploy → verify → (edit → regenerate → redeploy).

## Before the first deploy

These steps are manual, and certificate issuance and reachability
depend on every one of them. Order matters; the
[journey map](/docs/explanation/onboarding-journey/#the-ordering-dependencies)
explains why.

**prod (VPS):**

- [x] DNS: `A`/`AAAA` for the apex **and every service subdomain**
  point at the server IP. Verify with `dig`/`for`-loop as in
  [prepare a domain](/docs/how-to/prepare-a-domain/#verify-before-you-deploy)
- [x] Provider firewall + host: ports **80/443** reachable (HTTP-01
  must complete from outside)
- [x] SSH works as `cloud-admin` on the configured port — you have
  logged in **once manually** so the host key is trusted, and
  `~/.ssh/config` and `remote_port` both updated after provisioning
- [x] Vault complete: `domus secrets check -e prod` all rows set
- [x] *(if external services)* `<slug>-edge` network created on the host

**homelab:**

- [x] deSEC delegation live: the Delegation column or
  `dig NS yourdomain.com` shows `ns1.desec.io` ([set up deSEC](/docs/how-to/set-up-desec/))
- [x] `DESEC_TOKEN` in the vault and `tls: desec` in `project.yaml`
- [x] LAN DNS answers `*.<domain>` with the box's private IP; WireGuard
  profiles work off-LAN ([network prep](/docs/how-to/prepare-homelab-network/))
- [x] Vault complete: `domus secrets check -e homelab`

**both:** run the derived checklist and close any open row before you
dial the stack:

```bash
domus onboard          # or: domus status
```

**Strongly recommended first:** run `dev` before either.
[the tutorial](/docs/tutorials/getting-started/) exists so the hosting
environment's first boot isn't also your first SSO/TLS experience. On
dev you'll trust Caddy's `tls internal` root CA and add the
`.dev.home` entries
([why there's no HTTP path](/docs/explanation/why-https-everywhere/)).

## Transport

Chosen from `remote_host` in `project.yaml`:

| Mode | When | What happens |
| ---- | ---- | ------------ |
| **Control node** (typical for prod/homelab) | `remote_host` set | rsync the rendered tree + decrypt secrets **locally**, inject over SSH. The server never holds the age key |
| **Same-machine** | `remote_host` unset, e.g. a box deploying itself | deploy with `--local`; the age key must have been provisioned out-of-band (`SOPS_AGE_KEY_FILE=/etc/domus/prod.keys.txt`, `chmod 600`) |
| **Local (dev)** | unset | `.sops/dev/keys.txt` in the working tree |

If the encrypted vault exists but no usable key is found, the CLI
**fails loudly** rather than deploying with empty secrets.

## The deploy

```bash
domus deploy up -e prod
```

On protected environments (`prod`/`homelab`) it confirms first; onboarding's
`--yes` never skips that confirmation, though scripted
`--force` skips it deliberately. First image pull takes a few minutes.

Verify. Don't eyeball, script it:

```bash
domus deploy health -e prod          # non-zero exit if anything is down
domus deploy logs -e prod | grep -i error
curl -I https://auth.yourdomain.com
curl -I https://calendar.yourdomain.com
curl -I https://photos.yourdomain.com
curl -I https://drive.yourdomain.com
```

**First certificate issuance can take a few minutes**, so don't panic on
the first 502s. Failure modes and their fixes (stale token, leftover
`_acme-challenge`, not delegated, DNS not propagated) are in
[Troubleshooting](/docs/how-to/troubleshoot/#certificates).

## Immediately after: bootstrap

A *started* stack is not a *usable* one. Run the first-startup table.
It seeds the directory, restarts Seafile, creates the photos admin,
initializes the backup repository, and hands you the human rows:

```bash
domus deploy bootstrap -e prod
```

See [Finish first startup](/docs/how-to/bootstrap-apps/).

## The update loop (forever after)

Because everything is generated, every change follows the same loop:

```bash
$EDITOR project.yaml        # image bumps, new settings, new family members
domus env generate --all    # re-render
git diff && git commit      # the diff is the review
domus deploy up -e prod     # compose applies the diff
domus deploy health -e prod
```

- **Image updates:** bump tags under `shared.images`, regenerate,
  deploy. (`deploy up` pulls and recreates, locally or on the remote.)
- **Restart without changes:** `domus deploy restart -e prod`
- **Check without touching:** `domus deploy validate -e prod`; drift
  check via `domus env generate --check --all` in CI
- **Stop, keep data:** `domus deploy down -e prod`
- **New CLI binary installed?** `domus upgrade` re-syncs tool-managed
  deploy files to match it
- **Tear down (destructive):** `domus deploy destroy -e prod`; types
  the word `destroy` on every environment including dev, because the
  volumes go with it

## Day-2 posture checks

Periodic monitoring is short:

```bash
domus deploy logs restic-scheduler -e prod | tail    # last backup
docker stats --no-stream                              # headroom
```

The cadence, key hygiene, and standing duties are in
[keep it running](/docs/how-to/keep-it-running/).
