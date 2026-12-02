---
title: "Run backups"
date: 2026-11-24
draft: false
weight: 160
summary: "From `backup-init` to the nightly schedule, and how to check a run actually happened."
tags: ["backups", "restic"]
aliases: ["/docs/backups/"]
showTableOfContents: true
showBreadcrumbs: true
---

Backups run daily on `prod`/`homelab` with no human in the loop,
provided you did two human things once: created the B2 bucket with a
list+delete key ([prepare B2](/docs/how-to/prepare-backblaze-b2/)) and
initialized the repository (`backup-init`, part of
[bootstrap](/docs/how-to/bootstrap-apps/#the-automated-rows)). The
strategy and rationale live in
[Backup strategy](/docs/explanation/backup-strategy/).

## Order law

```text
deploy setup → secrets (B2_*) → backup-init (restic init) → backup run → schedule
```

A `backup run` before `backup-init` fails: there is no repository. The
ordering is one arrow in the journey; in practice it's the first thing
that bites.

## First backup, by hand

Right after the stack is up and the repository initialized:

```bash
domus backup run -e prod        # one full snapshot, now
domus backup list -e prod       # it exists
domus backup verify -e prod     # repository integrity (restic check + snapshot listing)
```

The first snapshot of a full photo library takes a while; every one
after it transfers only what changed (restic deduplication), which is
why the daily cadence is affordable.

## The schedule

- **prod:** daily 03:00 + a weekly pass, in your **application
  timezone** (DST-safe), via the generated restic crontab.
- **homelab:** daily 02:00 + weekly; with `backup.local_copy: true`,
  each snapshot also mirrors to the mounted disk (NFS).
- **dev:** disabled by design.

Retention prunes automatically (7 daily / 4 weekly / 6 monthly,
`shared.backup.*`), which is why the B2 key needs delete permission;
pruning is list + delete work.

## Checking a run

```bash
domus backup list -e prod
domus deploy logs restic-scheduler -e prod | tail -50
# the raw equivalents the CLI wraps:
docker compose logs restic-scheduler
docker compose exec restic-scheduler restic snapshots
docker compose exec restic-scheduler restic check
```

Healthy answer to "did last night work?": a snapshot with last night's
timestamp and a `check` that finishes without errors.

## If backups fail

Start with the three usual suspects in [Backups failing in
Troubleshooting](/docs/how-to/troubleshoot/#backups-failing):

- **Repository unreachable:** B2 credentials/region problem → recheck
  `B2_ACCOUNT_ID`/`B2_ACCOUNT_KEY` against the bucket named in
  `RESTIC_REPOSITORY`.
- **Repository locked:** wrong `RESTIC_PASSWORD`, usually a rotation
  that changed one side only.
- **Prune errors despite successful snapshots:** the key lacks
  list/delete.

And when something is *missing* (no snapshots, empty repository, wrong
idea what the password ever was), that's recovery territory:
[restore data](/docs/how-to/restore-data/),
[Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/),
or [Cases A/B/C](/docs/how-to/recover-a-lost-age-key/) for the age key.

## Prove you can recover

`backup run` proves credentials work today; the monthly
`restore verify --from prod` proves you could recover on the day you
need it. See [restore data](/docs/how-to/restore-data/) and the
standing cadence in [keep it running](/docs/how-to/keep-it-running/).
