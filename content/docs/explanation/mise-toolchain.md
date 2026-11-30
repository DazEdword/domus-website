---
title: "The three mise files"
date: 2026-11-29
draft: false
weight: 60
summary: "Why Domus uses mise, which mise.toml is which, and how the dev and control-node toolchains stay in lockstep."
tags: ["toolchain", "mise", "contributing"]
showTableOfContents: true
showBreadcrumbs: true
---

Domus shells out to a small set of tools: **sops** and **age** seal and open
your secrets vault, **ansible-core** provisions the host, and **git** plus
**rsync** move files. Getting the same, verified versions of those tools onto
every machine (yours, your contributors', CI) is what
[mise](https://mise.jdx.dev) is for in this project.

This project has three mise files. They sound alike and do very different
jobs, so it's worth keeping them straight.

## Mise files

| File | What it is | Who reads it |
| --- | --- | --- |
| `internal/assets/static/mise.toml` | The **canonical control-node manifest**, embedded in the `domus` binary itself | `domus env generate` (copies it into projects); `domus control check/install`; CI |
| `<your project>/mise.toml` | Your project's control-node contract, generated into every domus project | mise (when you run `domus control install`); `domus control check` compares your machine against it |
| `mise.dev.toml` (domus repo) | The **development** toolchain for hacking *on* domus itself, opt-in, never loaded by default | contributors and CI, only with `MISE_ENV=dev` |

## How operators use it

After `domus init` and `domus env generate`, the project carries a `mise.toml`
pinning exact, tested versions of sops, age, and ansible-core, installed from
their verifiable GitHub releases (`github:` backend) and an isolated Python
venv (`pipx:` backend), never from loose package-manager channels:

```bash
domus control check      # verify this machine against the project's pins
domus control install    # realize them via mise (git/rsync come from your OS)
domus control uninstall  # remove exactly what was installed within the mise sandbox
```

The design rationally is as follows:

- **Resolution is mise first, PATH second.** `check` judges the exact binaries
  domus subprocesses will run: mise's own install metadata, not a binary's
  self-report. A native copy of a pinned tool (say, an old `brew` sops) is
  reported as a shadow, never as a pass.
- **mise itself stays yours.** domus verifies it and points at the official
  bootstrap, but never pipes an installer into your shell. And `git`/`rsync`
  deliberately remain system packages: mise must not own them, and
  `domus control uninstall` therefore never affects them.
