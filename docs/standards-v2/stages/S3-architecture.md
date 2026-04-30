# S3: Architecture Design

> **Skill:** SK-S3-01 (minimal architecture)
> **Layer:** L1 | **Role:** Reasoner | **Trigger:** "architecture" / "design" / "架构" | **Budget:** ~3K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P1 Think Before Acting | Every component must trace to a requirement |
| P2 Simplicity First | Simplest architecture that meets requirements; no speculative services |
| P5 Security | mTLS + RBAC on all service boundaries |

---

## Atomic Process

```
1. TOPOLOGY   → Draw service graph (Mermaid syntax)
2. SPEC       → Per-service: responsibility, protocol, data store
3. SCALE      → Define scaling signal per service (e.g., CPU>70% → HPA)
4. FAULT      → Define fault tolerance (circuit breaker at >50% errors)
```

---

## Output Template

```yaml
architecture:
  topology: |
    graph TD
      A[Client] --> B[API Gateway]
      B --> C[Service A]
      B --> D[Service B]

  services:
    - name: [service name]
      responsibility: [single sentence]
      protocol: gRPC|REST
      data_store: [type + name]
      scaling_signal: [metric + threshold]
      fault_tolerance: [strategy]

  cross_cutting:
    service_mesh: [istio/linkerd/none]
    observability: [OTel config]
    auth: [mTLS + RBAC details]
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| No single point of failure | Critical path | SK-S3-01 |
| Scaling defined per service | 100% | SK-S3-01 |
| Circuit breaker defined | 100% | SK-S3-01 |
| Each service ≤1 responsibility | 100% | SK-S3-01 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Microservices for a 3-person team | P2 | Consider monolith first |
| "We might need X later" | P2 | YAGNI — build when needed |
| No fault tolerance defined | P4 | Must have circuit breaker |
| Component without requirement trace | P1 | Remove or link to REQ |

---

## Dependencies

→ **Next stage:** stages/S4-api.md (API contract) or stages/S5-data.md (data model)
→ **Reference:** specs/safety-advanced.md §6 (disaster recovery for architecture)
