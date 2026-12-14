# DEVOPS / SRE --- Monitoring Lab Guide

### Kubernetes Observability with K3s

**Step-by-step installation and configuration**

> **Stack:** Kubernetes (K3s) • Helm • Prometheus • Grafana • Loki •
> Alloy • OpenTelemetry Collector • Tempo

------------------------------------------------------------------------

## Purpose

Build a Kubernetes observability stack in an iximiuz Labs K3s
playground. Collect metrics with Prometheus, pod logs with Grafana Alloy
and Loki, and distributed traces with OpenTelemetry Collector and Tempo.
Explore metrics, logs, and traces in Grafana.

## Environment

-   **Client:** Windows 11 + Ubuntu on WSL2 running the `labctl` client.
-   **Remote shell:** iximiuz playground shell (prompt:
    `laborant@dev-machine`) for `kubectl` and Helm commands.

## Status at the End

Prometheus, Grafana, Loki, and Grafana Alloy were installed; all
monitoring pods were `Running`; Loki readiness and labels API checks
succeeded; Loki was added to Grafana, and the Grafana dashboard opened
at `localhost:3000`.

------------------------------------------------------------------------

## 1. Lab Architecture and Traffic Flow

    Kubernetes Nodes & Pods  →  Prometheus (Metrics)  →  Grafana (Dashboards)
                             →  Alloy (Pod Logs)       →  Loki (Log Store)  →  Grafana

-   **Prometheus** scrapes metrics from Kubernetes components and
    exporters.
-   **Grafana** queries Prometheus for metrics.
-   **Grafana Alloy** discovers Kubernetes pods and reads their logs
    through the Kubernetes API.
-   **Alloy** pushes those logs to **Loki**.
-   **Grafana** queries Loki when you explore logs.

> **Important:** The lab uses a single-replica Alloy Deployment with
> Kubernetes API log collection. Loki authentication is disabled and
> Loki storage is ephemeral. These are lab settings, **not** production
> recommendations.

------------------------------------------------------------------------

## 2. Prepare Ubuntu WSL2 and Install labctl

Open PowerShell on Windows and check that Ubuntu is installed:

``` bash
wsl -l -v
```

If you need to reset the Ubuntu password, open Ubuntu as root from
PowerShell:

``` bash
wsl -d Ubuntu -u root
passwd jitendra_reddy
```

Return to the normal Ubuntu user and verify:

``` bash
whoami
```

Install the iximiuz `labctl` CLI inside Ubuntu WSL:

``` bash
curl -sf https://labs.iximiuz.com/cli/install.sh | sh
```

Authenticate:

``` bash
labctl auth login
```

> **Expected:** The login command may say `Already logged in` if
> authentication is already configured.

------------------------------------------------------------------------

## 3. Start and Enter Your K3s Playground

Start a K3s playground **only if** you do not already have a running
one:

``` bash
labctl playground start k3s
```

Record the **Run ID** printed by `labctl`. Use your own current Run ID
in the next command:

``` bash
labctl ssh YOUR_RUN_ID
```

> **Shell distinction:** The Windows/WSL Ubuntu shell runs `labctl`.
> After SSH, the remote playground prompt appears as
> `laborant@dev-machine:~$`. Run `kubectl` and Helm commands in this
> remote shell.
>
> **Avoid:** Do not start another playground if your current one is
> already running. Reuse its Run ID.

------------------------------------------------------------------------

## 4. Check the Kubernetes Cluster

Confirm the Kubernetes connection:

``` bash
kubectl get nodes -o wide
kubectl get namespaces
```

Check node resource usage and allocatable resources:

``` bash
kubectl top nodes
kubectl describe nodes | grep -A 8 "Allocatable:"
```

> The lab cluster previously showed three nodes: `cplane-01`, `node-01`,
> and `node-02`, with about **8 allocatable CPUs** and **\~12 GiB
> allocatable memory** in total. Your current numbers may differ.

Create the monitoring namespace:

``` bash
kubectl create namespace monitoring
```

> If it already exists, Kubernetes will report that the namespace
> already exists. That is fine; continue.

------------------------------------------------------------------------

## 5. Install Helm Chart Repositories

Add the Prometheus Community and Grafana repositories, then update the
local chart index:

``` bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

Add the Grafana Community repository for the Loki chart:

``` bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update
```

Verify the repositories and chart:

``` bash
helm repo list
helm search repo prometheus-community/kube-prometheus-stack
helm search repo grafana/alloy
```

------------------------------------------------------------------------

## 6. Install Prometheus and Grafana

### 6.1 Create the Values File

Create a YAML file in the remote playground shell:

``` bash
nano monitoring-values.yaml
```

Paste the complete configuration below. In nano, save with `Ctrl+O`,
press `Enter`, then exit with `Ctrl+X`.

``` yaml
alertmanager:
  enabled: false

grafana:
  enabled: true
  adminUser: admin
  adminPassword: "LabGrafana@2026!"
  persistence:
    enabled: false
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 384Mi

prometheus:
  enabled: true
  prometheusSpec:
    replicas: 1
    retention: 6h
    retentionSize: "1GB"
    scrapeInterval: 30s
    evaluationInterval: 30s
    resources:
      requests:
        cpu: 200m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 1Gi

prometheusOperator:
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 256Mi

kube-state-metrics:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 128Mi

prometheus-node-exporter:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 128Mi
```

### 6.2 Install Using Helm

``` bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values monitoring-values.yaml \
  --wait \
  --timeout 10m
```

### 6.3 Verify

``` bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Wait until the Grafana, Prometheus, Operator, kube-state-metrics, and
node-exporter pods show `Running` and their `READY` columns show all
containers ready (e.g., `3/3` or `2/2`).

> **Grafana lab login:** Username `admin`; password `LabGrafana@2026!`.
> This is a temporary lab password. **Do not reuse it in production.**

------------------------------------------------------------------------

## 7. Install Loki

### 7.1 Create `loki-values.yaml`

``` bash
nano loki-values.yaml
```

Paste this single-binary, filesystem-backed configuration. Save with
`Ctrl+O`, `Enter`, `Ctrl+X`.

``` yaml
deploymentMode: Monolithic

loki:
  auth_enabled: false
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
    allow_structured_metadata: true
    retention_period: 24h

singleBinary:
  replicas: 1
  persistence:
    enabled: false
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 1Gi

gateway:
  enabled: false
lokiCanary:
  enabled: true
chunksCache:
  enabled: false
resultsCache:
  enabled: false

backend:
  replicas: 0
read:
  replicas: 0
write:
  replicas: 0
ingester:
  replicas: 0
querier:
  replicas: 0
queryFrontend:
  replicas: 0
queryScheduler:
  replicas: 0
distributor:
  replicas: 0
compactor:
  replicas: 0
indexGateway:
  replicas: 0
bloomPlanner:
  replicas: 0
bloomBuilder:
  replicas: 0
bloomGateway:
  replicas: 0
```

### 7.2 Install Loki

``` bash
helm upgrade --install loki grafana-community/loki \
  --namespace monitoring \
  --values loki-values.yaml \
  --wait \
  --timeout 10m
```

### 7.3 Verify Loki Pods and Service

``` bash
kubectl get pods -n monitoring
kubectl get svc loki -n monitoring
```

The Loki service is available inside the cluster at:

    http://loki.monitoring.svc.cluster.local:3100

The log push endpoint used by Alloy is:

    http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push

------------------------------------------------------------------------

## 8. Install Grafana Alloy to Collect Kubernetes Logs

### 8.1 Create `alloy-values.yaml`

``` bash
nano alloy-values.yaml
```

Paste the configuration below. This uses one Alloy Deployment replica.
Alloy discovers pods through the Kubernetes API and forwards their logs
to Loki. Save with `Ctrl+O`, `Enter`, `Ctrl+X`.

``` yaml
controller:
  type: deployment
  replicas: 1

alloy:
  mounts:
    varlog: false

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

configMap:
  create: true
  content: |
    logging {
      level = "info"
      format = "logfmt"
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
        url = "http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push"
      }
    }
```

### 8.2 Install Alloy

``` bash
helm upgrade --install alloy grafana/alloy \
  --namespace monitoring \
  --values alloy-values.yaml \
  --wait \
  --timeout 10m
```

### 8.3 Verify Alloy

``` bash
kubectl get pods -n monitoring
kubectl get deployments -n monitoring
```

Find the Alloy pod/deployment name. In this lab it was
`alloy-679b6cffbf-n2zfb` and the pod showed `2/2 Running`. Read its
Alloy container logs:

