# Safety Advanced Spec

> **Skill:** SK-SPEC-SF-ADV | **Layer:** L2 | **Load:** Complex scenarios (release, audit, disaster recovery) | **Budget:** ~2.7K tokens
> **Depends:** SK-SPEC-SF-CORE | **Principles:** P5 (Security), P4 (Goal-Driven)

---

## §4 Change Control Constraints

### 4.1 Version Consistency Verification

```
Before any document version change:
□ REQ version upgrade → check if ARCH/API/DDL/TEST versions need sync
□ Downstream doc version >= upstream doc version (no version inversion)
□ Same REQ-ID docs form a DAG (no circular dependencies)
□ MAJOR change must cascade to all downstream docs
□ Version conflict or circular dependency detected → REFUSE + output conflict report
```

### 4.2 Compatibility Assertion (Mandatory)

| Scenario | Required Declaration | Consequence if Missing |
|:---|:---|:---|
| Release contains incompatible change | `BREAKING_CHANGE: true` + full impact list | AI **refuses** to release |
| Release contains only compatible change | `NON_BREAKING: true` + compatibility rationale | WARNING issued |
| Cannot determine compatibility | Default to `BREAKING_CHANGE` | Hiding Breaking = **severe violation** |

### 4.3 Change Granularity Hard Limits

| Metric | Limit | Exceeded Action |
|:---|:---:|:---|
| Files per PR | <=20 | Must SPLIT_PR |
| Lines added/deleted per file | <=500 | Must SPLIT_PR or split function |
| Modules per change | <=3 | Must justify cross-module necessity |
| Functions per change | <=20 | Consider refactoring |
| PR diff size | <=1 MB | Must SPLIT_PR |

### 4.4 Grayscale Release (P0/P1 Mandatory)

| Stage | Traffic | Duration | Go-full Condition | Rollback Trigger |
|:---|:---:|:---:|:---|:---|
| Phase 1 | 1%-5% | 30 min | Error rate <0.5%, P99 normal | Error rate >2% or P99 exceeded |
| Phase 2 | 10%-30% | 60 min | Error rate <0.3%, core metrics OK | Any metric abnormal |
| Phase 3 | 50%-80% | 120 min | All metrics stable | Any metric abnormal |
| Full | 100% | Ongoing | — | — |

**Required monitoring during grayscale:**
```
□ API success rate (per endpoint)
□ P50/P90/P99 latency
□ QPS and concurrent connections
□ Error log volume (by error code)
□ Business core metrics (login rate, conversion rate, etc.)
```

### 4.5 Dependency Version Locking

| Tool | Lock Strategy |
|:---|:---|
| npm/yarn/pnpm | package-lock.json / yarn.lock / pnpm-lock.yaml (CI must use lock file) |
| Maven/Gradle | Exact version numbers (not ranges like [1.2,2.0)) |
| Go Modules | go.sum verification, explicit versions in go.mod |
| Python pip | pip-tools (pip-compile) to generate lock file |
| Ruby Bundler | Gemfile.lock (CI must use lock file) |

**Dependency upgrade pre-check:**
```
□ New version has known vulnerabilities? (Snyk/Dependabot/OWASP)
□ New version License compliant?
□ New version introduces Breaking Change?
□ Business code changes required after upgrade?
□ Rollback plan exists? (restore old lock file)
```

### 4.6 Document Sync After Code Change

| Code Change Type | Must Sync | Deadline |
|:---|:---|:---|
| API interface change | API.yaml + CHANGELOG.md | Before commit |
| DDL change | DATABASE_DDL.sql + CONSISTENCY.md + CHANGELOG.md | Before commit |
| Architecture adjustment | ARCHITECTURE.md + CHANGELOG.md | Before commit |
| Config change | DEPLOY.yaml or config doc | Before commit |
| Test case change | TEST_SPEC.js | With code commit |
| Any change | IMPACT_ANALYSIS.md (if exists) | Before commit |

---

## §5 Rollback Assurance

### 5.1 Rollback Plan by Change Type

