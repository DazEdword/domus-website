---
title: "Recover from a lost restic password"
date: 2026-12-01
draft: false
weight: 185
summary: "The one key with no re-issue path: recover the password from your bundle, or start the repository fresh."
tags: ["recovery", "restic", "backups", "lost-key"]
showTableOfContents: true
showBreadcrumbs: true
---

`RESTIC_PASSWORD` encrypts every snapshot client-side before upload
([backup strategy](/docs/explanation/backup-strategy/#encryption-and-keys)).
Unlike the age key, it has no re-key path from the outside: restic can
hold several passwords for one repository (`restic key add`), but only
*from inside* — with the last known password gone, every snapshot
already made is permanently unreadable, even if the bucket is
perfectly intact.

The running stack is unaffected. This is strictly a backup-plane
problem: the services keep serving, and the damage is what a restore
can no longer reach.

> {{< icon "triangle-exclamation" >}} There is no third option.
> Brute-forcing restic encryption is not a recovery plan. If
> `domus restore` fails with a wrong-password error and the bundle has
> nothing, the snapshots are gone — decide fast and start the fresh
> repository. Every day of delay is a day with zero backups.

## Case A: the bundle has the password

The designed path — `RESTIC_PASSWORD` is one of the three things
[out-of-band backup](/docs/how-to/back-up-your-keys/#what-exactly-to-store)
demands you store:

1. Retrieve the password from your password manager or offline copy.
2. `domus secrets edit -e <env>` — set `RESTIC_PASSWORD` back to it
   (skip this if only the *machine* lost it and the vault is intact).
3. `domus deploy up -e <env>` so `restic-scheduler` recreates with it.
4. Prove the repository opens: `domus backup verify -e <env>`, then a
   full `domus restore verify --from <env>`.

If the vault itself is also lost, `RESTIC_PASSWORD` was inside it —
do the [age key recovery](/docs/how-to/recover-a-lost-age-key/) first;
it either recovers the vault (and the password with it) or hands you
this page as the follow-up.

## Case B: the password is gone

Treat every snapshot as gone; nothing makes them readable again. The
recovery is a new repository and closing the window it left:

1. **Mint a new password** and set it in the vault:
   `domus secrets edit -e <env>` → `RESTIC_PASSWORD`
   (e.g. `openssl rand -hex 32`).
2. **Clear the dead repository at B2.** The old blobs can't be pruned
   — retention needs repository access — so they sit in the bucket as
   unreadable garbage you're paying storage on. Delete the bucket's
   *contents*, keep the bucket and its application key
   ([prepare B2](/docs/how-to/prepare-backblaze-b2/)).
3. **Recreate the services** onto the new password: `domus deploy up -e <env>`.
4. **Re-initialize:** `domus deploy bootstrap -e <env>` runs
   `backup-init` (`restic init` inside `restic-scheduler`,
   idempotent). Proof it worked: `domus backup list -e <env>`.
5. **Take the first snapshot the same day:** `domus backup run -e <env>`.
   The empty repository means no dedup baseline: this one transfers
   the full data set, exactly like the first backup ever.
6. **Refresh the bundle**: update the `RESTIC_PASSWORD` entry and
   re-verify it, per the
   [habit section](/docs/how-to/back-up-your-keys/#the-habit-not-just-the-event).

If there is any chance the password *leaked* rather than went missing,
rotate the B2 application key too — bucket contents plus password is
everything an attacker needs to read the family's photos.

## Check before you declare it dead

- Did the repository ever have a second password (`restic key add`)?
  Any surviving one opens the repository; use it to remove the lost
  one (`restic key list`, then `restic key remove <ID>`) and set a
  fresh `RESTIC_PASSWORD` in the vault. The tooling only initializes
  one, so this applies only if you did it by hand.
- On **homelab** with `backup.local_copy: true`, the NFS mirror is
  unencrypted and password-free — it still covers whatever it synced.
  Check it before writing the history off
  ([prepare homelab network](/docs/how-to/prepare-homelab-network/)).
- Check the bundle *again*, in the second location, on a different
  device than the one you lost. Most Case Bs end at step zero.

## What it costs

Case A is an afternoon of careful verification. Case B costs the
snapshot history plus the gap between the last good backup and the
first new one — data written in that window exists in exactly one
copy, so treat step 5 as urgent, not routine. Then
[re-prove recovery](/docs/how-to/restore-data/#verify-a-backup-without-touching-anything)
within days; the restore test is what proves the new repository is
real.

This cost is the entire argument for the
[back-up-your-keys habit](/docs/how-to/back-up-your-keys/). If the age
key is what you actually lost, go to
[Cases A/B/C](/docs/how-to/recover-a-lost-age-key/).
