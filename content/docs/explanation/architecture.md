---
title: "Architecture"
date: 2026-10-19
draft: false
weight: 10
summary: "How Domus Cloud components fit together and how a request reaches your data."
tags: ["architecture", "networking"]
aliases: ["/docs/architecture/"]
showTableOfContents: true
showBreadcrumbs: true
---

At its core, Domus Cloud is a Docker Compose stack designed to run on a single server.
Caddy terminates TLS and routes each subdomain through Authelia
(forward-auth), which authenticates against LLDAP's directory. The apps
share a Postgres instance and a Valkey cache, with MariaDB dedicated to
Seafile. A scheduled backup service manages Restic snapshots for all volumes,
keeping them in an encrypted off-site repository.

## The stack at a glance

{{< mermaid >}}

```mermaid
flowchart TD
    Users(["📱💻 Family devices"])

    subgraph Edge["Edge"]
        Caddy["Caddy<br/>TLS · per-subdomain virtual hosts"]
    end

    subgraph Access["Identity & Access"]
        Authelia["Authelia<br/>SSO portal · TOTP/passkey 2FA · OIDC provider"]
        LLDAP["LLDAP<br/>LDAP user directory"]
    end

    subgraph Apps["Applications"]
        Immich["Immich<br/>photos + ML worker"]
        AFFiNE["AFFiNE<br/>wiki"]
        Firefly["Firefly III<br/>finance"]
        Seafile["Seafile<br/>file sync"]
        Radicale["Radicale<br/>calendar + contacts"]
        KitchenOwl["KitchenOwl<br/>groceries + recipes"]
        Vault["Vaultwarden<br/>password vault"]
    end

    subgraph Extras["User-managed services"]
        Addons["Compose additions"]
        External["Independent Compose (shared network)"]
    end

    subgraph Data["Data Stores"]
        Postgres[("PostgreSQL<br/>VectorChord")]
        Valkey[("Valkey<br/>cache / queues")]
        MariaDB[("MariaDB")]
    end

    subgraph Backup["Backup"]
        direction LR
        Restic["Restic scheduler<br/>daily encrypted snapshots"]
        B2[("Backblaze B2")]
    end

    Users -->|"HTTPS 443"| Caddy
    Caddy -.->|"forward_auth"| Access
    Caddy ==>|"authenticated"| Apps
    Caddy -->|"own vhost"| Extras
    Access -.->|"SSO"| Apps

    Access -->|"config & users"| Postgres
    Immich & AFFiNE & Firefly & Vault --> Postgres
    Immich & Seafile & AFFiNE & Firefly --> Valkey
    Seafile --> MariaDB

    Data -.->|"all volumes"| Backup
    Restic -->|"rest: b2"| B2
```

{{< /mermaid >}}

| Layer | Component | Responsibility |
| ----- | --------- | -------------- |
| Edge | **Caddy** | Automatic HTTPS (plain image or the `-desec` variant), one virtual host per subdomain, forward-auth to the portal |
| Identity | **Authelia** | Single sign-on portal, TOTP/passkey 2FA, OIDC provider, access policies |
| Identity | **LLDAP** | The user/group directory behind every login |
| Apps | **Radicale, Immich, Seafile, AFFiNE, Firefly III, KitchenOwl, Vaultwarden** | Calendar/contacts, photos, files, wiki, finance, groceries, passwords |
| User-managed | **External_services** | Your own apps (media server, home automation, custom services) on their own vhosts (no portal relation except Edge ingress) |
| Data | **PostgreSQL (VectorChord), Valkey, MariaDB** | Shared relational store + vector search, cache/queues, Seafile's own database |
| Resilience | **Restic scheduler** | Daily encrypted snapshots of every volume to Backblaze B2 |
| Dev mail | **Mailpit** | The dev profile's SMTP catcher for testing |
| Observability | **OTel Collector · Prometheus · Loki · Tempo · Grafana** | Metrics, logs, traces, dashboards. Run optionally and independently. |

## Request lifecycle

Every HTTPS request (local or remote) funnels through Caddy's
`forward_auth` to the Authelia portal before an app is reached:

{{< mermaid >}}

```mermaid
sequenceDiagram
    autonumber
    participant U as User browser
    participant C as Caddy
    participant A as Authelia
    participant L as LLDAP
    participant S as Service (e.g. Immich)

    U->>C: https://photos.yourdomain.com
    C->>A: forward_auth (subrequest)
    alt no session
        A-->>U: redirect to auth portal
        U->>A: credentials + TOTP
        A->>L: LDAP bind / group check
        L-->>A: user verified
        A-->>U: session cookie, back to service
    end
    C->>S: reverse_proxy (original request)
    S-->>U: app content
```

{{< /mermaid >}}

Services never manage their own accounts: authentication is delegated to
Authelia via OIDC (Immich, Seafile, AFFiNE, KitchenOwl, Vaultwarden),
header injection (Firefly III), or basic auth over CalDAV/CardDAV
(Radicale). Vaultwarden is the strictest case: SSO is its *only* login
path.
The directory of record is always LLDAP, and the directory itself is
never publicly exposed. If needed, the admin UI can be reached over an SSH tunnel.

## DNS-01 & LAN / remote access

