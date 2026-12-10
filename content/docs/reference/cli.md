---
title: "CLI Reference"
date: 2026-10-19
draft: false
weight: 10
summary: "CLI commands, flags, environment variables, and configuration."
tags: ["cli", "reference"]
aliases: ["/docs/cli-reference/"]
showTableOfContents: true
showBreadcrumbs: true
---

The `domus` CLI is the main tool managing a Domus Cloud
deployment: project creation, configuration, deployment, secrets, backups, and provisioning.

## Getting help: the CLI documents itself

You don't need to memorize a reference to use domus: every command is self-describing. This documentation covers some of the CLI basics, for in depth help refer to the CLI itself.

```bash
domus --help                 # which groups exist and what they do
domus deploy --help          # one group: its verbs and their one-liners
domus deploy up --help       # one verb: full description, every flag + default
domus help deploy up         # same thing, spelled differently
```

Help renders through the CLI's own styled output; add `--plain` for ANSI-free text.

## Global behavior

| | |
| --- | --- |
| Project discovery | Searches upward from the current directory for `project.yaml`; override with `--dir` |
| Environment selection | `-e, --env <name>` (default `dev`); falls back to the project's activated default (`domus env activate`) |
| Output | Styled (lipgloss) by default; `--plain` for ANSI-free, script-friendly text; `--theme light\|dark\|auto` |
| Execution location | Remote environments deploy over SSH; `--local` forces local execution |
| User config | `--config <path>`; default `~/.config/domus/config.yaml` (macOS: `~/Library/Application Support/domus/config.yaml`) (see `domus config`) |

## Confirmations and automation flags

Two automation flags exist, on different surfaces; they are not interchangeable:

| Flag | Applies to | Semantics |
| ---- | ---------- | --------- |
| `--yes` | `domus onboard` / `domus deploy bootstrap` | Accepts **proposed automatable steps**, but never skips a confirmation gate: the confirmations stay interactive. |
| `--force` (`-y`) | Individual verbs | Skips that verb's confirmation **deliberately** — the escape hatch for scripted automation. |

