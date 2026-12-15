# domus-website

Website and Documentation for Domus Cloud.

[![CI](https://github.com/DazEdword/domus-website/actions/workflows/ci.yml/badge.svg)](https://github.com/DazEdword/domus-website/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/DazEdword/domus-website/badge)](https://scorecard.dev/viewer/?uri=github.com/DazEdword/domus-website)

Built with [Hugo](https://gohugo.io/) and the
[Blowfish](https://blowfish.page/) theme (v3.12.0, installed as a git submodule
in `themes/blowfish`).

## Prerequisites

- `hugo` **0.168.0+ extended** (Blowfish v3.12.0 requires Hugo >= 0.168.0, <= 0.171.0)
- `git`

## Setup

```bash
git clone --recurse-submodules git@github.com:DazEdword/domus-website.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Running locally

```bash
hugo server
```

The site is served at `http://localhost:1313/`.

## Building

```bash
hugo --gc --minify
```

Output is written to `public/` (git-ignored).

## Content

- `content/_index.md` — homepage (landing layout; hero copy/CTAs in front matter)
- `content/docs/` — documentation, organized by Diátaxis:
  `tutorials/`, `how-to/`, `reference/`, `explanation/`
- `content/posts/` — blog / announcements
- `content/about.md` — about page

New content:

```bash
hugo new posts/my-post.md
hugo new docs/how-to/my-guide.md   # put it in its quadrant
```

## Configuration

Theme/site config lives in `config/_default/`:

- `hugo.toml` — site settings (`baseURL`, theme, taxonomies)
- `params.toml` — theme options (color scheme, homepage layout, menus, footer)
- `languages.en.toml` — title, description, author/branding
- `menus.en.toml` — header/footer navigation

See the [Blowfish docs](https://blowfish.page/docs/configuration/) for the
full reference. Most options ship commented-out — uncomment to enable.

## Updating the theme

```bash
git submodule update --remote --merge
```

## Deployment (Netlify)

Deploys via `netlify.toml` (auto-detected when the repo is connected to a
Netlify site):

- Build command: `hugo --gc --minify`
- Publish dir: `public/`
- `HUGO_VERSION` is pinned to `0.168.0` (Blowfish v3.12.0's supported
  window) and `GIT_SUBMODULE_STRATEGY=recursive` so the theme is checked
  out during CI builds.

Deploy previews build with `-b $DEPLOY_PRIME_URL` so links resolve correctly
on preview URLs.

## CI & Security

Every PR and push to `main` runs (`.github/workflows/`):

- `ci.yml` — production Hugo build, offline link/anchor check (lychee),
  yamllint of `.github`, plus the security scans from `verify.yml`.
- `verify.yml` — TruffleHog (verified secrets), Trivy filesystem and
  configuration scans; CRITICAL/HIGH findings fail the build.
- `scorecard.yml` — OSSF Scorecard on `main` (push + weekly), results
  published to the badge above.
- `pr-lint.yml` — Conventional Commits PR titles.
- `release.yml` — release-please; Dependabot keeps Actions and the theme
  submodule current.

All third-party actions are pinned to commit SHAs. Security issues: see
[SECURITY.md](SECURITY.md).
