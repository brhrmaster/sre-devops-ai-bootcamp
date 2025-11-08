# Integração GitHub Actions com Kubernetes

Este guia complementa a documentação principal do GitHub Actions com exemplos específicos de integração com Kubernetes.

## Workflows para Kubernetes

### 1. Build e Deploy Básico

```yaml
name: Build e Deploy Kubernetes
on:
  push:
    branches: [ main ]
    paths:
      - 'k8s/**'
      - 'src/**'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: production
    
    env:
      REGISTRY: ghcr.io
      IMAGE_NAME: ${{ github.repository }}
      
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      # Autenticação no Registry
      - name: Login no Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      # Build e Push da Imagem
      - name: Build e Push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
      
      # Setup Kubernetes
      - name: Setup kubectl
        uses: azure/setup-kubectl@v3
      
      # Configurar cluster
      - name: Configurar Kubernetes
        uses: azure/k8s-set-context@v3
        with:
          method: kubeconfig
          kubeconfig: ${{ secrets.KUBE_CONFIG }}
      
      # Deploy com Kustomize
      - name: Deploy para Kubernetes
        run: |
          cd k8s/overlays/production
          kustomize edit set image minha-app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          kustomize build | kubectl apply -f -
          kubectl rollout status deployment/minha-app -n producao

### 2. Pipeline Multi-Ambiente

```yaml
name: Kubernetes Multi-Ambiente
on:
  push:
    branches: [ develop, staging, main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    # Matriz de ambientes
    strategy:
      matrix:
        include:
          - branch: develop
            environment: dev
            namespace: desenvolvimento
          - branch: staging
            environment: staging
            namespace: homologacao
          - branch: main
            environment: production
            namespace: producao
    
    # Deploy apenas no ambiente correto
    if: github.ref == format('refs/heads/{0}', matrix.branch)
    environment: ${{ matrix.environment }}
    
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      # Setup Kubernetes tools
      - name: Setup Kubernetes tools
        uses: yokawasa/action-setup-kube-tools@v0.9.2
        with:
          kubectl: '1.24.0'
          kustomize: '4.5.4'
          helm: '3.8.0'
      
      # Configurar cluster
      - name: Configurar Kubernetes
        uses: azure/k8s-set-context@v3
        with:
          method: kubeconfig
          kubeconfig: ${{ secrets.KUBE_CONFIG }}
      
      # Deploy específico para cada ambiente
      - name: Deploy para ${{ matrix.environment }}
        run: |
          cd k8s/overlays/${{ matrix.environment }}
          kustomize build | kubectl apply -f -
          kubectl rollout status deployment/minha-app -n ${{ matrix.namespace }}

### 3. Canary Deployment com Argo Rollouts

```yaml
name: Canary Deployment
on:
  push:
    tags:
      - 'v*'

jobs:
  canary-deploy:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      # Instalar kubectl e plugin do Argo Rollouts
      - name: Setup Argo Rollouts
        run: |
          curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
          chmod +x ./kubectl-argo-rollouts-linux-amd64
          sudo mv ./kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
      
      # Deploy Canary
      - name: Iniciar Canary Deployment
        run: |
          kubectl argo rollouts set image minha-app minha-app=minha-app:${{ github.ref_name }}
          kubectl argo rollouts promote minha-app
      
      # Monitorar progresso
      - name: Monitorar Canary
        run: |
          kubectl argo rollouts get rollout minha-app --watch
          
### 4. Validação e Testes

```yaml
name: Validação Kubernetes
on:
  pull_request:
    paths:
      - 'k8s/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      # Validar manifestos Kubernetes
      - name: Kubeval
        uses: instrumenta/kubeval-action@master
        with:
          files: k8s/base
      
      # Verificar políticas com Conftest
      - name: Conftest
        uses: instrumenta/conftest-action@master
        with:
          files: k8s/base
          policy: policy/kubernetes
      
      # Lint Helm charts
      - name: Helm Lint
        if: hashFiles('helm/**') != ''
        run: |
          helm lint helm/*/
      
      # Dry run do deploy
      - name: Deploy Dry Run
        run: |
          kubectl apply -f k8s/base --dry-run=client
```

## Boas Práticas

1. **Segurança**:
   - Use OIDC para autenticação no cluster

     ```bash
     # Exemplo: configuração de contexto usando kubeconfig gerado por OIDC
     echo "$KUBE_CONFIG_OIDC" > ~/.kube/config
     kubectl config view --minify
     ```
   - Limite permissões do service account

     ```bash
     # Criar Role e RoleBinding mínimos
     kubectl apply -f - <<EOF
     apiVersion: rbac.authorization.k8s.io/v1
     kind: Role
     metadata:
       name: deployer
     rules:
     - apiGroups: ["apps"]
       resources: ["deployments"]
       verbs: ["get","list","watch","patch","update"]
     EOF
     kubectl create rolebinding deployer-binding --role=deployer --serviceaccount=ci:deployer-sa
     ```
   - Encripte secrets sensíveis

     ```bash
     # Exemplo: criar Secret a partir de arquivo criptografado (sops) ou via kubectl
     kubectl create secret generic db-credentials --from-literal=username=admin --from-literal=password="$(cat secret.txt)"
     ```
   - Use ferramentas de scanning de imagens

     ```bash
     # Exemplo: scan com trivy
     trivy image --severity HIGH,CRITICAL ghcr.io/me/minha-app:latest
     ```

2. **Organização**:
   - Use Kustomize para diferentes ambientes

     ```bash
     # Build para ambiente production
     cd k8s/overlays/production
     kustomize build . | kubectl apply -f -
     ```
   - Mantenha manifestos em diretório separado

     ```bash
     # Validar estrutura
     tree k8s | sed -n '1,120p'
     ```
   - Use tags semânticas para releases

     ```bash
     # Exemplos de tagging semantic
     git tag -a v1.2.0 -m "release v1.2.0"
     git push origin v1.2.0
     ```
   - Documente variáveis de ambiente necessárias

     ```bash
     # Gerar template .env.example
     echo "DB_HOST=postgres" > .env.example
     echo "DB_USER=<<user>>" >> .env.example
     ```

3. **Monitoramento**:
   - Implemente health checks

     ```bash
     # Testar readiness/liveness localmente
     kubectl exec -it deploy/minha-app -- curl -f http://localhost:8080/health || echo "unhealthy"
     ```
   - Configure alertas de falha

     ```bash
     # Exemplo: checar rules do Prometheus
     kubectl -n monitoring get prometheusrule
     ```
   - Monitore tempo de deploy

     ```bash
     # Medir rollout duration
     kubectl -n producao rollout status deployment/minha-app --watch
     ```
   - Use labels para rastreamento

     ```bash
     # Aplicar label para rastrear versão
     kubectl label deploy/minha-app app.kubernetes.io/version=1.2.0 --overwrite
     ```

4. **Rollbacks**:
   - Mantenha histórico de revisões

     ```bash
     # Listar revisões do deployment
     kubectl rollout history deployment/minha-app
     ```
   - Teste procedimento de rollback

     ```bash
     # Reverter para revisão anterior
     kubectl rollout undo deployment/minha-app --to-revision=3
     ```
   - Automatize verificações pós-deploy

     ```bash
     # Exemplo: checar endpoints após deploy (executar em workflow)
     curl -fsS https://api.meuapp.com/health || exit 1
     ```
   - Documente procedimentos de emergência

     ```bash
     # Comandos rápidos para emergência
     kubectl scale deployment/minha-app --replicas=0 -n producao
     kubectl rollout undo deployment/minha-app -n producao
     ```