| Change Type | Rollback Plan Required | Test Required | No Plan = |
|:---|:---|:---|:---|
| Pure code change | Git revert commit hash | Revert in test env + all tests pass | **Block release** |
| Config change | Old config backup + one-click restore | Restore in staging + verify | **Block release** |
| DDL add column | Rollback SQL (ALTER TABLE DROP COLUMN) | Execute rollback SQL in test DB | **Block release** |
| DDL change type | Reverse migration script (with data restore) | Full forward+reverse migration drill | **Block release** |
| Data correction (DML) | Pre-correction snapshot + restore script + consistency check | Restore from backup + verify | **Block release** |
| Dependency upgrade | Old version lock file backup | Restore old version + compile + full test | **Block release** |
| Multi-component change | Step-by-step rollback playbook (with order + dependency graph) | End-to-end rollback drill | **Block release** |

### 5.2 Data Operation Safety

```
□ Production data ops require DBA presence (or DBA-approved self-service tool)
□ Create data snapshot or table-level backup before operation
□ DML statements must preview affected rows with WHERE condition
□ Large batch ops (>1000 rows) must execute in batches (LIMIT + OFFSET)
□ DELETE ops prefer soft delete (UPDATE SET is_deleted = 1)
□ Schema changes on large tables (>1M rows) must use Online DDL tools
□ All data ops logged with before/after images in audit log
□ Data correction scripts must be idempotent (safe to re-execute)
```

### 5.3 Rollback SLA

| Priority | Max Rollback Time | Exceeded Action |
|:---|:---:|:---|
| P0-Critical | <=5 min | Escalate to CTO |
| P1-Major | <=15 min | Escalate to tech lead + consider emergency shutdown |
| P2-Minor | <=30 min | Notify on-call team for support |
| P3-Trivial | <=60 min | Follow up next business day |

---

## §6 Disaster Recovery

### Service Levels

| Level | RPO | RTO | Availability | Examples |
|:---|:---|:---|:---|:---|
| L1 Critical | 0 | <=5min | 99.99% | Payment, Auth |
| L2 Important | <=1min | <=15min | 99.95% | API Gateway, Config |
| L3 Normal | <=15min | <=1hr | 99.9% | Reports, Analytics |
| L4 Tolerable | <=1hr | <=4hr | 99.5% | Internal tools |

### Failover Modes

| Mode | Cost | RPO | RTO | Use for |
|:---|:---|:---|:---|:---|
| Active-Active | High | 0 | ~0 | L1 services |
| Active-Hot Standby | Med-High | <=1min | <=5min | L1/L2 |
| Active-Warm Standby | Med | <=15min | <=30min | L2/L3 |
| Active-Cold Standby | Low | <=1hr | <=4hr | L4 |

### Backup Strategy

| Data | Frequency | Retention | Encrypted |
|:---|:---|:---|:---|
| Database full | Daily 02:00 | 30 days | AES-256 |
| Database incremental | Every 15min | 7 days | AES-256 |
| Config files | Per change | Permanent | Git |
| Secrets | Per rotation | 90 days | HSM |

---

## §7 Audit & Logging

### 7.1 Log Categories

| Category | Content | Retention |
|:---|:---|:---|
| Execution log | Input, output, duration per task | 30 days |
| Decision log | Key decisions + rationale | 90 days |
| Error log | All errors and exceptions | 180 days |
| Audit log | All code modification operations | 90 days |

### 7.2 Log Format

```json
{
  "timestamp": "YYYY-MM-DDTHH:mm:ssZ",
  "action": "code_generate|doc_write|schema_change|...",
  "trace_id": "trace-{UUID}",
  "input_hash": "sha256(input)",
  "output_hash": "sha256(output)",
  "status": "success|failure|partial",
  "duration_ms": 1200,
  "risk_level": "low|medium|high"
}
```

---

## Dependencies

-> **Core safety:** specs/safety-core.md (AI constraints + error handling)
-> **Used by:** stages/S8-audit.md (disaster recovery + rollback verification)
-> **Used by:** stages/S3-architecture.md (failover mode selection)
-> **Used by:** stages/S2-change.md (change control constraints)
-> **Related:** specs/change-control.md (version numbering + compatibility rules)
-> **Related:** specs/cross-cutting.md (rollback plan template)
