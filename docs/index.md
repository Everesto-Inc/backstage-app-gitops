# Backstage in production

> **Who this is for:** anyone on the platform team who needs to understand, change or fix the running portal at
> <https://backstage.everesto.live>. You don't need to know Backstage's code for these pages — that lives in
> [backstage-app's docs](/catalog/default/component/backstage-app/docs).

This repository is **how Backstage itself is deployed**. It holds no code, only the description of what should run in
the cluster. ArgoCD reads it and makes the cluster match. Every other application on the platform has a repo like this
one (`<app>-gitops`), and Backstage now follows the same rule. Its CD pipeline also shows up in Backstage like any
other: **DevOps Space *backstage* → Pipelines → backstage-app-gitops**, with tabs for the pods, status, secrets and
dashboards.

## The whole picture in one diagram

```mermaid
flowchart LR
  dev([push to main<br/>backstage-app]) --> loop[Loop CI<br/>checks in parallel + image build]
  loop -->|all green| img[(ghcr.io/everesto-inc/backstage<br/>sha-xxxxxxx)]
  loop -->|job deploy| tag[tag bumped in<br/>apps/prod/values.yaml<br/>this repo]
  tag --> argo[ArgoCD app prod-backstage<br/>auto-sync]
  argo --> pod[Backstage pod<br/>ns prod-backstage]
  inf[(Infisical<br/>project backstage / prod)] -->|External Secrets| pod
  pod -->|TLS| db[(PostgreSQL<br/>GCP VM)]
  user([you]) -->|backstage.everesto.live| traefik[Traefik on alb] -->|NodePort 30700| pod
```

## What's in this repo

| Path | What it is |
|---|---|
| `apps/prod/` | A small Helm chart wrapping the official Backstage chart: our settings (`values.yaml`) plus one ExternalSecret |
| `argocd/` | The ArgoCD project and app for Backstage. Applied once by hand, see [Setup](setup.md) |
| `grafana/` | Dashboards as code, imported into Grafana's platform org by Backstage's access sync |
| `deployment.json` | Tells Backstage how this deployment differs from a tenant app (prod only, Helm, auto-sync) |
| `docs/` | These pages |

## How it differs from a tenant app

Backstage runs the platform, so a few things are deliberately different from the apps it creates for teams:

| | Tenant app (`<app>-gitops`) | Backstage (this repo) |
|---|---|---|
| Environments | dev + prod | **prod only** — `yarn start` on a laptop is the dev environment |
| Manifests | kustomize, written by Backstage | **Helm**: the official Backstage chart + our values |
| Sync | manual, a person clicks *Sync* | **automatic**: a green build on main is live a few minutes later |
| Changed through | Backstage buttons (Deploy, Promote, Secrets, Config) | **git and Infisical only** — the Backstage page is read-only |
| Secrets | Infisical project `<space>-<app>-gitops` | Infisical project `backstage` |
| Dashboards | the space's Grafana org | Grafana's **platform org** (platform-team only) |

The read-only page is on purpose: if Backstage could edit its own secrets, one wrong value could lock everyone out of
the very tool you'd need to fix it.

## Where to go next

| You want to… | Read |
|---|---|
| understand what happens between a push and production | [From a commit to production](shipping.md) |
| know what runs in the cluster and why it's configured that way | [What runs](what-runs.md) |
| add, change or rotate a secret or a setting | [Secrets and config](secrets-and-config.md) |
| see how it's doing | [Monitoring](monitoring.md) |
| fix something that's broken | [Runbook](runbook.md) |
| rebuild everything from nothing | [Setup from scratch](setup.md) |

!!! warning "This repository is public"
    Never commit a secret value, a password, a database host or an internal IP. Secrets live in Infisical; the
    Traefik route (with private IPs) lives in the private Ansible repo. GitHub secret scanning and push protection are
    on, but they're a safety net, not a plan.
