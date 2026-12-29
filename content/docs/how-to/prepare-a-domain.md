---
title: "Register and point a domain"
date: 2026-11-24
draft: false
weight: 20
summary: "Registrar requirements, the records that must exist before the first deploy, and how to prove they did."
tags: ["domain", "dns", "registrar"]
showTableOfContents: true
showBreadcrumbs: true
---

Your family cloud lives on your top domain `<your domain>`, or in `<subdomain>.<your domain>`.
Domains are not managed by this tool at all. This document specifies capabilities required to
have a smooth setup with domus.

## What to look for in a registrar

- **You can edit nameservers (NS records).** Mandatory for the homelab
  path (delegating the zone to deSEC) and useful regardless.
- **You can edit DNSSEC records (DS).** Strongly desired for homelab:
  publishing deSEC's DS record at the registrar protects the delegated
  zone end to end.
- **You can manage A/AAAA records** (or you're happy pointing the zone's
  nameservers somewhere else you control).

Any mainstream registrar meeting these works (which should be the vast majority of them).
Buy the domain you want the family to type and renew annually.

## Decide where the DNS zone is served

You have two paths, and Domus supports both:

- **Registrar-hosted zone** (typical for the VPS (`prod`) path): you
  keep DNS where you bought the domain and manage records there.
  Certificates issue via HTTP-01, so you only need A records.
- **deSEC-hosted zone** (the homelab path): after creating a deSEC
  account you add the domain/zone there and **delegate it by changing
  the registrar's NS records** to deSEC's nameservers. This is a
  step-by-step job of its own: [Set up deSEC](/docs/how-to/set-up-desec/).

## The record shape (before the first deploy)

> Note: You will need your VPS created and exposed via public IP.
> If you don't have it yet, see [specs](/docs/how-to/provision-a-host/#before-you-rent).

### Production (VPS, HTTP-01)

```text
yourdomain.com      A     <VPS public IPv4>
yourdomain.com      AAAA  <VPS public IPv6>   (optional but recommended)
*.yourdomain.com    A     <VPS public IPv4>
```

The apex **and every service subdomain** must resolve to the server
**before the first `deploy up -e prod`**: certificate issuance uses
HTTP-01 validation, which reaches your box over the public internet.
A missing wildcard or stale record doesn't warn; the first deploy's
cert request just fails. Ports 80/443 must be reachable (provider
firewall + Caddy + host firewall, if any).

This is law because "it works from inside the LAN" proves nothing here:
HTTP-01 is the outside-in test, and it runs whether or not you're
watching.

### Homelab (deSEC, DNS-01)

```text
yourdomain.com      A     <server's private LAN IP>
*.yourdomain.com    A     <server's private LAN IP>
_acme-challenge…    TXT   (Caddy writes these itself via the deSEC API)
```

Public records exist so clients outside your LAN can find the zone at
all (and so Let's Encrypt can discover the delegation); traffic
reaches the box through LAN DNS or WireGuard, not the public internet.
The LAN-side pieces (router DNS, WireGuard) belong to
[Prepare the homelab network](/docs/how-to/prepare-homelab-network/).

## Verify before you deploy

```bash
# Authoritative answers, not your local cache:
dig +short yourdomain.com @1.1.1.1
dig +short "auth.yourdomain.com" @1.1.1.1
# For every service name you plan to use:
for s in auth calendar contacts drive photos wiki accounting shopping passwords; do
  echo "$s -> $(dig +short "$s.yourdomain.com" @1.1.1.1)"
done

# Prod only: proof the port is actually reachable from outside
curl -I http://yourdomain.com          # Caddy answers (even a redirect counts)
```

If records were recent, wait for TTL expiry or query a public resolver
directly as above. `domus deploy bootstrap --check` won't complain about
DNS, but the first real deploy will, so this little loop is worth the
30 seconds.

## Gotchas

- **Newly registered domains can take time** to appear in the global
  NS sets (minutes to hours before delegation queries resolve).
- **DNSSEC**: if your registrar supports it, publish the DS record
  deSEC shows you. Skipping it works; you just have an unsigned chain.
- **`access_note` in project.yaml** reminds you of the records each
  environment expects. Read it after generating
  (`domus env get prod`).

Next: [Set up deSEC](/docs/how-to/set-up-desec/) (homelab) or
[Prepare SSH access](/docs/how-to/prepare-ssh/) (prod).
