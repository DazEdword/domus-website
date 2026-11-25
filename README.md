# domus-website

Website and Documentation for Domus Cloud.

Built with [Hugo](https://gohugo.io/) and the
[Blowfish](https://blowfish.page/) theme (v3.9.0, installed as a git submodule
in `themes/blowfish`).

## Prerequisites

- `hugo` **0.164.0+ extended** (Blowfish v3.9.0 requires Hugo >= 0.164.0, <= 0.167.0)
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
- `HUGO_VERSION` is pinned to `0.167.0` (Blowfish v3.9.0's supported
  window) and `GIT_SUBMODULE_STRATEGY=recursive` so the theme is checked
  out during CI builds.

Deploy previews build with `-b $DEPLOY_PRIME_URL` so links resolve correctly
on preview URLs.
