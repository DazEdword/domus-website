---
title: "Keep it running"
date: 2026-11-24
draft: false
weight: 200
summary: "Day-two obligations as cadences: backups proven, keys fresh, images bumped, and the standing duties nobody automates for you."
tags: ["day-2", "maintenance", "cadence"]
showTableOfContents: true
showBreadcrumbs: true
---

Domus automates the deployment; the *operating* is a handful of
habits, cheap on a schedule and expensive when forgotten. This page is
the standing list: put the monthly rows in a calendar with the family
name on it. That's the trick that works.

## The cadences

| Interval | Task | Prove it |
| -------- | ---- | -------- |
| Daily | Nightly backup completes | `domus deploy logs restic-scheduler -e <env> \| tail`; or the health row you already watch |
| Weekly | Snapshots exist; disk + log headroom | `domus backup list -e <env>`; `docker stats --no-stream` |
| Monthly | **Test a restore** | `domus restore verify --from prod`, inspect, `restore verify destroy` |
| Monthly | Rotate through anything exposed | Anyone who left? LLDAP removal. Leaked SMTP/B2 keys? Rotate at source |
| Quarterly | Image bumps, access-log review, performance pass | The update loop below |
| Quarterly | Refresh + **re-verify** the out-of-band key backup | See [back up your keys](/docs/how-to/back-up-your-keys/#verify-the-backup-actually-works) |

The one-line version: **if the last restore test is older than the
photo archive you care about, test it this week.**

## Config and image updates

Same loop as every change you've ever made, which is the point of a
generated stack:

```bash
$EDITOR project.yaml       # bump tags under shared.images, change limits, add a member
domus env generate --all
git diff && git commit
domus deploy up -e <env>
domus deploy health -e <env>
```

CI-side drift check keeps you honest: `domus env generate --check --all`
fails on any generated file edited by hand.

**New CLI binary installed?** Refresh the tool-managed deploy files to
match it:

```bash
domus upgrade
```

## Environment ergonomics

One default per checkout, so `-e` stops being muscle memory:

```bash
domus env activate prod        # stored for this project directory only
domus env list                 # what's defined
# -e still overrides per command; DOMUS_ENV too
```

## Key and credential hygiene

- **After any exposure** (laptop gone, collaborator left, a secret in
  a screenshot), rotate at the source: SMTP app password, B2 key,
  then the vault
  ([manage secrets](/docs/how-to/manage-secrets/#rotating-a-secret)).
- **After any re-key or new environment:** refresh the
  [out-of-band bundle](/docs/how-to/back-up-your-keys/) and re-verify
  it opens.
- **Know the recovery cases before you need them:**
  [age key A/B/C](/docs/how-to/recover-a-lost-age-key/) and the
  [restic password paths](/docs/how-to/recover-a-lost-restic-password/).
  The 20 minutes of
  reading now is the difference in how the bad night goes.
- **OIDC secrets:** URL-safe only (no `+ / =`). Authelia hashes for
  you.

## Monitoring that takes no effort

```bash
domus deploy health -e prod                     # script it, cron it, alert on exit code
domus deploy logs -e prod | grep -i error       # the ten-second gut check
domus status                                    # onboarding verdicts, still true today
```

The Grafana stack is there when curiosity or an incident strikes.
[Start it on demand](/docs/how-to/set-up-observability/).

## People changes

New family member or a departing teen: the declarative roster is
`lldap.users` in `project.yaml` → generate → deploy →
`bootstrap --step lldap-admin`. The interactive path (tunnel + UI) and
removal notes are in
[invite your family](/docs/how-to/invite-your-family/).
