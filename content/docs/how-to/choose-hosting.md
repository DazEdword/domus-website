---
title: "Choose your hosting model"
date: 2026-11-24
draft: false
weight: 10
summary: "Domus Cloud deployment guide."
tags: ["hosting", "environments"]
showTableOfContents: true
showBreadcrumbs: true
---

A Domus project is expected to be:

1. Hosted in exactly **one place**: at home (`homelab`) or on a VPS (`prod`).
2. Managed from another computer (the control node).

`domus init`, the project wizard, asks about the target deployment env early in the process, and generates `dev` plus that single hosting environment. What it means to manage the project from a separate machine is covered in [two devices, one control plane](#two-devices-one-control-plane).

The `dev` profile exists in both worlds regardless of what you pick:
always localhost, self-signed TLS, Mailpit, with seeded test users. It is a complete local environment, not a second deployment target.

## The decision table

| | **homelab** | **prod (VPS)** |
| --- | ----------- | -------------- |
| Hardware | A box you own on your LAN (mini PC, old laptop, NAS) | A rented public server |
| TLS | deSEC **DNS-01**: no open ports needed, works behind CGNAT | Let's Encrypt **HTTP-01**: needs ports 80/443 reachable |
| Public exposure | None: services resolve to a private LAN IP; off-LAN via WireGuard | Everything on a public IP |
| Auth posture | One-factor by default (the network is yours; HTTPS anyway) | Strict two-factor + 12-char passwords |
| Backups | Off-site (restic → B2) **plus local copy** on a mounted disk (optional) | Off-site only |
| Failure domains | Your power, your router, your ISP, your disk | The provider's |
| Moving parts you own | Router DNS + DHCP entries, WireGuard, optional NFS | Virtually none: the provider's network just works |
| Cost profile | ~$0 hardware amortized + electricity | Depends on provider |
| Operated from | The control node (on the LAN or via WireGuard) | The control node (anywhere with SSH) |

## Sizing the host

A Domus host runs the entire family of apps at once: identity, photos,
files, wiki, finances, groceries, plus the databases underneath them.
Picking individual apps out of the stack is on the roadmap; until it
lands, plan the machine around the whole set.

The photos app requires comparatively more resources than any other service, as it computes thumbnails, video transcoding, face and place recognition. Its own guidance starts
at 6 GB of RAM for a dedicated machine (8 GB for comfort); since here
it shares the host with everything else, the practical bands are:

| Host | What to expect |
| --- | --- |
| **4 GB** | The workable floor for two or three people. Consider `immich_machine_learning: false` in `project.yaml`: uploads, thumbnails, and albums keep working; face and place recognition rest |
| **8 GB** | Comfortable with ML on, ingest flowing, and room for the [observability stack](/docs/how-to/set-up-observability/) |
| **16 GB** | Large libraries, many devices syncing at once, plenty of room to experiment |

CPU matters less than memory: two vCPUs is enough to start, and the ML worker simply takes a little longer.

`domus deploy up` checks the host before starting anything: RAM+swap
too small to hold the database and the photos service together stops
the deploy with an error; a merely tight host gets a
warning and proceeds. Knobs live in
[project.yaml](/docs/reference/project-yaml/#services-and-limits).

## Two devices, one control plane

Whichever model you pick, a deployment is always **two devices in two
roles**: the **host** (the homelab box or VPS) where the stack runs,
and the **control node**, the single device you run `domus` from, which
manages the deployments themselves. One project means one home and one
seat of control.

{{< mermaid >}}
```mermaid
flowchart LR
    CN["Control node<br/>every domus command runs here<br/>repo · age keys · SSH key · dev profile"]
    HOST["Host<br/>homelab box or VPS<br/>the stack runs here"]
    B2[("Backblaze B2<br/>encrypted snapshots")]

    CN ==>|"SSH: rsync + injected secrets"| HOST
    HOST -->|"restic, daily"| B2
```
{{< /mermaid >}}

The control node is the only place the cloud's "keys to the kingdom" live together:

- the git repository: `project.yaml`, the generated tree, and the SOPS-encrypted vaults;
- the age private key(s) that open those vaults, minted per environment by the `domus` setup;
- the SSH keypair that `domus provision` copies onto the host and every later deploy authenticates with.

Deploys push from there: rsync of the rendered tree plus secrets decrypted **locally** and injected over SSH, so the host never holds the age key
([why that matters](/docs/explanation/security-model/#secrets-by-design)).

The `dev` profile lives on the control node too. You iterate locally, then ship to the one host. Although the `dev` profile is generated automatically, it can be stopped or destroyed.

**Picking the control node.**

Any modest unix machine (Linux or macOS) should suffice. Domus Cloud has been tested thoroughly with Ubuntu 24 and Linux Mint.

If you're picking the **homelab** target, it is assumed that
the host resolves to a private LAN IP, so the control node must be inside the network, on the LAN itself, or WireGuarded in like every other device
([network prep](/docs/how-to/prepare-homelab-network/#3-wireguard-server-on-the-box-profiles-for-devices)).

On the **VPS** path the control node can be anywhere with SSH reach to the public IP.

## Which one is for you?

**Pick homelab if** you already run a home server or want a reason to, your router will let you point DNS for your domain at a LAN address, you can stand up WireGuard for off-LAN devices, and you're comfortable owning those pieces. The setup the docs describe is longer
([deSEC](/docs/how-to/set-up-desec/),
[homelab network](/docs/how-to/prepare-homelab-network/)) but the steady state is the most private topology you can run: nothing listening on any public port, with real wildcard certificates.

**Pick prod (VPS) if** you want family cloud uptime independent of your household's power and router, travel frequently, or your router isn't flexible enough to be configured properly. Everything is documented and automatable from the provider's fresh Ubuntu image down to the last container. This is the path the [first production deploy tutorial](/docs/tutorials/first-production-deploy/)
covers.

## What doesn't change with your choice

- `dev` first, always: it costs nothing and
  [exercises all the SSO/TLS behavior](/docs/tutorials/getting-started/)
  without touching the hosting environment.
- B2: one bucket either way, named for the environment you picked
  (dev never needs one); never share a bucket across environments
  ([prepare B2](/docs/how-to/prepare-backblaze-b2/)).
- Secrets, age keys, and the bootstrap flow are identical in shape;
  only `tls` mode, auth posture, and the playbook differ
  ([profile comparison](/docs/reference/environments/#profile-comparison)).

Once decided, continue with the matching path: [set up deSEC](/docs/how-to/set-up-desec/)
(homelab) or [provision the host](/docs/how-to/provision-a-host/) (prod).
