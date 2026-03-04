# Skill: Dockerfile Generator

## Trigger
Activate when the user needs to containerize an application or asks about Docker — phrases like "tạo Dockerfile", "containerize", "Docker", "docker build", "docker image", "container hóa".

## Purpose
Generate production-ready, optimized Dockerfiles following Docker best practices.

## Process

### Step 1 — Identify Stack
Determine:
- Language & runtime (Node.js, Python, Java, Go, etc.)
- Framework
- Build tool (npm, pip, maven, gradle)
- Production server needs

### Step 2 — Apply Multi-Stage Build

**Node.js (TypeScript) Example**:
```dockerfile
# ─── Stage 1: Dependencies ───────────────────────────────────────────
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# ─── Stage 2: Builder ────────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ─── Stage 3: Production ─────────────────────────────────────────────
FROM node:20-alpine AS production
WORKDIR /app

# Security: non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json ./

USER appuser

ENV NODE_ENV=production
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s \
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "dist/main.js"]
```

**Python (FastAPI) Example**:
```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

FROM python:3.12-slim AS production
WORKDIR /app
RUN useradd -r -s /bin/false appuser
COPY --from=builder /root/.local /home/appuser/.local
COPY . .
USER appuser
ENV PATH=/home/appuser/.local/bin:$PATH
EXPOSE 8000
HEALTHCHECK CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Step 3 — .dockerignore
```
node_modules/
.git/
.env
.env.local
*.log
dist/
coverage/
.DS_Store
README.md
Dockerfile*
docker-compose*
```

### Step 4 — docker-compose.yml (Development)
```yaml
version: '3.9'
services:
  app:
    build:
      context: .
      target: production
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=${DATABASE_URL}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

### Step 5 — Build & Run Commands
```bash
# Build
docker build -t myapp:latest .

# Run
docker run -d -p 3000:3000 --env-file .env myapp:latest

# With compose
docker-compose up -d

# Check logs
docker logs -f <container-id>
```

### Step 6 — Security Checklist
- Non-root user ✓
- No secrets in image ✓
- Minimal base image (alpine/slim) ✓
- Multi-stage build (no dev deps in prod) ✓
- HEALTHCHECK defined ✓
- Pinned base image version ✓

## Output Format
Complete Dockerfile, .dockerignore, docker-compose.yml with inline comments explaining each decision.
