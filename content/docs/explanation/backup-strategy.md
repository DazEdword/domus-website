---
title: "Backup strategy"
date: 2026-11-24
draft: false
weight: 40
summary: "Protecting your data."
tags: ["backups", "restic"]
showTableOfContents: true
showBreadcrumbs: true
---

Backups live in one container: `restic-scheduler` runs alongside the stack,
dumps the databases, snapshots every persistent volume, encrypts
client-side, deduplicates, and pushes the result to Backblaze B2, where it
is retained on a policy.
Verification is part of the tooling, and you can test snapshot recovery
locally with a command.

## Data backups

The snapshots are filesystem-level copies of the Docker volumes:
databases (Postgres, MariaDB), uploaded photos, Seafile libraries, wiki
data, the password vault, app configuration state. Before each
snapshot, `pre-backup.sh`
also takes consistent application-level db dumps, `pg_dump` for the
Postgres databases and `mysqldump` for Seafile's MariaDB databases, which are
then written to `/data/db_dumps` and included alongside the raw volumes
in the same snapshot.
We manage the two layers for redundancy: the raw volume state
lets [a full system restore](/docs/how-to/restore-data/#full-system-rebuild)
rebuild the machine as it was, while the dumps give a
transactionally consistent restore path for any single database even if
its raw volume is captured mid-write.

One caveat on the password vault: its contents are encrypted with each
user's master password, which isn't backed up anywhere. A restore
returns the vault intact, but unlocking it is still up to the member who
set the password.

## Encryption and keys

Snapshots are encrypted client-side with `RESTIC_PASSWORD` before
upload. B2 stores ciphertext only, so the provider, transport, and
anyone reading your bucket never see plaintext. This means:

- A B2 credential leak yields unreadable blobs (still best practice to rotate the key).
- A lost **restic password** means every snapshot already made is gone, forever.
  The bucket may be perfectly intact and its contents are still unreadable.
  Save and protect your restic password. If it's lost, treat the
  snapshots as gone and start a fresh repository (`restic init`, new
  `RESTIC_PASSWORD`), per
  [recover a lost restic password](/docs/how-to/recover-a-lost-restic-password/).

The potential for data loss explains why
[out-of-band backup](/docs/how-to/back-up-your-keys/) insists on
properly keeping `RESTIC_PASSWORD`.

## Cadence and retention

Scheduled backups run in the **application timezone** (`app_timezone`)
to ensure consistency (not the server's UTC). It varies per environment:

- **dev:** disabled.
- **prod:** daily at 03:00 plus a weekly pass. If your VPS supports backups and snapshots, they are recommended as well.
- **homelab:** daily at 02:00, with an optional `backup.local_copy` to a
  mounted disk or NFS share if you'd rather have an unencrypted, on-site backup (recommended).

Retention prunes automatically to keep the repository clean: 7 daily,
4 weekly, 6 monthly snapshots (as per `shared.backup.*` in `project.yaml`).
Pruning needs the B2 key to allow **list and delete**, a write-only key
keeps uploading without pruning ([prepare Backblaze B2](/docs/how-to/prepare-backblaze-b2/)).

## Environment isolation

Each environment restores **only its own backups**: `-e <env>` names
both source and destination, so a prod snapshot cannot be poured into
homelab's volumes by accident. The one sanctioned exception is
`domus restore verify --from <env>`, which restores that environment's data into
dev's disposable `_restored` volumes for local verification, separately from dev's own volumes.
Upon verification, they can be torn down with `domus restore verify destroy`.

An untested backup is an act of faith; we recommend verifying backups every now and then ([restore data](/docs/how-to/restore-data/)).

## Manual backup-related work

The CLI and tooling cover generation, encryption, dedup, scheduling, and
pruning, but some steps can't be fully automated:

1. **First-time initialization**: a repository must exist before the first
   snapshot, so `backup-init` (`restic init`) has to run before the first
   `backup run`. [The onboarding journey](/docs/explanation/onboarding-journey/) places this step in the sequence.
2. **Periodic proof**: a monthly `restore verify --from <homelab/prod>`
   can help spot snapshot problems before they hurt
   ([keep it running](/docs/how-to/keep-it-running/)).
3. **Key safeguarding**: look after your
   `RESTIC_PASSWORD` ([or recover it](/docs/how-to/recover-a-lost-restic-password/)).

More on operating backups: [Run backups](/docs/how-to/run-backups/) and
[Restore data](/docs/how-to/restore-data/).