The CLI confirms before damage or exposure ([what "protected" means](/docs/reference/environments/#what-protected-means)):

| Gate | Where it fires |
| ---- | -------------- |
| Protected-environment confirmation | `deploy up`, `deploy down`, `deploy restart`, `deploy bootstrap`, `secrets edit`, `secrets decrypt` on `prod` and `homelab` |
| Plaintext-exposure confirmation | Before vault values are decrypted and printed |
| Typed-word confirmation | `deploy destroy` and `domus restore`, in **every** environment including dev — the volumes do not undelete |

For scripts and CI: `domus secrets check -e prod` is read-only, never prints
values, and exits non-zero with `--strict` when a required secret is unset.
In a non-interactive terminal `domus onboard` degrades to the plain checklist
rather than answering prompts for you.

## Top-level commands

```bash
domus init                        # the project wizard: collects answers, writes project.yaml (first step of any project)
domus onboard                     # onboarding: guided checklist through every incomplete stage
domus status                      # onboarding progress, derived from the artifacts themselves
domus upgrade                     # refresh tool-managed deploy/ files after installing a new CLI binary
domus version                     # print version information
```

`domus onboard` is idempotent: progress is ascertained programmatically from files.

## `domus env`: environments and generation

```bash
domus env list                            # environments defined in project.yaml
domus env get prod                        # full configuration for one environment
domus env activate prod                   # set this project's default env (stored per checkout)
domus env generate                        # render deploy/ files for the active env
domus env generate --all                  # render every environment
domus env generate --check --all          # report drift against project.yaml/payload, write nothing (CI)
domus env generate --force                # overwrite local edits to managed files instead of keeping them
domus env generate --adopt                # keep local edits and record them as the new baseline
```

> {{< icon "triangle-exclamation" >}} **Order dependency:** generate
> **before** `domus deploy setup`; setup copies `dev`'s generated `.env`
> onto the hosting environment and errors without it.

## `domus config`: the user config file

This is **not** the deployment; it is the CLI's own preferences. Every
key has a default, so skipping it is never a failure.

```bash
domus config init                         # create the file with documented defaults
domus config set                          # edit interactively
domus config set theme dark               # set one key and value
domus config edit                         # open the file in $VISUAL/$EDITOR
domus config remove                       # delete the file (asks first)
```

## `domus deploy`

```bash
domus deploy setup -e prod                # scaffold: age key + SOPS rule + seeded encrypted vault
domus deploy up -e prod                   # render + sync + compose up (local or over SSH)
domus deploy up -e prod --no-wait         # don't poll for healthy containers afterwards
domus deploy down -e prod                 # stop services, preserve data
domus deploy restart -e prod              # restart everything without pulling
domus deploy destroy -e prod              # tear down AND delete volumes (type the word destroy to confirm)
domus deploy ps -e prod                   # service status table (--raw for unmediated compose output)
domus deploy health -e prod               # health check (exits non-zero when unhealthy)
domus deploy logs -e prod                 # follow all logs
domus deploy logs immich-server -e prod   # one service's logs
domus deploy shell authelia -e prod       # shell inside a service container
domus deploy validate -e prod             # validate rendered compose files without touching the stack
```

Transport is chosen from `remote_host` in `project.yaml`: with it set, the CLI decrypts secrets **locally** and injects them over SSH (the server never holds the age key); with it unset, commands run on the current machine. Force local execution with `--local`. Full explanation
in [Deployment transport](/docs/how-to/deploy-an-environment/#transport).

### `domus deploy otel`: the observability stack

Manual start/stop in **any** environment; it is not part of `deploy up`.

```bash
domus deploy otel up -e prod              # start collector, Prometheus, Loki, Tempo, Grafana
domus deploy otel down -e prod            # stop it
domus deploy otel logs -e prod            # follow logs (default: grafana)
```

See [Set up observability](/docs/how-to/set-up-observability/).

## `domus secrets`

```bash
domus secrets edit -e prod                # decrypt → $EDITOR → re-encrypt on save (SOPS stays the only writer)
domus secrets decrypt -e prod             # print decrypted values to stdout
domus secrets encrypt -e prod             # create-only bootstrap of the vault (refuses to overwrite)
domus secrets check -e prod               # audit which required secrets are set — read-only, never prints values
domus secrets check -e prod --strict      # additionally exit non-zero when any required secret is unset
domus secrets backup --all                # bundle age keys + vault copies + backup creds, print the safekeeping routine
domus secrets backup --all -o - | age -r <personal-key> -o keys.tar.gz.age   # pipe to age, nothing touches disk
```

`secrets backup` writes to `~/.config/domus/backups` by default (macOS:
`~/Library/Application Support/domus/backups`) and
refuses to place the plaintext bundle inside the repo; `--out <dir>`
overrides. All values live in `deploy/env/secrets.<env>.enc.yaml` (SOPS + age). Losing the age key at `.sops/<env>/keys.txt` is unrecoverable. [Read this before you skip the backup](/docs/how-to/back-up-your-keys/). What each key means is in [Secrets vocabulary](/docs/reference/secrets/).

## `domus backup` / `domus restore`

```bash
domus backup run -e prod                  # trigger a backup now
domus backup list -e prod                 # list snapshots
domus backup verify -e prod               # repository integrity (restic check + snapshot listing)

domus restore -e homelab                  # latest snapshot → own volumes (overwrite; typed confirmation)
domus restore -e homelab 4f3a2b91         # pin a snapshot ID/prefix from `backup list`
domus restore verify --from prod          # prod backup → disposable dev _restored volumes
domus restore verify destroy              # tear down the _restored volumes
```

Each environment restores only its own backups; `restore verify --from` is the one sanctioned cross-environment path. Details in [Restore data](/docs/how-to/restore-data/).

## Environment variables

Every persistent flag has an env var and an optional user-config entry:

| Variable | Flag | Purpose |
| -------- | ---- | ------- |
| `DOMUS_DIR` | `--dir` | Domus project root |
| `DOMUS_ENV` | `-e` / `--env` | Target environment |
| `DOMUS_PLAIN` | `--plain` | ANSI-free output |
| `DOMUS_THEME` | `--theme` | `light` / `dark` styled output |
| `DOMUS_LOCAL` | `--local` | Force local execution even when `remote_host` is set |

A handful of variables are read **directly**, by design. They belong to other tools or the OS, not to Domus:

| Variable | Read by | Why it stays external |
| -------- | ------- | --------------------- |
| `SOPS_AGE_KEY_FILE` | secrets + env loader | Standard SOPS variable; the `sops` binary honors the same name |
| `EDITOR` / `VISUAL` | secrets + config editors | The universal "which editor?" convention |
| `NO_COLOR` | output renderer | Cross-tool standard honored by hundreds of CLIs |

The rule of thumb: Domus's own knobs use `DOMUS_*`; variables owned by
SOPS, the terminal, or the OS are read as-is, so the CLI stays
compatible with the ecosystem around it. The user config location is not
one of them: it is the OS-standard home from Go's `os.UserConfigDir`
(`~/.config` on Linux, `~/Library/Application Support` on macOS), with
`--config` as the per-invocation override.
