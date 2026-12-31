# repo-health

Shared configuration for a weekly health check across a set of personal repositories.

- `active.json`, `active-untested.json`, `dormant.json`: Renovate presets, one per maintenance tier. A repo opts in with a one-line `renovate.json` (see `templates/renovate.json`) and changes tier by changing the preset name.
- `.github/workflows/smoke.yml`: a reusable workflow that proves a repo still installs from its lockfile, builds, and starts. The smoke workflow template, `templates/repo-health.yml`, is retired for installs. CI no longer runs on GitHub. Tests and builds run locally or in a Grok Build cloud agent, never in GitHub Actions.

| Tier | Updates | Automerge |
|---|---|---|
| active | monthly, plus security at any time | patch, minor, pin, digest, lockfile maintenance, once CI is green |
| active-untested | same as active | none |
| dormant | security only | none |

Archived repos carry no Renovate config; they are archived on GitHub instead.

The source of truth for this repo lives in a private admin repository and is published here. Edit it there.
