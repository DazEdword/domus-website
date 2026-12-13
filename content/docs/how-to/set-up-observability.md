---
title: "Set up observability"
date: 2026-11-24
draft: false
weight: 190
summary: "Start the OTel stack on demand, reach Grafana over an SSH tunnel, and prove the datasources answer."
tags: ["observability", "grafana", "otel"]
showTableOfContents: true
showBreadcrumbs: true
---

The metrics/logs/traces stack (OTel Collector → Prometheus, Loki,
Tempo → Grafana, with Alloy shipping container logs) ships with every
environment but starts **on demand**: `domus deploy up` never pulls it
up, in any profile. You decide when telemetry is worth its memory. The
plumbing is generated and preconfigured, so what you run is just the
commands and the SSH tunnel.

## Start it

```bash
domus deploy otel up -e prod
domus deploy otel logs -e prod            # follows grafana by default
domus deploy otel down -e prod            # done for now — data survives in its volumes
```

## Reach Grafana: SSH tunnel

Grafana is not exposed publicly, so port-forward through the same SSH
you deploy over:

```bash
ssh -L 3000:localhost:3000 cloud-admin@<remote_host>
# then open http://localhost:3000
```

Log in with the admin pair from the vault:

```bash
domus secrets decrypt -e prod | grep -E 'GRAFANA_ADMIN_USER|GRAFANA_ADMIN_PASSWORD'
```

(`GRAFANA_ADMIN_USER` defaults to `admin`; the password was generated
with the rest of the vault. Treat it as a credential worth putting in
your [out-of-band backup](/docs/how-to/back-up-your-keys/) if you use
it daily.)

## Prove it: the datasource rows

These checks are the `observability-datasources` guidance row of the
[sign-off table](/docs/how-to/sign-off-the-stack/#observability), and they
verify everything here:

1. **Connections → Data sources**: Prometheus and Loki are
   pre-configured; both must **Save & test** green.
2. Explore → Prometheus: query `up`; a series list means the
   collector is feeding Prometheus.
3. Explore → Loki: any container's log stream (`{container="caddy"}`
   or via the service selector) proves the log path.
4. Dashboards: the provisioned set renders with data (request rates,
   container memory, error logs).

If datasources hang: check the collector is running
(`domus deploy otel logs collector -e prod`), then Prometheus and Loki
themselves with `docker compose ps`. Telemetry only exists while
`otel up` has it running; a `down`'d stack tests grey until it's
started again.

## What the stack sees

Instrumented services emit OTLP to the collector, which fans out:
Prometheus (metrics), Loki (logs, also via Alloy reading container
logs), Tempo (traces). See the
[architecture diagram](/docs/explanation/architecture/#observability).
Infrastructure logs stay in UTC and correlate cleanly; dashboards
render in your browser's timezone regardless.

## When to run it

Permanent is fine on the homelab box (it has the headroom); on a 2 GB
prod VPS, start it for the month you're tuning something (incident,
memory pressure, a new photo library) and `down` it after. The data
volumes keep history across restarts, so this cycle costs you
continuity, not capacity.
