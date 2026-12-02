---
title: "Create the Backblaze B2 bucket"
date: 2026-11-24
draft: false
weight: 50
summary: "One bucket for your hosting environment, an application key that may list and delete, and where the key pair goes."
tags: ["b2", "backblaze", "restic"]
showTableOfContents: true
showBreadcrumbs: true
---

Off-site backups need somewhere off-site to live. The default and documented target is Backblaze B2: restic writes encrypted snapshots to a bucket and retention pruning forgets old ones. The account setup is manual:

## 1. One bucket for your hosting environment

Sign up at backblaze.com and create **one bucket**: `your-project-prod`
or `your-project-homelab`, whichever hosting environment you chose. A
project runs one hosting environment ("one home per project"), and dev
needs no bucket at all since restic is disabled there by design. You
are not provisioning for a prod-plus-homelab future you don't plan to
run.

The rule that matters is an isolation policy: environments never
*share* a bucket. Each environment restores only its own backups
([why](/docs/explanation/backup-strategy/#environment-isolation)), and
sharing a bucket would turn that policy into a naming convention,
which rots; retention pruning also stays environment-shaped, so a
homelab's daily 02:00 cadence can't collide with prod's. If you ever
do bring up a second backup-enabled environment, it gets its own
bucket.

Bucket name goes into `project.yaml` as the restic repository URL:

```text
b2:your-project-prod
```

(`b2:<bucket>[:<path-prefix>]`. The `b2:` prefix is what makes the
credential keys required.)

## 2. Make an application key with list + delete

In B2 → App Keys → **Add a new application key**:

- **Capability: Read and write**, not "upload only".
- Confirm the permissions include **listBuckets/listFileNames and
  deleteFile**: restic *forgets and prunes* old snapshots, which is
  list + delete work. A write-only key uploads happily forever, then
  the nightly prune fails, then the bucket and your patience grow
  without bound. The CLI never enforces this permission detail.
- (Optional) restrict the key to the one bucket: least privilege
  works fine here.

## 3. Record the pair

The key screen shows a **keyID** and an **applicationKey**. This is
the only time the latter is visible. They become vault entries, not
`project.yaml` entries:

| Value | Vault key |
| ----- | --------- |
| keyID | `B2_ACCOUNT_ID` |
| applicationKey | `B2_ACCOUNT_KEY` |

Fill them with `domus secrets edit -e <env>` alongside `SMTP_PASSWORD`
(and `DESEC_TOKEN` on homelab), see
[manage secrets](/docs/how-to/manage-secrets/).
Until both are set, `domus secrets check` keeps the keys row open for a
`b2:` repository, and the first `domus backup run` (or `backup-init`)
fails to reach the repository.

## 4. Include them in the out-of-band backup

These two values plus `RESTIC_PASSWORD` are the backup-critical trio:
the age keys decrypt the vault, but the vault still needs the **B2
pair and restic password** for snapshots to be readable, and the
restic password has no reset path at all. Put them into the same
out-of-band ritual as the age keys
([back up your keys](/docs/how-to/back-up-your-keys/)); rotate them at
B2 any time you suspect exposure ([keep it running](/docs/how-to/keep-it-running/)).

## Cost reality

Storage is ~$6/TB/month; with restic dedup, a mostly-stable photo
library barely moves day to day. Expect low single digits for a family
cloud, not the scary number you'd get from "raw library size × daily ×
365".

Next: [Prepare SSH access](/docs/how-to/prepare-ssh/).
