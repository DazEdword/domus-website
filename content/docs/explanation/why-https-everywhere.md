---
title: "Why HTTPS everywhere (even in development)"
date: 2026-11-24
draft: false
weight: 50
summary: "Authelia hard-rejects HTTP, and what that means for dev, clients, and testing."
tags: ["tls", "authelia", "caddy"]
showTableOfContents: true
showBreadcrumbs: true
---

The stack uses Authelia as a centralized SSO/OIDC provider, and Authelia **hard-rejects HTTP**: session cookies, OIDC redirect URIs, and forward-auth targets must all be `https://` (or `wss://`). Implications:

- **`dev` is still HTTPS.** Caddy serves self-signed certificates via `tls internal`. You can trust Caddy's internal root CA on client machines once, and every service behaves exactly as it will in production. There is **no plain-HTTP testing path**: dev exercises the real TLS + SSO setup.
- **Clients that distrust self-signed certs need one-time exceptions.**
  The Seafile desktop client's embedded browser needs
  `--ignore-certificate-errors` on dev; its Python stack needs the CA
  bundle (already mounted in the dev compose; see
  [Troubleshooting](/docs/how-to/troubleshoot/#seafile-oidc-ssl-certificate-error-dev-only)).
  Production certificates from Let's Encrypt need nothing special.
- **The homelab topology keeps certificates without public ingress.**
  Wildcard certs come from DNS-01 challenges through the deSEC API, so
  ports 80/443 never listen publicly while `*.<domain>` resolves to a
  private IP ([topology explained](/docs/explanation/architecture/#dns-01--lan--remote-access)).

## Trusting Caddy's internal CA

The root certificate lives in the `caddy_data` volume at
`caddy/pki/authorities/local/root.crt`. How you trust it depends on the OS.
