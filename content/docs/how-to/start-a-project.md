---
title: "Start a project"
date: 2026-11-24
draft: false
weight: 80
summary: "Collect the project wizard's answers, run `domus init`, generate before you scaffold, and get your project repository right."
tags: ["init", "wizard", "git", "project"]
showTableOfContents: true
showBreadcrumbs: true
---

The release binary embeds the
payload (templates + static deploy files); your project is only what
the CLI generates. Run the scaffold phase end to end in the order that
works: `init` → generate → git → setup.

## Before you run init

The project wizard asks ~25 questions and writes **nothing until you accept the
review screen**. Gather the answers first (ten minutes of
cross-checking saves a re-run and fresh keys):

| Answer | Notes |
| ------ | ----- |
| Project name + slug | The name is human-facing; the slug names `/opt/<slug>`, the compose project, every volume, and `<slug>-edge` |
| Hosting model | homelab or VPS ([decide here](/docs/how-to/choose-hosting/)) |
| Primary domain + auth realm | The realm is what the login pages say |
| Admin email | Directory/notification admin |
| **ACME email** | **A real one: Let's Encrypt expiry notices go here** |
| Timezone(s) | Infrastructure stays UTC (`timezone`); your wall clock is `app_timezone` (app day boundaries and the backup window) |
| Service hostnames | Standard set (auth/calendar/contacts/drive/photos/wiki/accounting/shopping/passwords) or custom per service |
| SMTP | **Required.** Host/port/user/from ([the email config and its app password](/docs/how-to/prepare-smtp/)) |
| Family roster | Per member: login id, display name, email, admin?; the wizard also asks the expected user count, which sizes resource tiers |
| Restic repository | `b2:<bucket>` ([the bucket must already exist](/docs/how-to/prepare-backblaze-b2/)); empty disables backups |
| Remote server | host / user / port / directory (`/opt/<slug>`) |
| External services | *(optional)* each app's `container:port` upstream, behind the edge network you'll create later |

## 1. Create the directory and run the project wizard

```bash
mkdir -p ~/my-homecloud && cd ~/my-homecloud
domus init
```

The screens, in order: **Your project** (name, then generated slug:
Enter accepts, typing replaces) → **hosting model** ("Where will this
family cloud live?"; a note explains `dev` is automatic) → **Identity
and network** → **Service hostnames** (standard? one confirm; else a
field per service) → **Outbound mail** (required — configure or defer
with a warning) → **Family accounts** (count,
then per member; existing lists can be kept on re-runs) → **Backups**
→ **Remote server** → **review**.

Re-running `domus init` is safe and idempotent; it pre-fills from the
matching environment's current values. Choose the hosting model the
same way you'd answer the wizard; two hosting environments in one
project means two boxes pretending to be one family cloud.

## 2. Generate before anything else

```bash
domus env generate --all
```

One order dependency to know: `deploy setup` copies `dev`'s generated
`.env` onto the hosting environment and **errors without it**, so
generate first, every time. The command renders the whole
environment-specific tree from `project.yaml`: compose files and
overrides, the Caddyfile (in your TLS mode's variant),
Authelia/AFFiNE/Immich configs, restic crontabs, LLDAP bootstrap
JSON, and the Ansible trees + inventories for provisioning. Managed
files carry a `GENERATED — do not edit` header.

## 3. Git hygiene: private repo, correct contents

```bash
git init
git add project.yaml deploy/            # deploy/ is generated — and committable
git commit -m "Scaffold <project>"
```

- The repo **must be private**: it contains your encrypted vault, your
  domain, your family's emails, and your topology.
- Commit `project.yaml`, the generated `deploy/` (including
  `deploy/env/secrets.<env>.enc.yaml`, which is SOPS-encrypted and
  safe to store), and the templates' drift-check expectations.
- **Never commit `.sops/`**: the age identity keys must stay out of
  git. Verify it's ignored **before the first push**:
  ```bash
  git status --ignored | grep -F '.sops'
  git check-ignore -v .sops/prod/keys.txt    # silent = not ignored!
  ```
- Push to your private remote (GitHub/GitLab/whatever you run).

## 4. Scaffold each environment

```bash
domus deploy setup -e dev        # always: dev exists in every project
domus deploy setup -e prod       # (or homelab) — your hosting environment
```

Per environment this creates the **age identity key**
(`.sops/<env>/keys.txt`), the `.sops.yaml` creation rule, and the
**seeded encrypted vault**: `deploy/env/secrets.<env>.enc.yaml` with
nearly every value randomly minted. The CLI prints a warning about
backing the key up.

## 5. Back up the keys, out of band, right now

Do not defer **[Back up your keys](/docs/how-to/back-up-your-keys/)**.
Lost age key = permanently unreadable secrets; lost restic password =
permanently unreadable snapshots. Everything after this is recoverable;
this is not.

## 6. Fill the human-minted secrets, then re-audit

```bash
domus secrets edit -e prod       # DESEC_TOKEN / SMTP_PASSWORD / B2_* — as applicable
domus secrets check -e prod      # until every required row is set
```

`domus onboard` (onboarding) shows the same derived checklist (config, project,
generation, keys, secrets), confirming the scaffold phase is complete
before you dial a stack. Continue with the
[first-production-deploy tutorial](/docs/tutorials/first-production-deploy/):
it walks host prep, proofs, and deploy in order.
