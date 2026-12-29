# K8TRE Agent Guide

## Repository Structure

- `app_of_apps/root-app-of-apps.yaml` — Root Argo CD `Application` bootstrapping `appsets/` (patches `repoURL` and `targetRevision` across all ApplicationSets).
- `appsets/` — Argo CD `ApplicationSet`s (`agnostics/`, `federation/`, `identity/`, `workspaces/`, `observability/`) using Matrix (`git` directory + `clusters` selector) generators and the `kustomize-with-envsubst-v1.0` CMP plugin.
- `agnostics/` — Platform infrastructure plane. Provider-specific components use `<component>/<vendor>/envs/{dev,stg,prd}/` and match cluster labels (`vendor`, `secret-store`, or `external-dns`).
- `apps/` — Vendor-agnostic K8TRE applications (`backend`, `cr8tor`, `gitea`, `guacamole`, `jupyterhub`, `keycloak`, `observability-*`). They rely on standard abstractions:
  - `ClusterSecretStore/secret-store` (External Secrets Operator)
  - `StorageClass`es `rwo-default` and `rwx-default`
  - `Gateway/internal-gateway` in namespace `gateway`
  - `trust-manager` `Bundle/k8tre-ca-bundle` (public CAs + internal `k8tre-ca`)
- `ci/` & `tests/` — Secret bootstrapping (`ci/create-ci-secrets.py` supports `kubernetes`, `aws-ssm`, and `gcp-sm`) and pytest/Playwright E2E tests.
- `../k8tre-gcp` — Companion Terraform/OpenTofu repository provisioning GCP/GKE infrastructure, networking, Cloud DNS, Certificate Manager, Cloud Armor, storage classes, Cilium, and Argo CD.

## Argo CD ApplicationSet & CMP Conventions

- All `ApplicationSet`s set `goTemplate: true` and `goTemplateOptions: ["missingkey=error"]`.
- **Do not use Sprig `hasKey` or `get` on `.metadata.labels`:** Argo CD passes `.metadata.labels` as a Go `map[string]string` (not `map[string]interface{}`), which fails with `RenderTemplateParamsError`. For optional provider-specific cluster labels, use:
  ```yaml
  value: "{{range $k, $v := .metadata.labels}}{{if eq $k \"project-id\"}}{{$v}}{{end}}{{end}}"
  ```
- Any new `${VAR}` placeholder added to an ApplicationSet's `plugin.env` must also be added to the `cmp-plugin` `sed` script (e.g. in `../k8tre-gcp/apps.tf`). Because `plugin.yaml` is mounted via `subPath`, **`argocd-repo-server` must be restarted** (`kubectl rollout restart deployment argocd-repo-server -n argocd`) after updating `cmp-plugin`.
- `ExternalSecret` `remoteRef.key` names must only contain lowercase letters, numbers, hyphens, and underscores (required by GCP Secret Manager).

## GCP / GKE Architecture (with `../k8tre-gcp`)

### Cluster Labels & Workload Identity
- `../k8tre-gcp/apps.tf` sets cluster secret labels: `vendor=gcp`, `secret-store=gcp`, `external-dns=gcp`, `environment`, `cluster-name`, `external-domain`, `region`, `project-id`, and `gateway-ip-name`, plus cluster secret annotation `gateway-allowed-cidrs` (`[cidr1,cidr2]`).
- `../k8tre-gcp/k8tre-gke/serviceaccounts.tf` uses **direct Kubernetes ServiceAccount IAM bindings** via GKE Workload Identity Federation (`principal://iam.googleapis.com/.../subject/ns/<ns>/sa/<sa>`) for `external-secrets/external-secrets` and `externaldns/externaldns-sa`. No `iam.gke.io/gcp-service-account` KSA annotations are required.
- Storage classes `rwo-default` and `rwx-default` are provisioned by `../k8tre-gcp/apps.tf` (`agnostics/storage-class/gcp/README.md` is a placeholder, matching `aws/`).
- `cluster-autoscaler`, `loadbalancer`, `kare-dns`, and `nginx` are not needed on GKE (no `gcp/` overlays).