``` bash
kubectl logs deployment/alloy -n monitoring -c alloy --tail=50
```

Look for errors:

``` bash
kubectl logs deployment/alloy -n monitoring -c alloy --tail=200 | grep -i error
```

> **If `deployment/alloy` is not found:** Use
> `kubectl get deployments -n monitoring` and
> `kubectl get pods -n monitoring` to identify the actual name, then
> substitute it in the logs command.

------------------------------------------------------------------------

## 9. Verify Loki Is Ready and Receiving Labels

Run a temporary curl pod to check Loki readiness:

``` bash
kubectl run loki-check \
  --namespace monitoring \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -s http://loki.monitoring.svc.cluster.local:3100/ready
```

**Expected output:**

    ready

Check labels available in Loki:

``` bash
kubectl run loki-label-check \
  --namespace monitoring \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -s http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/labels
```

The lab returned:

``` json
{"status":"success","data":["instance","job","pod","service_name","stream"]}
```

This confirms Loki has indexed label names from ingested log streams.
The exact labels depend on the collection configuration and available
logs.

------------------------------------------------------------------------

## 10. Open Grafana at `localhost:3000`

The Grafana service is inside the Kubernetes cluster. The
`kubectl port-forward` command exposes its service port 80 as port 3000
in the remote playground shell:

``` bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

Keep this command running. To open the remote playground port from
Windows localhost, use the `labctl port-forward` feature from a
**separate Ubuntu WSL terminal**, using your current playground Run ID:

``` bash
labctl playground list
labctl port-forward YOUR_RUN_ID -m dev-machine -L 3000:3000
```

> **Port-forward note:** The second command is run in Ubuntu WSL,
> **not** inside the `laborant@dev-machine` remote shell. Keep both
> forwarding processes running while using Grafana. If the `labctl`
> syntax differs in a newer CLI version, check `labctl --help` and the
> playground/port-forward help for that installed version.

Open this address in the Windows browser:

    http://localhost:3000

Sign in with:

  Field      Value
  ---------- --------------------
  Username   `admin`
  Password   `LabGrafana@2026!`

The Grafana dashboard opened successfully in the lab.

------------------------------------------------------------------------

## 11. Add Loki as a Grafana Data Source

1.  In Grafana, open **Connections**.

2.  Choose **Data sources**.

3.  Click **Add data source**.

4.  Search for and select **Loki**.

5.  In the **URL** field, enter the in-cluster Loki service address:

        http://loki.monitoring.svc.cluster.local:3100

6.  Leave other settings at their defaults for this lab.

7.  Click **Save & test**.

> The user confirmed that Loki connected successfully.

------------------------------------------------------------------------

## 12. View Kubernetes Logs in Grafana Explore

1.  In Grafana, open **Explore**.
2.  Choose **Loki** as the data source.
3.  Select **Code** mode if the query builder is shown.
4.  Set the time range to **Last 15 minutes** (or a suitable range).
5.  Enter a LogQL query and click **Run query**.

### 12.1 Useful LogQL Examples

``` logql
# Logs from the monitoring namespace
{namespace="monitoring"}

# All streams with a pod label
{pod=~".+"}

# Prometheus-related pod logs
{pod=~".*prometheus.*"}

# Grafana pod logs
{pod=~".*grafana.*"}

# Search log lines containing the word "error"
{pod=~".+"} |= "error"

# Loki-related pod logs
{pod=~".*loki.*"}
```

> **If a query returns no logs:** Widen the time range, check that Alloy
> is `Running`, inspect Alloy logs, and confirm the label names with the
> Loki labels API. Label names and values are case-sensitive.

------------------------------------------------------------------------

## 13. Final Verification Checklist

-   [ ] `labctl` authenticated and connected to the intended K3s
    playground
-   [ ] `kubectl` can list cluster nodes
-   [ ] `monitoring` namespace exists
-   [ ] Prometheus and Grafana Helm release installed
-   [ ] Loki Helm release installed
-   [ ] Alloy Helm release installed
-   [ ] All monitoring pods show `Running` and ready containers
-   [ ] Loki `/ready` endpoint returned `ready`
-   [ ] Loki labels API returned `status` `success`
-   [ ] Grafana opened at `http://localhost:3000`
-   [ ] Loki data source **Save & test** succeeded
-   [ ] Grafana Explore returned Kubernetes log lines

