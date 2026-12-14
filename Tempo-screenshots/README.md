# Grafana + Tempo + OpenTelemetry – Distributed Tracing Lab

Hands-on lab that sends traces from a Python (Flask) app, through an OpenTelemetry Collector, into Grafana Tempo, and visualizes them in Grafana.

**Environment:** GitHub Codespaces + K3d + Kubernetes + Helm
**Namespace:** `monitoring`

---

## Table of Contents

1. [Architecture](#1-architecture)
2. [Project structure](#2-project-structure)
3. [Create the project directory](#3-create-the-project-directory)
4. [Install K3d and create the cluster](#4-install-k3d-and-create-the-cluster)
5. [Configure Helm repositories](#5-configure-helm-repositories)
6. [Install Grafana](#6-install-grafana)
7. [Install Grafana Tempo](#7-install-grafana-tempo)
8. [Install OpenTelemetry Collector](#8-install-opentelemetry-collector)
9. [Create the sample Python application](#9-create-the-sample-python-application)
10. [Build the Docker image](#10-build-the-docker-image)
11. [Deploy the application](#11-deploy-the-application)
12. [Generate traces](#12-generate-traces)
13. [Verify trace delivery](#13-verify-trace-delivery)
14. [View traces in Grafana](#14-view-traces-in-grafana)
15. [Troubleshooting](#15-troubleshooting)
16. [Stop port-forwarding](#16-stop-port-forwarding)
17. [Clean up](#17-clean-up)
18. [Concepts and interview questions](#18-concepts-and-interview-questions)
19. [Values files compared](#19-values-files-compared)

---

## 1. Architecture

```text
User Request
     |
     v
Python Application
     |
     | OTLP gRPC :4317
     v
OpenTelemetry Collector
     |
     | OTLP gRPC :4317
     v
Grafana Tempo
     |
     | HTTP Query :3200
     v
Grafana Dashboard
     |
     v
Trace Visualization
```

| Component | Responsibility |
|---|---|
| K3d | Runs a lightweight Kubernetes cluster |
| Kubernetes | Deploys and manages the workloads |
| Helm | Installs and manages Grafana, Tempo and Collector |
| Grafana | Visualizes traces |
| Tempo | Stores and queries distributed traces |
| OpenTelemetry Collector | Receives and exports telemetry |
| Python application | Generates trace spans |
| OTLP | Protocol used to transfer telemetry |

---

## 2. Project structure

```text
grafana-tempo-lab/
│
├── grafana-values.yaml
├── tempo-traces-values.yaml      (used in this lab)
├── otel-traces-values.yaml       (used in this lab)
├── tempo-values.yaml             (optional alternative, see section 19)
├── otel-values.yaml              (optional alternative, see section 19)
├── sample-app.yaml
│
└── sample-app/
    ├── app.py
    ├── requirements.txt
    └── Dockerfile
```

---

## 3. Create the project directory

```bash
mkdir -p /workspaces/K3d_SRE_Lab/grafana-tempo-lab
cd /workspaces/K3d_SRE_Lab/grafana-tempo-lab
```

---

## 4. Install K3d and create the cluster

### Step 1: Install K3d

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
```

### Step 2: Create the cluster

```bash
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
```

### Step 3: Verify the cluster

```bash
kubectl get nodes -o wide
kubectl cluster-info
```

### Step 4: Create the monitoring namespace

```bash
kubectl create namespace monitoring
kubectl get namespaces
```

**Screenshot – cluster created, node Ready, `monitoring` namespace Active:**

![K3d cluster and monitoring namespace](images/01-k3d-cluster-namespace.png)

---

## 5. Configure Helm repositories

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm repo list
```

**Screenshot – repositories added and updated:**

![Helm repositories](images/03-helm-repos.png)

---

## 6. Install Grafana

### Step 1: Create `grafana-values.yaml`

```yaml
adminUser: admin
adminPassword: admin123

service:
  type: ClusterIP

persistence:
  enabled: false

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Tempo
        type: tempo
        access: proxy
        url: http://tempo.monitoring.svc.cluster.local:3200
        isDefault: false
```

### Step 2: Install with Helm

```bash
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f grafana-values.yaml
```

### Step 3: Verify

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
helm list -n monitoring
```

### Step 4: Access Grafana

```bash
nohup kubectl port-forward -n monitoring svc/grafana 3000:80 > grafana-port-forward.log 2>&1 &
ps -ef | grep '[k]ubectl port-forward'
cat grafana-port-forward.log
```

Open port **3000** from the Codespaces **Ports** tab and log in:

```text
Username: admin
Password: admin123
```

**Screenshot – Grafana home page after login:**

![Grafana home](images/02-grafana-home.png)

---

## 7. Install Grafana Tempo

Tempo stores distributed tracing data. The OpenTelemetry Collector sends application traces to it.

### Step 1: Create `tempo-traces-values.yaml`

```yaml
tempo:
  retention: 1h
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 256Mi
```

### Step 2: Install Tempo

```bash
helm upgrade --install tempo grafana-community/tempo \
  --namespace monitoring \
  -f tempo-traces-values.yaml
```

### Step 3: Verify

```bash
kubectl get pods -n monitoring
kubectl get svc tempo -n monitoring
helm list -n monitoring
```

| Port | Purpose |
|---|---|
| 3200 | Tempo HTTP query API |
| 4317 | OTLP gRPC receiver |
| 4318 | OTLP HTTP receiver |

**Screenshot – Tempo Helm release deployed:**

![Tempo install](images/04-tempo-install.png)

> **Note:** this screenshot was taken with the `grafana/tempo` chart, which prints a *"this chart is deprecated"* warning. This guide uses `grafana-community/tempo`, the maintained chart.

---

## 8. Install OpenTelemetry Collector

### Step 1: Create `otel-traces-values.yaml`

```yaml
mode: deployment
replicaCount: 1

image:
  repository: otel/opentelemetry-collector

command:
  name: otelcol

presets:
  logsCollection:
    enabled: false
  hostMetrics:
    enabled: false
  kubeletMetrics:
    enabled: false
  clusterMetrics:
    enabled: false
  kubernetesEvents:
    enabled: false
  kubernetesAttributes:
    enabled: false

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

  processors:
    memory_limiter:
      check_interval: 1s
      limit_mib: 96
      spike_limit_mib: 24
    batch:
      timeout: 5s
      send_batch_size: 512

  exporters:
    debug:
      verbosity: basic
    otlp/tempo:
      endpoint: tempo.monitoring.svc.cluster.local:4317
      tls:
        insecure: true

  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [otlp/tempo, debug]
      metrics:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [debug]
      logs:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [debug]
```

### Step 2: Install the Collector

```bash
helm upgrade --install otel-collector \
  open-telemetry/opentelemetry-collector \
  --namespace monitoring \
  -f otel-traces-values.yaml
```

### Step 3: Verify

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
helm list -n monitoring
kubectl logs deployment/otel-collector-opentelemetry-collector -n monitoring
```

The Collector Deployment name is `otel-collector-opentelemetry-collector`.

---

## 9. Create the sample Python application

```bash
mkdir -p sample-app
cd sample-app
```

### `app.py`

```python
from flask import Flask
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

app = Flask(__name__)

resource = Resource.create({
    "service.name": "sample-python-app"
})

provider = TracerProvider(resource=resource)

exporter = OTLPSpanExporter(
    endpoint="otel-collector-opentelemetry-collector.monitoring.svc.cluster.local:4317",
    insecure=True
)

provider.add_span_processor(
    BatchSpanProcessor(exporter)
)

trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)


@app.route("/")
def home():
    with tracer.start_as_current_span("home-request"):
        return "Hello! OpenTelemetry tracing is working."


@app.route("/hello")
def hello():
    with tracer.start_as_current_span("hello-request"):
        return "Hello from OpenTelemetry!"


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### `requirements.txt`

```text
Flask
opentelemetry-api
opentelemetry-sdk
opentelemetry-exporter-otlp-proto-grpc
```

### `Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## 10. Build the Docker image

Run inside the `sample-app` directory:

```bash
docker build -t sample-otel-app:v1 .
docker images | grep sample-otel-app
k3d image import sample-otel-app:v1 -c ai-devops-lab
```

**Why import the image?** It is built in the Codespace's Docker environment. Importing makes it available to the K3d Kubernetes nodes.

---

## 11. Deploy the application

```bash
cd ..
```

### `sample-app.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: sample-otel-app
  namespace: monitoring

spec:
  replicas: 1

  selector:
    matchLabels:
      app: sample-otel-app

  template:
    metadata:
      labels:
        app: sample-otel-app

    spec:
      containers:
        - name: sample-otel-app
          image: sample-otel-app:v1
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 5000
```

```bash
kubectl apply -f sample-app.yaml
kubectl get pods -n monitoring
kubectl get deployment -n monitoring
kubectl rollout status deployment/sample-otel-app -n monitoring
```

---

## 12. Generate traces

```bash
kubectl port-forward -n monitoring deployment/sample-otel-app 5000:5000
```

In a second terminal:

```bash
curl http://localhost:5000/
curl http://localhost:5000/hello
curl http://localhost:5000/
```

Expected responses:

```text
Hello! OpenTelemetry tracing is working.
Hello from OpenTelemetry!
Hello! OpenTelemetry tracing is working.
```

**Screenshot – app responding in the browser:**

![App response](images/05-app-response.png)

---

## 13. Verify trace delivery

```bash
kubectl logs deployment/sample-otel-app -n monitoring
kubectl logs deployment/otel-collector-opentelemetry-collector -n monitoring --since=10m
kubectl get svc tempo -n monitoring
kubectl get pods -n monitoring -o wide
```

The Collector's debug exporter should show trace data after requests are generated. If you see export errors, confirm Tempo is running and its OTLP gRPC receiver is on port 4317.

---

## 14. View traces in Grafana

Go to **Grafana → Explore → Tempo**, choose the **TraceQL** query type and run:

```traceql
{ resource.service.name = "sample-python-app" }
```

More queries:

```traceql
{ span.name = "home-request" }
{ span.name = "hello-request" }
```

Open a trace to inspect its spans, duration and details.

**Screenshot – TraceQL query (left) and the `home-request` trace detail (right):**

![Grafana Tempo trace](images/06-grafana-trace.png)

---

## 15. Troubleshooting

| Task | Command |
|---|---|
| All monitoring resources | `kubectl get all -n monitoring` |
| Collector logs | `kubectl logs deployment/otel-collector-opentelemetry-collector -n monitoring --since=10m` |
| Tempo logs | `kubectl logs statefulset/tempo -n monitoring --since=10m` |
| App logs | `kubectl logs deployment/sample-otel-app -n monitoring` |
| Helm releases | `helm list -n monitoring` |
| Services and ports | `kubectl get svc -n monitoring` |
| App rollout | `kubectl rollout status deployment/sample-otel-app -n monitoring` |
| Restart Collector | `kubectl rollout restart deployment/otel-collector-opentelemetry-collector -n monitoring` |
| Restart Tempo | `kubectl rollout restart statefulset/tempo -n monitoring` |
| Restart app | `kubectl rollout restart deployment/sample-otel-app -n monitoring` |

---

## 16. Stop port-forwarding

```bash
ps -ef | grep '[k]ubectl port-forward'
pkill -f 'kubectl port-forward'
```

This stops all matching `kubectl port-forward` processes in the current environment.

---

## 17. Clean up

```bash
helm uninstall grafana -n monitoring
helm uninstall tempo -n monitoring
helm uninstall otel-collector -n monitoring
kubectl delete -f sample-app.yaml
kubectl delete namespace monitoring
k3d cluster delete ai-devops-lab
```

---

## 18. Concepts and interview questions

**1. What is OpenTelemetry?**
An open-source observability framework used to generate, collect and export traces, metrics and logs.

**2. What is the OpenTelemetry Collector?**
It receives telemetry from applications, processes it, and forwards it to observability backends.

**3. What is Grafana Tempo?**
A distributed tracing backend used to store and query trace data.

**4. Prometheus vs Tempo?**
Prometheus mainly stores and queries metrics; Tempo stores and queries distributed traces.

**5. What is OTLP?**
OpenTelemetry Protocol, used to transfer telemetry between applications, collectors and backends.

**6. What is a trace and a span?**
A trace is the complete journey of a request through an application. A span is one operation within that trace.

---

> **Config note:** the `*-traces-values.yaml` and `*-values.yaml` files are alternatives, not a required pair. Use one file per component and do not install duplicate Helm releases. See [section 19](#19-values-files-compared) for the differences.

**Expected final result:** Grafana, Tempo, the OpenTelemetry Collector and the sample Python app all run in the `monitoring` namespace, and Grafana Explore shows traces for `sample-python-app`.

---

## 19. Values files compared

The lab has two pairs of values files. **They are alternatives, not extras.** Pick one file per component and install one Helm release per component (same release name, so running with a different `-f` file just upgrades it).

| Component | Minimal (used in this lab) | Explicit / alternative |
|---|---|---|
| OpenTelemetry Collector | `otel-traces-values.yaml` | `otel-values.yaml` |
| Tempo | `tempo-traces-values.yaml` | `tempo-values.yaml` |

All four files are in this folder with comments removed (values only).

### 19.1 `otel-traces-values.yaml` vs `otel-values.yaml`

Only **two things** differ. Everything else (mode, replicas, image, presets, resources, receivers, processors) is identical.

| Setting | `otel-traces-values.yaml` | `otel-values.yaml` |
|---|---|---|
| Exporter name for Tempo | `otlp/tempo` | `otlp_grpc/tempo` |
| Pipelines | `traces`, `metrics`, `logs` | `traces` only |

**1. Exporter name (`otlp/tempo` vs `otlp_grpc/tempo`)**
Both send OTLP over gRPC to `tempo.monitoring.svc.cluster.local:4317`. `otlp` is the long-standing exporter type; `otlp_grpc` is the newer name used by recent Collector releases. The part after the slash (`/tempo`) is just a label. Whatever name you declare under `exporters:` must be used identically in `pipelines:`. If your Collector version rejects one name, use the other.

**2. Pipelines**
A pipeline is the route a signal takes: receiver → processors → exporter.

- `otel-traces-values.yaml` accepts all three signals. Traces go to Tempo and the debug log. Metrics and logs go to the **debug exporter only**, so they are printed in the Collector log and not stored anywhere (Tempo stores traces only). This stops an app that also sends metrics or logs from getting errors, and it is a ready base if you add Prometheus or Loki later.
- `otel-values.yaml` accepts traces only. If an app sends metrics or logs, the Collector typically rejects them with an error. For this lab, which only sends traces, that is fine.

**Which to use:** `otel-traces-values.yaml` is the safer default. Use `otel-values.yaml` if you want the strictest, traces-only Collector.

**What each OTel setting means**

| Setting | Meaning |
|---|---|
| `mode: deployment` / `replicaCount: 1` | One central Collector Pod instead of a DaemonSet on every node. Lightweight for K3d. |
| `image.repository` | Slim core Collector image (smaller than the `contrib` image). |
| `command.name: otelcol` | Binary name inside the core image. The chart defaults to a different image's binary, so this must be set when you change the image. |
| `presets.*: false` | Turns off the chart's built-in log, host, kubelet, cluster and event collection to save CPU and RAM. |
| `resources` | Requests 50m CPU / 64Mi RAM, capped at 200m CPU / 128Mi RAM. |
| `receivers.otlp` | Entry doors: gRPC on `4317`, HTTP on `4318`. |
| `processors.memory_limiter` | Throttles data before the Pod reaches its 128Mi limit (avoids OOMKill). Its 96Mi limit is below that cap on purpose. |
| `processors.batch` | Groups spans and sends every 5s or 512 spans, whichever comes first. |
| `exporters.debug` | Prints brief summaries to the Collector log. Useful for checking data arrives. |
| `exporters.otlp*/tempo` | Sends spans to Tempo's Service on `4317`. `tls.insecure: true` because there is no TLS inside the lab. |
| `service.pipelines` | Wires receivers → processors → exporters for each signal. |

<details>
<summary><code>otel-traces-values.yaml</code> (default for this lab)</summary>

```yaml
mode: deployment
replicaCount: 1

image:
  repository: otel/opentelemetry-collector

command:
  name: otelcol

presets:
  logsCollection:
    enabled: false
  hostMetrics:
    enabled: false
  kubeletMetrics:
    enabled: false
  clusterMetrics:
    enabled: false
  kubernetesEvents:
    enabled: false
  kubernetesAttributes:
    enabled: false

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

  processors:
    memory_limiter:
      check_interval: 1s
      limit_mib: 96
      spike_limit_mib: 24
    batch:
      timeout: 5s
      send_batch_size: 512

  exporters:
    debug:
      verbosity: basic
    otlp/tempo:
      endpoint: tempo.monitoring.svc.cluster.local:4317
      tls:
        insecure: true

  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [otlp/tempo, debug]
      metrics:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [debug]
      logs:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [debug]
```

</details>

<details>
<summary><code>otel-values.yaml</code> (traces only)</summary>

```yaml
mode: deployment
replicaCount: 1

image:
  repository: otel/opentelemetry-collector

command:
  name: otelcol

presets:
  logsCollection:
    enabled: false
  hostMetrics:
    enabled: false
  kubeletMetrics:
    enabled: false
  clusterMetrics:
    enabled: false
  kubernetesEvents:
    enabled: false
  kubernetesAttributes:
    enabled: false

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 128Mi

config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318

  processors:
    memory_limiter:
      check_interval: 1s
      limit_mib: 96
      spike_limit_mib: 24
    batch:
      timeout: 5s
      send_batch_size: 512

  exporters:
    debug:
      verbosity: basic
    otlp_grpc/tempo:
      endpoint: tempo.monitoring.svc.cluster.local:4317
      tls:
        insecure: true

  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [otlp_grpc/tempo, debug]
```

</details>

### 19.2 `tempo-traces-values.yaml` vs `tempo-values.yaml`

The shared settings (`tempo.retention`, `tempo.receivers`, `resources`) are identical. `tempo-values.yaml` additionally **spells out** settings that the chart would otherwise decide for you:

| Setting | `tempo-traces-values.yaml` | `tempo-values.yaml` |
|---|---|---|
| `tempo.retention: 1h` | yes | yes |
| `tempo.receivers` (OTLP 4317 / 4318) | yes | yes |
| `resources` | yes | yes |
| `replicas: 1` | chart default | set explicitly |
| `persistence.enabled: false` | chart default | set explicitly |
| `tempo.storage` (local backend, WAL path, traces path) | chart default | set explicitly |
| `service` (ClusterIP, port 3200) | chart default | set explicitly |
| `tempoQuery.enabled: false` | not set | set explicitly |
| `serviceMonitor.enabled: false` | not set | set explicitly |

**Explanation of the extra settings**

| Setting | Meaning |
|---|---|
| `replicas: 1` | One Tempo Pod (`tempo-0`) instead of a scaled-out distributed setup. |
| `persistence.enabled: false` | No PVC, so no storage provisioning in K3d. Traces are lost when the Pod restarts, which is fine for a lab. |
| `tempo.storage.trace.backend: local` | Keeps trace blocks on the container filesystem at `/var/tempo/traces`. |
| `tempo.storage.trace.wal.path` | Write-ahead log at `/var/tempo/wal`, where incoming spans are staged safely before being written to blocks. |
| `service.type: ClusterIP` / `port: 3200` | Internal-only Service so Grafana can query `http://tempo.monitoring.svc.cluster.local:3200`. |
| `tempoQuery.enabled: false` | Disables the optional Jaeger-style query add-on. |
| `serviceMonitor.enabled: false` | Disables the Prometheus Operator `ServiceMonitor`, which this lab does not have. |

**Settings shared by both files**

| Setting | Meaning |
|---|---|
| `tempo.retention: 1h` | Traces are deleted after one hour to keep memory and disk low. |
| `tempo.receivers.otlp` | Ingestion doors for the Collector: gRPC `4317`, HTTP `4318`. |
| `resources` | Requests 50m CPU / 64Mi RAM, capped at 200m CPU / 256Mi RAM. |

> **Check before relying on the extras:** `tempoQuery`, `serviceMonitor` and `service.port` come from older Tempo chart layouts. Helm silently ignores keys a chart does not define, so they will not break the install, but they may do nothing on `grafana-community/tempo`. Check what your chart version supports with:
>
> ```bash
> helm show values grafana-community/tempo
> ```
>
> Also, `tempo-traces-values.yaml` does not set `persistence` at all. If the Tempo Pod ever sticks in `Pending` waiting for a volume, add `persistence: { enabled: false }` as in `tempo-values.yaml`.

<details>
<summary><code>tempo-traces-values.yaml</code> (default for this lab)</summary>

```yaml
tempo:
  retention: 1h
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 256Mi
```

</details>

<details>
<summary><code>tempo-values.yaml</code> (explicit)</summary>

```yaml
replicas: 1

persistence:
  enabled: false

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 200m
    memory: 256Mi

tempo:
  retention: 1h
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"
  storage:
    trace:
      backend: local
      local:
        path: /var/tempo/traces
      wal:
        path: /var/tempo/wal

service:
  type: ClusterIP
  port: 3200

tempoQuery:
  enabled: false

serviceMonitor:
  enabled: false
```

</details>

### 19.3 Which file should I use?

| Goal | Use |
|---|---|
| Follow this lab as written | `otel-traces-values.yaml` + `tempo-traces-values.yaml` |
| Collector that accepts only traces | `otel-values.yaml` |
| Make every Tempo setting visible and self-documenting | `tempo-values.yaml` |

Switch a file on an existing release with `helm upgrade --install`, not a second install:

```bash
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  --namespace monitoring -f otel-values.yaml

helm upgrade --install tempo grafana-community/tempo \
  --namespace monitoring -f tempo-values.yaml
```