### Single Cilium L4 LoadBalancer & Private DNS (`agnostics/gateway/gcp/`, `agnostics/externaldns/gcp/`)
- **Single `Gateway/internal-gateway` (`cilium-lb-gateway-class`):**
  - Uses a `CiliumGatewayClassConfig` (`agnostics/gateway/gcp/base/gateway-class-lb.yaml`) with `service.type: LoadBalancer` and `service.loadBalancerSourceRanges: ${GATEWAY_ALLOWED_CIDRS}` (enforced by GKE's native GCP firewall rule on both port 80 and port 443 — no Cloud Armor or `PREMIUM` network tier required).
  - Patches `spec.infrastructure.annotations` with `cloud.google.com/l4-rbs: "enabled"`, `cloud.google.com/network-tier: "Standard"`, and `networking.gke.io/load-balancer-ip-addresses: "${GATEWAY_IP_NAME}"` pointing to a regional `STANDARD` static IP resource (`google_compute_address.gateway` in `../k8tre-gcp/services.tf`). Do not use `Gateway.spec.addresses` on GKE (Cilium maps it to `io.cilium/lb-ipam-ips`, which GKE's LoadBalancer controller ignores), and `l4-rbs: "enabled"` is required so GKE uses the backend-service L4 controller (legacy target-pool ignores `load-balancer-ip-addresses`).
  - Public wildcard DNS (`*.<domain>` → static IP) is managed externally.
  - Because `cmp-plugin` uses `sed` and CIDRs contain `/`, `GATEWAY_ALLOWED_CIDRS` uses `|` as the `sed` delimiter and an unquoted YAML flow sequence (`[1.2.3.4/32,...]`) passed via cluster secret annotation.
- **TLS termination (`gateway/gw-tls`) & in-cluster trust:**
  - Terminated in Cilium Envoy using `gateway/gw-tls`, synced from GCP Secret Manager secret `gateway-tls` (`tls.crt` + `tls.key`) via `agnostics/gateway/gcp/base/gw-tls-external-secret.yaml` (`cert-manager.io/cluster-issuer` is removed from `internal-gateway`).
  - `../k8tre-gcp` populates `gateway-tls` via `module "certificate"` (`var.gateway_tls_mode`): either `"selfsigned"` (ECDSA self-signed CA cert for dev/`nip.io`) or `"lego"` (weekly `cert-sync/lego-cert-sync` `CronJob` on `k8tre-dev-argocd` with direct KSA Workload Identity running `ghcr.io/manics/lego-cert-sync-image:main` with `lego --dns-persist` against Google Trust Services).
  - `gw-tls-external-secret.yaml` also mirrors `ca.crt` (the self-signed cert in `selfsigned` mode, or the AIA-resolved root CA in `lego` mode) into `cert-manager/gateway-tls-ca` (label `k8tre.io/trust-bundle: "true"`), which `agnostics/trust-manager/base/trust-bundle.yaml` merges into `k8tre-ca-bundle` via `secret.selector` so in-cluster pods trust `selfsigned`, `googletrust-staging`, and `googletrust` prod certs automatically.
- **Intra-cluster traffic (private Cloud DNS):**
  - `external-dns` (`agnostics/externaldns/gcp/base/values.yaml`) runs with `--google-zone-visibility=private`, `--gateway-label-filter=app.kubernetes.io/component=gateway`, and `sources: [gateway-httproute, service, pod]` (including `pod` for `dc0.ad.${DOMAIN}`).
  - With Cilium `kubeProxyReplacement: true`, pods connecting to `internal-gateway`'s `LoadBalancer` IP are intercepted in eBPF on the source node and routed directly to `cilium-envoy` — keeping all pod-to-pod HTTPS traffic inside the cluster.

### Cilium & GKE Cloud DNS Network Policies
- GKE Dataplane V2 (`ADVANCED_DATAPATH`) does **not** expose `cilium.io/v2` CRDs (`CiliumNetworkPolicy` / `CiliumClusterwideNetworkPolicy`). `../k8tre-gcp` therefore uses `LEGACY_DATAPATH` + self-managed OSS Cilium (`kubeProxyReplacement: true`, `bpf.hostLegacyRouting: true`, `gatewayAPI.enabled: true`, `rollOutCiliumPods: true`, `operator.rollOutPods: true`) and installs the `grpcroutes.gateway.networking.k8s.io` CRD (missing from GKE `CHANNEL_STANDARD`, required by Cilium's Gateway controller).
- With GKE `cluster_dns = "CLOUD_DNS"`, pods resolve DNS via **`169.254.20.10:53`** (and GKE metadata at `169.254.169.254:80`), which Cilium may classify as `toEntities: [host]` as well as `toCIDR`.
- Any Cilium policy using `toFQDNs` must attach `rules.dns: [{matchPattern: "*"}]` on its port `53` egress rules (including `toEntities: [host]` port `53`).
- `agnostics/default-network-policy/gcp/base/clusterwide-networkpolicy.yaml` defines:
  - `allow-all-selected-namespaces` (`kube-system`)
  - `k8tre-default-network-policy` (non-project namespaces: VPC, GKE metadata/Cloud DNS, Private Google Access VIPs, `**.googleapis.com`, `**.${DOMAIN}`, GCP LB health-check ingress)
  - `allow-gke-cloud-dns-project-namespaces` (project namespaces: **port `53` only** for VDI and Jupyter singleuser pods, keeping port `80` metadata blocked).

## Validation

Validate kustomize overlays (including Helm charts) and ApplicationSets before committing:

```bash
kubectl kustomize --enable-helm --load-restrictor LoadRestrictionsNone <path>
kubectl kustomize appsets
```

Avoid committing untracked local helper files (`TASK1.md`, `install-*.sh`, `argocd-portforward.sh`).
