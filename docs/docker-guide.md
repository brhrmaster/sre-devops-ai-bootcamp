# Guia Docker

## Visão Geral
O Docker é uma plataforma para desenvolvimento, envio e execução de aplicações em containers. Containers permitem empacotar uma aplicação com todas as suas dependências em uma unidade padronizada.

## Cookbook

### 1. Construindo Imagens
```dockerfile
# Exemplo de Dockerfile multi-stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-slim
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm install --production
CMD ["npm", "start"]
```

### 2. Gerenciamento de Cache
- Use `.dockerignore` para excluir arquivos desnecessários
- Ordene as camadas do Dockerfile do menos para o mais mutável
- Combine comandos RUN usando `&&` para reduzir camadas

### 3. Boas Práticas de Segurança
- Utilize imagens base oficiais e atualizadas
- Não execute containers como root
- Escaneie imagens em busca de vulnerabilidades
- Implemente limites de recursos

### 4. Docker Compose
```yaml
# Exemplo de docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
    volumes:
      - .:/app
```

### 5. Networking

- Crie redes dedicadas para isolamento
- Use DNS interno para comunicação entre containers
- Exponha apenas as portas necessárias

```yaml
# Exemplo de rede dedicada
docker network create minha-rede

# Conectando containers
docker run -d --name banco --network minha-rede postgres:14
docker run -d --name api --network minha-rede \
  -e DB_HOST=banco \
  minha-api:latest

# Exemplo de docker-compose com rede
services:
  api:
    networks:
      - backend
  db:
    networks:
      - backend

networks:
  backend:
    driver: bridge
    internal: true  # Rede isolada sem acesso externo
```

### 6. Volumes e Persistência

- Use volumes nomeados para dados persistentes
- Implemente estratégia de backup para volumes
- Considere volumes para cache de build

```bash
# Criando e usando volumes nomeados
docker volume create dados-postgres
docker run -d \
  --name postgres \
  -v dados-postgres:/var/lib/postgresql/data \
  postgres:14

# Backup de volume
docker run --rm \
  -v dados-postgres:/source:ro \
  -v $(pwd):/backup \
  alpine tar czf /backup/postgres-backup.tar.gz -C /source .

# Docker Compose com volumes
services:
  db:
    volumes:
      - dados-postgres:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro

volumes:
  dados-postgres:
```

### 7. Monitoramento

- Configure healthchecks
- Implemente logging estruturado
- Exporte métricas para Prometheus

```dockerfile
# Exemplo de Dockerfile com healthcheck
FROM nginx:alpine
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

# Docker Compose com logging e healthcheck
services:
  api:
    image: minha-api
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    labels:
      - "prometheus.enable=true"
      - "prometheus.port=3000"
      - "prometheus.path=/metrics"
```

### 8. Otimização

- Minimize o tamanho das imagens
- Utilize multi-stage builds
- Implemente cache eficiente de camadas


```dockerfile
# Exemplo de Dockerfile otimizado
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Camada de desenvolvimento
FROM builder AS dev
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

# Camada de produção
FROM node:18-alpine AS prod
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
RUN npm run build && \
    npm prune --production && \
    rm -rf src tests
```

#### Use um arquivo `.dockerignore` para excluir arquivos desnecessários
```plain
node_modules
npm-debug.log
Dockerfile
.git
*.md
```


## Exemplo - Rodando Postgres

```bash
docker container run \
  --name postgres-17 \
  -p 5432:5432 \
  -v dados-postgres:/var/lib/postgresql/mydata \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=mySecretPassword \
  -e POSTGRES_DB=postgres \
  -e PGDATA=/var/lib/postgresql/mydata \
  -d \
  postgres:17
```