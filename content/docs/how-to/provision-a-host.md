---
title: "Provision a host"
date: 2026-11-24
draft: false
weight: 110
summary: "Obtain the machine, verify root SSH, run the Ansible playbook, and verify configuration changes."
tags: ["provisioning", "ansible", "vps", "homelab"]
showTableOfContents: true
showBreadcrumbs: true
---

Provisioning turns a fresh Ubuntu box into a deployable Domus host:
it manages Docker, the admin user, SOPS/age, and the security
hardening. `domus env generate` has already rendered a tailored
Ansible tree per hosting environment
(`deploy/provision/vps/ansible/`, `deploy/provision/homelab/ansible/`)
with the inventory wired to your `remote_host` / `remote_user` /
`remote_port`, `domus provision` runs it.

> Note: Use a fresh Ubuntu box, exclusively.
> Do NOT use a machine currently hosting anything else,
> nor running other workloads.
> The provisioning process will create new users, change firewall
> configurations, and run other potentially disruptive process.
> Loss of access or data could occur.
> For more details on the provisioning process, see the [provision code assets](https://github.com/DazEdword/domus/tree/main/internal/assets).
> You can also see the generated provision files in your domus project's `./deploy/provision/<env>`

`domus onboard` treats this as a journey stage of its own: the
**provision** checks the host live (ssh dials, docker answers),
offers the first-run playbook with its root-SSH warning when docker is
missing, and keeps **deployment** blocked until the machine is ready.

The two environments get their own playbook and their own steps. Pick
your section below and follow it end to end; the closing sections
apply to both.

## Production (VPS)

### Before you rent

- Ubuntu **24.04+**. **4 GB
  RAM / 2 vCPU / 50 GB disk** is the minimum requirement, **8 GB RAM** the
  comfortable choice (especially with machine learning and the observability stack on).
  ([Sizing the host](/docs/how-to/choose-hosting/#sizing-the-host).)
  Providers such as Hetzner, DigitalOcean, Vultr, Linode, OVH and many others should just work.
- **Root SSH on port 22**: this is the playbook's first-run assumption. Follow your provider's
  instructions to ensure you have a root password login or, better, the provider's SSH-key panel
  injecting your public key. ([keypair + ssh-copy-id](/docs/how-to/prepare-ssh/))
- **Connect once, manually**: `ssh root@<VPS_IP> hostname`. This proves root login AND
  establishes trust in the host key — every automated path (onboard probes, Ansible, deploy
  rsync) runs without a terminal and cannot accept that key itself. Reused an IP after a
  rebuild? Run `ssh-keygen -R <VPS_IP>` and connect again.
- Provider firewall (if any) allowing **22** now, and **80/443** for the
  stack later.
- Write the `Host` block in `~/.ssh/config` (port 22 at this stage)
  [before running anything](/docs/how-to/prepare-ssh/#configure-sshconfig).

### Run the playbook

```bash
domus provision vps
```

The command dials the host first and picks the connection identity from
what answers: only root on port 22 means the machine is fresh, and the
run proceeds in **bootstrap mode** — the plan panel states the switch
and the root-SSH prerequisite before the confirmation. The configured
admin identity answering means a normal, idempotent re-run of the same
command. `--bootstrap` forces bootstrap mode explicitly.

### What the VPS playbook does

Full public-internet hardening: system updates; admin user creation (disables root login);
**project deployment root** (`remote_dir` from `project.yaml`) created and
owned by the admin; SSH hardened to key-only and **moved to a custom
port**; UFW (80, 443, old + new SSH); Fail2Ban; Docker + Compose; SOPS +
age + Go + deploy tooling; ClamAV; unattended security upgrades; sysctl
kernel hardening; a Lynis audit.

### After provisioning: the port change

SSH now lives on the custom port. Before your next deploy, in this
order:

1. Verify the new door: `ssh cloud-admin@<VPS> -p <new-port>`
2. Update `~/.ssh/config` (`Port <new-port>`)
3. Update `remote_port` in `project.yaml`
4. Re-render: `domus env generate -e prod`

(The generated Ansible inventory and everything reading it must agree
with reality. Full context:
[prepare SSH: the port change](/docs/how-to/prepare-ssh/#after-provisioning-the-port-change).)

## Homelab (Ubuntu box at home)

### Before you start

- Ubuntu **24.04+** on the home box, **4 GB RAM / 2 CPU / 50 GB** minimum requirement, more is better. See
  ([sizing the host](/docs/how-to/choose-hosting/#sizing-the-host)).
- **Root SSH on port 22** over the LAN: this is the playbook's
  first-run assumption. Inject your public key or use the root
  password. ([keypair + ssh-copy-id](/docs/how-to/prepare-ssh/))
- **Connect once, manually**: `ssh root@<LAN_IP> hostname` — the same
  host-key-acceptance rule as the VPS; automated paths have no terminal.
- There is no provider and no provider firewall. Reserve the LAN
  address and complete the
  [network prep](/docs/how-to/prepare-homelab-network/) first.
- Write the `Host` block in `~/.ssh/config` (port 22 at this stage)
  [before running anything](/docs/how-to/prepare-ssh/#configure-sshconfig).

### Run the playbook

```bash
domus provision homelab
```

Same identity detection as the VPS: a fresh box answering only root on
port 22 runs in bootstrap mode (stated in the plan panel, confirmed
before anything runs); the plain command converges on every re-run.
`--bootstrap` forces bootstrap mode explicitly.

### What the homelab playbook does

Deliberately lighter: the box is behind your NAT, so the playbook
omits UFW, Fail2Ban, ClamAV, and the SSH port move. It does: system
updates; admin user with sudo; the **project deployment root**
(`remote_dir`) created and owned by the admin; SSH setup (your control
node's public key, `MaxAuthTries 3`); Docker + SOPS + age + Go; a Lynis
audit; **and the NFS backup mount** (`/etc/fstab` entry + mount point) for
`backup.local_copy`. The export itself is yours to create
([homelab network prep](/docs/how-to/prepare-homelab-network/#4-optional-nfs-share-for-the-local-backup-copy)).

### After provisioning

Nothing to absorb. Port 22, LAN address, done.

## Both environments: optional edge network, once per host

If this host will route `external_services` (self-managed apps with
their own compose projects), create the shared network they attach to
**before the first `deploy up`** on that host:

```bash
ssh cloud-admin@<host>
docker network create <project-slug>-edge     # e.g. domusclouddemo-edge
```

This step is **intentionally not scripted**: the network is
host-specific setup, left out of Ansible, mage, and the CLI on
purpose. Apps then attach their containers to
`<slug>-edge`, and each one gets an `external_services` entry
(`subdomain`, `upstream: container:port`, `description`) in
`project.yaml`. Presence exposes the hostname; there is deliberately
no Authelia/LLDAP integration for external stacks: protect them
yourself if they should have it.

## Both environments: verify the host is deploy-ready

```bash
# From the control node:
ssh cloud-admin@<host> "docker --version && sops --version && age --version"
# Config agrees with reality:
domus deploy validate -e prod
```

Continue with the [pre-first-deploy proofs and your first
deploy](/docs/how-to/deploy-an-environment/#before-the-first-deploy).
