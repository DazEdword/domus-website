---
title: "Security model"
date: 2026-10-19
draft: false
weight: 30
summary: "How Domus Cloud authenticates, protects secrets, and what its threat model looks like."
tags: ["security", "auth", "secrets"]
aliases: ["/docs/security/"]
showTableOfContents: true
showBreadcrumbs: true
---

Security in Domus Cloud is structural: authentication, transport
encryption, and secret management are part of the design. Every service
sits behind one portal, every connection is HTTPS, and every credential
lives in a file that is safe to commit. This page explains *why* the
pieces are arranged this way; operating them lives in
[manage secrets](/docs/how-to/manage-secrets/),
[back up your keys](/docs/how-to/back-up-your-keys/), and
[invite your family](/docs/how-to/invite-your-family/).

## The authentication model

{{< steps >}}
{{< step title="Request arrives at Caddy" number="1" >}}
Every subdomain (`photos.`, `drive.`, `wiki.`, `shopping.`…) is a
virtual host that first issues a `forward_auth` subrequest to Authelia.
{{< /step >}}
{{< step title="Authelia checks the session" number="2" >}}
If you have a valid session cookie, the request is released to the app.
Otherwise you are redirected to `https://auth.yourdomain.com`.
{{< /step >}}
{{< step title="You log in with 2FA" number="3" >}}
Credentials are verified against **LLDAP** (the LDAP directory of
record); on `prod`, passkey or TOTP two-factor is enforced with
12-character passwords. On `homelab` and `dev` the posture is one-factor
(the network is yours), but HTTPS anyway
([why](/docs/explanation/why-https-everywhere/)).
{{< /step >}}
{{< step title="The app trusts the proxy" number="4" >}}
Apps consume identity via OIDC (Immich, Seafile, AFFiNE, KitchenOwl,
Vaultwarden) or trusted headers from the proxy (Firefly III, Radicale).
They never store their own passwords.
{{< /step >}}
{{< /steps >}}

Built-in protections:

- Automatic HTTPS everywhere (Let's Encrypt, or DNS-01 for the homelab topology)
- Passkey/TOTP two-factor on the portal where it matters
- Strong password requirements enforced at the directory
- Centralized access control (one policy point for every app)
- Encrypted off-site backups
- No service listening on public ports in the DNS-01/homelab topology
- The directory admin UI is never publicly exposed; by design it has no subdomain

## Secrets by design

All credentials for an environment live in **one SOPS-encrypted file**,
`deploy/env/secrets.<env>.enc.yaml`, committed to the repository. The
design has three load-bearing properties:

- **Safe storage in unsafe places.** The vault is encrypted at rest
  with age, so it is safe in git, in CI artifacts, and in provider
  backups; none of them ever see plaintext. The structure (which keys
  exist) is public; the values are not.
- **Templates never see secrets.** Generated config references
  `${VAR}` / `__PLACEHOLDER__`; values are injected at deploy time by
  the CLI. That separation is what makes the drift check trustworthy:
  anything in git is either generated from `project.yaml` or encrypted.
- **The server never holds the age key.** In control-node mode the CLI
  decrypts **locally** and injects values over SSH, so compromising the
  deployed box yields the running container's environment, not your
  vault, and not the keys to yesterday's backups. Same-machine deploys
  must provision the key out-of-band (`SOPS_AGE_KEY_FILE`, `chmod 600`).

Nearly every value is **randomly minted** by `domus deploy setup`; only
three are ever typed by a human ([the vocabulary](/docs/reference/secrets/)),
which is why requiredness is derived from configuration, not from habit:
flip `tls: desec` and `DESEC_TOKEN` becomes mandatory; a `b2:` repository
URL makes the B2 keys mandatory; dev's Mailpit makes SMTP free.

OIDC client secrets are the clearest example of the injection design: one
plaintext, in one encrypted file, rendered into **both** Authelia and the
relying app at deploy time. A mismatch between the two sides is almost
always stale config, never a hash/rotation disagreement (the one rule:
[keep them URL-safe](/docs/reference/secrets/#url-safe-oidc-secrets)).

Passwords (Vaultwarden) is the deliberate exception to "no app manages
its own secrets": the vault's master password is never in the vault
file, never injected, and never recoverable — it encrypts the vault's
contents client-side. SSO is the only sign-in path, the container
publishes no port, and even the `/admin` panel runs tokenless behind
the gateway's admin-group rule. Losing the master password loses the
vault; the restore path is the restic snapshot, not a password reset.

## Protected environments

`prod` and `homelab` are marked **protected**: anything that changes a
running stack (`deploy up|down|restart|bootstrap`) or exposes plaintext
(`secrets edit|decrypt`) states its target and asks first. Two kinds of
asking behave differently:

- Onboarding and bootstrap **propose** steps; `--yes` may accept the
  proposals.
- The confirmation shown before damage or exposure is the last human
  checkpoint, and `--yes` never skips it. The verb-level `--force`
  exists deliberately for scripted automation, and `deploy destroy`
  makes you type the word `destroy` in every environment (including
  dev), because volumes do not undelete.

Details and the full matrix:
[CLI: confirmations and automation flags](/docs/reference/cli/#confirmations-and-automation-flags).

## The threat models behind provisioning

The two Ansible playbooks are deliberately different, because the two
topologies have different adversaries:

| | VPS (public internet) | Homelab (behind NAT) |
| --- | --------------------- | -------------------- |
| Adversary | Internet-wide scanners and brute-forcers | Physical/network insiders; nothing external can reach you |
| Hardening | UFW, Fail2Ban, ClamAV, key-only SSH moved to a custom port, unattended upgrades, sysctl + Lynis audits | SSH setup (authorized key, `MaxAuthTries 3`), Lynis audit; **no firewall/port move**, because there is nothing to protect from outside |
| Extra | None | NFS mount for the local backup copy |

So the port change after VPS provisioning is the playbook doing its job,
and the homework to absorb it (`~/.ssh/config`, `remote_port`,
regeneration) is part of
[Provision the host](/docs/how-to/provision-a-host/#after-provisioning-the-port-change).

## Where the human responsibility lies

The system automates almost everything *after* the foundation exists.
Three foundations exist only because you maintain them:

1. **The out-of-band key backup.** The age key has no back door and no
   reset; the restic password decrypts every snapshot. Losing them
   after the vault does is the only truly unrecoverable failure in the
   design ([the habit](/docs/how-to/back-up-your-keys/)).
2. **2FA enrollment before rollout.** The portal is only as strong as
   the first account's second factor
   ([sign-off table](/docs/how-to/sign-off-the-stack/#identity)).
3. **The restore proof.** Backup logs prove snapshots; only a restore
   proves recovery ([Cases A/B/C](/docs/how-to/recover-a-lost-age-key/)).
