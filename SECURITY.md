# Security Policy

Domus Cloud is a project built with privacy, transparency, and security in
mind. Any security reports will get priority treatment.

This policy covers the **website and documentation repository**. The `domus`
CLI and the stack it ships are covered by the
[domus security policy](https://github.com/DazEdword/domus/blob/main/SECURITY.md).

## Supported Versions

Only the **latest `main`** of this site is deployed and supported. Fixes ship
forward with the next release (release-please tags from `main`); older site
releases are not backported.

## Reporting a Vulnerability

Use **private vulnerability reporting** on GitHub: open a report from the
[security tab](https://github.com/DazEdword/domus-website/security/advisories/new).
The report is visible only to you and the maintainer, and you can collaborate
on a fix privately. If GitHub is unavailable to you, email
support@domuscloud.cc. Please don't include live secrets in the first
message; describe the issue and we'll arrange a channel.

Please **don't** open a public issue, PR, or discussion with the details
before triage.

## Scope

**In scope** — findings you can report through the channel above:

- The published site itself (domuscloud.cc): anything injectable in the
  rendered pages, or a regression in the security headers set in
  `netlify.toml` (CSP, HSTS, frame-ancestors, …).
- The CI/CD pipeline and the GitHub settings of this repository: anything
  that could let a contributor or a fork poison `main`, the released
  content, or the deploy — including unpinned or over-privileged workflow
  steps and the `pull_request_target`-style token exposures we guard
  against.
- Documentation that would, if followed verbatim, ship an insecure setup
  (weak defaults, plaintext secret handling, exposed management ports).
  These are usually fixable as ordinary issues; report privately if a
  public issue would itself be a roadmap for attackers.

**Out of scope**:

- Vulnerabilities in upstream services (Immich, Seafile, Caddy,
  Authelia, …) or in the Blowfish theme — report those to their projects.
- Vulnerabilities in the `domus` CLI or generated stacks — report those in
  the [domus repository](https://github.com/DazEdword/domus/security/advisories).
- Contentions about wording, styling, or the deployment choices of your own
  instance after you changed it.

## Scanning Posture

Every PR and push to `main` runs: TruffleHog (verified-secret scan), Trivy
filesystem and configuration scans (CRITICAL/HIGH fail the build), a Hugo
production build with an offline link/anchor check, and yamllint. OSSF
Scorecard runs on pushes to `main` and weekly, publishing results.
Dependabot opens update PRs for GitHub Actions and the theme submodule.
A finding from those scans is a normal bug — open a regular issue, not a
private report.
