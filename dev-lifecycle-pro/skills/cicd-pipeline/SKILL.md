# Skill: CI/CD Pipeline

## Trigger
Activate when the user needs to set up CI/CD pipelines — phrases like "CI/CD", "pipeline", "GitHub Actions", "GitLab CI", "tự động deploy", "continuous deployment", "build pipeline", "auto deploy".

## Purpose
Generate complete CI/CD pipeline configurations for automated testing, building, and deployment.

## Process

### Step 1 — Determine Platform
- **GitHub Actions** (most common)
- **GitLab CI/CD**
- **Jenkins**
- **CircleCI**

### Step 2 — Define Pipeline Stages
Standard stages:
1. **Lint** — Code style checks
2. **Test** — Unit + integration tests
3. **Build** — Compile/bundle
4. **Security Scan** — SAST, dependency check
5. **Build Image** — Docker build & push
6. **Deploy Staging** — Auto deploy to staging
7. **Deploy Production** — Manual gate + deploy

### Step 3 — GitHub Actions Pipeline

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # ─── Lint & Test ────────────────────────────────────────────────────
  test:
    name: Lint & Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run type-check

      - name: Unit tests
        run: npm run test:coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  # ─── Security Scan ──────────────────────────────────────────────────
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Dependency audit
        run: npm audit --audit-level=high

      - name: SAST Scan
        uses: github/codeql-action/init@v3
        with:
          languages: javascript

  # ─── Build & Push Image ─────────────────────────────────────────────
  build:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: [test, security]
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix={{branch}}-
            type=ref,event=branch
            type=semver,pattern={{version}}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ─── Deploy Staging ──────────────────────────────────────────────────
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'
    environment: staging
    steps:
      - name: Deploy to staging server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.STAGING_SSH_KEY }}
          script: |
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:develop
            docker-compose -f /opt/app/docker-compose.staging.yml up -d

  # ─── Deploy Production ───────────────────────────────────────────────
  deploy-production:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://myapp.com
    steps:
      - name: Deploy to production
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:main
            docker-compose -f /opt/app/docker-compose.prod.yml up -d
            docker image prune -f
```

### Step 4 — Branch Strategy
```
main        → Production (manual approval gate)
develop     → Staging (auto deploy)
feature/*   → PR → CI only (test + lint)
hotfix/*    → Fast-track to main
```

### Step 5 — Required GitHub Secrets
```
CODECOV_TOKEN        → Code coverage reporting
STAGING_HOST         → Staging server IP
STAGING_USER         → SSH username
STAGING_SSH_KEY      → SSH private key
PROD_HOST            → Production server IP
PROD_USER            → SSH username
PROD_SSH_KEY         → SSH private key
```

### Step 6 — Rollback Strategy
```bash
# Quick rollback: redeploy previous image
docker pull myapp:sha-abc123
docker-compose up -d
```

## Output Format
Complete YAML pipeline file with secrets list, branch strategy diagram, and rollback instructions.
