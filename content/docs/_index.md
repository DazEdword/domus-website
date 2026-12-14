---
title: "Documentation"
date: 2026-10-19
draft: false
description: "Documentation for Domus Cloud."
summary: "Guides and reference material for running Domus Cloud."
---

This is the main knowledge base for Domus. The docs are organised
as per the [Diátaxis framework](https://diataxis.fr/):

## [Tutorials](/docs/tutorials/)

Guided lessons you follow end to end with the purpose of leaning; they end with something working.

1. **[Getting Started](/docs/tutorials/getting-started/)**. Your first local working stack in ~15 minutes.
2. **[First Production Deploy](/docs/tutorials/first-production-deploy/)**. A more manual alternative to `domus onboard`.

## [How-to Guides](/docs/how-to/)

Concrete tasks with clear goals in ordered steps. This includes some
**manual steps** that we can't automate for you, such as setting up accounts, managing records, and other
habits and best practices ([why that matters](/docs/explanation/onboarding-journey/#the-human-only-steps-are-the-point)):

- Before anything runs: [hosting model](/docs/how-to/choose-hosting/), [domain](/docs/how-to/prepare-a-domain/), [deSEC](/docs/how-to/set-up-desec/), [SMTP](/docs/how-to/prepare-smtp/), [B2](/docs/how-to/prepare-backblaze-b2/), [SSH](/docs/how-to/prepare-ssh/), [homelab network](/docs/how-to/prepare-homelab-network/) guides.
- Building: [start a project](/docs/how-to/start-a-project/), [back up keys](/docs/how-to/back-up-your-keys/), [secrets](/docs/how-to/manage-secrets/), [provision](/docs/how-to/provision-a-host/), [deploy](/docs/how-to/deploy-an-environment/), [bootstrap](/docs/how-to/bootstrap-apps/), [sign-off](/docs/how-to/sign-off-the-stack/).
- Running & Operating: [family rollout](/docs/how-to/invite-your-family/), [break-glass password resets](/docs/how-to/reset-a-password-break-glass/), [devices](/docs/how-to/connect-devices/), [backups](/docs/how-to/run-backups/), [restores](/docs/how-to/restore-data/), [lost age keys](/docs/how-to/recover-a-lost-age-key/), [lost backup keys](/docs/how-to/recover-a-lost-restic-password/), [observability](/docs/how-to/set-up-observability/), [maintenance](/docs/how-to/keep-it-running/), [troubleshooting](/docs/how-to/troubleshoot/).

## [References](/docs/reference/)

Accurate descriptions and in-depth information:

- [CLI](/docs/reference/cli/)
- [project.yaml](/docs/reference/project-yaml/).
- [secrets glossary](/docs/reference/secrets/).
- [services](/docs/reference/services/).
- [environment profiles](/docs/reference/environments/).

## [Explanation](/docs/explanation/)

Understanding architectural and design decisions, and why things work in a given way:

- [architecture](/docs/explanation/architecture/).
- [the onboarding journey & sequencing rules](/docs/explanation/onboarding-journey/).
- [security model](/docs/explanation/security-model/).
- [backup strategy](/docs/explanation/backup-strategy/).
- [why HTTPS everywhere](/docs/explanation/why-https-everywhere/).

> {{< icon "circle-info" >}} Convention used throughout these docs: `yourdomain.com`
> stands for your own domain, `<server>` for your host's address, and
> `your-username` for one of the accounts in your directory.
