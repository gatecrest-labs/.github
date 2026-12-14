# Shared security checks

One reusable workflow, [`.github/workflows/security.yml`](../.github/workflows/security.yml),
runs the same security checks in every public gatecrest-labs repository. Each repository
calls it from a small `.github/workflows/security-checks.yml`, so a change here reaches all
of them at once.

## What it checks

| Check | When it runs | What it does |
| --- | --- | --- |
| **CodeQL** | Pull requests, pushes to the main branches, Mondays, by hand | Static analysis of Python, JavaScript and the workflow files themselves. Results go to the repository's **Security → Code scanning** page. Skipped on Dependabot pull requests. |
| **Secret scan (gitleaks)** | Same | Looks for keys, tokens and passwords. A pull request scans its own commits, a push scans the pushed commits, and the weekly and manual runs scan the files as they are now (not the whole history). Values are redacted in the log. A repository's own `.gitleaks.toml` is used when present. |
| **Dependency review** | Pull requests | Flags a new or upgraded dependency with a known vulnerability of high or critical severity. Needs the repository's dependency graph turned on; until it is, the check passes with a warning. Turn it off with `dependency-review: false` in a repository with no packages. |

GitHub does not run a workflow from the `.github` repository in other repositories by
itself, so the caller file in each repository is what turns the checks on. Organization-wide
required workflows and rulesets need a paid plan; this approach works on the free plan.

## Warn first, block later

The checks start **non-blocking**: a possible secret or a vulnerable dependency shows as a
warning in the run's summary and the check still passes, so existing pull requests are not
held up. CodeQL findings appear as code scanning alerts either way.

When a repository is clean, make the checks blocking by adding `blocking: true` to its caller:

```yaml
    with:
      blocking: true
```

## Adding the checks to a repository

Create `.github/workflows/security-checks.yml`:

```yaml
name: Security checks

on:
  pull_request:
  push:
    branches: [main, development]
  schedule:
    - cron: "23 7 * * 1" # Mondays 07:23 UTC
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: security-${{ github.ref }}
  cancel-in-progress: true

jobs:
  security:
    uses: gatecrest-labs/.github/.github/workflows/security.yml@main
    permissions:
      contents: read
      actions: read
      security-events: write
    with:
      codeql-languages: '["python","javascript-typescript","actions"]'
```

Set `codeql-languages` to what the repository contains (`'["actions"]'` for a repository
with no code), and list its long-lived branches under `push`.

## What this workflow cannot do

These are repository or organization settings, and only an owner can turn them on under
**Settings → Code security**:

- **Secret scanning and push protection.** Free on public repositories. Push protection stops
  a secret before it is pushed, which the gitleaks check cannot do.
- **Dependency graph**, which dependency review and Dependabot alerts need.
- **Dependabot alerts and security updates.**
- **Private vulnerability reporting**, so people can report a problem privately.

Dependabot version updates also cannot be shared from here: each repository keeps its own
`.github/dependabot.yml`. The one in this repository keeps the pinned actions in the shared
workflow up to date.
