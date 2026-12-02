---
title: "Back up your keys out of band"
date: 2026-11-24
draft: false
weight: 90
summary: "Back up your keys. Really. Please back up your keys!"
tags: ["keys", "age", "restic", "recovery"]
showTableOfContents: true
showBreadcrumbs: true
---

> {{< icon "triangle-exclamation" >}} **Backup your keys as soon as your setup is complete.**
> There is no back door and no rollback: a lost age key makes
> every `secrets.<env>.enc.yaml` it protects permanently unreadable; a
> lost restic password makes every snapshot permanently unreadable.

## What exactly to store

All out of band, meaning **not in the git repo, not on the deployed
server**:

1. **Every environment's age identity key:** the whole `.sops/`
   directory (`.sops/<env>/keys.txt` per environment). This decrypts
   the vault.
2. **The restic password** (`RESTIC_PASSWORD`) and the **B2
   credentials** (`B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY`), per env. This decrypts
   and reaches the backups. If the pair leaks, an attacker reads every
   snapshot; if the restic password is lost, existing snapshots can't be unencrypted.
3. **An offline copy of the current encrypted vault files**
   (`secrets.<env>.enc.yaml`). They're in git, but it helps to keep a snapshot in
   case history gets rewritten or the remote disappears.

Pick at least two: a password manager (with attachments or secure
notes), an encrypted disk kept somewhere physically separate, or
printed and in a safe.

## The quick bundle (README's method)

From the project root, tar the keys and encrypt to **your personal age
key** (not the environment's; if the machine dies you need a key you
kept):

```bash
# One-time: a personal identity if you don't have one
XDG_DATA_HOME="${XDG_DATA_HOME:-$HOME/.local/share}"
test -f "$XDG_DATA_HOME/age/key.txt" || mkdir -p "$XDG_DATA_HOME/age"
age-keygen -o "$XDG_DATA_HOME/age/key.txt" 2>/dev/null   # prints the public key

# Bundle the keys
tar czf - .sops | age -r <your-personal-age-pubkey> -o ~/domus-keys.tar.gz.age
```

Then add `RESTIC_PASSWORD`, `B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY` (grab
them with `domus secrets decrypt -e <env>`, protected environments
ask once) to the same password manager entry or a sibling encrypted
note.

## Verify the backup actually works

An unverified backup is a rumor. Once, immediately, and again whenever
you rotate:

```bash
age -d -i "$XDG_DATA_HOME/age/key.txt" ~/domus-keys.tar.gz.age | tar tzf -
# → should list .sops/<env>/keys.txt for every environment
```

Restore a `keys.txt` to a temp dir and check it decrypts the vault:

```bash
SOPS_AGE_KEY_FILE=/tmp/restore-test/prod-keys.txt sops \
  deploy/env/secrets.prod.enc.yaml >/dev/null && echo vault opens
```

## The habit, not just the event

Keys degrade in usefulness silently (an environment added later, a
re-key, a rotated restic password) while your bundle stays
yesterday's. Fold it into the cadence in
[Keep it running](/docs/how-to/keep-it-running/): after **any** change
to `.sops/`, vault sealing, or backup credentials, refresh and
re-verify the bundle. The monthly restore-verification already forces
the question "would this actually work?".

## Why the order in the journey puts this here

`domus deploy setup` is the moment the key is born; `env generate`
before it is only so setup can copy dev's `.env`. The vault is seeded
with real, working values the same second the key exists. From then
on, everything that can go wrong with the machine (disk, theft, your
own `rm -rf`, a laptop in a lake) only matters if the key did too.
That asymmetry is the entire reason this page is a step of the
journey rather than a footnote.

What to do if you're reading this **after** losing a key:
[Recover from a lost age key (Cases A/B/C)](/docs/how-to/recover-a-lost-age-key/)
or [Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/).