------------------------------------------------------------------------

## 14. Troubleshooting Quick Reference

  -------------------------------------------------------------------------------------------
  Problem                Checks / Action
  ---------------------- --------------------------------------------------------------------
  Pod stuck `Pending` /  `kubectl describe pod POD_NAME -n monitoring`; inspect Events, image
  `ContainerCreating`    pulls, and resource availability.

  Pod is not ready       `kubectl get pods -n monitoring`;
                         `kubectl describe pod POD_NAME -n monitoring`; inspect container
                         logs.

  Alloy log errors       `kubectl logs deployment/alloy -n monitoring -c alloy --tail=100`;
                         verify its config and Loki service URL.

  Loki readiness fails   `kubectl get pods,svc -n monitoring`;
                         `kubectl logs loki-0 -n monitoring --all-containers --tail=100`.

  Grafana cannot reach   Use the in-cluster URL
  Loki                   `http://loki.monitoring.svc.cluster.local:3100` in Grafana, **not**
                         `localhost`.

  Grafana localhost page Ensure `kubectl port-forward` is still running and the `labctl`
  unavailable            forwarding process is active in WSL.

  Explore shows no logs  Increase time range; check Alloy logs; inspect labels from
                         `/loki/api/v1/labels`; try `{pod=~".+"}`.
  -------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Lab Limitations and Security Notes

-   The Grafana password is stored as plain text in the lab values file.
    Use a **secret-management approach** and a strong unique password in
    production.
-   Loki `auth_enabled` is `false` in this isolated lab. Production Loki
    deployments should be protected by authentication and network
    controls.
-   Loki and Grafana **persistence are disabled** in these values files.
    Data may be lost if pods are recreated or the playground is deleted.
-   The Loki setup uses a **single replica** and filesystem storage. It
    is for learning, not high availability.
-   The playground is temporary. **Save your YAML files outside the
    playground** if you want to keep them after the lab ends.

------------------------------------------------------------------------

## 16. Screenshot Checkpoints

No actual screenshots were attached in this conversation, so this guide
does not pretend to contain screenshots from your machine. Capture these
real screenshots while repeating or reviewing the lab, then insert them
at the matching sections:

-   WSL terminal showing `labctl` authentication and playground SSH
    connection (Sections 2--3).
-   `kubectl get nodes -o wide` showing the K3s nodes (Section 4).
-   `helm list -n monitoring` and `kubectl get pods -n monitoring`
    showing the installed stack (Sections 6--8).
-   Loki `/ready` output showing `ready` and labels API output showing
    `status success` (Section 9).
-   Grafana home page open at `localhost:3000` (Section 10).
-   Grafana Loki data source page showing **Save & test** success
    (Section 11).
-   Grafana Explore showing log lines for `{namespace="monitoring"}`
    (Section 12).

------------------------------------------------------------------------

## 17. What Has Been Completed and What Comes Next

### Completed in this lab

-   K3s playground access through `labctl` CLI.
-   Prometheus and Grafana installation through Helm.
-   Loki installation through Helm.
-   Grafana Alloy installation and Kubernetes pod log collection.
-   Loki readiness and label verification.
-   Grafana access through `localhost:3000` and Loki data source
    configuration.
-   Kubernetes logs explored using LogQL.

### Suggested next practical exercises

-   Build a custom Grafana dashboard for node and pod CPU/memory.
-   Create Prometheus alert rules for high CPU, memory pressure, and pod
    restarts.
-   Configure Alertmanager and a notification receiver.
-   Practice troubleshooting an application using metrics and logs
    together.

------------------------------------------------------------------------

**Stack:** Prometheus • Grafana • Loki • Grafana Alloy • OpenTelemetry
Collector • Tempo

------------------------------------------------------------------------

## 18. Add Distributed Tracing with Grafana Tempo

### 18.1 Architecture and Data Flow

The tracing part of the lab adds two components:

``` text
Python application
       |
       | OTLP gRPC (4317)
       v
OpenTelemetry Collector
       |
       | OTLP gRPC (4317)
       v
Grafana Tempo
       |
       | HTTP query API (3200)
       v
Grafana Explore
```

-   **Python application:** creates spans for application operations
    such as order processing, validation, and payment.
