# Guia Prometheus e Grafana

## Visão Geral

Prometheus é um sistema de monitoramento e alerta de código aberto focado em séries temporais; Grafana é a ferramenta de visualização que consome essas métricas. Este guia traz exemplos práticos (cookbook) e um passo-a-passo de instalação no Kubernetes para iniciantes.

## Cookbook — Exemplos por tópico

### 1. Configuração Básica do Prometheus

Exemplo mínimo de `prometheus.yml` com descoberta no Kubernetes:

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        target_label: __metrics_path__
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        target_label: __address__
        replacement: $1:$2
```

### 2. Exporters Principais (exemplos)

- Node Exporter (DaemonSet):

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true
      containers:
      - name: node-exporter
        image: quay.io/prometheus/node-exporter:latest
        args: ["--path.rootfs=/host"]
        volumeMounts:
        - name: root
          mountPath: /host
      volumes:
      - name: root
        hostPath:
          path: /
```

- cAdvisor (container metrics):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cadvisor
  namespace: monitoring
spec:
  containers:
  - name: cadvisor
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
    - containerPort: 8080
      name: http
    volumeMounts:
    - mountPath: /var/run
      name: varrun
  volumes:
  - name: varrun
    hostPath:
      path: /var/run
```

- Blackbox Exporter (endpoint checks):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-exporter
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: blackbox
  template:
    metadata:
      labels:
        app: blackbox
    spec:
      containers:
      - name: blackbox
        image: prom/blackbox-exporter:latest
        args: ["--config.file=/etc/blackbox/config.yml"]
```

### 3. PromQL — queries úteis (exemplos)

- Taxa de requisições HTTP por segundo (5m):

```text
rate(http_requests_total[5m])
```

- Percentil 95 da latência (histograma):

```text
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
```

- Uso médio de CPU por pod (últimos 5m):

```text
avg by (pod) (rate(container_cpu_usage_seconds_total[5m]))
```

### 4. Alertmanager — regras e rota básica

Exemplo de regra Prometheus (PrometheusRule CRD) que dispara quando erro de 5xx sobe:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: app-rules
  namespace: monitoring
spec:
  groups:
  - name: app.rules
    rules:
    - alert: High5xxErrorRate
      expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Taxa alta de 5xx ({{ $value }})"
        description: "Verificar serviços responsáveis por 5xx"
```

Exemplo simples de `alertmanager.yml` com rota para um webhook:

```yaml
global:
  resolve_timeout: 5m
route:
  receiver: 'team-webhook'
receivers:
  - name: 'team-webhook'
    webhook_configs:
      - url: 'https://hooks.example.com/alerts'
```

### 5. Grafana — Dashboards (exemplos)

- Importar dashboard via API (exemplo mínimo):

```bash
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -d @dashboard.json https://grafana.example.com/api/dashboards/db
```

- Exemplo de ConfigMap para provisionamento de dashboard (via Operator):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboard-app
  labels:
    grafana_dashboard: "1"
data:
  dashboard.json: |
    { "title": "App Dashboard", "panels": [] }
```

### 6. Grafana — Alertas (exemplos)

- Criar regra de alerta no Grafana (exemplo via API):

```bash
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -d '{"name":"High Error Rate","dashboardUid":"abc","panelId":2,"condition":"A > 0.1"}' \
  https://grafana.example.com/api/ruler-alerts/alert-rules
```

### 7. Integração com Kubernetes (ServiceMonitor / CRD)

Exemplo de `ServiceMonitor` (usado pelo Prometheus Operator) para expor métricas do serviço `minha-app`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: minha-app-monitor
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app: minha-app
  endpoints:
  - port: http
    path: /metrics
    interval: 15s
```

### 8. Boas Práticas (com comandos de referência)

- Retenção e armazenamento do TSDB

```bash
# Definir retenção de tempos de séries em 15 dias ao instalar Prometheus via Helm
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.retention=15d
```

- Backup e restauração

```bash
# Backup do PVC do Prometheus (exemplo simplificado)
kubectl -n monitoring exec prometheus-0 -- tar czf - /prometheus > prometheus-backup.tgz
# Exportar dashboards do Grafana via API
curl -s -H "Authorization: Bearer $GRAFANA_API_KEY" https://grafana.example.com/api/search | jq '.' > dashboards-list.json
```

- Alta disponibilidade (Thanos / replicação)

```bash
# Verificar réplicas e StatefulSet
kubectl -n monitoring get statefulset
# Instalar Thanos sidecar (exemplo conceitual via Helm values)
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --set prometheus.thanos.create=true
```

- Otimização de queries e dashboards

```bash
# Usar o endpoint API para testar queries
kubectl -n monitoring port-forward svc/prometheus 9090:9090 &
curl -g 'http://localhost:9090/api/v1/query?query=rate(http_requests_total[5m])'
```

- Gestão de recursos e limites

```bash
# Ajustar recursos para Prometheus e Grafana via Helm values
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --set prometheus.resources.limits.memory=4Gi --set prometheus.resources.requests.memory=2Gi
```

### 9. Visualizações Comuns

- USE Method (Utilization, Saturation, Errors)
- RED Method (Rate, Errors, Duration)
- SLIs/SLOs — defina queries PromQL como SLI e use Grafana para alertas
- Capacity planning — simular retenção x uso de disco e extrapolar custos

## How‑to: Instalação no Kubernetes (para iniciantes)

Este passo-a-passo usa o chart `kube-prometheus-stack` (Prometheus Operator + Grafana) via Helm — é a maneira mais simples e robusta para começar.

1. Instalar Helm (se não tiver):

```bash
# macOS (homebrew)
brew install helm
# Linux (script)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

2. Adicionar repositório e atualizar:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

3. Instalar `kube-prometheus-stack` (valores mínimos; personalize em `values.yaml`):

```bash
kubectl create namespace monitoring || true
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.enabled=true \
  --set grafana.adminPassword='sua-senha-segura' \
  --set prometheus.prometheusSpec.retention=15d
```

4. Acessar Grafana (port-forward temporário):

```bash
kubectl -n monitoring port-forward svc/prometheus-grafana 3000:80
# Abra http://localhost:3000  (user: admin, password: a senha definida)
```

5. Validar Prometheus targets:

```bash
kubectl -n monitoring port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 &
open http://localhost:9090/targets
```

6. Próximos passos recomendados:

- Configure `ServiceMonitor` para cada serviço que exporta `/metrics`.
- Crie `PrometheusRule` com alertas essenciais (CPU alto, OOM, 5xx spikes).
- Provisione dashboards Grafana via ConfigMaps ou API.
- Configure retenção e storage (PVCs com `storageClass` adequada).

---

Se quiser, eu posso:

- Gerar um `values.yaml` de exemplo para sua stack com sugestões de recursos.
- Criar `ServiceMonitor` e `PrometheusRule` de exemplo para uma aplicação da amostra.
- Converter comandos bash para PowerShell (Windows).

```bash
# Ajustar requests/limits no deployment do exporter
kubectl -n monitoring set resources deployment/node-exporter --limits=cpu=200m,memory=256Mi --requests=cpu=50m,memory=64Mi
# Verificar uso de recursos
kubectl -n monitoring top pods | head -n 20
```
