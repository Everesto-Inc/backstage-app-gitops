# From a commit to production

Shipping a change to Backstage needs no buttons and no tickets. Merge to `main` in `backstage-app`, and if every
check passes, the new version is live roughly **10–15 minutes later**. This page walks through what happens in that
time, what can stop it, and how to undo it.

## The journey

```mermaid
sequenceDiagram
  autonumber
  actor Dev as You
  participant App as backstage-app (main)
  participant Loop as Loop CI (GitHub Actions)
  participant GHCR as ghcr.io
  participant Repo as backstage-app-gitops
  participant Argo as ArgoCD
  participant K3s as prod-backstage

  Dev->>App: merge / push
  App->>Loop: CI starts (a newer push cancels this run)
  par all at the same time
    Loop->>Loop: Gitleaks · Trivy deps · tests (audit + tsc + jest) · lint · Semgrep
  and
    Loop->>Loop: image build (cached) + Trivy image scan
  end
  Loop->>Loop: SonarQube (as soon as the tests hand over coverage)
  Loop->>GHCR: publish sha-xxxxxxx (only if everything passed)
  Loop->>Repo: job deploy: tag → apps/prod/values.yaml
  Argo->>Repo: notices the commit (polls every ~3 min)
  Argo->>K3s: sync: old pod stops, new pod starts
  K3s-->>Dev: Backstage answers again (~2–5 min after the sync)
```

### 1. CI in `backstage-app` (Loop)

Backstage's CI runs on **Loop**, the same shared pipeline every app on the platform uses. Each check is its own job,
and they all start together:

| Job | What it does | Fails the run when |
|---|---|---|
| Secrets (Gitleaks) | scans the whole git history for committed keys | anything is found |
| Dependencies (Trivy) | `yarn.lock` against known vulnerabilities | a HIGH/CRITICAL issue with a fix exists (exceptions: `.trivyignore`) |
| Tests + coverage | `ci/test.sh`: `yarn install`, `yarn npm audit` (high+), `tsc`, all Jest tests with coverage | any of them fails |
| Lint | `ci/lint.sh` (ESLint on the whole repo) + hadolint on the Dockerfile | an error is found |
| Code security (Semgrep) | the default Semgrep ruleset | a finding is reported |
| Image (build + Trivy) | builds the image from `packages/backend/Dockerfile`, scans it | the build fails, or a fixable HIGH/CRITICAL issue is in the image |
| Quality gate (SonarQube) | analysis + coverage on sonar.everesto.live | the quality gate fails |

The Dockerfile builds everything itself (install, frontend and backend bundle, production dependencies) on GitHub's
16 GB ARM runner, never on our small VMs. Docker layers are cached in GitHub Actions, so a change to the code alone
skips the slow `yarn install` steps.

Only when **all** of them pass does Loop's *Publish* job push `ghcr.io/everesto-inc/backstage:sha-<7>`. Pull requests
run the same checks but never publish or deploy.

### 2. The deploy job

Right after Publish, the `deploy` job in `backstage-app/.github/workflows/ci.yml` commits the new tag into
`apps/prod/values.yaml` of **this** repo (`chore: backstage image → sha-xxxxxxx`). It pushes with a **deploy key**
(secret `GITOPS_DEPLOY_KEY`): an SSH key that can write to this repository and nothing else.

### 3. ArgoCD

The ArgoCD app `prod-backstage` watches `apps/prod` here with **automated sync, prune and self-heal**. Within about
three minutes it renders the chart and applies the change. Because the deployment strategy is `Recreate`, the old pod
stops **before** the new one starts, so expect **~2 minutes where the portal is down** while the new pod boots and
runs its database migrations. That's a deliberate trade-off, explained in [What runs](what-runs.md#one-pod-recreate).

## What doesn't trigger a deploy

- **Docs-only changes** (`docs/**`, `*.md`, `mkdocs.yml`, `catalog-info.yaml`) start no pipeline at all. TechDocs
  reads them straight from GitHub.
- **A newer push** to the same branch cancels the run that's still going. A cancelled run publishes nothing, but the
  next one carries both commits.
- **Any red check.** Nothing reaches the cluster until it's fixed.

## Rolling back

The deployed version is just one line in git, so rolling back is just a commit:

```bash
git clone git@github.com:Everesto-Inc/backstage-app-gitops.git && cd backstage-app-gitops
git log --oneline -5 -- apps/prod/values.yaml     # find the bad "chore: backstage image → sha-…" commit
git revert <that commit> && git push               # ArgoCD deploys the previous tag within ~3 min
```

The last five images are kept in ghcr.io, so you can also set `tag:` by hand to any of them. The next green build
moves forward again, so fix the cause in `backstage-app` too.

!!! tip "Watching a deploy"
    Backstage → DevOps Space *backstage* → **backstage-app-gitops** → **CD** tab shows the status chain (git → ArgoCD
    → secrets → running) and the pod. If Backstage itself is down, use ArgoCD (argocd.everesto.live → `prod-backstage`)
    or the commands in the [Runbook](runbook.md).
