# K3d SRE Monitoring Lab – Loki, Grafana & Alloy

## 1. Project Overview

This project demonstrates how to build a Kubernetes monitoring and observability environment using K3d, Helm, Loki, Grafana, and Grafana Alloy.

### Objectives

- Create a local Kubernetes cluster using K3d.
- Install Loki for log aggregation.
- Install Grafana for log visualization.
- Install Grafana Alloy to collect Kubernetes pod logs.
- Configure persistent storage.
- Connect Grafana with Loki.
- Access Grafana through GitHub Codespaces.
- Verify log collection and troubleshoot common issues.

## 2. Architecture

```text
             Kubernetes Cluster (K3d)
                       |
          +------------+------------+
          |                         |
      Application Pods          System Pods
          |                         |
          +------------+------------+
                       |
                 Grafana Alloy
                 (Log Collector)
                       |
                       v
                     Loki
                 (Log Storage)
                       |
                       v
                    Grafana
                (Visualization)
                       |
                       v
               GitHub Codespaces
                 Browser Access
```

## 3. Prerequisites

- GitHub account
- GitHub Codespaces
- Linux terminal
- kubectl
- Helm
- K3d
- Docker

Check the available tools:

```bash
docker --version
kubectl version --client
helm version
```

## 4. Install K3d

Install K3d:

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Verify:

```bash
k3d version
```

## 5. Create Kubernetes Cluster

Create the K3d cluster:

```bash
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
```

Set the Kubernetes context:

```bash
kubectl config use-context k3d-ai-devops-lab
```

Verify the cluster:

```bash
kubectl get nodes -o wide
```

Expected result: The K3d server node should be in `Ready` status.

## 6. Install Helm and Add Grafana Repository

Add the Grafana Helm repository:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
```

Update repositories:

```bash
helm repo update
```

Create the monitoring namespace:

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

## 7. Install Loki

Create the Loki configuration file:

```bash
nano loki-values.yaml
```

Add the following configuration:

```yaml
deploymentMode: SingleBinary

loki:
  auth_enabled: false
  useTestSchema: false

  commonConfig:
    replication_factor: 1

  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: loki_index_
          period: 24h

  storage:
    type: filesystem

  limits_config:
    volume_enabled: true

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    size: 10Gi
    accessModes:
      - ReadWriteOnce

backend:
  replicas: 0

read:
  replicas: 0

write:
  replicas: 0

test:
  enabled: false
```

Save the file and install Loki:

```bash
helm upgrade --install loki grafana/loki \
  --namespace monitoring \
  -f loki-values.yaml \
  --set loki.useTestSchema=false \
  --wait \
  --timeout=10m
```

Check Loki resources:

```bash
kubectl get pods -n monitoring
```

Check StatefulSets:

```bash
kubectl get statefulsets -n monitoring
```

Check Helm release:

```bash
helm list -n monitoring
```

## 8. Install Grafana Alloy

Alloy collects logs from Kubernetes pods and forwards them to Loki.

Create the configuration file:

```bash
nano alloy-values.yaml
```

Add:

```yaml
controller:
  type: daemonset

alloy:
  configMap:
    create: true
    content: |
      logging {
        level = "info"
      }

      discovery.kubernetes "pods" {
        role = "pod"
      }

      loki.source.kubernetes "pods" {
        targets = discovery.kubernetes.pods.targets
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.monitoring.svc.cluster.local/loki/api/v1/push"
        }
      }
```

Install Alloy:

```bash
helm upgrade --install alloy grafana/alloy \
  --namespace monitoring \
  -f alloy-values.yaml \
  --wait \
  --timeout=10m
```

Verify Alloy:

```bash
kubectl get daemonsets -n monitoring
kubectl get pods -n monitoring
```

Check Alloy logs:

```bash
kubectl logs daemonset/alloy -n monitoring --all-containers=true --tail=100
```

Alloy should discover Kubernetes pods and start collecting their logs.

## 9. Install Grafana

Create the Grafana values file:

```bash
nano grafana-values.yaml
```

Add:

```yaml
replicas: 1

persistence:
  enabled: true
  type: pvc
  size: 5Gi
  accessModes:
    - ReadWriteOnce

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 1Gi

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        access: proxy
        url: http://loki-gateway.monitoring.svc.cluster.local
        isDefault: false
        editable: true