-   **OpenTelemetry Collector:** receives OTLP traces, processes them,
    and exports them to Tempo.
-   **Tempo:** stores and makes traces searchable.
-   **Grafana:** queries Tempo through its HTTP API and displays traces.

> **Important ports:** `4317` is OTLP gRPC ingestion; `4318` is OTLP
> HTTP ingestion; `3200` is Tempo's HTTP query/API port. Use port `3200`
> for Grafana's Tempo data source, not `4317`.

### 18.2 Confirm the Helm repositories

Run these commands in the remote `laborant@dev-machine` shell:

``` bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

Check available charts:

``` bash
helm search repo grafana/tempo
helm search repo grafana-community/tempo
helm search repo open-telemetry/opentelemetry-collector
```

Before installing or upgrading, inspect the chart's values. Chart keys
can change between versions:

``` bash
helm show values grafana/tempo > tempo-chart-defaults.yaml
helm show values open-telemetry/opentelemetry-collector > otel-chart-defaults.yaml
```

The examples below follow the lab's single-binary Tempo and
Deployment-mode Collector pattern. If the chart version you select uses
different keys, compare with the generated defaults before applying the
file.

### 18.3 Create `tempo-values.yaml`

``` bash
nano tempo-values.yaml
```

Use this single-binary, local-storage lab configuration:

``` yaml
tempo:
  reportingEnabled: false
  retention: 24h

  server:
    http_listen_port: 3200

  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

  storage:
    trace:
      backend: local
      local:
        path: /var/tempo/traces
      wal:
        path: /var/tempo/wal

  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 1Gi

persistence:
  enabled: false

replicas: 1
```

Save the file in nano with `Ctrl+O`, `Enter`, then `Ctrl+X`.

> This is a learning configuration. Local storage and disabled
> persistence mean traces can be lost when the pod is recreated or the
> playground is deleted. The exact Tempo chart schema is
> version-dependent; use `helm show values` for the chart you actually
> install.

### 18.4 Install Tempo

For the lab chart repository used in this guide:

``` bash
helm upgrade --install tempo grafana/tempo \
  --namespace monitoring \
  --values tempo-values.yaml \
  --wait \
  --timeout 10m
```

If your chart is available only from `grafana-community`, use the exact
chart returned by `helm search repo` and inspect its values first. Do
not switch chart names without checking the values schema.

Verify the release, pods, and services:

``` bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring | grep tempo
```

Find the Tempo service and confirm its ports:

``` bash
kubectl describe svc tempo -n monitoring
```

If the service is not named `tempo`, use the actual service name shown
by `kubectl get svc -n monitoring`.

Check Tempo readiness from inside the cluster:

``` bash
kubectl run tempo-check \
  --namespace monitoring \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -s http://tempo.monitoring.svc.cluster.local:3200/ready
```

Expected output is normally:

``` text
ready
```

### 18.5 Create `otel-values.yaml`

The OpenTelemetry Collector receives OTLP from the Python application
and forwards traces to Tempo. Create the file:

``` bash
nano otel-values.yaml
```

Use this Deployment-mode configuration:

``` yaml
mode: deployment

replicaCount: 1

image:
  repository: otel/opentelemetry-collector

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: ${env:MY_POD_IP}:4317
        http:
          endpoint: ${env:MY_POD_IP}:4318

  processors:
    memory_limiter:
      check_interval: 5s
      limit_percentage: 80
      spike_limit_percentage: 25
    batch: {}

  exporters:
    otlp_grpc:
      endpoint: tempo.monitoring.svc.cluster.local:4317
      tls:
        insecure: true
    debug:
      verbosity: basic

  extensions:
    health_check:
      endpoint: ${env:MY_POD_IP}:13133

  service:
    extensions:
      - health_check
    pipelines:
      traces:
        receivers:
          - otlp
        processors:
          - memory_limiter
          - batch
        exporters:
          - otlp_grpc
          - debug
      metrics: null
      logs: null
```

Save the file. The exporter is named `otlp_grpc` to avoid the deprecated
exporter name `otlp` seen in the lab's Helm output.

> The Collector chart requires a valid health-check extension and
> matching pipeline component names. The chart's defaults and available
> components can vary by version. If Helm reports an invalid component
> or configuration, inspect `otel-chart-defaults.yaml` and the Collector
> pod logs.

### 18.6 Install the OpenTelemetry Collector

``` bash
helm upgrade --install otel-collector \
  open-telemetry/opentelemetry-collector \
  --namespace monitoring \
  --values otel-values.yaml \
  --wait \
  --timeout 10m
