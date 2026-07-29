# Multichoice legacy CI/CD snapshot

Frozen copies of the Multichoice (`ZanderCowboy/multichoice`) GitHub Actions release train as it existed before simplifying to **develop + manual `release-workflow`**.

These files are **templates / documentation**, not live workflows for this repo. They are useful as:

- Interview talking points (multi-environment versioning, Play tracks, GitHub App commits)
- Reference when designing similar Flutter/Android release pipelines
- A sandbox starting point for experiments in this repo

## Layout

| Path | Source in Multichoice |
|------|------------------------|
| `workflows/develop_workflow.yml` | `.github/workflows/develop_workflow.yml` |
| `workflows/staging_workflow.yml` | `.github/workflows/staging_workflow.yml` |
| `workflows/production_workflow.yml` | `.github/workflows/production_workflow.yml` |
| `docs/github-workflows-README.md` | `.github/README.md` |
| `docs/workflows-README.md` | `docs/workflows/README.md` |
| `docs/protected-branch-and-github-app.md` | `docs/protected-branch-and-github-app.md` |
| `actions/create-git-tag/README.md` | `.github/actions/create-git-tag/README.md` |
| `diagrams/` | `docs/Draw IO/` workflow & version-bump diagrams |

## Legacy model (archived)

```text
feature PRs ──merge──► develop ──auto──► Firebase App Distribution (dev)
                           │
                           ▼
                     PR into rc ──auto──► Play internal (prod flavor, -RC suffix)
                           │
                           ▼
              manual production-workflow ──► Play production + GitHub Release
```

### Versioning highlights

- Semantic versioning `MAJOR.MINOR.PATCH+BUILD` via PR labels (`major` / `minor`|`feature` / `patch`|`bug`)
- Staging added a `-RC` suffix; production stripped `-RC` and uploaded to the Play production track
- Version commits used a dedicated GitHub App (VersionBumpingBot) on protected branches
- Pattern: compute version → deploy → commit only after success

## Target Multichoice model (post-simplification)

```text
feature PRs ──merge──► develop ──auto──► Firebase App Distribution
                           │
              manual release-workflow ──► Play internal (no -RC)
                           │
              optional create_github_release ──► GitHub Release
                           │
              promote in Play Console ──► production track
```

The `rc` branch, `-RC` suffix, and CI upload to the Play production track are retired in favor of Play Console promotion from internal.
