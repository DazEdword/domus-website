---
title: "The onboarding journey"
date: 2026-11-24
draft: false
weight: 20
summary: "The full journey from scratch to a running family cloud: the project and onboarding wizards, capabilities, and steps."
tags: ["onboarding", "journey"]
showTableOfContents: true
showBreadcrumbs: true
---

A Domus deployment materialises through an ordered sequence of **user steps** (domain registration, account creation, record management...) and **domus steps** (the tooling automations for each stage). The two interleave, and the CLI will need some preconditions to be met in order to enable a deployment. That ordering is covered by this page.

All steps below are attributed to either:

| Tag | Meaning |
| --- | ------- |
| **You** | User-only. Managing your domain, registering to external services, and other processes. The how-to guides can assist you. |
| **domus** | Automated. The CLI handles it, either directly or after you confirm the proposed action. |

## The onboarding journey

Two CLI features carry the automated side of the journey:

| Feature | Command | What it covers |
| ------- | ------- | -------------- |
| **project wizard** | `domus init` | Asks the project questions, then writes `project.yaml` (source of truth). |
| **onboarding walk** | `domus onboard` | A derived checklist over the whole journey, completed stage by stage. |

`domus onboard` is the command containing much of the automatable bits of this journey. It opens with a welcome panel that explains the process and links to the relevant guides, then reads what already exists (artifacts, files, probe results) and checks status for the different stages: **config**, **project**, **generation**, **control-tools**, **keys**, **secrets**, **mail**, **provision**, **deployment**, **bootstrap**. `domus status` reports the same table at any time without changing anything.

The **mail** stage manages outbound
mail configuration enabling password resets, invites, and alerts. Ensures `SMTP_PASSWORD` is in the vault, **and** a verified SMTP handshake. Deferring it in the wizard
is allowed, with password resets falling back to
[the break-glass reset](/docs/how-to/reset-a-password-break-glass/).

Again, **domus**-tagged stages can be completed automatically, either by the onboard command or by using oter commands. For instance, if the `project.yaml` is missing, `domus init` and/or `domus onboard` will create it, helped by your input. Sign-off contains any post-deployment work that becomes the user's responsibility as the instance's admin, and will vary depending on how you decide to run it (see [the guide](/docs/how-to/sign-off-the-stack/)).

Steps that domus can't manage include: domain registration, VPS rental, the SSH port change, DNS records, key backups, the family rollout.

If you prefer to drive, every stage in the onboard journey can be run with a explicit, isolated command: (`init`, `env generate`, `deploy setup`, `secrets`, `provision`, `deploy`, `bootstrap`).

## Prerequisites and preparation

Everything in this stage is for **You**. These steps set the scenario for later installation and deployment, and you should be comfortable with them before you attempt onboarding:

1. [Choose the hosting model](/docs/how-to/choose-hosting/): homelab or VPS.
2. [Register a domain](/docs/how-to/prepare-a-domain/). Your registrar must let you edit nameservers, and ideally support DNSSEC records.
3. Host preparation (pick one):
   - *(homelab)*
     1. [Set up deSEC](/docs/how-to/set-up-desec/): account → zone → NS
        delegation → DS record → API token. Propagation can take 24 to
        48 hours, so start here first.
     2. [Prepare the homelab network](/docs/how-to/prepare-homelab-network/):
        a static LAN IP, router DNS for `*.<domain>`, a WireGuard server
        and client profiles, and an optional NFS share for the local
        backup copy.
   - *(prod)*
     1. [Rent the VPS](/docs/how-to/provision-a-host/#before-you-rent):
        Ubuntu 24.04+, 2 GB RAM / 2 CPU / 50 GB disk, **root SSH on
        port 22**, and a provider firewall open on 22/80/443.
4. [Prepare Backblaze B2](/docs/how-to/prepare-backblaze-b2/): one bucket for the hosting environment, and an application key with **list + delete** rights (restic prune needs delete).
5. [Prepare SMTP](/docs/how-to/prepare-smtp/) (**required**): record the host, port, user, and from-address. Many providers require 2FA before an app password can be minted, and SPF/DKIM can affect mail deliverability. Without a working relay, password resets only happen through [the break-glass procedure](/docs/how-to/reset-a-password-break-glass/).
6. [Prepare the control node](/docs/how-to/prepare-ssh/#prepare-the-control-node): Install the tooling and create an SSH keypair.
7. [Prepare your project data](/docs/how-to/start-a-project/#before-you-run-init).
8. *(optional)* Plan `external_services`. The `<slug>-edge` network is created **by hand, once per host**, an intentional manual step.

## Project scaffold

The first stage with CLI work in it, though the vault keys remain your responsibility. An
`domus onboard` run from an empty directory drives items 3–9 for you, one confirmation each.

1. **You**: create the project directory (`mkdir ~/my-homecloud && cd`).
2. **domus** *(optional)*: `domus config init` / `config set`. Purely
   informational user config; every key already has a default.
3. **domus**: `domus init` runs the project wizard: **Your project** → **hosting
   model** → **Identity and network** → **Service hostnames** → **Outbound
   mail** (required; deferral warned and tracked) → **Family accounts** → **Backups** → **Remote server** →
   review. Nothing is written until you accept the review.
4. **domus**: `domus env generate --all`, run **before** setup (see
   [The ordering dependencies](#the-ordering-dependencies)).
5. **You**: [Git hygiene](/docs/how-to/start-a-project/). Make the repo
   private; commit `project.yaml`, the generated `deploy/`, and
   `secrets.<env>.enc.yaml`; **never `.sops/`**; push.
6. **domus**: `domus deploy setup -e <env>` generates the age key and
   the `.sops.yaml` rule and seeds the encrypted vault. Nearly every
   value is randomly minted.
7. **You**: [**Back up the age keys!**](/docs/how-to/back-up-your-keys/).
8. **domus**: `domus secrets edit -e <env>` to fill the only user-minted
   secrets (`DESEC_TOKEN`, `SMTP_PASSWORD`, and the `B2_ACCOUNT_ID` /
   `B2_ACCOUNT_KEY` pair), behind its plaintext-exposure confirmation.
9. **domus**: re-audit with `domus secrets check` (onboarding runs
   check → edit → re-audit for you).

## Host preparation

1. **You**: [Write `~/.ssh/config`](/docs/how-to/prepare-ssh/#configure-sshconfig), adding the `ControlMaster` block for each `remote_host`. Connection multiplexing is required for reasonable deploy speed.
2. **You**: [Verify root SSH on port 22](/docs/how-to/prepare-ssh/#verify-root-ssh)
   to the fresh box — by **connecting once manually** (`ssh root@<host> hostname`).
   Both provisioning playbooks assume root SSH on their first run, and only an
   interactive connect can accept the server's host key; automated commands fail
   the handshake until you have.
3. **domus**: `domus provision vps|homelab` dials the host, picks the identity it
   can use (root on 22 ⇒ bootstrap mode, stated in the plan panel), shows the plan
   and waits for your confirmation, then runs Ansible: hardening, and other host setup.
4. **You**: [Finish VPS provisioning by hand](/docs/how-to/provision-a-host/#after-provisioning-the-port-change). Log in as `cloud-admin` on the new port, update `~/.ssh/config`
   **and** `remote_port`, then run `domus env generate -e prod`.
5. **You** *(optional)*: `docker network create <slug>-edge` on every
   host that will route external stacks, **before** the first
   `deploy up`.

The walk has a **provision** stage: it probes the host live (does ssh
dial, does `docker` answer over it — and, on a silent deploy identity,
whether the fresh-host door at root:22 answers), offers
`domus provision <target>` for a host that is not provisioned yet, and
blocks the deployment stage until the machine is ready. The manual port
change afterwards is still invisible to it: if `remote_port` and
reality disagree, the next probe reports the host unreachable and the
fix is on you (`env generate`, plus the updated `~/.ssh/config`).

## Pre-first-deploy checklist

Everything here is **You**, and certificate issuance depends on it: a missing record is not a
configuration error. Nothing surfaces it until the first `deploy up` runs the ACME order and
fails. No onboarding stage probes DNS either — once the checklist is green, the walk will happily
offer `deploy up` against unreachable records. Only you can tell whether the branch below is
true.

1. Proofs, one branch only ([how-to](/docs/how-to/deploy-an-environment/#before-the-first-deploy)):
   - *(prod)* Point `A`/`AAAA` records for the apex **and every service
     subdomain** at the VPS IP; verify with `dig` and `curl -I`; confirm
     80/443 are reachable. HTTP-01 validation can only succeed once
     these records resolve, which is why this precedes the first deploy.
   - *(homelab)* Confirm the deSEC delegation is live (`dig NS`), put
     `DESEC_TOKEN` in the vault, and make LAN DNS answer `*.<domain>`
     with the box's private IP. DNS-01 issuance depends on the live
     delegation and the token's `_acme-challenge` writes.
2. **domus** *(recommended)*: [Try `dev` first](/docs/tutorials/getting-started/)
   with `domus deploy up -e dev`. Trusting Caddy's `tls internal` root CA on
   each client and adding the `.dev.home` hosts entries is on **You**:
   Authelia hard-rejects HTTP, so there is no plain-HTTP path to test.

## Deploy and first startup

1. **domus**: `domus deploy up -e <env>` runs rsync + decrypt-locally +
   `compose up` over SSH, behind the protected-environment confirmation
   (`--yes` during onboarding never skips this confirmation). The
   server never holds the age key.
2. **domus**: verify with `domus deploy health` / `logs` from the
   control node.
3. **You**: prove it from the outside — `curl -I
   https://auth|calendar|photos|drive.<domain>`. First certificate
   issuance can take a few minutes; failure modes are in
   [Troubleshooting](/docs/how-to/troubleshoot/).
4. **domus**: `domus deploy bootstrap -e <env>` confirms, then runs each
   automatable, create-if-not-exists step: the **lldap-admin** seed,
   **seafile-restart**, **photos-admin** (asks the admin password once,
   stores it nowhere), and **backup-init** (`restic init`).

## The first-startup table

These are the bootstrap registry's guidance rows, the sign-off work
covered in [Sign off the stack](/docs/how-to/sign-off-the-stack/):
things a probe can neither perform nor verify, which is why they are not
a checklist stage. When the machine work finishes, `domus onboard` closes
with an outro pointing here, and `domus deploy bootstrap -e <env>
--check` prints the same list on demand. A healthy stack shows no red
flag for any step below.

1. [Confirm the SSO portal](/docs/how-to/sign-off-the-stack/#identity):
   sign in at `auth.<domain>` *after* the seed, and register a **passkey
   or TOTP for at least one account before adding the family** (prod
   enforces 2FA and 12-character passwords).
2. [Seafile admin](/docs/how-to/sign-off-the-stack/#applications): sign in
   with `SEAFILE_ADMIN_EMAIL` and its matching password, create the
   first team library, and **change the admin password immediately**.
3. [AFFiNE](/docs/how-to/sign-off-the-stack/#applications): create the
   first admin (it cannot be pre-seeded), then paste the OIDC Client ID
   (`affine`) and `AFFINE_OIDC_SECRET` under Admin → Settings → OAuth.
   This is one-time and, by the app's design, invisible to the
   environment. Create the shared workspace.
4. [Firefly III](/docs/how-to/sign-off-the-stack/#applications): run its
   setup wizard; the app key is `FIREFLY_APP_KEY`. Connect your first
   bank feed or CSV.
5. [KitchenOwl](/docs/how-to/sign-off-the-stack/#applications): the first
   OIDC sign-in silently creates the account; create the household and
   invite the family by link or QR.
6. [Vault organization](/docs/how-to/sign-off-the-stack/#applications): the
   first SSO sign-in at the passwords URL creates the vault account; as
   the admin, create the shared organization and invite members by
   email. Master passwords are unrecoverable — the backup restores the
   vault, never the password.
7. [Prove sync the hard way](/docs/how-to/sign-off-the-stack/#verify-services): put
   one calendar and one contact through a CalDAV/CardDAV round-trip and
   **confirm it on a second device**.
8. [Prove outbound mail](/docs/how-to/sign-off-the-stack/#verify-services): the
   **mail** stage already verified the relay handshake without sending; trigger a
   password-reset from the portal and check the inbox and spam (on dev,
   the Mailpit UI) — that closes the deliverability question. If mail
   is still unconfigured, resets meanwhile need
   [the break-glass route](/docs/how-to/reset-a-password-break-glass/).
9. [Prove one restore](/docs/how-to/sign-off-the-stack/#verify-services):
   `domus restore verify --from <env>` into dev's disposable volumes,
   inspect, then `restore verify destroy`. A backup that was never
   restored proves nothing.
10. [Observability](/docs/how-to/sign-off-the-stack/#observability):
   `domus deploy otel up -e <env>`, tunnel to Grafana, log in with
   `GRAFANA_ADMIN_*`, and confirm the Prometheus and Loki datasources
   answer.

## Family rollout and day-2 obligations

With a live stack behind you, everything from here is yours to own.

1. [Invite the family](/docs/how-to/invite-your-family/): hand out
   temporary passwords out of band; everyone signs in, changes theirs,
   and registers 2FA. For later users: `lldap.users` → generate → deploy
   → `bootstrap --step lldap-admin`.
2. [Connect devices](/docs/how-to/connect-devices/): the Immich, Seafile,
   AFFiNE, and KitchenOwl apps, the Passwords web vault, plus the
   DAVx5 / Apple / Thunderbird endpoints. On self-signed dev, Seafile desktop needs
   `--ignore-certificate-errors`; off-LAN devices get their WireGuard
   profiles.
3. [Keep it running](/docs/how-to/keep-it-running/). These are standing
   duties on a cadence, not one-time steps:
   - Run the first `domus backup run`, then schedule verifications, and
     keep checking disk and logs.
   - Re-prove restores regularly and keep out-of-band key backups fresh.
   - Rotate the SMTP, B2, and age-equivalent secrets after any exposure.
   - Read [Recovery Cases A/B/C](/docs/how-to/recover-a-lost-age-key/)
     and the [restic password paths](/docs/how-to/recover-a-lost-restic-password/)
     before you ever need them.
   - After image bumps: generate → `deploy up`. After a new CLI binary:
     `domus upgrade`.
   - Ergonomic: `domus env activate <env>` per checkout.

## The human-only steps are the point

It is tempting to read the **You** stages as automation gaps — leftovers
waiting for a future release to erase them. Most are the opposite: the
design deliberately keeps a human on the critical path where a machine
holding the same power would be the weakest link. The age keys no
command will back up for you, the restore proven on a second device,
the first AFFiNE admin that cannot be pre-seeded, the 2FA registered
before anyone else is invited — each resists a failure mode
(silent key loss, plausible-but-broken backups, unmanned admin access)
that no probe can see. The
[security model](/docs/explanation/security-model/#where-the-human-responsibility-lies)
reaches the same conclusion from the threat side.

## The ordering dependencies

These dependencies are implicit in the code and never spelled out by any
single command. Each arrow means the same thing: doing the later step
first either **fails** or **silently corrupts** the earlier one.

{{< mermaid >}}
```mermaid
flowchart LR
    A[env generate] --> B[deploy setup]
    B --> C[secrets edit]
    C --> D[deploy up]
    P[provision] --> D
    DNS[DNS / delegation] --> D
    D --> E[deploy bootstrap]
    E --> F[sign-off outro: human table]
    F --> G[family rollout]
```
{{< /mermaid >}}

| Rule | Why |
| ---- | --- |
| `env generate` → `deploy setup` | setup copies `dev`'s generated `.env` onto the hosting env and errors without it |
| Root SSH on port 22, host key accepted once manually, **before** the first `provision` run | the playbooks' first-run assumption; non-interactive commands cannot trust a new host key |
| Post-provision SSH port change **before** the next deploy | every remote command uses `remote_port` + `~/.ssh/config` |
| `DESEC_TOKEN` + delegation **before** the first homelab deploy | DNS-01 issuance and the `_acme-challenge` writes |
| DNS records **before** the first prod deploy | HTTP-01 validation connects to wherever the records point |
| Edge network **before** first `deploy up` on that host | external stacks must resolve over `<slug>-edge` |
| LLDAP seed **before** first SSO sign-in | accounts come from the directory; the portal has nothing to check against yet |
| `backup-init` (restic init) **before** `backup run` | there is no repository to write snapshots into until it exists |

The diagram has no `onboard` node on purpose: the walk observes these
arrows, it is not one of them.

## Other manual steps and recommended reading

1. [Domain registration](/docs/how-to/prepare-a-domain/)
2. [The full deSEC account/zone/delegation/token flow, with propagation timing](/docs/how-to/set-up-desec/)
3. [`ssh-keygen` + copying the pubkey to root](/docs/how-to/prepare-ssh/)
4. [Editing `~/.ssh/config`, both before and after provisioning](/docs/how-to/prepare-ssh/)
5. [Building the WireGuard + router DNS stack](/docs/how-to/prepare-homelab-network/)
6. [App passwords and 2FA quirks](/docs/how-to/prepare-smtp/#app-passwords-and-2fa-quirks)
7. [SPF/DKIM for mail deliverability](/docs/how-to/prepare-smtp/#deliverability-spf-dkim-and-a-little-dmarc)
8. [The out-of-band key-backup habit (age keys, restic password, B2 credentials)](/docs/how-to/back-up-your-keys/)

Continue with the
[Getting Started tutorial](/docs/tutorials/getting-started/), or follow
the same journey by hand in
[First Production Deploy](/docs/tutorials/first-production-deploy/).