Domus is designed to allow you keeping your server  off the public internet if so you prefer.
In this topology (the homelab model) Caddy runs the `-desec` image, which
completes Let's Encrypt **DNS-01 challenges** through the deSEC API
instead of exposing ports.

That frees your public DNS records to point straight at a **private LAN
IP** (split horizon):

- On the LAN, your router's DNS resolves every `*.yourdomain.com` name
  to the server's private address. All services work by real hostname,
  with valid wildcard certificates, and no hairpin NAT.
- Off-LAN devices open a **WireGuard** tunnel and become "just another
  LAN client": the exact same names resolve to the same private IPs.
- No service is ever listening on a public port.

{{< mermaid >}}

```mermaid
flowchart TD
    LAN(["📱💻 Devices on the LAN"])
    REM(["🌍 Devices off-LAN"])

    subgraph Public["Public DNS"]
        DNS["Zone<br/>A/AAAA *.yourdomain.com → 192.168.10.75<br/>TXT _acme-challenge via deSEC API"]
        LE["Let's Encrypt<br/>DNS-01 validation"]
    end

    subgraph Router["Router network services"]
        RDNS["Router DNS + DHCP<br/>yourdomain.com → 192.168.10.75<br/>for every LAN client"]
        WG["WireGuard<br/>tunnels off-LAN devices in<br/>same names · same private IPs"]
    end

    subgraph Home["Home server"]
        Caddy["Caddy · DNS-01<br/>TLS · per-subdomain virtual hosts"]
        Authelia["Authelia portal<br/>SSO · 2FA"]
        Apps["Radicale · Immich · Seafile · AFFiNE · Firefly III · KitchenOwl · Vaultwarden"]
    end

    LAN -.->|"DNS query"| RDNS
    REM ==>|"tunnel home"| WG
    WG -.->|"now a LAN client"| RDNS
    RDNS ==>|"resolves to private IP"| Caddy

    DNS -.->|"TXT records"| LE
    LE ==>|"wildcard cert"| Caddy

    Caddy -.->|"forward_auth"| Authelia
    Authelia ==>|"authenticated"| Apps
```

{{< /mermaid >}}

Classic VPS deployments are simpler: point `@` and `*` at the public IP
and Caddy uses HTTP-01 validation, but the DNS-01 + WireGuard pattern
means a home server can hold a valid `*.yourdomain.com` certificate
while not expoosing your server to the public internet.
Note that both halves of the homelab picture (the deSEC zone and the router/WireGuard setup)
must be configured **manually**: [set up deSEC](/docs/how-to/set-up-desec/)
and [prepare the homelab network](/docs/how-to/prepare-homelab-network/).

## Data stores

- **PostgreSQL with VectorChord** is shared by Authelia, LLDAP, Immich,
  AFFiNE, Firefly III, and Vaultwarden. The VectorChord extension gives
  Immich's reverse-image search its vector index, so one database serves
  relational and embedding workloads.
- **Valkey** provides the cache and queue layer for Immich, Seafile,
  AFFiNE, and Firefly III.
- **MariaDB** is dedicated to Seafile, which at the time of writing does not offer 
  first-party Postgres support.
- All databases run in **UTC** with no timezone configured; timestamps
  are stored and dumped in UTC so data survives host changes and DST is
  a non-issue for storage. Local time is applied only to the application
  layer (photo timelines, financial day boundaries, cron wall-clock
  schedules) via the `app_timezone` key in `project.yaml`.

## Observability

{{< mermaid >}}

```mermaid
flowchart LR
    subgraph Producers["Instrumented services"]
        Apps["Caddy · Authelia · Immich · Seafile · AFFiNE · cAdvisor"]
    end

    Apps -->|"OTLP gRPC :4317"| Collector["OTel Collector"]
    Collector --> Metrics["Prometheus"]
    Collector --> Traces["Tempo"]
    Collector --> Logs["Loki"]
    Alloy["Alloy<br/>(docker logs)"] --> Logs
    Metrics & Traces & Logs --> Grafana["Grafana"]
```

{{< /mermaid >}}

Instrumented services emit OTLP to a collector that fans out to
Prometheus (metrics), Loki (logs), and Tempo (traces), all visualized
in Grafana. **The stack ships with every environment but starts on
demand** because it costs memory that a small prod box may not have
([how to run it](/docs/how-to/set-up-observability/)). Infrastructure
logs stay in UTC so they correlate cleanly across services (dashboards
render in the viewer's browser timezone anyway).

## Simplifying operations

The stack is designed to be manageable from one place:

- **`project.yaml` is the single source of truth.** Domains, TLS mode,
  SMTP, admin emails, image tags, backup targets, timezone policy,
  resource and log settings, and remote host details all live there.
  That source of truth generates the actual configuration that will be used:
  compose files, Caddyfile, Authelia config, and other artifacts.
  There is a the drift check that warns of hand-edits. Details in
  [project.yaml reference](/docs/reference/project-yaml/).
- **Secrets never enter templates.** Credentials live in one
  SOPS-encrypted YAML per environment, committed to the repo safely,
  and are injected at deploy time (locally) so the target server never
  holds the age key. See [Security model](/docs/explanation/security-model/#secrets-by-design).
