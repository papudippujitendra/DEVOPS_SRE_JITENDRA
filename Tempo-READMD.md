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
├── tempo-traces-values.yaml
├── otel-traces-values.yaml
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
persistence:
  enabled: false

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

> **Config note:** `otel-values.yaml` / `otel-traces-values.yaml` and `tempo-values.yaml` / `tempo-traces-values.yaml` are not separate mandatory files. For this lab use the two `*-traces-values.yaml` files above, and do not install duplicate Helm releases just because filenames differ.

**Expected final result:** Grafana, Tempo, the OpenTelemetry Collector and the sample Python app all run in the `monitoring` namespace, and Grafana Explore shows traces for `sample-python-app`.
