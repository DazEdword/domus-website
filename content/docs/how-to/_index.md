---
title: "How-to Guides"
date: 2026-10-19
draft: false
weight: 20
description: "Task-oriented guides: each one answers a concrete question and ends when the task is done."
summary: "Step-by-step guides for every concrete task, including the human-only steps the CLI cannot automate."
---

A how-to guide addresses a **task**: "I need to do X." It assumes some
familiarity, gives you the steps in the order that works, and stops when
the task is done. Each guide here exists because a step of the
[onboarding journey](/docs/explanation/onboarding-journey/) needs a
human: an account, a decision, a record at your registrar that no
command can make for you.

## Accounts, assets, and decisions

- [Choose your hosting model](/docs/how-to/choose-hosting/): homelab vs VPS, one home per project
- [Register and point a domain](/docs/how-to/prepare-a-domain/): registrar requirements and the records that must exist **before the first deploy**
- [Set up deSEC for DNS-01 certificates](/docs/how-to/set-up-desec/): account, zone, NS delegation, DS record, API token (homelab path)
- [Prepare SMTP credentials](/docs/how-to/prepare-smtp/) (**required**): provider endpoints (Fastmail/Gmail/Proton/Zoho), app-password quirks, the handshake check, SPF/DKIM
- [Create the Backblaze B2 bucket](/docs/how-to/prepare-backblaze-b2/): one for your hosting environment (dev needs none), key with list+delete
- [Prepare SSH access](/docs/how-to/prepare-ssh/): keypair, root SSH on port 22, the `~/.ssh/config` block, both before **and after** provisioning
- [Prepare the homelab network](/docs/how-to/prepare-homelab-network/): static LAN IP, router DNS, WireGuard, NFS backup share

## Building and running the stack

- [Start a project](/docs/how-to/start-a-project/): the project wizard's answers, `domus init`, generating before setup, git hygiene
- [Back up your keys out of band](/docs/how-to/back-up-your-keys/): the single most consequential non-automatable step
- [Manage secrets](/docs/how-to/manage-secrets/): what only a human can mint, editing, auditing, rotating
- [Provision the host](/docs/how-to/provision-a-host/): rent the box, run the playbook, survive the port change
- [Deploy an environment](/docs/how-to/deploy-an-environment/): pre-deploy proofs, first deploy, the update loop
- [Finish first startup (bootstrap)](/docs/how-to/bootstrap-apps/): what `domus deploy bootstrap` automates and how the checklist verifies it
- [Sign off the stack](/docs/how-to/sign-off-the-stack/): the post-deployment instance administrator checklist
- [Invite your family](/docs/how-to/invite-your-family/): temporary passwords, 2FA enrollment order, growing the roster
- [Reset a password without email](/docs/how-to/reset-a-password-break-glass/): break-glass only — tunnel to LLDAP and write it by hand until (not instead of) configuring SMTP
- [Connect devices](/docs/how-to/connect-devices/): phones, laptops, calendar clients, WireGuard profiles

## Backups and recovery

- [Run backups](/docs/how-to/run-backups/): first backup, schedules, checking runs
- [Restore data](/docs/how-to/restore-data/): in-place restores, cross-environment verification, full rebuild
- [Recover from a lost age key](/docs/how-to/recover-a-lost-age-key/): Cases A, B, and C. Learn them before you need them
- [Recover from a lost restic password](/docs/how-to/recover-a-lost-restic-password/): the one key with no re-issue path

## Day two and beyond

- [Set up observability](/docs/how-to/set-up-observability/): the OTel stack, Grafana over SSH, datasource checks
- [Keep it running](/docs/how-to/keep-it-running/): cadences, image bumps, binary upgrades, key hygiene
- [Troubleshoot](/docs/how-to/troubleshoot/): known failure modes and fixes
