---
name: docker-ci-patterns
description: >
  Production-grade Docker and CI/CD patterns for containerization and pipelines.
  Use this skill whenever creating Dockerfiles, docker-compose configs, CI/CD
  pipelines, GitHub Actions workflows, container optimization, or deployment
  configs. Triggers on: Dockerfile, docker-compose, container, containerize,
  GitHub Actions, CI/CD pipeline, CI pipeline, deploy, deployment, build image,
  docker build, docker run, pipeline fail-fast, AMBIENTES objective in AIBO.
  Scope negativo: NOT for Kubernetes orchestration. NOT for cloud-specific IaC.
  Applies container and pipeline best practices AUTONOMOUSLY without asking.
---

# Docker & CI Patterns

## Propósito

Aplica patrones de producción para containerización y CI/CD. Genera configs
que son seguras, eficientes y verificables desde el primer draft. No pregunta
— aplica las reglas automáticamente al generar cualquier config de Docker o CI.

## Cuando se Activa

- Creando o modificando Dockerfiles
- Configurando docker-compose para desarrollo/producción
- Construyendo pipelines de CI/CD (GitHub Actions, GitLab CI)
- En el objetivo AIBO "Ambientes" o "Migrar"

## Docker Patterns

### Dockerfile Multi-Stage (patrón estándar OBLIGATORIO)

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine AS production
RUN addgroup -g 1001 appgroup && adduser -u 1001 -G appgroup -s /bin/sh -D appuser
WORKDIR /app
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/package.json ./

USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

CMD ["node", "dist/index.js"]
```

**Reglas obligatorias**:
- SIEMPRE alpine como base (imagen pequeña y segura)
- SIEMPRE non-root user (seguridad)
- SIEMPRE multi-stage (build separado de runtime)
- SIEMPRE HEALTHCHECK definido
- SIEMPRE `.dockerignore` presente
- `COPY package*.json` ANTES de `COPY .` (cache de layers)
- Pinear versión específica: `node:20-alpine`, NO `node:latest`

### docker-compose para desarrollo

```yaml
services:
  app:
    build:
      context: .
      target: builder  # Stage de build, no producción
    volumes:
      - .:/app
      - /app/node_modules  # Excluir node_modules del bind mount
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "--spider", "http://localhost:3000/health"]
      interval: 10s
      timeout: 5s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev_password  # Solo para dev local
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dev"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  pgdata:
```

### .env.example (SIEMPRE generar junto al Dockerfile)

```bash
# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug

# Database
DATABASE_URL=postgres://dev:dev_password@localhost:5432/app_dev

# External Services (replace with real values)
API_KEY=your-api-key-here
SECRET_KEY=your-secret-here
```

### .dockerignore (SIEMPRE incluir)

```
node_modules
.git
.gitignore
.env
.env.*
!.env.example
dist
coverage
*.log
.DS_Store
Dockerfile
docker-compose*.yml
.github
README.md
docs/
```

## CI/CD Patterns

### GitHub Actions — Pipeline Fail-Fast

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    needs: lint  # Fail fast: no tests si lint falla
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    needs: test  # Fail fast: no build si tests fallan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/
```

**Patrón fail-fast**: `lint → test → build`. Cada job depende del anterior.
No perder tiempo en build si lint falla.

### Para Python (equivalente)

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: 'pip'
      - run: pip install ruff
      - run: ruff check .

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: 'pip'
      - run: pip install -e ".[test]"
      - run: pytest tests/ -x --tb=short
```

## Anti-Patrones

1. **Root user**: Nunca correr como root en producción — crear user dedicado
2. **Latest tag**: Siempre pinear versión (`node:20-alpine`, no `node:latest`)
3. **Sin healthcheck**: Container sin healthcheck = invisible para orquestador
4. **Secretos en imagen**: NUNCA `COPY .env` ni hardcodear secrets en Dockerfile
5. **Sin .dockerignore**: Contexto de build enorme, builds lentos, secretos expuestos
6. **Pipeline monolítica**: Un job gigante. Dividir en lint → test → build → deploy
7. **Sin cache**: Usar cache de layers de Docker y cache de npm/pip en CI
8. **Orden de COPY incorrecto**: `COPY . .` antes de `COPY package.json` rompe el cache

## Checklist

- [ ] Dockerfile: multi-stage, alpine, non-root, healthcheck
- [ ] `.dockerignore` presente y completo
- [ ] docker-compose: volumes correctos, healthchecks, `depends_on` con `condition`
- [ ] `.env.example` generado (sin secretos reales)
- [ ] CI pipeline: fail-fast (`lint → test → build`)
- [ ] Cada config es EJECUTABLE y verificada localmente
- [ ] Imágenes pinean versión específica (no `latest`)
- [ ] Secrets solo via variables de entorno, nunca hardcodeados
