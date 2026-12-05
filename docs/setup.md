# Setup from scratch

You only need this page to rebuild Backstage's deployment from nothing (a new cluster, a disaster) or to understand
what was set up by hand once. Day to day, everything goes through git.

The steps run in order. Commands run on the control-plane (`ssho control-plane`) unless noted. The only secret values
you ever type by hand are in step 4, and they go straight into the cluster, never into a file.

## 1. Database (GCP VM)

On the database VM, as the `postgres` user (`sudo -u postgres psql`):

```sql
CREATE ROLE backstage LOGIN;
\password backstage          -- asks twice, hidden: never type a password inside a command
CREATE DATABASE backstage OWNER backstage;
```

The owner may create schemas, so Backstage makes one per plugin inside `backstage`.

## 2. GitHub

**OAuth app** (sign-in): GitHub → Settings → Developer settings → OAuth Apps → New

- Homepage URL: `https://backstage.everesto.live`
- Authorization callback URL: `https://backstage.everesto.live/api/auth/github/handler/frame`

**GitHub App** (repos, teams, commits): in backstage-app run `yarn backstage-cli create-github-app Everesto-Inc` and
install it on all repositories of the organisation. It writes a `*-credentials.yaml` file. Copy its values into
Infisical (next step), then delete the file.

## 3. Infisical

At <https://infisical.everesto.live>:

1. Project **`backstage`** → environment **`prod`** → root folder `/`: add every key listed in
   [Secrets and config](secrets-and-config.md).
2. Note the project's **slug** (Settings). It goes into `platform/cluster-secret-store.yaml` in gitops-backstage
   (`projectSlug`).
3. Organization → Access Control → **Identities** → create `k8s-eso` (Universal Auth), add it to project `backstage`
   with role **Viewer** (read only), copy its **Client ID / Client Secret** for step 4.

## 4. Cluster: the secret source

```bash
# Infisical login → the PLATFORM namespace external-secrets, never the app namespace
sudo kubectl -n external-secrets create secret generic infisical-backstage-auth \
  --from-literal=clientId='<client id>' --from-literal=clientSecret='<client secret>'

# from a checkout of Everesto-Inc/gitops-backstage (the platform repo)
sudo kubectl apply -f platform/cluster-secret-store.yaml
sudo kubectl get clustersecretstore infisical-backstage        # STATUS Valid

# Backstage's read-only view of the cluster (pods, logs, ArgoCD status of every app)
sudo kubectl apply -f platform/backstage-k8s-readonly.yaml
```

## 5. CI secret

The `deploy` job pushes the new image tag here with a **deploy key**: an SSH key that can write to this one repository
and nothing else. It belongs to no person and never expires. Create it once:

```bash
ssh-keygen -t ed25519 -N '' -C 'backstage-app CI → backstage-app-gitops' -f gitops-deploy-key
```

- **This repo** → Settings → Deploy keys → *Add deploy key*: paste `gitops-deploy-key.pub`, tick **Allow write
  access**.
- **backstage-app** → Settings → Secrets and variables → Actions → *New repository secret* `GITOPS_DEPLOY_KEY`: paste
  the whole `gitops-deploy-key` file (the private half).
- Delete both files from your disk.

Also needed in backstage-app: **`SONAR_TOKEN`**, an analysis token for SonarQube project `backstage-app`, used by
Loop's SonarQube job.

## 6. ArgoCD

From a checkout of this repo. One command applies both files, the project first (`appproject.yaml` sorts before
`argocd.yaml`):

```bash
sudo kubectl apply -n argocd -f argocd/
```

Then check:

```bash
sudo kubectl -n argocd get application prod-backstage                   # Synced  Healthy (after a few minutes)
sudo kubectl -n prod-backstage get externalsecret backstage-secrets      # SecretSynced  True
```

## 7. Route and DNS

- Traefik route: Ansible repo `files/traefik/conf.d/backstage.yml` → AWX job **sync_traefik_routes**.
- Cloudflare: record `backstage`, proxied.

## 8. Catalog

The catalog entities live in `everesto-catalog/platform/systems.yaml`: Component `backstage-app` and Resource
`backstage-app-gitops`. On the Resource, the annotations `argocd/app-name: prod-backstage`,
`everesto.live/namespace: backstage` and `everesto.live/envs: prod` connect it to the CD tabs.
`everesto.live/protected: "true"` means nobody can delete it from Backstage.

## Who can sign in

Only GitHub users listed as a `User` in `everesto-catalog/platform/org.yaml` (`metadata.name` = GitHub username).
Everyone else is refused.

---

## History: the move from gitops-backstage (December 2026)

Until December 2026, Backstage's deployment lived in `Everesto-Inc/gitops-backstage`, next to the platform files.
It moved here so Backstage follows the same `<app>-gitops` rule as every other app. Now `gitops-backstage` is only the
**platform** repo: tenant files, ArgoCD config, the secret store and the read-only role.

The move changed no running object (same Application name, same chart, same values, plus one label). The cut-over was:

1. Push this repo with `apps/prod` identical to the old one.
2. Add the deploy key here and `GITOPS_DEPLOY_KEY` in backstage-app (step 5).
3. `sudo kubectl apply -n argocd -f argocd/`: the project now allows this repo, and the same app `prod-backstage`
   gets the new `repoURL`. Both are applied in one go, so the app and its project never disagree.
4. Check `prod-backstage` is Synced / Healthy from the new repo, and only then remove `apps/` and `argocd/` from
   gitops-backstage. Removing them earlier would make ArgoCD prune Backstage.
