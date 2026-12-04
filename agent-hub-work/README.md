# agent-hub (Kubernetes)

Plain manifests for the Agent Hub **Work** instance (separate namespace, database, secrets and OIDC), following the same pattern as
`ai-orchestrator/`: Jenkins builds and pushes the images, commits the new tags here, and Argo CD
syncs this directory. Application source: https://github.com/Luseramia/agent-hub.

## Runtime shape

| Workload | Command | Port | Service |
|---|---|---|---|
| `agent-hub-api` | `node apps/api/dist/main.js` | 3000 | `agent-hub-api` (ClusterIP, public via `agent-hub-work-api.tarchunk.win`) |
| `agent-hub-mcp` | `node apps/mcp/dist/main.js` | 3001 | `agent-hub-work-mcp` (ClusterIP, public via `agent-hub-work-api.tarchunk.win/mcp`, bearer token required) |
| `agent-hub-worker` | `node apps/worker/dist/main.js` | 3002 | `agent-hub-worker` (cluster only) |
| `agent-hub-web` | nginx, static dashboard | 8080 | `agent-hub-web` (public via `agent-hub-work.tarchunk.win`) |

All four run the same `agent-hub-server` image except `web`, which uses `agent-hub-web`.
`agent-hub-migrate` is a **PreSync hook** Job that runs `node database/dist/cli.js run` before every
sync, from the same server image.

- Images: `registry.registry.svc.cluster.local:5000/agent-hub-server:<build>` and
  `.../agent-hub-web:<build>`. The checked-in `bootstrap` tags only exist until the first Jenkins
  run.
- Namespace: `agent-hub`.
- Probes: API/MCP/worker use `/health/live` and `/health/ready`; web uses `/healthz`.
- TLS: cert-manager `letsencrypt-dns01` via ingress-nginx (hosts `agent-hub-work.tarchunk.win`,
  `agent-hub-work-api.tarchunk.win`). DNS must exist in Cloudflare before the certificate can be issued.
- The worker runs with a read-only root filesystem; `HOME=/tmp/home` and `GIT_WORKDIR=/tmp/git` are
  backed by an `emptyDir`.

## Configuration and secrets (in-cluster only)

Non-secret settings live in `configmap.yaml`. Secrets live in Vault (KV v2, path `agent-hub`) and
are materialised by the `agent-hub-secrets` ExternalSecret — no `.env` file and no committed Secret.

`configmap.yaml` currently sets `INSTANCE_ID=work`, `AUTH_MODE=oidc`, `OIDC_ENABLED=true`.
Mandatory secret keys are `database-url`, `session_secret` and `oidc_client_secret`:

```bash
vault kv put agent-hub/work \
  database_url="postgres://agent_hub:<password>@<host>:5432/agent_hub"
```

Optional keys (uncomment the matching entry in `external-secret.yaml`):
`session_secret`, `oidc_client_secret`, `git_credential`, `git_known_hosts`.

### One-time Vault + ESO setup

ESO is already installed cluster-wide but the `monitoring` SecretStore uses its own Vault role.
Create a role for this namespace (needs a Vault admin token):

```bash
vault policy write agent-hub-read - <<'EOF'
path "secret/data/agent-hub/*" { capabilities = ["read"] }
EOF
vault write auth/kubernetes/role/external-secrets-agent-hub \
  bound_service_account_names=external-secrets \
  bound_service_account_namespaces=external-secrets \
  policies=agent-hub-read ttl=1h
```

Adjust `bound_service_account_namespaces` to wherever the `external-secrets` controller ServiceAccount
actually lives (`kubectl -n external-secrets get sa`).

## First deployment

1. Merge this repository's `agent-hub/` directory and `argocd/agent-hub.yaml` to `main`.
2. Bootstrap the namespace and the secret before Argo CD syncs the PreSync migration hook:

   ```bash
   kubectl apply -f agent-hub/namespace.yaml -f agent-hub/secret-store.yaml -f agent-hub/external-secret.yaml
   kubectl -n agent-hub wait --for=condition=Ready externalsecret/agent-hub-secrets --timeout=120s
   ```

3. Register the application once:

   ```bash
   kubectl apply -f argocd/agent-hub.yaml
   ```

4. In Jenkins, create a Pipeline job from SCM `https://github.com/Luseramia/agent-hub.git`,
   branch `main`, script path `Jenkinsfile` (or paste the Jenkinsfile inline). It uses the existing
   `kaniko` ServiceAccount/Vault role and the `github_key` SSH credential, like the Codex pipeline.
5. Run the job once so the two images exist and the tags in this directory become real.
6. Watch the rollout:

   ```bash
   kubectl -n agent-hub get pods
   kubectl -n agent-hub rollout status deployment/agent-hub-api --timeout=5m
   ```

## Database: choose one

The manifests do **not** pin where PostgreSQL lives; only the `database-url` secret decides.

- **Option A — PostgreSQL in this cluster.** Enable `postgres-statefulset.yaml` by adding it to the
  Argo CD `directory.include` list and create `agent-hub-postgres` (key `postgres-password`) plus the
  Vault `database_url`. PVC uses `truenas-nfs-storage`. Self-contained, but you own backup/upgrade.
- **Option B — existing Patroni/Postgres HA on the Docker host** (`pg`, 192.168.1.58). Create a
  dedicated database and role there and point `database_url` at it. No database running in the
  cluster, but the DB is outside GitOps and reachable over the LAN.
- **Option C — CloudNativePG operator** (not installed today). Best long-term for HA/backup inside
  the cluster, but adds an operator and CRDs to maintain.

## Before the first sync

1. Register an OIDC client at the company IdP with redirect URI
   `https://agent-hub-work-api.tarchunk.win/v1/auth/oidc/callback`.
2. Put `oidc_client_secret` into Vault (`vault kv put agent-hub/work ...`) and set
   `OIDC_ISSUER_URL` / `OIDC_CLIENT_ID` in `configmap.yaml`.
3. The Work instance must never share the Personal database, secrets or Git mirror.

## Rollback

Revert the image-tag commit in Git; Argo CD syncs the previous tag. `kubectl set image` changes are
undone by self-heal. Config and secret changes are read at Pod start, so restart only the affected
Deployment after changing them.
