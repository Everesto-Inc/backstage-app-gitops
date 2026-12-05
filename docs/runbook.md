# Runbook

When something's wrong with the running portal: find the symptom, check the likely cause, apply the fix. Problems
*inside* Backstage's features (sign-in, access sync, templates) are covered in
[backstage-app's operations page](/catalog/default/component/backstage-app/docs/operations/).

All commands run on the control-plane (`ssho control-plane`) and only **read**, unless the row says otherwise.
Nothing in the cluster is ever deleted by hand: change git and let ArgoCD do it.

## First, a health check

```bash
sudo kubectl -n prod-backstage get pods                                   # 1/1 Running, few restarts
sudo kubectl -n argocd get application prod-backstage                      # Synced  Healthy
sudo kubectl -n prod-backstage get externalsecret backstage-secrets        # SecretSynced  True
curl -s -o /dev/null -w '%{http_code}\n' https://backstage.everesto.live   # 200
sudo kubectl -n prod-backstage logs deploy/backstage --since=15m | grep -iE "error|warn" | tail -40
```

If Backstage answers, the deployment page (CD tab) shows the same in one place, with the reason for whatever is
blocked.

## Symptoms

| Symptom | Likely cause | Fix |
|---|---|---|
| 503 / "no available server" for ~2 minutes right after a merge | a deploy: `Recreate` stops the old pod first | nothing — wait. Still down after 6 min? Next rows |
| Pod `Running` but `0/1`, restarts after ~5 min | startup too slow (migrations, a slow database) or a crash late in boot | read the logs (`--previous` after a restart). If it's just slow, it usually succeeds on the next try |
| `CrashLoopBackOff`, logs mention Postgres / TLS / `self-signed certificate` | database host, password or CA changed | check Infisical `backstage/prod`: `POSTGRES_HOST` must match the certificate's name; `POSTGRES_CA` must be the server's current CA |
| `CreateContainerConfigError`: secret `backstage-secrets` not found | the ExternalSecret stopped syncing, usually because a key it lists is missing in Infisical | `sudo kubectl -n prod-backstage describe externalsecret backstage-secrets` names the key → add it in Infisical (see [Secrets](secrets-and-config.md#adding-a-new-secret)) |
| ExternalSecret `SecretSyncedError`, store not valid | the Infisical login of the ClusterSecretStore expired or was rotated | in Infisical, identity `k8s-eso` → new client secret → update secret `infisical-backstage-auth` in ns `external-secrets` ([Setup](setup.md) step 4) |
| `ImagePullBackOff` | the tag in `values.yaml` doesn't exist (deleted, or a typo) | revert the last tag commit here ([Rolling back](shipping.md#rolling-back)) |
| `OOMKilled`, memory panel at the red line | a large TechDocs build, or a burst of catalog work | usually a one-off. Repeated: find the cause in the logs before raising `limits.memory` — the node is shared |
| `too many connections` in the logs | a new plugin with a big pool, or two pods at once | keep every pool at `max: 3` or less (`app-config.production.yaml`); check that `strategy` is still `Recreate` |
| ArgoCD `OutOfSync` and stays so | a sync error (bad values, an object the project doesn't allow) | argocd.everesto.live → `prod-backstage` → the sync error message. Fix in git |
| ArgoCD `Unknown`, "repository not found" | the app points at a repo it can't read | `argocd/argocd.yaml` must point at `backstage-app-gitops` and the AppProject must allow it. Re-apply both ([Setup](setup.md) step 6) |
| Login loop or "unable to resolve user identity" | not a deployment problem | see backstage-app's operations page |
| New version not live 20 min after a merge | CI red, or the deploy job failed | backstage-app → Actions → the run. `deploy` red at checkout or push = `GITOPS_PAT` expired or lost access to this repo |

## Routine tasks

| Task | How |
|---|---|
| Deploy | merge to `main` in backstage-app. That's it |
| Roll back | revert the tag commit here ([details](shipping.md#rolling-back)) |
| Restart without a change (writes) | `sudo kubectl -n prod-backstage rollout restart deployment backstage` (~2 min downtime) |
| Apply a changed secret now (writes) | see [Secrets](secrets-and-config.md#changing-a-secrets-value) |
| Upgrade the official chart | bump `version:` in `Chart.yaml`, run `helm dependency update apps/prod` locally (updates `Chart.lock`), compare `helm template` before/after, open a PR |
| Renew `GITOPS_PAT` (before it expires) | GitHub → fine-grained token, repository **backstage-app-gitops** only, *Contents: read and write* → backstage-app → Settings → Secrets → Actions → `GITOPS_PAT` ([Setup](setup.md) step 5) |
