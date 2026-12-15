---
title: "Prepare the homelab network"
date: 2026-11-24
draft: false
weight: 70
summary: "Static LAN IP, router DNS for *.domain, WireGuard for off-LAN devices, optional NFS for the local backup copy: the stack the docs reference but no command builds."
tags: ["homelab", "wireguard", "router", "nfs", "dns"]
showTableOfContents: true
showBreadcrumbs: true
---

The homelab topology promises real certificates and zero public
ingress: `*.<domain>` resolves to a **private IP**, off-LAN devices get
the same answers through a tunnel, and nothing listens on port 80/443
from the internet's perspective. The certificates are handled by
[deSEC DNS-01](/docs/how-to/set-up-desec/). Domus references the
network constantly and never automates it: the docs use the tunnel,
but nothing documents creating it. This page builds it.

Do all of this before your first homelab deploy; the
[pre-deploy proofs](/docs/how-to/deploy-an-environment/#before-the-first-deploy)
check exactly these four pieces.

## 1. Reserve a static LAN IP for the box

On the server itself (or via DHCP reservation; pick one, not both):

```yaml
# netplan (/etc/netplan/*.yaml) — Ubuntu 24.04
network:
  version: 2
  ethernets:
    eno1:
      addresses: [192.168.10.75/24]
      routes: [{ to: default, via: 192.168.10.1 }]
      nameservers: { addresses: [192.168.10.1] }
```

The same address goes in `project.yaml` as `remote_host` for homelab,
in the zone's public A records, and in the router DNS below. Write it
down once; three places read it.

## 2. Make router DNS answer `*.<domain>` with that IP

Every LAN client must resolve `photos.<yourdomain.com>` to the box,
without hairpin NAT. Options, best first:

- **Router wildcard DNS**: most consumer/prosumer routers (OpenWrt,
  pfSense/OPNsense with unbound/dnsmasq) accept either a wildcard A
  override for the domain or a local zone. Example (dnsmasq-style):
  ```text
  address=/yourdomain.com/192.168.10.75
  ```
  which maps *the whole domain* (apex and every subdomain) to the box,
  exactly what the stack expects.
- **Local DNS server on the network** (Pi-hole/AdGuard/Unbound) with a
  conditional forward or wildcard zone for your domain; point the
  router's DHCP DNS option at it.
- **Hosts files on every device**: works for laptops, useless for
  phones; fine for the first test, not for the family.

Proof from any LAN client:

```bash
dig +short auth.yourdomain.com      # → 192.168.10.75
getent hosts photos.yourdomain.com  # on the box itself too
```

## 3. WireGuard: server on the box, profiles for devices

A phone outside the house needs to become "just another LAN client".
Set this up **before** the family asks for photos on the road; it is
the step nobody documents until they're stranded.

Server side (on the homelab box):

```bash
sudo apt install wireguard
wg genkey | sudo tee /etc/wireguard/server.key | wg pubkey | sudo tee /etc/wireguard/server.pub
```

```ini
# /etc/wireguard/wg0.conf
[Interface]
Address = 10.8.0.1/24
PrivateKey = <server.key>
ListenPort = 51820
# NAT so tunnel clients reach LAN hosts by private IP
PostUp = iptables -t nat -A POSTROUTING -o %f -s 10.8.0.0/24 -j MASQUERADE
```

Plus the boring mandatory pieces: enable `net.ipv4.ip_forward=1`, bring
the interface up at boot (`wg-quick@wg0`), and **open UDP 51820** for
the tunnel. That single port is the only public-facing door in this
topology, so keep it WireGuard-only (a provider router port-forward,
or CGNAT-friendly options like TCP-over-443 tunnel providers if your
ISP won't cooperate).

Client side: one `[Peer]` + profile per device (the `wg` tooling or
your router's WG app generates QR configs phones can scan):

```ini
[Interface]                # the laptop/phone
PrivateKey = <client.key>
Address = 10.8.0.2/32
DNS = 192.168.10.1          # or the box itself — must resolve yourdomain.com!

[Peer]
PublicKey = <server.pub>
Endpoint = yourdomain.com:51820
AllowedIPs = 192.168.10.0/24, 10.8.0.1/32
PersistentKeepalive = 25
```

The non-obvious trap: the client's tunnel DNS must resolve your domain
to **private IPs** (that's the entire contract: point `DNS` at your
router/local DNS server, not a public resolver). When it does,
`photos.<domain>` from a phone on hotel Wi-Fi behaves exactly like at
home; when it doesn't, you get the public A record and a refused
connection.

Proof: connect, then `dig +short auth.yourdomain.com` returns
192.168.10.75 and `curl -I https://auth.yourdomain.com` gives a
200-shaped answer.

## 4. Optional: NFS share for the local backup copy

`backup.local_copy` mirrors each snapshot to a mounted disk
(`local_backup_mount`, e.g. `/media/backups/domus`). The homelab
playbook will wire the **fstab entry and mount** for you
([what the playbook does](/docs/how-to/provision-a-host/#what-the-homelab-playbook-does)),
but it cannot export the share. On the NAS/box that hosts it:

```text
/srv/backups  192.168.10.75(rw,sync,no_subtree_check)
```

(`exports` + `exportfs -ra`). The playbook's mount matches this path
and address. If you skip the local copy, skip the share: the feature
is opt-in via `project.yaml`.

## Checklist before the first homelab deploy

- [ ] Box has its reserved static IP (and it matches `remote_host`)
- [ ] LAN clients resolve every `*.<domain>` to it (`dig` proves it)
- [ ] WireGuard answers on UDP 51820 and at least one client profile works off-LAN
- [ ] Tunnel DNS gives private answers
- [ ] (If local copies) NFS export exists where the playbook expects it
- [ ] deSEC delegation + token in place ([separate guide](/docs/how-to/set-up-desec/))

Continue with [Start a project](/docs/how-to/start-a-project/).