```

Verify:

``` bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring | grep -E 'otel|collector'
```

Get the exact Collector service name and ports:

``` bash
kubectl get svc -n monitoring
```

The service created by this release is often named
`otel-collector-opentelemetry-collector`, but always use the name
returned by your cluster.

Inspect Collector logs:

``` bash
kubectl logs deployment/otel-collector-opentelemetry-collector \
  -n monitoring \
  --tail=100
```

If the deployment name differs, find it first:

``` bash
kubectl get deployments -n monitoring
```

------------------------------------------------------------------------

## 19. Create and Run the Python OpenTelemetry Demo

### 19.1 Install the Python virtual-environment package

On the remote Ubuntu playground shell, check the Python version:

``` bash
python3 --version
```

If `python3 -m venv` reports that `ensurepip` is unavailable, install
the matching package. For Python 3.12:

``` bash
sudo apt update
sudo apt install -y python3.12-venv
```

If your Python version is different, install the matching
`pythonX.Y-venv` package or the distribution package:

``` bash
sudo apt install -y python3-venv
```

### 19.2 Create the Python project

``` bash
mkdir -p ~/python-otel-demo
cd ~/python-otel-demo
```

Create `requirements.txt`:

``` bash
cat <<'EOF' > requirements.txt
opentelemetry-api
opentelemetry-sdk
opentelemetry-exporter-otlp-proto-grpc
EOF
```

Remove an incomplete virtual environment if one was created earlier,
then create it again:

``` bash
rm -rf venv
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The terminal prompt should now begin with `(venv)`.

### 19.3 Create `app.py`

``` bash
cat <<'EOF' > app.py
import time

from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import (
    OTLPSpanExporter,
)

resource = Resource.create({
    "service.name": "python-otel-demo",
    "deployment.environment": "development",
})

provider = TracerProvider(resource=resource)

exporter = OTLPSpanExporter(
    endpoint="localhost:4317",
    insecure=True,
)

provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("python-demo")


def validate_order(order_id):
    with tracer.start_as_current_span("validate-order") as span:
        span.set_attribute("order.id", order_id)
        time.sleep(0.2)
        print(f"Order {order_id} validated")


def process_payment(order_id):
    with tracer.start_as_current_span("payment-processing") as span:
        span.set_attribute("order.id", order_id)
        time.sleep(0.3)
        print(f"Payment completed for order {order_id}")


def process_order(order_id):
    with tracer.start_as_current_span("process-order") as span:
        span.set_attribute("order.id", order_id)
        print(f"Processing order {order_id}")
        validate_order(order_id)
        process_payment(order_id)
        print(f"Order {order_id} completed")


try:
    for order_id in range(1, 11):
        process_order(order_id)
        time.sleep(1)
finally:
    # Flush pending spans before the application exits.
    provider.shutdown()

print("Python tracing demo finished. Check Collector logs and Tempo for exported traces.")
EOF
```

### 19.4 Forward the Collector's OTLP port

The Python program sends traces to `localhost:4317`. Therefore, a
port-forward must be running in the same remote playground network
environment.

Open a second remote playground terminal and run the command with the
actual service name:

``` bash
kubectl port-forward -n monitoring svc/otel-collector-opentelemetry-collector 4317:4317
```

Keep this command running. If your service has another name, replace it
with the name from:

``` bash
kubectl get svc -n monitoring
```

### 19.5 Run the Python program

In the first remote playground terminal:

``` bash
cd ~/python-otel-demo
source venv/bin/activate
python app.py
```

Expected application output includes:

``` text
Processing order 1
Order 1 validated
Payment completed for order 1
Order 1 completed
...
Python tracing demo finished. Check Collector logs and Tempo for exported traces.
```

Check the Collector logs for successful export or errors:

``` bash
kubectl logs deployment/otel-collector-opentelemetry-collector \
  -n monitoring \
  --tail=100
```

