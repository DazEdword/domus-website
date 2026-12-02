---
title: "Restore data"
date: 2026-11-24
draft: false
weight: 170
summary: "Restore your own environment, verify another's backups safely, or rebuild from nothing."
tags: ["restore", "restic", "recovery"]
showTableOfContents: true
showBreadcrumbs: true
---

Restores are the reason backups exist. Two commands cover almost every
situation: `domus restore` (your own environment, real volumes) and
`domus restore verify` (any environment's backups, disposable dev
volumes). Everything beyond them is the same idea at larger scale.

> {{< icon "triangle-exclamation" >}} Restores into primary volumes
> **overwrite** them. `-e <env>` names both source and destination: an
> environment can only restore **its own** backups. Before any real
> restore, take a safety-net snapshot of the current state:
> `domus backup run -e <env>`.

## Restore your own environment

```bash
domus restore -e homelab                    # latest snapshot
domus restore -e homelab 4f3a2b91           # pinned snapshot ID/prefix from `domus backup list`
```

The command shows volume sizes and requires a typed confirmation: the
volumes on the other side of that prompt are the family's photos.

## Verify a backup without touching anything

This is the monthly habit, and the only sanctioned cross-environment
path:

```bash
domus restore verify --from prod            # prod's latest snapshot → dev's *_restored volumes
# … inspect: dev's stack comes up pointed at the restored copies;
#     dev's own primary volumes are never touched …
domus restore verify destroy                # tear the sandbox down
```

Browse the restored state exactly like production (web UIs, files,
databases) and discard it when satisfied. A backup that survives this
test is a backup; a `check` that passes only proves the blobs are
intact.

## One file, or one folder, from a snapshot

Full-restore is a hammer. For "that deleted spreadsheet":

```bash
# Narrow restore into a staging path:
docker compose exec restic-scheduler restic restore latest --target /restore \
  --include /data/seafile/...

# Or mount the whole repository read-only and copy what you need:
docker compose exec restic-scheduler restic mount /mnt/backup
ls /mnt/backup/hosts/<host>/snapshots/
# … copy …
fusermount -u /mnt/backup
```

## Full system rebuild

The nuclear option: a dead disk, a replaced server. Because everything
is generated from `project.yaml` and encrypted in the vault, steps 1
to 3 are plain commands:

1. **Provision a fresh host**: [start-a-project](/docs/how-to/start-a-project/)
   isn't needed (the repo has everything);
   [provision the host](/docs/how-to/provision-a-host/) is. The age
   key comes from your [out-of-band backup](/docs/how-to/back-up-your-keys/).
2. **Deploy the stack:** `domus deploy up -e prod`
3. **Restore the volumes:** `domus restore -e prod <snapshot>`
4. **Bootstrap + verify:** `domus deploy bootstrap -e prod`,
   `domus deploy health -e prod`, log in to each service, re-run
   `backup-init`/first `backup run` only if the repository itself is
   gone too.

## If the keys are part of the disaster

- Unknown/rotated `RESTIC_PASSWORD` → the repository won't open;
  snapshots are only as dead as your last backup of it. See
  [Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/).
- Lost age key → [Recover from a lost age key: Cases A/B/C](/docs/how-to/recover-a-lost-age-key/).

Continue with the [maintenance cadence](/docs/how-to/keep-it-running/)
that schedules the next verification.
