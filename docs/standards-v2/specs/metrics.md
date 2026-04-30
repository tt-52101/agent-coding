# Metrics Spec

> **Skill:** SK-SPEC-METRICS | **Layer:** L2 Reference | **Load:** When measuring quality or designing dashboards
> **Principles:** P4 (Goal-Driven), P7 (Communication)

---

## §1 Quality Metrics Framework

### Four Quadrants

| | Speed | Stability |
|:---|:---|:---|
| **Delivery** | Lead Time | Change Failure Rate |
| **Operation** | Deployment Frequency | MTTR / MTBF |

### Metric Definitions

| Metric | Definition | Target | Measurement |
|:---|:---|:---:|:---|
| **Lead Time** | S1 start → S8 approval | P0≤1d, P1≤3d, P2≤1w | Timestamp diff |
| **Deployment Frequency** | Deploys per week | ≥2/week (trunk-based) | CI/CD logs |
| **Change Failure Rate** | (Failed deploys / Total deploys) × 100% | ≤15% | Deploy + rollback logs |
| **MTTR** | Incident detected → Service restored | P0≤5min, P1≤15min | Incident system |
| **MTBF** | Mean time between failures | ≥720h (30 days) | Incident system |

---

## §2 AI Performance Metrics

| Metric | Definition | Target |
|:---|:---|:---:|
| **Hallucination Rate** | (Hallucinated outputs / Total outputs) × 100% | ≤1% |
| **Rework Rate** | (Failed gates / Total gates) × 100% | ≤10% |
| **Escalation Rate** | (Escalated tasks / Total tasks) × 100% | ≤5% |
| **Token Efficiency** | (Actual tokens / Estimated tokens) × 100% | 80%-120% |
| **Confidence Accuracy** | (Correct confidence / Total confidence assessments) × 100% | ≥90% |
| **Self-Correction Success** | (Fixed on retry / Total failures) × 100% | ≥70% |

---

## §3 Dashboard Design

### Executive Dashboard

| Panel | Metric | Refresh |
|:---|:---|:---:|
| DORA Metrics | Lead Time + Deploy Freq + Change Fail Rate + MTTR | Daily |
| Security Posture | OWASP findings / Secrets scan results | Real-time |
| AI Performance | Hallucination + Rework + Escalation rates | Daily |
| System Health | Error rate + P99 + Availability | Real-time |

### Operational Dashboard

| Panel | Metric | Alert |
|:---|:---|:---|
| Gate Pass Rate | Per-stage pass/fail | <90% |
| Review Findings | A/B/C class distribution | A-class >0 |
| Test Coverage | Core path coverage trend | <90% |
| Rollback History | Rollback count + reasons | Any rollback |

### AI Agent Dashboard

| Panel | Metric | Alert |
|:---|:---|:---|
| Skill Performance | Per-skill success rate | <80% |
| Tool Usage | Tool call frequency + errors | Error rate >5% |
| Memory Hit Rate | Knowledge base lookup success | <50% |
| State Distribution | Time spent in each state | REVIEWING >50% |

---

## §4 Continuous Improvement

### Trend Analysis

| Trend | Interpretation | Action |
|:---|:---|:---|
| Lead time increasing | Process bottleneck | Identify slowest stage → optimize |
| Change failure rate increasing | Quality degradation | Strengthen S7 review + S8 audit |
| Hallucination rate increasing | AI drift | Update anti-hallucination rules |
| Escalation rate increasing | AI hitting limits | Expand tool set or adjust scope |
| MTTR decreasing | Better incident response | Document what changed |
| Coverage decreasing | Test debt accumulating | Enforce S6 gate |

### Improvement Cycle

```
Measure (S9 metrics)
    │
    ▼
Analyze (trend + root cause)
    │
    ▼
Propose (improvement IMP-{NNN})
    │
    ▼
Implement (update docs/stages/skills)
    │
    ▼
Verify (next S9 retrospective)
    │
    └──────→ Back to Measure
```

---

## §5 SLA Definitions

| Priority | Lead Time | Review Time | Deploy Time | Rollback Time |
|:---|:---:|:---:|:---:|:---:|
| P0 | ≤1 day | ≤2 hours | ≤1 hour | ≤5 min |
| P1 | ≤3 days | ≤4 hours | ≤4 hours | ≤15 min |
| P2 | ≤1 week | ≤1 day | ≤1 day | ≤1 hour |
| P3 | ≤2 weeks | ≤2 days | ≤2 days | ≤4 hours |

---

## Dependencies

→ **Used by:** stages/S9-retrospective.md (metrics collection)
→ **Used by:** stages/S8-audit.md (audit targets)
→ **Governance:** governance/GOVERNANCE.md (quality gate targets)
→ **Related:** specs/safety-advanced.md §5.3 (rollback SLA)
