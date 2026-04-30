# Infra Spec

> **Skill:** SK-SPEC-INFRA | **Layer:** L2 Reference | **Load:** When infrastructure decisions needed
> **Principles:** P2 (Simplicity), P5 (Security), P4 (Goal-Driven)

---

## §1 Environment Management

### Environment Tiers

| Tier | Purpose | Data | Access | Deploy From |
|:---|:---|:---|:---|:---|
| **Local** | Developer workstation | Mock/Sample | Developer | Local build |
| **Dev** | Feature development | Synthetic | Team | Feature branch |
| **Test** | Integration testing | Synthetic | CI/CD | develop branch |
| **Staging** | Pre-production validation | Anonymized prod | QA + Dev | release branch |
| **Production** | Live traffic | Real | On-call only | Tagged release |

### Environment Isolation Rules

| Rule | Enforcement |
|:---|:---|
| No prod data in non-prod | All non-prod use synthetic or anonymized data |
| No prod credentials in non-prod | Each env has own service accounts |
| Config per environment | No `if (env === 'prod')` in code — use config injection |
| Feature flags for gradual rollout | New features default OFF in prod, enabled via flag |

---

## §2 Containerization

### Dockerfile Standards

```dockerfile
# Multi-stage build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json .
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json .
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
CMD ["node", "dist/main.js"]
```

| Standard | Rule |
|:---|:---|
| Multi-stage build | Separate build and runtime stages |
| Non-root user | `USER node` or equivalent |
| Health check | HTTP endpoint `/health` with 200 OK |
| Minimal base image | Alpine or distroless preferred |
| No secrets in image | All secrets injected at runtime |
| Layer caching | `COPY package*.json` before `COPY .` |

### K8s Standards

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {service-name}
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
  template:
    spec:
      containers:
        - name: app
          image: {registry}/{service}:{tag}
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
```

| Standard | Rule |
|:---|:---|
| Resource limits | Both requests and limits defined |
| Liveness probe | `/health` — restart if unhealthy |
| Readiness probe | `/ready` — remove from LB if not ready |
| Rolling update | `maxUnavailable: 0` for zero-downtime |
| PodDisruptionBudget | Min available replicas during disruption |

---

## §3 Configuration Management

### Config Hierarchy

```
Priority (high to low):
1. Runtime env vars (K8s Secret/ConfigMap)
2. Config center (Apollo/Nacos)
3. Environment-specific config file (config.prod.yaml)
4. Default config file (config.default.yaml)
```

### Secret Management

| Type | Storage | Rotation |
|:---|:---|:---|
| API keys | Vault / AWS Secrets Manager / Azure Key Vault | 90 days |
| DB passwords | Same as above | 90 days |
| TLS certs | Same as above | 365 days |
| Feature flags | Config center | On-demand |

### Config Validation

```
At startup:
□ All required config keys present
□ All config values valid (type, range, format)
□ Secrets resolved (not placeholder)
□ No default values in production
```

---

## §4 Capacity Planning

### Sizing Formula

```
Required Nodes = ceil( Peak QPS × Latency(s) / Concurrency_per_Node )

Where:
- Concurrency_per_Node = CPU_cores × Threads_per_core × Target_CPU_utilization
- Target_CPU_utilization = 70% (leave headroom)
```

### Scaling Signals

| Metric | Scale Up When | Scale Down When | Cooldown |
|:---|:---|:---|:---:|
| CPU | >70% for 2 min | <30% for 10 min | 5 min |
| Memory | >80% for 2 min | <40% for 10 min | 5 min |
| Request latency | P99 > baseline × 1.5 | P99 < baseline × 1.1 | 3 min |
| Queue depth | >100 messages | <10 messages | 2 min |

---

## Dependencies

→ **Used by:** stages/S3-architecture.md (topology + scaling signals)
→ **Used by:** stages/S8-audit.md (infra audit)
→ **Related:** specs/deployment.md (deploy strategies)
→ **Related:** specs/safety-advanced.md §6 (disaster recovery levels)
