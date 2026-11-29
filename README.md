# microservices-app-config

The **GitOps source of truth** for the cluster. Argo CD watches this repository and
continuously deploys whatever is defined here to Kubernetes (k3s). This is the **CD**
half of the pipeline; the application repositories only do **CI**.

```
 app repo (source code only)            this repo (deployment config)          cluster
┌───────────────────────────┐          ┌────────────────────────────┐        ┌──────────┐
│ push → Jenkins CI         │  new tag │ apps/<svc>/kustomization   │  sync  │ k3s      │
│ test → build → scan →     │ ───────▶ │   images[].newTag: <tag>   │ ─────▶ │ (Argo CD │
│ push image to Docker Hub  │ (commit) │ + manifests, SealedSecrets │        │  applies)│
└───────────────────────────┘          └────────────────────────────┘        └──────────┘
```

## Principles

- **Source code and deployment config are separate.** Application repos contain only
  code, Dockerfile, tests, DB migrations and the `Jenkinsfile`. Every Kubernetes YAML
  lives here.
- **Jenkins never touches the cluster.** It holds no kubeconfig. Its last stage
  publishes the image to Docker Hub and commits the new image tag to this repo.
- **Argo CD is the only thing that deploys.** A commit to `main` here is a deployment.
- **Git is the source of truth.** Auto-sync, `prune` and `selfHeal` are on, so manual
  `kubectl` edits to managed resources are reverted. Change Git, not the cluster.

## Repository layout

```
apps/
  <service>/                 one kustomize app per service
    kustomization.yaml       resource list, image tag, migrations ConfigMap
    deployment.yaml  service.yaml  postgres.yaml  migration-job.yaml
    sealed-secrets.yaml      encrypted secrets (safe to commit)
    migrations/              Flyway SQL (synced here by the service's Jenkins job)
argocd/                      Argo CD "Application" manifests (one per app/stack)
monitoring/
  kube-prometheus-stack/     Helm values for Prometheus / Grafana / Alertmanager
  extras/                    ServiceMonitors, alert rules, dashboard, sealed secrets
```

Current applications: `auth-service`, `payment-service`,
`microservices-frontend-service`, `kube-prometheus-stack`, `monitoring-extras`.

## How a deployment happens

1. A developer pushes to a service repo.
2. Jenkins tests, builds, scans and pushes `nandul2424/<image>:<build>-<sha>` to
   Docker Hub.
3. Jenkins commits to this repo: it sets `images[].newTag` in
   `apps/<service>/kustomization.yaml` and syncs the service's `db/migrations/*.sql`
   into `apps/<service>/migrations/`.
4. Argo CD detects the commit (polls about every 3 minutes), renders the kustomize app
   and applies it. A rolling update starts.

## Adding a new service

1. **Create the app folder** `apps/<new-service>/` with at least `deployment.yaml`,
   `service.yaml` and a `kustomization.yaml`. Copy `apps/payment-service/` as a
   template (it includes Postgres, migrations and a SealedSecret). In
   `kustomization.yaml` set `namespace`, list the `resources`, and declare the image:

   ```yaml
   images:
     - name: nandul2424/<image-repo>
       newTag: latest          # Jenkins overwrites this on every build
   ```

2. **Create the Argo CD Application** `argocd/<new-service>.application.yaml`.
   Copy `argocd/payment-service.application.yaml` and change `metadata.name` and
   `spec.source.path` to `apps/<new-service>`. The `path` is what tells Argo CD which
   files belong to the service.

3. **Add secrets** if needed (see below).

4. **Add monitoring** if the service exposes `/metrics`: add a `ServiceMonitor` to
   `monitoring/extras/servicemonitors.yaml`.

5. **Open a pull request and merge to `main`.**

6. **Register the app once** (the only manual cluster command):

   ```bash
   kubectl apply -f argocd/<new-service>.application.yaml
   ```

   From then on, Argo CD monitors the folder and deploys all its YAML.

7. **Wire the service's Jenkinsfile**: set `CONFIG_DIR = 'apps/<new-service>'` and its
   Docker Hub repo (copy the payment or auth `Jenkinsfile`).

> `kubectl apply -f argocd/...` creates only the pointer (the Application). Never
> `kubectl apply` the `apps/` folders yourself; Argo CD will fight you over ownership.

Check status:

```bash
kubectl -n argocd get applications

## Working with secrets

**Never commit a plain Kubernetes `Secret`, passwords, tokens or kubeconfigs.** This repo uses [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets): 
secrets are encrypted with the cluster's public key into a `SealedSecret`, which is safe to commit.
Only the controller running in the cluster (`kube-system/sealed-secrets-controller`)
can decrypt it.

### Create or rotate a secret

You need `kubeseal` and either access to the cluster or the public certificate.

```bash
# 1. Write the plain Secret locally. DO NOT commit this file.
cat > /tmp/secret.yaml <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: my-service-db-credentials
  namespace: microservices
type: Opaque
stringData:
  POSTGRES_USER: myuser
  POSTGRES_PASSWORD: change-me
  POSTGRES_DB: mydb
EOF

# 2. Seal it (strict scope: bound to this exact name + namespace).
kubeseal --format yaml --scope strict < /tmp/secret.yaml \
  > apps/my-service/sealed-secrets.yaml

# 3. Delete the plain file, commit only the sealed one.
shred -u /tmp/secret.yaml
```

Reference the secret from a Deployment as usual (`secretKeyRef` / `envFrom`) using the
Secret's name. Add `sealed-secrets.yaml` to the app's `kustomization.yaml`
(see `apps/payment-service/kustomization.yaml` for the `sync-wave: "-1"` patch).

## Contributing

- `main` is protected: **changes go through pull requests.** Only the Jenkins CI key is
  allowed to push image-tag commits directly (ruleset bypass).
- Commits from CI look like `<service>: deploy <tag> [skip ci]`. Do not edit `newTag`
  or the `# BEGIN/END migrations` block by hand.
- Prefer small PRs: one service or one concern at a time.

