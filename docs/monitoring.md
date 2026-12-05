# Monitoring

Three places tell you how Backstage is doing. Use them in this order.

## 1. The deployment page in Backstage

DevOps Space *backstage* → Pipelines → **backstage-app-gitops** (or search for it):

| Tab | Shows |
|---|---|
| card on Pipelines | the deployed tag, when it was deployed, ArgoCD's sync / health |
| **CD** | the status chain (git → ArgoCD app → secret source → synced → secrets → running), the pod, its restarts, recent warnings and its **logs** (including the previous container's, after a crash) |
| **Secrets** | names and last change of every secret (never values), plus the plain config |
| **Monitoring** | the Grafana dashboard below, embedded |

All of it is live and read-only. It can't help when Backstage itself is down, so the other two places don't depend on it.

## 2. Grafana: "Backstage — health"

`grafana/dashboard.json` in this repo, imported into Grafana's **platform org** (folder *platform*) by Backstage's
access sync. Only platform-team can see it. Open it at grafana.everesto.live, or on the Monitoring tab.

| Panel | What normal looks like | Worry when |
|---|---|---|
| Ready / wanted replicas | 1 / 1 | ready is 0 for more than ~5 minutes (a deploy takes ~2) |
| Restarts · 24 h | 0, or 1 per deploy | it climbs without deploys: it's crashing |
| OOM kills · 24 h | 0 | anything above 0 |
| Memory per pod (limit = red dashed line) | steady, well below the line; short spikes during TechDocs builds | it hugs the 1536 Mi line |
| CPU per pod | high for 1–2 minutes after a start, then low | it stays high long after a start |
| Network | small, spikes on catalog refreshes | — |

The data comes from cAdvisor and kube-state-metrics (pod-level). Backstage doesn't expose its own `/metrics` yet, so
there are no request-level panels.

### Changing the dashboard

Git is the source of truth. A change made only in Grafana is **overwritten** by the next sync.

1. Edit it in Grafana, then **Share → Export → Save to file** (or edit the JSON directly).
2. Replace `grafana/dashboard.json` (keep `uid` = `app-backstage-app`), or add another `grafana/<name>.json`.
3. Open a pull request. After the merge, the access sync imports it within 30 minutes. To import it right away:
   Backstage → the **Access sync** card → **Preview**, then **Apply** (platform-team).

## 3. Alerts

The platform's Prometheus rules (Ansible repo, `files/prometheus/rules/`) watch every namespace, including
`prod-backstage`, and email platform-team:

| Alert | Fires when |
|---|---|
| `DeploymentUnavailable` | the Deployment misses replicas for 10 minutes |
| `PodCrashLooping` | the pod is stuck in CrashLoopBackOff / ImagePullBackOff for 10 minutes |
| `PodOOMKilled` | the pod was killed for using too much memory |
| `CertificateExpiresSoon` | the HTTPS certificate is close to expiring |

Traefik also health-checks Backstage every 15 seconds. When the check fails, users get a 503 instead of a hanging page.
