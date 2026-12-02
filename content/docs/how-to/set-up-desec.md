---
title: "Set up deSEC for DNS-01 certificates"
date: 2026-11-24
draft: false
weight: 30
summary: "The homelab path: account, zone, NS delegation, DS record, API token, and the propagation timing around all of it."
tags: ["desec", "dns-01", "homelab", "tls"]
showTableOfContents: true
showBreadcrumbs: true
---

The homelab topology gets real wildcard certificates without exposing
any port: Caddy completes Let's Encrypt **DNS-01** challenges by
creating temporary `_acme-challenge` TXT records through an API. deSEC
is the provider Domus ships support for (the `caddy-desec` image and
the `tls: desec` mode), and its free plan is enough.

The repo flags "domain not delegated to deSEC" as a *failure mode*. In
practice it is unfinished **steps of setup**. Start here as soon as
you've registered a domain: propagation can take **24 to 48 hours**,
and your first homelab deploy waits on it.

## 1. Create the account

Go to **my.desec.io**, sign up (free, email verification), and log in.

## 2. Add the domain/zone

In the deSEC portal, add your domain (`yourdomain.com`) as a new
zone/domain. deSEC becomes authoritative for it once you delegate (see
the next step).

## 3. Delegate at the registrar (NS records)

At your registrar, change the domain's nameservers to deSEC's:

```text
ns1.desec.io
ns2.desec.io
```

**Wait for propagation**, typically minutes to hours, worst case the
full 24 to 48 h depending on your registrar and previous NS TTLs.
Prove it:

```bash
dig NS yourdomain.com +short          # should now show ns1.desec.io / ns2.desec.io
# authoritative check, bypassing caches:
dig NS yourdomain.com @ns1.desec.io +short
```

The Delegation column on my.desec.io also flips to active when Let's
Encrypt and the rest of the world agree.

## 4. Publish the DS record (DNSSEC, if your registrar supports it)

After delegation, the deSEC zone page shows a **DS record** for DNSSEC.
Paste it into your registrar's DNSSEC field. Optional, and the stack
functions without it, but it's the difference between "TLS works" and
"the name → cert chain is cryptographically protected end to end."

## 5. Mint the API token

**my.desec.io → Account → API tokens → create.**

- The default token scope already allows writing RRsets of existing
  domains, exactly what DNS-01 TXT records need. Don't narrow it.
- The token value is **shown once**. Copy it now; there is no
  retrieval.

Later this becomes `DESEC_TOKEN` in the vault:
[manage secrets](/docs/how-to/manage-secrets/#fill-the-human-minted-keys).
Until it's set, `domus secrets check -e homelab` keeps the keys row
open, and the first homelab deploy cannot issue a certificate, because
Caddy has no way to prove control of the zone.

## 6. What Caddy does from here

With `tls: desec` + `caddy_desec: true` and `DESEC_TOKEN` present, each
certificate request (and renewal) creates a short-lived
`_acme-challenge.yourdomain.com` TXT record through the deSEC API,
completes DNS-01, and deletes it. No ports 80/443 required, works
behind CGNAT, and renewals need only the token to stay valid, one of
the first things to look at when a cert goes stale
([troubleshooting](/docs/how-to/troubleshoot/#certificates)).

## 7. Don't forget the LAN half

DNS-01 handles the *certificates*; your clients still need
`*.<domain>` to answer with the box's **private LAN IP**. That's the
router DNS/DHCP and WireGuard work in
[Prepare the homelab network](/docs/how-to/prepare-homelab-network/).
The pre-first-deploy checklist ties both halves together in
[Deploy an environment](/docs/how-to/deploy-an-environment/#before-the-first-deploy).

## Quick reference

| | |
| --- | --- |
| Portal | `my.desec.io` |
| Nameservers | `ns1.desec.io`, `ns2.desec.io` |
| Token | Account → API tokens (shown once) |
| Vault key | `DESEC_TOKEN` (required only when `tls: desec`) |
| Propagation budget | Plan for 24 to 48 h; verify with `dig NS` |
| Caddy image | `ghcr.io/dazedword/caddy-desec` (set by `caddy_desec: true`) |