```

Install Grafana:

```bash
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f grafana-values.yaml \
  --wait \
  --timeout=10m
```

Check Grafana:

```bash
kubectl get pods -n monitoring
```

## 10. Access Grafana in GitHub Codespaces

Start port forwarding:

```bash
kubectl port-forward -n monitoring deployment/grafana 3000:3000 --address 0.0.0.0
```

Open the **Ports** tab in GitHub Codespaces.

Find port `3000` and select **Open in Browser**.

### Grafana Login

Username:

```text
admin
```

Get the password:

```bash
kubectl get secret grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode

echo
```

Log in to Grafana.

## 11. Configure Loki Data Source

In Grafana:

1. Open Connections.
2. Select Data Sources.
3. Check whether Loki is already configured.
4. If it is missing, select Add data source.
5. Choose Loki.
6. Set the URL:

```text
http://loki-gateway.monitoring.svc.cluster.local
```

7. Select Save & Test.

The connection should succeed if Loki is healthy and reachable.

## 12. Generate Test Logs

Create a test pod:

```bash
kubectl run log-generator \
  --image=busybox \
  --namespace=monitoring \
  --restart=Never \
  -- sh -c 'i=1; while true; do echo "Loki test log number $i"; i=$((i+1)); sleep 2; done'
```

Check generated logs:

```bash
kubectl logs log-generator -n monitoring --tail=10
```

These logs should be collected by Alloy and sent to Loki.

## 13. Verify Loki Log Collection

Start Loki Gateway port forwarding:

```bash
kubectl port-forward -n monitoring svc/loki-gateway 3101:80
```

Keep this terminal running.

Open another terminal and check Loki readiness:

```bash
curl -s http://localhost:3101/ready
```

Expected output:

```text
ready
```

Check available labels:

```bash
curl -G -s "http://localhost:3101/loki/api/v1/labels" \
  --data-urlencode 'since=15m'
```

Query monitoring namespace logs:

```bash
START=$(date -u -d '15 minutes ago' +%s%N)
END=$(date -u +%s%N)

curl -G -s "http://localhost:3101/loki/api/v1/query_range" \
  --data-urlencode 'query={namespace="monitoring"}' \
  --data-urlencode "start=$START" \
  --data-urlencode "end=$END" \
  --data-urlencode 'limit=20'
```

Look for:

```text
Loki test log number
```

## 14. View Logs in Grafana

Open Grafana.

Navigate to:

```text
Explore → Loki
```

Select the time range:

```text
Last 15 minutes
```

Run this LogQL query:

```logql
{namespace="monitoring"}
```

To find the test logs:

```logql
{namespace="monitoring"} |= "Loki test log"
```

You should see the logs generated by the test pod.

### Example: Grafana Explore with Loki Logs

The screenshot below shows the Grafana Explore page querying Loki logs from the `monitoring` namespace. In this example, 241 log lines (77.0 kB) are returned for the `loki` container, with selected fields `pod` and `Log line`. The log entries are Loki's own INFO-level query metrics — e.g. `query_type=limited`, `status=200`, `duration=3.07ms`, `total_bytes=1.2kB` — confirming that Loki is healthy, receiving queries from Grafana, and returning results successfully.

![Grafana Explore – Loki logs from the monitoring namespace](images/grafana-explore-loki-logs.png)

## 15. Check Loki Volume Configuration

Loki volume information is useful for understanding log volume over time.

Check whether volume support is enabled:

```bash
kubectl get configmap -n monitoring -o yaml | grep -n -A5 -B5 volume_enabled
```

Expected configuration:

```yaml
limits_config:
  volume_enabled: true
```

Check the Loki volume API:

```bash
START=$(date -u -d '15 minutes ago' +%s%N)
END=$(date -u +%s%N)

curl -G -s "http://localhost:3101/loki/api/v1/index/volume" \
  --data-urlencode 'query={namespace="monitoring"}' \
  --data-urlencode "start=$START" \
  --data-urlencode "end=$END" \
  --data-urlencode 'step=1m' \
  --data-urlencode 'limit=10'
