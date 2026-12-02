# Kubernetes Monitoring Lab

K3d · GitHub Codespaces · Helm · Prometheus · Grafana

Create a single-node Kubernetes cluster. Install the monitoring stack, collect metrics, and test replica scaling.

## Architecture

```mermaid
flowchart TD
    A[GitHub Codespaces] --> B[Docker]
    B --> C[K3d / K3s server]
    C --> D[monitoring namespace]
    D --> E[kube-prometheus-stack]
    E --> P[Prometheus]
    E --> G[Grafana]
    E --> O[Prometheus Operator]
    E --> M[Alertmanager]
    E --> K[kube-state-metrics]
    E --> N[Node Exporter]
```

```mermaid
flowchart LR
    A[Kubernetes API] --> K[kube-state-metrics]
    B[Node metrics] --> N[Node Exporter]
    K -->|Metrics| P[Prometheus]
    N -->|Metrics| P
    P -->|Query results| G[Grafana]
    P -->|Alerts| M[Alertmanager]
```

## Environment

| Item | Configuration |
|---|---|
| Platform | GitHub Codespaces |
| Cluster | `monitoring-cluster` |
| Nodes | 1 server, 0 agents |
| Namespace | `monitoring` |
| Helm release | `monitoring` |
| Chart | `kube-prometheus-stack` |
| Chart version shown | `94.4.0` |

## 1. Prepare the cluster

Install Docker, kubectl, K3d and Helm before you start. Check the tools:

```bash
docker info
kubectl version --client
k3d version
helm version
```

```bash
k3d cluster create monitoring-cluster \
  --servers 1 \
  --agents 0 \
  --wait
kubectl get nodes -o wide
kubectl config current-context
kubectl get pods -n kube-system
kubectl create namespace monitoring
```

## 2. Add the Helm repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm repo list
helm search repo prometheus-community/kube-prometheus-stack
```

![Namespace and Helm repository](screenshots/01-setup.webp)

## 3. Install the monitoring stack

Use [values.yaml](values.yaml). Enable kube-state-metrics and set one replica for Prometheus, Grafana and Alertmanager.

![Initial Helm values](screenshots/02-values.webp)

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f values.yaml
kubectl get pods -n monitoring
```

![Initial monitoring pods](screenshots/03-pods.webp)

All six pods show `Running`. Grafana initially shows `2/3` containers ready.

## 4. Verify resources

```bash
kubectl get deployments -n monitoring
kubectl get pods -n monitoring | grep kube-state-metrics
kubectl get svc -n monitoring
```

![Deployment readiness](screenshots/04-deployments.webp)

Grafana, Prometheus Operator and kube-state-metrics deployments show `1/1` ready.

![Monitoring services](screenshots/05-services.webp)

| Service | Port |
|---|---:|
| Grafana | 80 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| kube-state-metrics | 8080 |
| Node Exporter | 9100 |

## 5. Scale monitoring components

Use [values-scaled.yaml](values-scaled.yaml) to set two replicas for Prometheus, Grafana and Alertmanager.

```bash
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f values-scaled.yaml
kubectl get deployments,statefulsets,daemonsets -n monitoring
kubectl get pods -n monitoring
```

| Component | Initial | Target |
|---|---:|---:|
| Prometheus | 1 | 2 |
| Grafana | 1 | 2 |
| Alertmanager | 1 | 2 |
| kube-state-metrics | 1 | 1 |
| Prometheus Operator | 1 | 1 |
| Node Exporter | 1 | 1 per eligible node |

The source lab notes report successful scaling. The supplied screenshots do not show final replica readiness. Two replicas on one node do not provide node-level high availability.

## 6. Access Grafana and Prometheus

Run each port-forward command in a separate terminal.

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-kube-prometheus-prometheus 9090:9090
```

In Codespaces, open the **Ports** tab. Keep both ports private. Open port `3000` for Grafana and port `9090` for Prometheus.

Grafana username: `admin`. Get the password:

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 -d
echo
```

## 7. Verify metrics

In Grafana, open **Explore**, select Prometheus and run `up`.

![Grafana up query](screenshots/06-grafana.webp)

Result: 22 time series returned. A value of `1` indicates a successful scrape.

In Prometheus, run `kube_pod_info`.

![Prometheus pod information](screenshots/07-prometheus.webp)

Result: 16 time series returned. The query confirms that Kubernetes pod information is available in Prometheus.

Additional queries to test:

| PromQL | Purpose |
|---|---|
| `kube_pod_status_phase` | Pod phases |
| `kube_node_info` | Node information |
| `kube_deployment_status_replicas` | Deployment replicas |
| `kube_deployment_status_replicas_available` | Available replicas |

## 8. Manage the lab

```bash
k3d cluster stop monitoring-cluster
k3d cluster start monitoring-cluster
```

To remove the cluster and its data:

```bash
k3d cluster delete monitoring-cluster
```

## References

[K3d](https://k3d.io/) · [Kubernetes](https://kubernetes.io/docs/) · [Helm](https://helm.sh/docs/) · [Prometheus](https://prometheus.io/docs/) · [Grafana](https://grafana.com/docs/) · [Helm chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