> **Troubleshooting `Connection refused`:** If Python reports that
> `localhost:4317` is refused, the Collector port-forward is not
> running, is using the wrong service, or is running in a different
> environment. Keep the port-forward terminal open while the Python
> program runs. The final Python print statement is not proof that
> traces reached Tempo; verify Collector logs and query Tempo in
> Grafana.

------------------------------------------------------------------------

## 20. Add Tempo and OpenTelemetry Data Sources in Grafana

### 20.1 Open Grafana

Use the existing Grafana port-forward in the remote playground shell:

``` bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

In a separate Ubuntu WSL terminal on the local machine, expose the
remote playground port using your actual Run ID:

``` bash
labctl playground list
labctl port-forward YOUR_RUN_ID -m dev-machine -L 3000:3000
```

Open:

``` text
http://localhost:3000
```

Sign in using the Grafana credentials configured in
`monitoring-values.yaml`.

### 20.2 Add Tempo as a Grafana Data Source

1.  Open **Connections → Data sources**.
2.  Click **Add data source**.
3.  Select **Tempo**.
4.  In the URL field, enter:

``` text
http://tempo.monitoring.svc.cluster.local:3200
```

5.  Click **Save & test**.

This is the in-cluster Tempo HTTP query endpoint. Do not enter the OTLP
gRPC ingestion port `4317` as the Grafana data source URL.

If the Tempo service name differs, check:

``` bash
kubectl get svc -n monitoring | grep tempo
```

### 20.3 Add OpenTelemetry Collector as a Grafana Data Source?

The OpenTelemetry Collector is a telemetry receiver/processor/exporter,
not the trace-query backend. For this lab, **add Tempo as the Grafana
tracing data source**, not the Collector. Grafana queries Tempo to
search and display traces.

### 20.4 Data Source Reference Table

  ----------------------------------------------------------------------------------------------------------------------------------------
  Component         Grafana data      URL / port                                                                         Purpose
                    source?                                                                                              
  ----------------- ----------------- ---------------------------------------------------------------------------------- -----------------
  Prometheus        Yes               `http://prometheus-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090`   Metrics
                                      (verify service name)                                                              

  Loki              Yes               `http://loki.monitoring.svc.cluster.local:3100`                                    Logs

  Tempo             Yes               `http://tempo.monitoring.svc.cluster.local:3200`                                   Traces

  OpenTelemetry     No, not for trace OTLP gRPC `4317`, OTLP HTTP `4318`                                                 Receives and
  Collector         search                                                                                               forwards
                                                                                                                         telemetry
  ----------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 21. Explore Traces with TraceQL

1.  In Grafana, open **Explore**.
2.  Select **Tempo** as the data source.
3.  Select **TraceQL** or query/code mode.
4.  Set the time range to **Last 15 minutes**.
5.  Run a query.

### 21.1 Find all traces from the Python service

``` traceql
{ resource.service.name = "python-otel-demo" }
```

### 21.2 Find order-processing spans

``` traceql
{ resource.service.name = "python-otel-demo" && name = "process-order" }
```

### 21.3 Find payment spans

``` traceql
{ resource.service.name = "python-otel-demo" && name = "payment-processing" }
```

### 21.4 Find validation spans

``` traceql
{ resource.service.name = "python-otel-demo" && name = "validate-order" }
```

### 21.5 Find spans for order ID 5

``` traceql
{ resource.service.name = "python-otel-demo" && span.order.id = 5 }
```

### 21.6 Find traces with error status

``` traceql
{ resource.service.name = "python-otel-demo" && status = error }
```

> Attribute names and query support depend on the attributes actually
> emitted and the Tempo/TraceQL version. Start with the service-name
> query to confirm ingestion.

------------------------------------------------------------------------

## 22. LogQL Queries for Loki

Open **Grafana → Explore → Loki**. These are LogQL examples for the Loki
log store.

### 22.1 Logs from the monitoring namespace

``` logql
{namespace="monitoring"}
```

### 22.2 Grafana pod logs

``` logql
{namespace="monitoring", pod=~".*grafana.*"}
```

### 22.3 OpenTelemetry Collector pod logs

``` logql
{namespace="monitoring", pod=~".*otel-collector.*"}
```

### 22.4 Search for error messages

``` logql
{namespace="monitoring"} |= "error"
```

### 22.5 Search for warning messages

``` logql
{namespace="monitoring"} |= "warning"
```