```

If the API returns no volume data, first verify that logs are being ingested and inspect the volume API response.

## 16. Common Troubleshooting Commands

### Check all monitoring pods

```bash
kubectl get pods -n monitoring -o wide
```

### Check deployments

```bash
kubectl get deployments -n monitoring
```

### Check StatefulSets

```bash
kubectl get statefulsets -n monitoring
```

### Check DaemonSets

```bash
kubectl get daemonsets -n monitoring
```

### Check services

```bash
kubectl get svc -n monitoring
```

### Check persistent volumes and claims

```bash
kubectl get pv
kubectl get pvc -n monitoring
```

### Check Alloy logs

```bash
kubectl logs daemonset/alloy -n monitoring --all-containers=true --tail=100
```

### Check Loki logs

```bash
kubectl logs statefulset/loki -n monitoring --all-containers=true --tail=100
```

### Check Grafana logs

```bash
kubectl logs deployment/grafana -n monitoring --tail=100
```

### Describe a pod

```bash
kubectl describe pod <POD_NAME> -n monitoring
```

## 17. Troubleshooting: Port 3100 Already in Use

Problem:

```text
Unable to listen on port 3100:
bind: address already in use
```

Reason:

Another process, possibly an existing kubectl port-forward, is already using port 3100.

Recommended solution: Use another local port.

```bash
kubectl port-forward -n monitoring svc/loki-gateway 3101:80
```

Test:

```bash
curl -s http://localhost:3101/ready
```

To identify an existing port-forward:

```bash
ps aux | grep '[k]ubectl port-forward'
```

Stop an old process only if you have confirmed it is no longer needed:

```bash
kill <PID>
```

## 18. Important Notes About Scaling

This lab uses local filesystem storage for Loki and SQLite for Grafana.

For this configuration:

- Keep Loki SingleBinary at one replica.
- Keep Grafana at one replica with its current SQLite and RWO PVC setup.
- Alloy runs as a DaemonSet, so it creates one pod per Kubernetes node.
- Adding K3d agent nodes increases the number of Alloy pods.

Create additional agent nodes if required:

```bash
k3d node create ai-devops-agent-1 \
  --cluster ai-devops-lab \
  --role agent
```

Check nodes:

```bash
kubectl get nodes
```

Check Alloy pods:

```bash
kubectl get pods -n monitoring -o wide
```

Do not manually scale the Alloy DaemonSet to add collectors. Add Kubernetes nodes instead.

## 19. Final Verification

Run these commands:

```bash
kubectl get nodes
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get pvc -n monitoring
helm list -n monitoring
```

Verify:

- Kubernetes node is Ready.
- Loki is running.
- Grafana is running.
- Alloy is running.
- Loki PVC is Bound, if persistence is enabled.
- Grafana PVC is Bound, if persistence is enabled.
- Loki data source is connected.
- Test logs are visible in Grafana Explore.

### Example: Healthy Cluster Resource State

The screenshot below shows the expected output of `kubectl get deployments`, `kubectl get statefulsets`, `kubectl get daemonsets`, and `kubectl get pods -n monitoring` for a healthy cluster. All workloads (`grafana`, `loki-gateway`, `loki`, `loki-chunks-cache`, `loki-results-cache`, `alloy`, `loki-canary`) are at their target replica count with `0` restarts, and every pod is `Running` on the `k3d-ai-devops-lab-server-0` node (pod IPs in the `10.42.0.x` range). This confirms that the full Grafana + Loki + Alloy stack has been deployed successfully.

![kubectl output – healthy Grafana + Loki monitoring stack](images/kubectl-resources-verify.png)

## 20. Useful Commands for Daily Operations

```bash
# Check cluster
kubectl get nodes

# Check monitoring pods
kubectl get pods -n monitoring

# Check services
kubectl get svc -n monitoring

# Check Helm releases
helm list -n monitoring

# Check Alloy logs
kubectl logs daemonset/alloy -n monitoring --tail=50

# Check Loki logs
kubectl logs statefulset/loki -n monitoring --tail=50

# Check Grafana logs
kubectl logs deployment/grafana -n monitoring --tail=50

# Delete test log pod
kubectl delete pod log-generator -n monitoring
```

## 21. Conclusion

In this project, a Kubernetes monitoring and observability environment was created using K3d and Helm.

Loki stores and indexes logs, Grafana Alloy collects Kubernetes pod logs, and Grafana provides a graphical interface to explore and analyze them.

This lab demonstrates practical DevOps and SRE skills involving Kubernetes, Helm, monitoring, log aggregation, persistent storage, and troubleshooting.

---

**Technologies Used:** K3d | Kubernetes | Helm | Grafana | Loki | Grafana Alloy | GitHub Codespaces
