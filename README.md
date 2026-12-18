# hub-platform-gitops

ArgoCD **App-of-Apps** for the K3s Hub. `infra-terraform` bootstraps ArgoCD and a single root
`Application` pointing at [`bootstrap/`](./bootstrap); everything below is reconciled from there.

```text
bootstrap/
├── appproject-platform.yaml        AppProject "platform" (allowed repos/charts, platform-admins role)
└── applications/<component>.yaml   one Application per component, ordered by sync-wave
platform/<component>/
├── values.yaml                     Helm values (chart pulled from upstream, values via $values multi-source)
├── manifests/                      extra resources deployed next to a chart
└── *.yaml + kustomization.yaml     pure-kustomize components
```

## Sync waves

| Wave | Components | Notes |
|------|------------|-------|
| -3 | `bank-vaults-operator`, `cert-manager`, `cloudnative-pg`, `crossplane`, `kubevela` | operators / CRDs |
| -2 | `vault`, `vault-secrets-webhook`, `trust-manager`, `vault-pki`, `crossplane-providers` | Vault CR with platform `externalConfig`; `ClusterIssuer vault-pki`; CA distributed as ConfigMap `platform-ca` |
| -1 | `external-dns`, `keycloak`, `seaweedfs`, `mongodb-operator`, `valkey-operator` | external-dns = MikroTik webhook; Keycloak on CNPG |
| 0 | `backstage`, `kargo`, `kube-prometheus-stack`, `crossplane-compositions`, `kubevela-definitions`, `argocd-config`, `spoke-baseline` | UIs with Keycloak OIDC; XRDs; OAM definitions; Spoke ApplicationSet |
| 1 | `iam-keycloak-gitops`, `spoke-clusters`, `dev-apps` | Keycloak realm; `XK3sCluster` manifests (Backstage PRs); `DEV_*` ApplicationSet |

## Hostnames (`*.hub.fkdevops.site`)

`argocd`, `kargo`, `kargo-webhooks`, `backstage`, `vault`, `keycloak`, `grafana`, `prometheus` (remote-write), `s3`.
All Ingresses use Traefik + `cert-manager.io/cluster-issuer: vault-pki`. DNS records are created by
external-dns (`ingress` source) – the Hub wildcard lives in
[`platform/external-dns/manifests/hub-wildcard.yaml`](./platform/external-dns/manifests/hub-wildcard.yaml).

## Secrets model

| Path | Consumer | Mechanism |
|------|----------|-----------|
| `secret/data/platform/mikrotik` | external-dns | webhook env injection, policy `platform-external-dns-policy` |
| `secret/data/platform/seaweedfs` | SeaweedFS S3 identity, Crossplane S3 ProviderConfig | webhook-mutated Secret |
| `secret/data/platform/oidc/<client>` | ArgoCD, Kargo, Backstage, Grafana (+ GitHub App creds) | webhook-mutated Secret / env, policy `platform-oidc-clients-policy` |
| `secret/data/apps/<app>/<env>/*` | application workloads | trait `vault-secrets` → role `app-<app>` on mount `kubernetes-<env>` |
| `secret/data/apps/<app>/<env>/postgres`, `s3-<name>`, `mongodb`, `valkey` | written by Crossplane Compositions | `provider-vault`, policy `platform-crossplane-policy` |

Namespaces opt in to the Bank-Vaults webhook with the label `vault.security.banzaicloud.io/mutate: enabled`.
Nothing secret is stored in this repository. One-time bootstrap steps for platform admins are in
[`platform/vault/README.md`](./platform/vault/README.md).

## Self-service infrastructure (Crossplane)

| XRD | Composition | Result |
|-----|-------------|--------|
| `XPostgresDatabase` | CloudNativePG `Cluster` on `hub` or a Spoke; prod = 2 instances + daily backup to SeaweedFS | creds → `…/postgres` |
| `XObjectBucket` | S3 bucket on SeaweedFS | creds → `…/s3-<name>` |
| `XNoSQLDatabase` | `MongoDBCommunity` or `Valkey` CR | creds → `…/mongodb` / `…/valkey` |
| `XK3sCluster` | VMs + K3s via `provider-terraform` (module `infra-terraform//modules/k3s-spoke`), ArgoCD cluster secret, KubeVela join, `kubernetes-<env>` Vault auth, `*.apps.<name>.fkdevops.site` `DNSEndpoint` | Spoke ready for `spoke-baseline` |

Developers never use these directly – KubeVela `ComponentDefinition`s `postgres-database`,
`object-bucket`, `nosql-database` and traits `vault-secrets`, `platform-ingress`
([`platform/kubevela-definitions`](./platform/kubevela-definitions)) are what `deploy/<env>/vela-app.yaml` uses.

## Validate locally

```bash
for d in bootstrap platform/vault platform/vault-pki platform/crossplane-providers \
         platform/crossplane-compositions platform/kubevela-definitions platform/dev-apps \
         platform/argocd-config platform/spoke-baseline platform/keycloak; do
  kubectl kustomize "$d" > /dev/null && echo "OK  $d"
done
```

## Known gaps / TODO before first `terraform apply`

- `infra-terraform/modules/k3s-spoke` (Terraform module used by `XK3sCluster`) does not exist yet.
- `hub-wildcard.yaml` target IP must be set to the Hub VM address.
- Backstage image `ghcr.io/fkdevopsdotsite/backstage` is built from `backstage-software-templates`.
- Verify CRD field names of `provider-vault` / `provider-terraform` against the installed versions
  (`kubectl explain`) – both are pinned but their schemas were written from documentation.
- Spoke Prometheus agents use `insecure_skip_verify` for remote-write until the Vault CA is distributed to Spokes.
- `platform/vault` pulls `iam-keycloak-gitops//vault-component` as a **remote Kustomize component**
  (developer + per-app Vault policies). The repository must be public or ArgoCD's repo-server needs
  git credentials for it; `kubectl kustomize platform/vault` fails locally until the repo is pushed.
