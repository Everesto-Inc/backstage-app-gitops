# Grafana dashboards of Backstage

Every `*.json` file in this folder is a Grafana dashboard. Backstage's access sync imports it into Grafana's
**platform org** (folder *platform*), visible to platform-team only. It's also shown in Backstage: *backstage-app-gitops*
→ **Monitoring** tab.

| File | What |
|---|---|
| `dashboard.json` | "Backstage — health": replicas, restarts, OOM kills, memory against the pod's limit, CPU, network (namespace `prod-backstage`) |

Git is the source of truth: a change made only in Grafana is overwritten by the next sync (every 30 minutes). To
change a dashboard, export it from Grafana (**Share → Export → Save to file**), replace the file here with a pull
request, and keep its `uid`. More: `docs/monitoring.md`.
