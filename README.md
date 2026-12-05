# backstage-app-gitops

How **Backstage itself** is deployed: <https://backstage.everesto.live>. ArgoCD reads this repo and keeps the cluster
in line with it. The code lives in [backstage-app](https://github.com/Everesto-Inc/backstage-app); the platform files
(tenant guardrails, ArgoCD config, secret store) live in
[gitops-backstage](https://github.com/Everesto-Inc/gitops-backstage).

```
backstage-app ──Loop CI (all checks green)──▶ ghcr.io/everesto-inc/backstage:sha-xxxxxxx
      │
      └─ job deploy ──▶ apps/prod/values.yaml (tag) ──▶ ArgoCD prod-backstage (auto-sync) ──▶ ns prod-backstage
```

| Path | What |
|---|---|
| `apps/prod/` | wrapper Helm chart: official Backstage chart 2.10.2 + `values.yaml` + `templates/external-secret.yaml` |
| `argocd/` | AppProject `backstage` + Application `prod-backstage` (applied once by hand) |
| `grafana/` | dashboards as code → Grafana platform org |
| `deployment.json` | how this deployment differs from a tenant app (read by Backstage) |
| `docs/` | the full docs: Backstage → *backstage-app-gitops* → Docs |

**Deploy** = merge to `main` in backstage-app. **Roll back** = revert the last `chore: backstage image → …` commit
here.

**This repo is public:** no secret values, no internal IPs, ever. Secrets live in Infisical (project `backstage`).
