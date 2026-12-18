# Vault (Bank-Vaults)

One-time, out-of-Git steps performed by a platform admin after the first sync.

## 1. Initial access

```bash
export KUBECONFIG=~/.kube/k3s-hub.yaml
export VAULT_ADDR=https://vault.hub.fkdevops.site
export VAULT_CACERT=<(kubectl -n vault get secret vault-tls -o jsonpath='{.data.ca\.crt}' | base64 -d)
export VAULT_TOKEN=$(kubectl -n vault get secret vault-unseal-keys -o jsonpath='{.data.vault-root}' | base64 -d)
vault status
```

## 2. Platform secrets (`secret/data/platform/*`)

```bash
# MikroTik RouterOS user for external-dns (group: read,write,api,rest-api)
vault kv put secret/platform/mikrotik \
  baseurl=https://192.168.1.254 username=external-dns password='…'   # MikroTik CRS326 (LAN DNS)

# KVM host access for Crossplane-provisioned Spoke clusters (provider-terraform + dmacvicar/libvirt)
vault kv put secret/platform/libvirt \
  ssh_private_key=@~/.ssh/crossplane_libvirt ssh_public_key="$(cat ~/.ssh/crossplane_libvirt.pub)"

# Keycloak bootstrap admin + first platform admin's temporary password (keycloak-config-cli)
vault kv put secret/platform/keycloak admin_password='…' kalous78_initial_password='…'

# SeaweedFS S3 root credentials (used by the Crossplane S3 ProviderConfig)
vault kv put secret/platform/seaweedfs access_key=… secret_key=…

# OIDC client secrets created in Keycloak realm "platform"
for c in vault argocd kargo backstage grafana; do
  vault kv put secret/platform/oidc/$c client_id=$c client_secret='…'
done
```

Vault's own OIDC client secret must also exist as a Kubernetes Secret for the bank-vaults
configurer (it cannot read Vault before configuring it):

```bash
kubectl -n vault create secret generic vault-oidc-client \
  --from-literal=client-secret='…'
```

## 3. Enable OIDC login (after Keycloak is Healthy)

Uncomment `./components/oidc` in `kustomization.yaml` and push. bank-vaults then configures the
discovery URL and role; log in with `vault login -method=oidc`.

## 4. Platform-admin client certificates (break-glass, optional)

```bash
step certificate create "platform-admins CA" ca.crt ca.key --profile root-ca --no-password --insecure
kubectl -n vault create secret generic vault-platform-admin-ca --from-file=ca.crt
# then uncomment ./components/cert-auth in kustomization.yaml and push
step certificate create fero.platform-admins.fkdevops.site fero.crt fero.key \
  --profile leaf --ca ca.crt --ca-key ca.key --not-after 8760h --no-password --insecure
vault login -method=cert -client-cert=fero.crt -client-key=fero.key name=platform-admin
```

## 5. Retire the root token

```bash
vault token revoke "$VAULT_TOKEN"
kubectl -n vault patch secret vault-unseal-keys -p '{"data":{"vault-root":null}}'
```

From now on use `vault login -method=oidc` (Keycloak group `platform-admins`) or the cert method.
