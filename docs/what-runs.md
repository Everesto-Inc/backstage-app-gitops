# What runs

Everything Backstage needs in the cluster comes from one Helm chart in `apps/prod`. It's a thin wrapper: the
**official Backstage chart** (pinned to 2.10.2 in `Chart.yaml`) does the heavy lifting, and we only add our settings
and one ExternalSecret. ArgoCD runs `helm dependency build` itself, so the chart archive is never committed.

## The objects

| Object | Name | From |
|---|---|---|
| Namespace | `prod-backstage` | created by ArgoCD (`CreateNamespace=true`) |
| Deployment | `backstage` (1 pod) | official chart + `values.yaml` |
| Service | `backstage`, **NodePort 30700** | official chart |
| ServiceAccount | `backstage` | official chart; its read-only rights come from the platform repo (below) |
| ExternalSecret → Secret | `backstage-secrets` | `templates/external-secret.yaml` |

Traffic arrives through Traefik on the `alb` VM: `backstage.everesto.live` → NodePort 30700 on the K3s nodes. Traefik
health-checks `/.backstage/health/v1/readiness` and skips a node that doesn't answer. The route lives in the private
Ansible repo (`files/traefik/conf.d/backstage.yml`) because it contains private IPs.

## The settings, and why

Every setting in `apps/prod/values.yaml` sits under `backstage:` because the official chart is a *dependency* of our
wrapper chart, and Helm passes that key down to it.

### Image

`ghcr.io/everesto-inc/backstage:<tag>`, linux/arm64. The `tag:` line is the one CI rewrites on every deploy. The
image is public, so no pull secret is needed.

### One pod, Recreate {#one-pod-recreate}

```yaml
strategy:
  type: Recreate
```

A normal rolling update would start the new pod before stopping the old one. For Backstage that means two pods at
once, each opening ~13 plugin database pools, and the shared PostgreSQL (which also serves Infisical) runs out of
connections, so the new pod fails. `Recreate` stops the old pod first. The price is about **two minutes of downtime per
deploy**, which is fine for an internal portal.

### Memory and CPU

```yaml
resources:
  requests: { cpu: 250m, memory: 768Mi }
  limits: { memory: 1536Mi }
```

The request is what the scheduler reserves for the pod. There's no CPU limit, so Backstage can
burst into any spare CPU at startup (it takes 1–2 minutes on one core). Memory is capped at **1536 Mi**: above that,
the kernel kills the pod (`OOMKilled`) rather than letting it squeeze the node. Large TechDocs builds are the usual
reason it gets close; see the [Runbook](runbook.md).

### Where it runs

The pod *prefers* the `dev-k3s-argocd` node (platform tools) and falls back to the control-plane if that node is full
or down. It's a preference, not a rule, so Backstage still comes back if a node dies.

### Health checks

```yaml
startupProbe:
  httpGet: { path: /.backstage/health/v1/liveness, port: 7007 }
  periodSeconds: 10
  failureThreshold: 30
```

Backstage needs a while to start: the first boot after an upgrade runs database migrations across clouds. The startup
probe gives it **five minutes** before Kubernetes gives up and restarts it.

### Labels

```yaml
commonLabels: { everesto.live/app: backstage-app }
backstage: { podLabels: { everesto.live/app: backstage-app } }
```

Every app on the platform carries `everesto.live/app=<app>`. That's how Backstage's own CD tab finds the pods, logs
and warnings of an application. These are labels only: the Deployment's selector stays the chart's own.

### Database

There's no database in the cluster (`postgresql.enabled: false`). Backstage uses **PostgreSQL on a GCP VM** (database
and user `backstage`, one schema per plugin) over TLS, verified against a pinned CA. The CA comes from the secret and
is mounted as a file at `/etc/backstage/postgres/ca.crt`. The non-secret parts (port, user) are plain values; the host
and password come from Infisical. Things to keep an eye on:

- **Connections**: the VM allows ~100, and every plugin pool is capped at 3 in `app-config.production.yaml`.
- **Egress**: query results travel GCP → OCI and count against the VM's ~1 GB/month free egress. Check GCP billing
  if traffic grows.
- **Latency**: cross-cloud round trips make the first start after an upgrade slow (hence the five-minute probe).

## What lives elsewhere

Some cluster objects Backstage depends on belong to the **platform**, not to this app, so they live in
`Everesto-Inc/gitops-backstage` (the platform gitops repo) and are applied by platform-team:

| Object | File in gitops-backstage | Why it's not here |
|---|---|---|
| ClusterSecretStore `infisical-backstage` | `platform/cluster-secret-store.yaml` | its Infisical login lives in namespace `external-secrets`, which this app's project can't touch |
| ClusterRole `backstage-read` (+ a RoleBinding per tenant namespace) | `platform/backstage-k8s-readonly.yaml`, tenant files | cluster-wide read rights; the `backstage` AppProject deliberately can't create cluster-wide objects |
| ArgoCD config (`argocd-cm`, RBAC) | `platform/argocd-config/` | shared by every space |

The `backstage` AppProject (`argocd/appproject.yaml`) only allows the namespace `prod-backstage`, this repo and the
official chart repo. A bad commit here can't reach anything else.
