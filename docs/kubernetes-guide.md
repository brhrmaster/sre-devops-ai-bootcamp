# Guia Kubernetes

## Visão Geral
Kubernetes (K8s) é uma plataforma de orquestração de containers que automatiza a implantação, escalonamento e gerenciamento de aplicações containerizadas.

## Cookbook

### 1. Estrutura Básica de Manifestos

```yaml
# Deployment com todas as boas práticas
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minha-app
  labels:
    app.kubernetes.io/name: minha-app
    app.kubernetes.io/instance: prod
    app.kubernetes.io/version: "1.0.0"
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: minha-app
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app.kubernetes.io/name: minha-app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
      - name: minha-app
        image: minha-app:1.0.0
        ports:
        - containerPort: 8080
          name: http
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: http
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app.kubernetes.io/name
                  operator: In
                  values:
                  - minha-app
              topologyKey: kubernetes.io/hostname
```

### 2. Gerenciamento de Configuração
- ConfigMaps para configurações não-sensíveis
- Secrets para dados sensíveis
- Variables de ambiente
- Volumes de configuração

```yaml
# ConfigMap com múltiplos tipos de configuração
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.properties: |
    ambiente=producao
    debug=false
    cache.ttl=3600
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://localhost:8080;
      }
    }

---
# Secret com diferentes tipos de dados
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  db.properties: |
    DB_USER=admin
    DB_PASSWORD=senha-segura
  tls.crt: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----

---
# Deployment usando configs
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minha-app
spec:
  template:
    spec:
      containers:
      - name: minha-app
        volumeMounts:
        - name: config
          mountPath: /etc/config
        - name: secrets
          mountPath: /etc/secrets
          readOnly: true
        env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: DB_USER
        envFrom:
        - configMapRef:
            name: app-config
      volumes:
      - name: config
        configMap:
          name: app-config
      - name: secrets
        secret:
          secretName: app-secrets
```

### 3. Networking
- Services (ClusterIP, NodePort, LoadBalancer)
- Ingress Controllers
- Network Policies
- Service Mesh (opcional)

```yaml
# Service com diferentes tipos
apiVersion: v1
kind: Service
metadata:
  name: minha-app
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app.kubernetes.io/name: minha-app

---
# Ingress com múltiplos hosts e paths
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minha-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.meuapp.com
    - web.meuapp.com
    secretName: meuapp-tls
  rules:
  - host: api.meuapp.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
  - host: web.meuapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80

---
# Network Policy restritiva
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app.kubernetes.io/name: web
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app.kubernetes.io/name: database
    ports:
    - protocol: TCP
      port: 5432
```

### 4. Persistência
- PersistentVolumes (PV)
- PersistentVolumeClaims (PVC)
- StorageClasses
- Backup e recuperação

```yaml
# StorageClass para volumes dinâmicos
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp2
  fsType: ext4
reclaimPolicy: Retain
allowVolumeExpansion: true

---
# PVC com seletor de StorageClass
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: fast

---
# StatefulSet com volumes persistentes
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    spec:
      containers:
      - name: postgres
        image: postgres:14
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast
      resources:
        requests:
          storage: 10Gi
```

### 5. Observabilidade
- Logs centralizados
- Métricas com Prometheus
- Visualização com Grafana
- Distributed Tracing

```yaml
# ServiceMonitor para Prometheus
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: app-monitor
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: minha-app
  endpoints:
  - port: http
    path: /metrics
    interval: 15s

---
# Pod com configuração de logs
apiVersion: v1
kind: Pod
metadata:
  name: app
  annotations:
    fluentbit.io/parser: json
spec:
  containers:
  - name: app
    image: minha-app:1.0.0
    env:
    - name: LOG_FORMAT
      value: json
    volumeMounts:
    - name: logs
      mountPath: /var/log
  volumes:
  - name: logs
    emptyDir: {}

---
# ConfigMap para Grafana Dashboard
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-dashboard
  labels:
    grafana_dashboard: "true"
data:
  dashboard.json: |
    {
      "title": "App Dashboard",
      "panels": [...]
    }
```

### 6. Segurança
- RBAC (Role-Based Access Control)
- Pod Security Policies
- Network Policies
- Secrets Management

```yaml
# Role e RoleBinding para acesso limitado
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
subjects:
- kind: User
  name: dev-user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

---
# Pod com configurações de segurança
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: app
    image: minha-app:1.0.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: {}
```

### 7. Escalabilidade
- Horizontal Pod Autoscaling (HPA)
- Vertical Pod Autoscaling (VPA)
- Cluster Autoscaling
- Load Testing

```yaml
# HPA baseado em CPU e memória
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: minha-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: minha-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80

---
# VPA para ajuste automático de recursos
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: minha-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: minha-app
  updatePolicy:
    updateMode: Auto
  resourcePolicy:
    containerPolicies:
    - containerName: '*'
      minAllowed:
        cpu: 50m
        memory: 64Mi
      maxAllowed:
        cpu: 1
        memory: 512Mi
```

### 8. CI/CD no Kubernetes
- GitOps com Flux ou ArgoCD
- Canary Deployments
- Blue-Green Deployments
- Rollbacks automatizados

```yaml
# Exemplo de Canary Deployment
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: minha-app
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 1h}
      - setWeight: 40
      - pause: {duration: 1h}
      - setWeight: 60
      - pause: {duration: 1h}
      - setWeight: 80
      - pause: {duration: 1h}
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: minha-app
  template:
    metadata:
      labels:
        app: minha-app
    spec:
      containers:
      - name: minha-app
        image: minha-app:1.0.0
        ports:
        - name: http
          containerPort: 8080

---
# Exemplo de Blue-Green Deployment
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: minha-app-bg
spec:
  strategy:
    blueGreen:
      activeService: minha-app-active
      previewService: minha-app-preview
      autoPromotionEnabled: false
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: minha-app
  template:
    metadata:
      labels:
        app: minha-app
    spec:
      containers:
      - name: minha-app
        image: minha-app:1.0.0
        ports:
        - name: http
          containerPort: 8080
```