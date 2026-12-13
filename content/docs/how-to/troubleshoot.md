---
title: "Troubleshooting"
date: 2026-10-19
draft: false
weight: 210
summary: "Known failure modes, fixes, and performance tuning."
tags: ["troubleshooting", "ops"]
aliases: ["/docs/troubleshooting/"]
showTableOfContents: true
showBreadcrumbs: true
---

Most problems in a Domus stack show up in one of four logs:
Caddy (routing/TLS), Authelia (login), the service itself, or
`restic-scheduler` (backups). Start with the CLI:

```bash
domus deploy health -e prod                     # what's unhealthy?
domus deploy logs -e prod | grep -i error       # recent errors everywhere
domus deploy logs <service> -e prod             # the one that's upset
```

## SSH works by hand but domus calls the host unreachable

Manual `ssh` connects, yet onboard rows say *"the host key is not
trusted yet"* (or Ansible reports `Host key verification failed`):
automated commands have no terminal, so **they cannot accept a new host
key** — you must connect directly once first.

```bash
ssh cloud-admin@<host> true         # accept the fingerprint, once
# Rebuilt server / reused IP? The stored key now conflicts:
ssh-keygen -R <host>
ssh cloud-admin@<host> true
```

Use the exact identity and port from `project.yaml` (`remote_user`,
`-p remote_port`): known_hosts keys non-default ports as `[host]:port`
entries, and provisioning's own login proof depends on it.

## Services won't start

```bash
domus deploy logs <service> -e dev      # read the failure
domus deploy validate -e dev            # is the compose file even valid?
domus deploy restart -e dev             # ...or a full cycle
```

In `dev`, crashed services **don't auto-restart**. That's intentional,
so you notice. Fix the cause, then `docker compose restart <service>`.
If several services fail at once, suspect a shared dependency: check
the Postgres and Valkey containers first.

## Can't log in

1. **Verify the user exists** in LLDAP. Tunnel to the admin UI:
   `ssh -L 17170:localhost:17170 <remote_user>@<remote_host>` → `http://localhost:17170`
2. **Check the auth logs:**
   ```bash
   domus deploy logs authelia -e prod | grep -i error
   domus deploy logs lldap -e prod
   ```
3. **Clock skew breaks TOTP**: make sure the server (and the phone)
   are time-synced.
4. **Locked out by a bad 2FA setup?** Reset the user's TOTP from the
   Authelia admin path, re-enroll, then re-seed directory users if
   needed: `domus deploy bootstrap -e prod --step lldap-admin`.
