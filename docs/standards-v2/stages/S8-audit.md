# S8: Delivery Audit

> **Skill:** SK-S8-01 (gate verification) + SK-S8-02 (OWASP audit)
> **Layer:** L1 | **Role:** Monitor | **Trigger:** "release" / "deploy" / "发布" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P4 Goal-Driven | If any gate fails, stop — don't "approve with conditions" |
| P5 Security | OWASP zero high-severity; no "we'll fix it next sprint" |
| P3 Surgical Changes | No undeclared Breaking changes in release |
| P7 Communication | All documentation must be updated before release |

---

## Atomic Process

```
1. SECURITY    → OWASP Top 10 zero high-severity findings
2. PERFORMANCE → P99 latency meets baseline
3. COMPATIBLE  → No undeclared Breaking changes
4. ROLLBACK    → Plan exists AND tested (P0/P1 mandatory)
5. DOCS        → README / API docs / CHANGELOG updated
```

---

## Output Template

```yaml
audit:
  id: AUD-{NNN}
  date: YYYY-MM-DD
  version: [SemVer being released]

  security:
    sast_result: PASS|FAIL
    owasp_top10: [findings list]
    secrets_scan: PASS|FAIL

  performance:
    p99_latency_ms: [value]
    baseline_ms: [value]
    result: PASS|FAIL

  compatibility:
    breaking_changes: [declared list]
    undeclared_breaking: NONE|[list]
    result: PASS|FAIL

  rollback:
    plan_exists: true|false
    plan_tested: true|false
    estimated_rollback_time: [minutes]

  documentation:
    readme_updated: true|false
    api_docs_updated: true|false
    changelog_updated: true|false

  verdict: APPROVED|REJECTED|CONDITIONAL
  conditions: [if CONDITIONAL]
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| OWASP zero high | 100% | SK-S8-02 |
| P99 meets baseline | 100% | SK-S8-01 |
| No undeclared Breaking | 100% | SK-S8-01 |
| Rollback tested | P0/P1: 100% | SK-S8-01 |
| Docs updated | 100% | SK-S8-01 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| "We'll fix the security issue in the next sprint" | P5 | Block release until fixed |
| Releasing without rollback plan for P0/P1 | P4 | Mandatory rollback plan + test |
| Skipping CHANGELOG update | P7 | Update before merge |
| "Approve with conditions" | P4 | All gates pass or REJECT |

---

## Dependencies

→ **Upstream:** stages/S7-code.md (code must pass review first)
→ **Reference:** specs/safety-advanced.md §6 (disaster recovery levels)
→ **Reference:** specs/cross-cutting.md (changelog template)
→ **Reference:** specs/change-control.md (rollback SLA)
