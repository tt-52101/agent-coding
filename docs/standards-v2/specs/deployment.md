# Deployment Spec

> **Skill:** SK-SPEC-DEPLOY | **Layer:** L2 Reference | **Load:** When deployment decisions needed
> **Principles:** P4 (Goal-Driven), P5 (Safety), P3 (Surgical)

---

## §1 Deployment Strategies

| Strategy | Risk | Downtime | Use When | Rollback Speed |
|:---|:---:|:---:|:---|:---:|
| **Blue-Green** | Low | Zero | Critical services, need instant rollback | Instant (switch traffic) |
| **Canary** | Low | Zero | Most production deploys | Fast (ramp down canary) |
| **Rolling** | Medium | Brief | Stateless services, tolerant of mixed versions | Medium (roll back pods) |
| **Recreate** | High | Yes | Dev/test only, stateful with downtime OK | Slow (redeploy all) |

### Strategy Selection Decision Tree

```
Is it a critical service (L1)?
├── YES → Blue-Green or Canary
│   └── Need instant rollback?
│       ├── YES → Blue-Green
│       └── NO → Canary
└── NO → Rolling (default)
    └── Stateful + can't run multiple versions?
        └── YES → Recreate (dev/test only)
```

---

## §2 Blue-Green Deployment

```
┌─────────┐     ┌─────────┐
│  Blue   │     │  Green  │
│ (live)  │◄────│ (idle)  │
└────┬────┘     └─────────┘
     │
  Traffic
```

### Steps

```
1. Deploy new version to Green (idle environment)
2. Run smoke tests on Green
3. Switch traffic router from Blue → Green
4. Monitor for 5-15 min
5. If issues → switch back to Blue (instant rollback)
6. If stable → Blue becomes next Green
```

### Requirements

| Requirement | Rule |
|:---|:---|
| Double infrastructure | 2× capacity needed during deploy |
| Database compatibility | New version must work with current DB schema |
| Session affinity | Use sticky sessions or shared session store |
| Health checks | Green must pass all health checks before switch |

---

## §3 Canary Deployment

```
┌─────────┐
│  Stable │ 95%
│ (v1.0)  │
└────┬────┘
     │
  ┌──┴──┐
  │Canary│ 5%
  │(v1.1)│
  └──────┘
```

### Steps

```
1. Deploy canary (5% traffic)
2. Monitor for 30 min
3. If metrics OK → increase to 25%
4. Monitor for 60 min
5. If metrics OK → increase to 50%
6. Monitor for 120 min
7. If metrics OK → 100%
8. Any step FAIL → ramp down canary to 0%
```

### Canary Metrics (Must Monitor)

| Metric | Baseline | Alert Threshold | Abort Threshold |
|:---|:---|:---:|:---:|
| Error rate | <0.1% | >0.5% | >2% |
| P99 latency | [baseline] ms | >1.5× baseline | >2× baseline |
| CPU usage | [baseline]% | >80% | >95% |
| Memory usage | [baseline]% | >80% | >95% |
| Business metric | [baseline] | >10% drop | >20% drop |

---

## §4 Pre-Deploy Checklist

### Infrastructure Checklist

```
□ DNS records correct and propagated
□ CDN cache invalidation plan ready
□ TLS certificates valid (not expiring within 30 days)
□ Firewall rules allow new ports if changed
□ Load balancer health checks configured
□ Database connections within pool limits
□ Message queues not backlogged
```

### Application Checklist

```
□ All env vars set and validated
□ Feature flags configured for this env
□ Migrations ready and tested (if DDL change)
□ Rollback plan tested and documented
□ Monitoring dashboards accessible
□ Alert rules active
□ On-call rotation confirmed
```

### Communication Checklist

```
□ Stakeholders notified of deploy window
□ On-call team aware of deploy
□ Rollback contact confirmed available
□ Status page updated (if user-facing)
```

---

## §5 Full-Link Tracing

### Trace Structure

```
Trace: deploy-{version}-{timestamp}
├── Span: pre-deploy-checks
├── Span: deploy-execution
│   ├── Span: infra-provision
│   ├── Span: app-deploy
│   └── Span: config-apply
├── Span: smoke-tests
├── Span: traffic-shift
├── Span: monitoring
└── Span: post-deploy-verify
```

### Required Tags

| Tag | Value | Purpose |
|:---|:---|:---|
| `deploy.version` | SemVer | Identify what was deployed |
| `deploy.strategy` | blue-green/canary/rolling | Track strategy used |
| `deploy.env` | dev/test/staging/prod | Environment |
| `deploy.initiator` | user/CI/automation | Who triggered |
| `deploy.result` | success/rollback/failure | Outcome |

---

## §6 Rollback Execution

### Automated Rollback Triggers

| Trigger | Action | Time Limit |
|:---|:---|:---:|
| Error rate >2% for 2 min | Auto-rollback | ≤2 min |
| P99 latency >2× baseline | Auto-rollback | ≤2 min |
| Health check fails >3 consecutive | Auto-rollback | ≤1 min |
| Manual abort | Immediate rollback | Immediate |

### Rollback Steps

```
1. Stop traffic to new version
2. Route 100% traffic to previous version
3. Verify previous version healthy
4. Notify stakeholders
5. Create incident ticket
6. Preserve new version logs for analysis
7. Do NOT delete new version artifacts until root cause found
```

---

## Dependencies

→ **Used by:** stages/S8-audit.md (deploy audit)
→ **Used by:** specs/infra.md (K8s deployment specs)
→ **Related:** specs/safety-advanced.md §5 (rollback SLA + data safety)
→ **Related:** specs/change-control.md (version compatibility)
