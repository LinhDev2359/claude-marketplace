# Skill: Monitoring & Observability Setup

## Trigger
Activate when the user needs to set up monitoring, logging, or alerting — phrases like "monitoring", "observability", "Prometheus", "Grafana", "logging", "alerting", "metrics", "cấu hình monitoring", "theo dõi hệ thống", "ELK stack".

## Purpose
Set up a complete observability stack covering metrics, logging, tracing, and alerting.

## Process

### Step 1 — Define Observability Strategy (Three Pillars)
1. **Metrics** — Numerical measurements over time (Prometheus + Grafana)
2. **Logs** — Event records (ELK Stack or Loki)
3. **Traces** — Request flow across services (Jaeger / Zipkin)

### Step 2 — Application Instrumentation

**Node.js with Prometheus**:
```typescript
// src/monitoring/metrics.ts
import { Registry, Counter, Histogram, Gauge } from 'prom-client';

export const registry = new Registry();

export const httpRequestsTotal = new Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status_code'],
  registers: [registry],
});

export const httpRequestDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5],
  registers: [registry],
});

export const activeConnections = new Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
  registers: [registry],
});

// Middleware
export function metricsMiddleware(req, res, next) {
  const end = httpRequestDuration.startTimer({ method: req.method, route: req.route?.path });
  res.on('finish', () => {
    httpRequestsTotal.inc({ method: req.method, route: req.route?.path, status_code: res.statusCode });
    end();
  });
  next();
}

// Health endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', registry.contentType);
  res.end(await registry.metrics());
});
```

### Step 3 — Structured Logging
```typescript
// src/logger.ts
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  formatters: {
    level: (label) => ({ level: label }),
  },
  base: {
    service: 'myapp',
    version: process.env.APP_VERSION,
    environment: process.env.NODE_ENV,
  },
});

// Usage:
logger.info({ userId: '123', action: 'login' }, 'User logged in');
logger.error({ err, requestId }, 'Request failed');
```

### Step 4 — Docker Compose Monitoring Stack
```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    image: prom/prometheus:v2.48.0
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

  grafana:
    image: grafana/grafana:10.2.0
    volumes:
      - grafana-data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
    ports:
      - "3001:3000"
    depends_on:
      - prometheus

  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    volumes:
      - loki-data:/loki

  promtail:
    image: grafana/promtail:2.9.0
    volumes:
      - /var/log:/var/log
      - ./monitoring/promtail.yml:/etc/promtail/config.yml

  jaeger:
    image: jaegertracing/all-in-one:1.51
    environment:
      - COLLECTOR_OTLP_ENABLED=true
    ports:
      - "16686:16686"   # UI
      - "4318:4318"     # OTLP HTTP

volumes:
  prometheus-data:
  grafana-data:
  loki-data:
```

### Step 5 — Prometheus Config
```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - 'alerts/*.yml'

scrape_configs:
  - job_name: 'myapp'
    static_configs:
      - targets: ['app:3000']
    metrics_path: '/metrics'
```

### Step 6 — Alert Rules
```yaml
# monitoring/alerts/app.yml
groups:
  - name: app_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status_code=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"

      - alert: SlowResponseTime
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Slow API response time (p95 > 2s)"

      - alert: ServiceDown
        expr: up{job="myapp"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service is down"
```

### Step 7 — Key Dashboards to Set Up
- **Service Health**: Request rate, error rate, latency (RED metrics)
- **Infrastructure**: CPU, Memory, Disk, Network
- **Business Metrics**: Active users, transactions/min
- **Database**: Query time, connection pool, slow queries

### Step 8 — SLO/SLA Definitions
```
Availability SLO:    99.9% uptime (< 8.7 hours downtime/year)
Latency SLO:         p95 < 500ms, p99 < 2s
Error Rate SLO:      < 0.1% 5xx errors
```

## Output Format
Application instrumentation code, docker-compose monitoring stack, Prometheus config, alert rules, and SLO definitions.
