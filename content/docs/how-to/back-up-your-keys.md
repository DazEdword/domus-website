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

> {{< icon "triangle-exclamation" >}} **Back your keys up as soon as your
> setup is complete:** `domus secrets backup --all`, then do what it
> prints. There is no back door and no rollback: a lost age key makes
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

## The one-command bundle

```bash
domus secrets backup --all
```

That collects the whole list above into one tarball:

- every `.sops/<env>/keys.txt`,
- an offline copy of each `deploy/env/secrets.<env>.enc.yaml`, plus the
  `.sops.yaml` recipient map,
- `credentials/<env>.txt` per env: `RESTIC_PASSWORD`, `B2_ACCOUNT_ID`,
  `B2_ACCOUNT_KEY` (only the ones actually set; the command reads the
  same audit `domus secrets check` uses and warns about the gaps).

The bundle lands in `~/.config/domus/backups` (macOS:
`~/Library/Application Support/domus/backups`), owner-only, never
inside the repo; the filename names the envs it protects and the moment
it was taken (`domus-secrets-backup-<project>-<envs>-<timestamp>.tar.gz`),
and `--out <dir>` moves it elsewhere. A destination inside the project
root is refused. Single environment instead? Drop `--all` and pass
`-e <env>`.

The tarball is **plaintext on purpose**. It holds your private keys and
backup passwords in the clear, and what happens next stays manual:
encrypting it is a decision about *your* personal key, and where the
copies live is a life decision, not a script's. The command's output
lays that out: encrypt, store in two places, verify, shred the
original.

To skip the plaintext stop entirely, pipe the bundle straight into
age:

```bash
domus secrets backup --all -o - | age -r <your-personal-age-pubkey> -o ~/domus-keys.tar.gz.age
```

With `-o -` the tarball is the only thing stdout carries; the warnings
and instructions go to stderr, so whatever sits at the pipe's end sees
clean bytes and nothing ever lands on disk in the clear.

## Verify the backup actually works

An unverified backup is a rumor. Once, immediately, and again whenever
you rotate. Decrypt the bundle and look inside:

```bash
age -d -i ~/.config/age/key.txt ~/domus-keys.tar.gz.age | tar tzf -
# → should list .sops/<env>/keys.txt and credentials/<env>.txt for every environment
```

Restore a `keys.txt` to a temp dir and check it decrypts the vault:

```bash
SOPS_AGE_KEY_FILE=/tmp/restore-test/prod-keys.txt sops \
  deploy/env/secrets.prod.enc.yaml >/dev/null && echo vault opens
```

## If you'd rather do it by hand

Same result, one fewer safety net. From the project root, tar the keys
and encrypt to **your personal age key** (not the environment's; if the
machine dies you need a key you kept). This covers `.sops/` only, so
the restic password and B2 pair must be copied separately, with `domus
secrets decrypt -e <env>` or otherwise:

```bash
# One-time: a personal identity if you don't have one
test -f ~/.config/age/key.txt || { mkdir -p ~/.config/age; age-keygen -o ~/.config/age/key.txt 2>/dev/null; }  # prints the public key

# Bundle the keys
tar czf - .sops | age -r <your-personal-age-pubkey> -o ~/domus-keys.tar.gz.age
```

## The habit, not just the event

Keys degrade in usefulness silently (an environment added later, a
re-key, a rotated restic password) while your bundle stays
yesterday's. Fold it into the cadence in
[Keep it running](/docs/how-to/keep-it-running/): after **any** change
to `.sops/`, vault sealing, or backup credentials, run `domus secrets
backup --all` again and repeat the routine. The monthly
restore-verification already forces the question "would this actually
work?".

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
