# Helm Charts Catalog

DevSecOps HQ Lab Helm Chart Repository. This repository hosts standalone CustomResourceDefinition (CRD) and utility Helm charts distributed via both a classic Helm repository and GitHub Container Registry (OCI).

## Available Charts

| Chart | Version | App Version | Description |
| --- | --- | --- | --- |
| [aws-load-balancer-controller-crds](charts/aws-load-balancer-controller-crds) | `3.8.0` | `3.8.0` | A Helm chart to install the CustomResourceDefinitions for AWS Load Balancer Controller |
| [cert-manager-crds](charts/cert-manager-crds) | `1.22.0` | `1.22.0` | A Helm chart to install the CustomResourceDefinitions for cert-manager (certificates, issuers, ACME orders and challenges) |
| [cilium-crds](charts/cilium-crds) | `1.20.6` | `1.20.6` | A Helm chart to install the CustomResourceDefinitions for Cilium (cilium.io v2 and v2alpha1) |
| [cloudflared](charts/cloudflared) | `0.1.0` | `0.1.0` | A Helm chart to install the Cloudflare Tunnel connector Deployment (HPA, VPA, ServiceMonitor/PodMonitor) |
| [cluster-api-crds](charts/cluster-api-crds) | `1.15.1` | `1.15.1` | A Helm chart to install the CustomResourceDefinitions for Cluster API core (clusters, machines, ClusterClass, IPAM, runtime extensions) |
| [external-dns-crds](charts/external-dns-crds) | `0.24.0` | `0.24.0` | A Helm chart to install the CustomResourceDefinitions for ExternalDNS (DNSEndpoint, DNSRecord) |
| [external-secrets-crds](charts/external-secrets-crds) | `3.0.0` | `3.0.0` | A Helm chart to install the CustomResourceDefinitions for External Secrets Operator (stores, external/push secrets, generators) |
| [external-snapshotter-crds](charts/external-snapshotter-crds) | `8.7.1` | `8.7.1` | A Helm chart to install the CustomResourceDefinitions for the Kubernetes CSI external-snapshotter (VolumeSnapshot and VolumeGroupSnapshot APIs) |
| [gateway-api-crds](charts/gateway-api-crds) | `1.7.1` | `1.7.1` | A Helm chart to install the CustomResourceDefinitions for Kubernetes Gateway API, standard channel |
| [gateway-api-exp-crds](charts/gateway-api-exp-crds) | `1.7.1` | `1.7.1` | A Helm chart to install the CustomResourceDefinitions for Kubernetes Gateway API, experimental channel |
| [kyverno-crds](charts/kyverno-crds) | `1.20.0` | `1.20.0` | A Helm chart to install the CustomResourceDefinitions for Kyverno (policies, CEL policies, exceptions, policy reports) |
| [node-local-dns](charts/node-local-dns) | `0.1.0` | `0.1.0` | A Helm chart to install the NodeLocal DNSCache DaemonSet (iptables, link-local or Cilium redirect modes; PodMonitor/PrometheusRule) |
| [prometheus-operator-crds](charts/prometheus-operator-crds) | `0.96.0` | `0.96.0` | A Helm chart to install the CustomResourceDefinitions for Prometheus Operator (Prometheus, Alertmanager, ServiceMonitor, PodMonitor, PrometheusRule and related monitoring.coreos.com resources) |
| [secrets-store-csi-driver-crds](charts/secrets-store-csi-driver-crds) | `1.6.2` | `1.6.2` | A Helm chart to install the CustomResourceDefinitions for Secrets Store CSI driver for Kubernetes secrets |
| [traefik-crds](charts/traefik-crds) | `3.8.3` | `3.8.3` | A Helm chart to install the CustomResourceDefinitions for Traefik Proxy (IngressRoutes, Middlewares, TLS options, transports) |
| [velero-crds](charts/velero-crds) | `1.91.0` | `1.91.0` | A Helm chart to install the CustomResourceDefinitions for Velero (backups, restores, schedules, locations, data movers) |
| [vertical-pod-autoscaler-crds](charts/vertical-pod-autoscaler-crds) | `1.8.1` | `1.8.1` | A Helm chart to install the CustomResourceDefinitions for the Kubernetes Vertical Pod Autoscaler (VerticalPodAutoscaler, checkpoints) |

## Usage

Charts are distributed in two ways:

1. **[Classic Helm Repository](https://helm.sh/docs/topics/chart_repository/)** via GitHub Pages
2. **[OCI Registry](https://helm.sh/docs/topics/registries/)** via GitHub Container Registry (ghcr.io)

---

### Method 1: Installing from the Helm Repository

Add the repository to Helm:

```bash
helm repo add dsohqlab https://dsohqlab.github.io/helm-charts
helm repo update
```

Install or upgrade a chart:

```bash
helm upgrade --install <release-name> dsohqlab/<chart-name> --version <version>
```

---

### Method 2: Installing from OCI Registry (Helm 3.8+)

All charts are pushed to the GitHub Container Registry under `ghcr.io/dsohqlab/helm-charts`.

Install directly from OCI:

```bash
helm upgrade --install <release-name> oci://ghcr.io/dsohqlab/helm-charts/<chart-name> --version <version>
```

---

### Uninstalling a Chart

To remove an installed release:

```bash
helm uninstall <release-name>
```

> [!NOTE]
> For CRD charts, removing the chart may retain or delete custom resource definitions depending on the `keepOnUninstall` value setting. Check the documentation in each chart directory for details.
