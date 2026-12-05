# Secrets and config

Backstage reads two kinds of settings at startup: **secrets** (passwords, keys, tokens) that come from Infisical, and
plain **config** that's written in git. Neither is ever edited from Backstage's own UI. The deployment page shows the
secret *names* and the config read-only, so a mistake can't lock everyone out of the portal.

## How a secret reaches the pod

```mermaid
flowchart LR
  INF[(Infisical<br/>project backstage · env prod)] -->|ClusterSecretStore infisical-backstage<br/>login in ns external-secrets| ESO[External Secrets Operator]
  ESO -->|every hour, or on demand| KS[Secret backstage-secrets<br/>ns prod-backstage]
  KS -->|env variables + one file| POD[Backstage pod]
```

`apps/prod/templates/external-secret.yaml` is an **allow-list**: only the keys it names are copied, even if more exist
in the Infisical project. Backstage reads them as environment variables (`extraEnvVarsSecrets`); `POSTGRES_CA` is also
mounted as a file.

| Key | What it's for |
|---|---|
| `POSTGRES_HOST`, `POSTGRES_PASSWORD` | the database (the host must match the name in the server's certificate) |
| `POSTGRES_CA` | PEM of the database server's CA, the public part only, used to verify TLS |
| `AUTH_GITHUB_CLIENT_ID`, `AUTH_GITHUB_CLIENT_SECRET` | "Sign in with GitHub" (GitHub OAuth app) |
| `GITHUB_APP_ID`, `GITHUB_APP_CLIENT_ID`, `GITHUB_APP_CLIENT_SECRET`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_APP_WEBHOOK_SECRET` | the GitHub App `backstage-tailored` on `Everesto-Inc`: reads the catalog, creates repos, teams and commits |
| `SONARQUBE_TOKEN` | user token of SonarQube user `backstage-bot` (Quality tab, creating projects) |
| `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`, `INFISICAL_ORG_ID` | identity `backstage-platform` (org admin), used by *Create deployment* |
| `REDIS_ADMIN_URL` | Redis user `backstage`, which may only manage per-app users (the Redis switch) |
| `GRAFANA_PASSWORD` | Grafana user `backstage-bot`, a server admin (space orgs, members, dashboards) |

## Changing a secret's value

1. Change it in Infisical: <https://infisical.everesto.live> → project **backstage** → environment **prod**.
2. Wait, or speed it up. The cluster copies it within an hour, but the pod only reads environment variables when it
   starts. To apply it now, on the control-plane (`ssho control-plane`):

    ```bash
    sudo kubectl -n prod-backstage annotate externalsecret backstage-secrets force-sync=$(date +%s) --overwrite
    sudo kubectl -n prod-backstage rollout restart deployment backstage
    ```

    The restart means about two minutes of downtime (`Recreate`).

The same two commands are shown on Backstage's deployment page → **Secrets** tab.

## Adding a new secret

The order matters. **An ExternalSecret that asks for a key Infisical doesn't have stops syncing entirely**, and then
the pod can't start after its next restart.

1. **First** add the key in Infisical (`backstage` / `prod`).
2. **Then** add it to `templates/external-secret.yaml` in a pull request (and to the table above).
3. Use it in `backstage-app` (`app-config.production.yaml`, `${MY_KEY}`), and ship that change as usual.

Removing one is the reverse: stop using it in the code, remove it from the ExternalSecret, then delete it in Infisical.

## Plain config

Settings that aren't secret live in git, so they're visible and reviewable:

| Where | What |
|---|---|
| `apps/prod/values.yaml` → `extraEnvVars` | environment variables of the pod (today `POSTGRES_PORT`, `POSTGRES_USER`) — shown on the deployment page → Secrets tab → **Config** |
| `backstage-app/app-config.production.yaml` | Backstage's real configuration: URLs, CSP, database pools, auth providers, tool URLs. Baked into the image |

To change an environment variable, edit `values.yaml` in a pull request. ArgoCD restarts the pod when it syncs.
