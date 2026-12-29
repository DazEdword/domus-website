---
title: "First Production Deploy"
date: 2026-11-24
draft: false
weight: 20
summary: "The complete ordered journey: a rented box and a domain to a live family cloud with proven backups and the family added."
tags: ["tutorial", "production", "homelab"]
showTableOfContents: true
showBreadcrumbs: true
---

This page is the full manual sequence that gets a real family cloud
live. Most of it can be driven for you instead: `domus onboard` walks
the journey, completes every automated stage, and stops with
instructions at each step requiring your input. Read this page to know what the walk
does on your behalf, or to drive every command yourself. Every phase
has a how-to guide with the copy-paste detail; this page keeps you
doing the phases in the order that works. The reasoning for that order
lives in [The onboarding journey](/docs/explanation/onboarding-journey/).

VPS steps are plain, homelab substitutions are marked 🏠. If you
haven't decided yet, read
[Choose your hosting model](/docs/how-to/choose-hosting/) first.

> {{< icon "circle-info" >}} Do this lesson **after** completing
> [Getting Started](/docs/tutorials/getting-started/).

## Before you start

Human homework; none of it involves `domus`. Start the slow pieces
first, since DNS propagation takes 24 to 48 hours.

- [ ] Hosting model chosen; [guide](/docs/how-to/choose-hosting/)
- [ ] Domain registered with a registrar that can edit nameservers (DNSSEC for 🏠); [guide](/docs/how-to/prepare-a-domain/)
- [ ] 🏠 deSEC account, zone, delegation, DS record, API token; [guide](/docs/how-to/set-up-desec/)
- [ ] VPS rented to spec, with **root SSH on port 22** and the provider firewall open on 22/80/443; [specs](/docs/how-to/provision-a-host/#before-you-rent)
- [ ] Connected to the host **once, manually** (`ssh root@<VPS_IP> hostname`) — automated commands cannot accept the server's host key themselves; [proof steps](/docs/how-to/prepare-ssh/#verify-root-ssh)
- [ ] B2: one bucket for the hosting environment, app key with list + delete; [guide](/docs/how-to/prepare-backblaze-b2/)
- [ ] **SMTP relay chosen (required)** — host/port/user/from recorded, app password minted; `domus onboard` verifies the handshake before mail is trusted; [guide](/docs/how-to/prepare-smtp/)
- [ ] 🏠 Network: static LAN IP, router DNS for `*.<domain>`, WireGuard profiles, optional NFS export; [guide](/docs/how-to/prepare-homelab-network/)
- [ ] Control node tooling installed, SSH keypair exists; [guide](/docs/how-to/prepare-ssh/#prepare-the-control-node)
- [ ] Wizard answers collected (name/slug, realm, admin and ACME emails, timezone, hostnames, SMTP relay, roster, restic repository, remote coordinates); [list](/docs/how-to/start-a-project/#before-you-run-init)

## 1. Scaffold the project

```bash
mkdir -p ~/my-homecloud && cd ~/my-homecloud
domus init                     # wizard; nothing written until review
domus env generate --all       # generate BEFORE setup (law #1)
```

Then git hygiene: private repo, commit `project.yaml` + generated
`deploy/`, verify `.sops/` is ignored, push.
→ [Start a project](/docs/how-to/start-a-project/)

## 2. Seal the environment

```bash
domus deploy setup -e prod     # (or -e homelab): age key + SOPS rule + seeded vault
```

> {{< icon "triangle-exclamation" >}} **Back up the age keys out of
> band right now**, plus `RESTIC_PASSWORD` and the B2 pair. The CLI
> warns; only you act.
> → [Back up your keys](/docs/how-to/back-up-your-keys/)

Fill the three human-minted secrets and re-audit until clean:

```bash
domus secrets edit -e prod         # SMTP_PASSWORD; B2_*; 🏠 DESEC_TOKEN
domus secrets check -e prod        # the loop closes here
```

→ [Manage secrets](/docs/how-to/manage-secrets/)

## 3. Prepare the host

```bash
# Control node first: ~/.ssh/config ControlMaster block, Port 22 (🏠 stays)
domus provision vps    # or: domus provision homelab — fresh hosts are
                       # detected and bootstrapped automatically (the
                       # plan panel says so before you confirm)
```

Read the plan it shows, confirm, let Ansible run. **VPS only:** do the
port change before anything else: log in as `cloud-admin` on the new
port, update `~/.ssh/config` and `remote_port` in `project.yaml`, then
`domus env generate -e prod` (law #2).

External stacks planned? Create the edge network on the host now
(`docker network create <slug>-edge`), before the first deploy
(law #3).

→ [Prepare SSH](/docs/how-to/prepare-ssh/),
[Provision the host](/docs/how-to/provision-a-host/)

## 4. Prove the path exists (certificates depend on it)

Work through the pre-first-deploy checklist in
[Deploy an environment](/docs/how-to/deploy-an-environment/#before-the-first-deploy),
prod or 🏠 homelab branch, and close every item. Law #4 (DNS records
before the first VPS deploy) and law #5 (token + delegation before the
first homelab deploy) both live there, and neither one surfaces until
certificate issuance fails.

Then let the machine confirm your homework:

```bash
domus onboard          # or: domus status; every open stage names its completing command
```

Among them the **mail** stage is required, not advisory: it runs the SMTP
handshake against your relay (without sending anything) and refuses to
close until the configuration and `SMTP_PASSWORD` actually authenticate
([what it checks](/docs/how-to/prepare-smtp/#confirm-it-works-without-sending-an-email)).

## 5. Deploy: the protected-environment confirmation

```bash
domus deploy up -e prod
```

It prints the target and waits, which is the protected-environment
confirmation doing its job. The deploy decrypts secrets locally and
injects them over SSH; the server never holds the age key
([transport](/docs/how-to/deploy-an-environment/#transport)). Watch it:

```bash
domus deploy health -e prod
domus deploy logs -e prod | grep -i error
curl -I https://auth.yourdomain.com    # first cert issuance can take minutes
```

Stuck cert? Match the mode to the failure in
[Troubleshooting: Certificates](/docs/how-to/troubleshoot/#certificates).

## 6. Bootstrap, then the human table

```bash
domus deploy bootstrap -e prod
```

It seeds the directory, restarts Seafile if the first boot overwrote
its OAuth settings fragment, creates the photos admin (asks the
password once, stores it nowhere), and runs `restic init`
(**before any `backup run`**: law #6). Take the first snapshot right
there; the nightly schedule won't produce one until 03:00:

```bash
domus backup run -e prod         # one full snapshot, now
domus backup list -e prod        # proof it exists
```

Then do the human first-startup rows in this order; every step's
detail is in
[Sign off the stack](/docs/how-to/sign-off-the-stack/):

1. **Portal:** sign in at `auth.<domain>` after the seed (law #7), and
   register a passkey or TOTP on your account while you're the only
   account (law #8).
2. **Apps:** Seafile admin (change the generated password immediately),
   then AFFiNE's first admin and one-time OIDC wiring, Firefly's setup
   wizard, the KitchenOwl family on its first OIDC sign-in, and the
   vault organization on your first SSO sign-in at `passwords.<domain>`.
3. **Proofs:** one calendar and one contact confirmed on a second
   device; a password-reset mail arriving (check spam too, SPF/DKIM
   decide); `domus restore verify --from prod` against the snapshot you
   just made, inspect, `restore verify destroy`.
4. *(Optional)* `domus deploy otel up -e prod`, tunnel to Grafana,
   confirm the datasources answer.

→ [Sign off the stack](/docs/how-to/sign-off-the-stack/),
[Finish first startup](/docs/how-to/bootstrap-apps/),
[Restore data](/docs/how-to/restore-data/),
[Set up observability](/docs/how-to/set-up-observability/)

## 7. Roll out the family

Hand out temporary passwords out of band; everyone signs in, changes
theirs, and registers 2FA. Their enrollment is routine because yours
happened in step 6. Devices follow per-service: DAVx5/Apple/Thunderbird,
Immich, Seafile, KitchenOwl invites, vault organization invites 🏠
(+WireGuard profiles for
off-LAN devices). Later roster changes go through `lldap.users` →
generate → deploy → `bootstrap --step lldap-admin`.

→ [Invite your family](/docs/how-to/invite-your-family/),
[Connect devices](/docs/how-to/connect-devices/)

## 8. Declare day two open

The first snapshot exists (step 6), so the maintenance cadences can
start: weekly snapshot check, monthly restore verification, quarterly
key-backup refresh and image bumps (`project.yaml` → generate →
`deploy up`), `domus upgrade` after every CLI binary update, and the
recovery cases read while things are calm.

→ [Keep it running](/docs/how-to/keep-it-running/),
[Recover from a lost age key](/docs/how-to/recover-a-lost-age-key/),
[Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/)
