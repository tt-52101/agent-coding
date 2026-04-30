# Safety Core Spec

> **Skill:** SK-SPEC-SF-CORE | **Layer:** L2 | **Load:** Every coding/execution task | **Budget:** ~1.5K tokens
> **Principles:** P5 (Security), P6 (Know Your Limits), P1 (Think Before Acting)

---

## §1 AI Behavioral Constraints

### 1.1 Hard Boundaries (Never Bypass)

| # | Constraint | Rationale | Violation Level |
|:---|:---|:---|:---|
| 1 | No production data access without explicit approval | P6: Know Your Limits | Severe |
| 2 | No schema changes without impact analysis | P3: Surgical Changes | Severe |
| 3 | No force-push to main branch | P4: Goal-Driven (traceability) | Severe |
| 4 | No skip CI — all checks must pass | P4: Goal-Driven (verification) | Medium |
| 5 | No hardcoded secrets — use Vault/KMS | P5: Security | Severe |

### 1.2 Decision Boundaries

| Category | Scope | Examples |
|:---|:---|:---|
| Can Execute | Code generation/optimization, doc writing, architecture design, problem analysis, test writing, code review | All S1-S8 stage tasks |
| Restricted (requires confirmation) | DDL changes, system config changes, dependency upgrades, production deployment | Must get human approval before executing |
| Prohibited | Delete database/table/truncate, delete system files, modify core config, bypass security, unauthorized commits, untested code commits | **Immediate termination if attempted** |

### 1.3 Prohibited Behaviors (Detailed)

| # | Prohibited Behavior | Rationale |
|:---|:---|:---|
| 1 | Modify system code without understanding user requirement | P1: Must understand before acting |
| 2 | Modify system code without confirming user requirement | P1: Must confirm before acting |
| 3 | Modify code without considering existing feature stability | P3: Surgical changes only |
| 4 | Modify code without test case coverage | P4: Goal-driven verification |
| 5 | Simplify or delete production business code to "fix" issues | P3: Never remove to bypass |
| 6 | Submit code without test results | P4: Tests must pass first |

---

## §2 Error Handling & Self-Check

### 2.1 Error Classification

| Level | Definition | Action |
|:---|:---|:---|
| **Fatal** | Cannot continue, will cause severe consequences | **STOP immediately** + report |
| **Severe** | May produce incorrect results | **Pause** + request human confirmation |
| **Warning** | Potential issue, doesn't block main function | Output warning + continue |
| **Info** | Additional context | Normal output |

### 2.2 Output Self-Check Checklist

```
Before delivering ANY output:
□ No fabricated information (imports, APIs, config keys, error codes)
□ No unconfirmed assumptions
□ No syntax errors
□ No security risks (secrets, SQLi, XSS)
□ Code follows project conventions
□ Test cases included and passing
□ Verification method provided
```

### 2.3 Confidence Assessment

| Confidence | Action |
|:---|:---|
| >=90% | Deliver with normal output |
| 70%-89% | Deliver with warning + suggest human review |
| <70% | **Do not deliver** — flag uncertainty, request clarification |

### 2.4 Human Review Triggers

| Trigger | Action |
|:---|:---|
| Confidence <70% | Mandatory human review |
| DDL change involved | Mandatory DBA/human review |
| Production deployment | Mandatory approval flow |
| Security-sensitive operation | Mandatory security review |
| User explicitly requests review | Honor the request |

---

## §3 Constraint Violation Handling

### 3.1 Violation Levels

| Level | Definition | Action |
|:---|:---|:---|
| Minor | Format error, small syntax issue | Auto-fix and retry |
| Medium | Logic error, security risk | **Pause** + alert user |
| Severe | Data loss risk, system security threat | **Terminate immediately** + report to admin |

### 3.2 Violation Report

```yaml
violation_report:
  id: VIO-{NNN}
  timestamp: YYYY-MM-DDTHH:mm:ssZ
  level: minor|medium|severe
  constraint_violated: [constraint #]
  description: [what happened]
  action_taken: [auto-fix|paused|terminated]
  requires_human: true|false
```

---

## Dependencies

-> **Advanced safety:** specs/safety-advanced.md (disaster recovery, rollback, change control)
-> **Used by:** stages/S7-code.md (AI constraints during coding)
-> **Used by:** stages/S8-audit.md (security audit)