5. **Fresh stack, empty directory?** The portal checks LLDAP: if the
   `lldap-admin` seed hasn't run, there are no accounts to find. That
   ordering is a feature: [bootstrap](/docs/how-to/bootstrap-apps/#the-automated-rows).

Remember: with 2FA on, CalDAV/CardDAV clients need an **app-specific
password**, not your login password.

## Certificates

First issuance can take a few minutes after `deploy up`, so give it that
time before treating it as a fault. If a certificate is stuck:

```bash
domus deploy logs caddy -e prod
```

Then match the error to the mode:

| Mode | Likely causes |
| ---- | ------------- |
| **prod (HTTP-01)** | The apex/subdomain records don't point at the server yet ([before-first-deploy law](/docs/how-to/prepare-a-domain/#the-record-shape-before-the-first-deploy)); 80/443 blocked by the provider firewall; DNS still propagating (test with `dig … @1.1.1.1`) |
| **homelab (DNS-01)** | `DESEC_TOKEN` invalid/rotated; zone not actually delegated to deSEC (`dig NS yourdomain.com`); a **stale `_acme-challenge` TXT** left from a failed attempt; delete it in the deSEC portal and retry |

Only once those are ruled out, clear Caddy's cached state:

```bash
docker compose exec caddy rm -rf /data/caddy/certificates
docker compose restart caddy
```

Self-signed `dev` certificates are *expected* to show warnings until
you trust Caddy's internal CA on the client
([why dev is HTTPS anyway](/docs/explanation/why-https-everywhere/)).

## Seafile OIDC: SSL certificate error (dev only)

**Symptoms:** login reaches Authelia but the callback fails; Seafile
logs show `SSLCertVerificationError: certificate verify failed`.

**Cause:** in dev, Caddy serves self-signed certificates, and Python
`requests` inside Seafile doesn't trust Caddy's internal root CA by
default.

**Fix (already applied in the dev compose):** the `caddy_data` volume
is mounted read-only into Seafile and `REQUESTS_CA_BUNDLE` points at
`/caddy_data/caddy/pki/authorities/local/root.crt`, with
`OAUTH_ENABLE_INSECURE_TRANSPORT=false`. If it breaks later:

```bash
docker exec seafile ls -la /caddy_data/caddy/pki/authorities/local/root.crt
docker exec seafile printenv REQUESTS_CA_BUNDLE
```

Production uses Let's Encrypt certificates that are trusted by default,
so no workaround is needed.

## Seafile OIDC: "Client secret did not match"

**Symptoms:** Authelia logs `Client authentication failed... provided
client secret did not match`; Seafile shows "Page unavailable" after
login.

**Cause:** OIDC client secrets are automated: the same plaintext
lives once in the encrypted secrets file and is injected into *both*
Authelia and Seafile at deploy time. A mismatch means the two sides
temporarily disagree: almost always a **stale config or env after a
secret change**, or a secret containing `+` / `/` characters mangled
during Seafile's form post. Failed logins can also create duplicate
Seafile profiles, causing 500s afterward.

**Fix:**

```bash
# 1. Set a URL-safe secret (no +, /, or =)
domus secrets edit -e prod     # SEAFILE_OIDC_SECRET = output of:
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='

# 2. Redeploy so both sides pick up the new value
domus deploy up -e prod
```

If you see "Page unavailable", clear the duplicate profile Seafile
created for that user (its DB, `profile_profile` table, row matching
the user's contact email), then force-recreate `authelia` and
`seafile`.

> Do **not** pre-hash OIDC client secrets; Authelia hashes the
> plaintext internally. The only manual requirement is keeping secrets
> URL-safe.

## Seafile admin

Lost access to Seafile's system admin panel (`/sys/`)? It requires a
staff user. Log in as any account that already has `is_staff`, or
promote one directly in the database:

```bash
docker exec seafile-db mysql -u root -p"$(docker exec seafile-db cat /run/secrets/seafile_db_root_password)" \
  -e "UPDATE ccnet_db.EmailUser SET is_staff=1 WHERE Email='<your-email>';"
```

Remember the `@auth.local` quirk: SSO-created users get a UUID-shaped
internal username, which is expected. Identify people by their
`contact_email`, and delete users from the Users page in `/sys/`.

## Backups failing

```bash
domus secrets decrypt -e prod -y | grep B2_ACCOUNT_ID   # credentials present?
domus backup list -e prod                               # can we reach the repo?
domus deploy logs restic-scheduler -e prod | tail -50   # last run's error
domus backup run -e prod                                # manual retry
```

- **Repository unreachable** is usually a B2 credentials/region problem:
  confirm the key belongs to the account holding the bucket named in
  `RESTIC_REPOSITORY`.
- **Repository *locked*** (wrong password): a `RESTIC_PASSWORD`
  rotation that changed one side only.
- **Prune failures only:** the B2 application key lacks list+delete
  ([prepare B2](/docs/how-to/prepare-backblaze-b2/)).
- **Nothing in the repo at all:** was `backup-init` ever run?
  [run backups: order law](/docs/how-to/run-backups/#order-law).
- Repository password lost entirely:
  [Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/).

## Memory pressure

The stack fits 2 GB, but photo ML workers and databases compete:

```bash
docker stats --no-stream    # find the hog
```

Set the tuning knobs in `project.yaml` so they survive
regeneration (never hand-edit the generated compose; the drift check
and payload sync treat that as a conflict):

```yaml
# environments.<env>.compose — Immich workers on tight hosts
immich_workers: 1
# per-container caps instead of editing compose by hand:
#   environments.<env>.compose.resources.<service>: { memory: …, cpus: … }
#   shared_buffers: 64MB        # Postgres tuning
#   valkey_memory: 256mb        # cache cap
```

When a container hits its cap during startup (Immich jobs, KitchenOwl's
first migration, …), **raise its service in project.yaml**, then run
`domus env generate --all` + `deploy up`. For larger libraries on
beefier hardware the opposite direction works. If memory pressure is
persistent, upgrade the VPS tier or prune old snapshots.

## Getting help

1. **Logs first**: `domus deploy logs <service> -e <env>`
2. **Reproduce in dev**: the dev profile exists precisely so prod
   stays boring
3. **Check the checklist**: `domus status` may already name the open
   row (keys sealed to a different age key, secrets missing, drift)
4. **Search this docs set**: [Reference](/docs/reference/),
   [How-to](/docs/how-to/), [Explanation](/docs/explanation/)
5. **Open an issue** on [GitHub](https://github.com/DazEdword) with
   the service, environment, and the relevant log excerpt