### 22.6 Count error log lines over five minutes

``` logql
sum(count_over_time({namespace="monitoring"} |= "error" [5m]))
```

> Label names depend on Alloy's discovered and relabeled streams. If a
> query returns no results, use Grafana Explore's Loki label browser or
> query `{pod=~".+"}` to inspect available streams. The Python demo's
> stdout is not automatically collected by Alloy unless it runs as a
> Kubernetes pod or its logs are otherwise made available to Alloy.

------------------------------------------------------------------------

## 23. Difference Between PromQL, LogQL, and TraceQL

  --------------------------------------------------------------------------------------------------------
  Query language    Backend           Used for          Example
  ----------------- ----------------- ----------------- --------------------------------------------------
  PromQL            Prometheus        Metrics           `up`

  LogQL             Loki              Logs              `{namespace="monitoring"}`

  TraceQL           Tempo             Distributed       `{ resource.service.name = "python-otel-demo" }`
                                      traces            
  --------------------------------------------------------------------------------------------------------

**Simple explanation:** - Metrics tell you **how much / how often**
something is happening. - Logs tell you **what happened**. - Traces show
**the journey of a request across operations or services**.

------------------------------------------------------------------------

## 24. Stop the Lab and Clean Up

### 24.1 Stop the Python program

In the terminal where Python is running, press the keyboard shortcut
**Ctrl+C**. Do not type `CTRL + C` as a shell command.

Deactivate the virtual environment:

``` bash
deactivate
```

### 24.2 Stop port-forward processes

In each terminal running `kubectl port-forward`, press **Ctrl+C**.

### 24.3 Stop or delete the iximiuz playground

Run `labctl` from the local Ubuntu WSL terminal where the CLI is
installed, **not** from the remote `laborant@dev-machine` shell.

List playgrounds:

``` bash
labctl playground list
```

Check the installed CLI's supported playground commands:

``` bash
labctl playground --help
```

Use the exact stop/delete command shown by your installed CLI version.
Playground lifecycle subcommands can differ between CLI versions. Verify
the Run ID before deleting because deletion removes the temporary
Kubernetes cluster and its lab resources.

### 24.4 Keep a copy of your lab files

Before deleting the playground, copy these files to your local machine
or repository:

``` text
monitoring-values.yaml
loki-values.yaml
alloy-values.yaml
tempo-values.yaml
otel-values.yaml
requirements.txt
app.py
```

The playground filesystem is temporary. Deleting the playground can
remove these files and all non-persistent lab data.

------------------------------------------------------------------------

## 25. Final Observability Lab Checklist

-   [ ] K3s playground started and connected using `labctl`.
-   [ ] `monitoring` namespace created.
-   [ ] Prometheus and Grafana installed.
-   [ ] Loki installed and readiness endpoint checked.
-   [ ] Grafana Alloy installed and forwarding Kubernetes pod logs to
    Loki.
-   [ ] Loki data source added and tested in Grafana.
-   [ ] LogQL queries return Kubernetes logs.
-   [ ] Tempo installed and its service exposes the HTTP query port.
-   [ ] OpenTelemetry Collector installed in Deployment mode.
-   [ ] Collector receives OTLP on port `4317` and exports to Tempo.
-   [ ] Python virtual environment created and dependencies installed.
-   [ ] Python demo ran while Collector port-forward was active.
-   [ ] Tempo data source added and tested in Grafana.
-   [ ] TraceQL query returns `python-otel-demo` traces.
-   [ ] Python process and port-forwards stopped cleanly.
-   [ ] YAML and Python files saved outside the temporary playground.

------------------------------------------------------------------------

## 26. Important References

-   [OpenTelemetry Collector Helm chart
    documentation](https://opentelemetry.io/docs/platforms/kubernetes/helm/collector/)
-   [OpenTelemetry Collector
    configuration](https://opentelemetry.io/docs/collector/configuration/)
-   [Grafana Tempo Helm chart
    documentation](https://grafana.com/docs/tempo/latest/)
-   [Grafana Tempo
    configuration](https://grafana.com/docs/tempo/latest/configuration/)

**Final stack:** Prometheus (metrics) • Grafana (visualization) • Loki
(logs) • Alloy (Kubernetes log collection) • OpenTelemetry Collector
(telemetry ingestion and processing) • Tempo (distributed tracing).
