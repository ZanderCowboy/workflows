# workflows

GitHub Actions devops sandbox and reference library.

Use this repo to:

- Experiment with develop / staging / production tagging and version bumps
- Keep reusable workflow patterns for interviews and future projects
- Archive real-world Flutter/Android release pipelines as documented snapshots

## Lightweight demo (this repo)

Protected branches: `develop`, `staging`, `main`.

### Feature or bug development

- Features: `feature/<issue-nr-description>` → `develop` — use `minor` label
- Bugs: `bug/<issue-nr-description>` → `develop` — use `patch` label
- No build: any → `develop` — use `no-build` label

### Release candidate

- `develop-into-staging` → `staging` — no labels needed
- Hotfixes: `hotfix/<issue-nr-description>` → `staging` — use `patch` label

### Production

- `staging-into-main` → `main` — no labels needed
- After production: `main-into-develop` → `develop` — no labels needed

Note: use `major` only when required.

### Demo workflows

- `.github/workflows/develop-workflow.yml`
- `.github/workflows/staging-workflow.yml`
- `.github/workflows/production-workflow.yml`
- Composite actions under `.github/actions/`

## Multichoice legacy snapshot

See [`examples/multichoice-legacy/`](examples/multichoice-legacy/) for a frozen copy of Multichoice’s three-track CI/CD (develop → rc/`-RC` staging → production), plus the versioning and protected-branch docs that explained it.

Multichoice is moving to a simpler model: automatic **develop** builds, and a manual **`release-workflow`** that publishes to Play **internal** (with an optional GitHub Release toggle). Production track promotion is done in Google Play Console.

## Resources

- <https://github.com/marketplace/actions/git-auto-commit>
