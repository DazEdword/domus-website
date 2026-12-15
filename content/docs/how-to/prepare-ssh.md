---
title: "Prepare SSH access"
date: 2026-11-24
draft: false
weight: 60
summary: "The keypair, root SSH on port 22 for provisioning, and the ~/.ssh/config every remote command depends on, before AND after provisioning."
tags: ["ssh", "control-node", "provisioning"]
showTableOfContents: true
showBreadcrumbs: true
---

`prod` and `homelab` deploys run `rsync` + `docker compose` **over
SSH**. The CLI doesn't ship a passphrase prompt and doesn't manage
your keys; it rides your machine's normal SSH machinery. Three human
pieces make that work: a keypair, the right `~/.ssh/config`, and root
access for the playbook's first run. Every one of them is implicit in
the code's assumptions and documented nowhere else.

## Prepare the control node

On the control node (the machine you run `domus` from, whether a daily
laptop or an always-on box):

```bash
# The toolchain
# domus binary: release from GitHub, or:
go install github.com/dazedword/domus/cmd/domus@latest
# plus: sops, age, rsync, ansible-core, git

# An SSH keypair must exist — provisioning copies your public key onto
# the box, and every later deploy authenticates with it:
test -f ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -C "you@yourmachine"
```

The keypair step is an **implicit prerequisite** the docs' happy paths
skip past: on a fresh machine without one, nothing else works and the
errors point at the server. Do it first.

## Configure ~/.ssh/config

Multiplexing is required for reasonable deploy speed: domus executes
many short SSH commands per deploy, and persistent connections make the
difference between seconds and minutes. Add a block **per remote host**,
matching `remote_host` / `remote_user` / `remote_port` from your
`project.yaml`:

```ssh
# Homelab — LAN address, standard port
Host 192.168.10.75
  ControlMaster auto
  ControlPersist 10m
  ControlPath ~/.ssh/cm-%r@%h:%p
  Port 22
  User cloud-admin

# Production (VPS) — public address; port 22 until provisioning, then
# whatever port the playbook moved SSH to (example: 77)
Host vps.example.net
  ControlMaster auto
  ControlPersist 10m
  ControlPath ~/.ssh/cm-%r@%h:%p
  Port 22
  User cloud-admin
```

`User` must match `remote_user` (the provisioning playbooks create the
admin user; before that you're root, see next section). If you run
multiple projects on different boxes, one block per host; keep aliases
in mind if you prefer names over IPs.

## Verify root SSH

**On a fresh box, pre-provisioning:** both playbooks assume **root SSH
on the standard port** on first run:

```bash
# Either a password login that works, or — better — inject your key now:
ssh-copy-id root@<VPS_IP>       # or the provider's "add SSH key" panel
ssh root@<VPS_IP> hostname      # check connectivity on port 22
```

That last command is a **mandatory check, not a convenience**. The first
interactive connect accepts the server's host key into your
`known_hosts`; automated paths may encounter errors and report the host as unreachable until you do. After a server rebuild on a
reused IP the key differs: `ssh-keygen -R <VPS_IP>`, then connect again.

Provider firewalls must allow 22 (plus 80/443 for the deploy later).
If your provider hands you a nonstandard setup, fix the SSH situation
**before** running `domus provision`: it does not negotiate.

## After provisioning: the port change

The VPS playbook **moves SSH to a custom port** (and disables root /
password login; that's the hardening working). The next deploy will
fail with a timeout unless you do the follow-up, by hand, in this
order:

1. Log in as the admin user on the new port and prove it:

   ```bash
   ssh cloud-admin@vps.example.net -p <your-port>
   ```

   (This connect also establishes trust for the `[host]:port` key entry —
   known_hosts stores non-default ports separately; and it is the proof
   the playbook's own login check was designed around.)
2. Update the `Host` block in `~/.ssh/config` (`Port 77`).
3. Update `remote_port: "77"` in `project.yaml`
   (homelab keeps 22; its playbook doesn't touch the port).
4. Re-render the deployment so the new port reaches the generated
   Ansible inventory and everything that reads it:
   
   ```bash
   domus env generate -e prod
   ```

The homelab box skips this whole section: behind your router, on its
LAN address, port 22 stays. It still needs the `Host` block with the
multiplexing lines.

## Verify the whole path before deploying

```bash
ssh cloud-admin@vps.example.net        # via config: no -p needed, port from file
ssh -O check vps.example.net           # multiplexing alive after a real connection
domus deploy validate -e prod          # renders + connects without touching the stack
```

Next: [Provision the host](/docs/how-to/provision-a-host/), or if you're
homelab: [prepare the network](/docs/how-to/prepare-homelab-network/).
