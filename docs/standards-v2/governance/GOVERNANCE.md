# GOVERNANCE.md — SDLC Stage Matrix

> **Skill:** SK-GOV-MATRIX | **Layer:** L3 Governance | **Load:** Architecture reviews, onboarding, compliance audits only
> **Principles:** P4 (Goal-Driven — gate chain), P1 (Think Before Acting — stage verification)

---

## SDLC Stage Matrix

| Stage | Gate In | Gate Out | Template | Skills |
|:---|:---|:---|:---|:---|
| 1. Requirement | User request received | PRD approved + negative constraints | S1-requirement.md | SK-S1-* |
| 1.5 Change Mgmt | Change request filed | Impact assessed + priority assigned | S2-change.md | SK-S2-* |
| 2. Architecture | PRD approved | Topology + scaling + fault tolerance | S3-architecture.md | SK-S3-* |
| 3. API Contract | Architecture approved | OpenAPI 3.1 validated | S4-api.md | SK-S4-* |
| 4. Data Model | API contract approved | DDL + CAP tradeoff | S5-data.md | SK-S5-* |
| 5. TDD | Data model approved | Tests written (Red) | S6-tdd.md | SK-S6-* |
| 6. Code | Tests pass (Green) | Code + review checklist | S7-code.md | SK-S7-* |
| 7. Audit | Code merged | OWASP + perf + rollback verified | S8-audit.md | SK-S8-* |
| 8. Retrospective | Release complete | Metrics + root cause + knowledge + improvement | S9-retrospective.md | SK-S9-* |

---

## PDCA Loop

```
Plan (S1-S3) → Do (S4-S7) → Check (S8) → Act (S9)
    ▲                                      │
    └──────────────────────────────────────┘
              Feedback loop
```

| PDCA Phase | Stages | Output | Feedback to Plan |
|:---|:---|:---|:---|
| **Plan** | S1 + S2 + S3 | PRD + Impact Report + Architecture | Updated requirements |
| **Do** | S4 + S5 + S6 + S7 | API + DDL + Tests + Code | Execution learnings |
| **Check** | S8 | Audit Report | Quality gaps |
| **Act** | S9 | Retrospective + Knowledge Update | Process improvements |

---

## Quality Gate Chain

```
Gate In → Execute → Gate Out → [PASS] → Next Stage
                        → [FAIL] → Rework / Escalate
```

| Gate | Fail Action | Escalate To |
|:---|:---|:---|
| S1 PRD incomplete | Return to user for clarification | Coordinator |
| S2 Impact underestimated | Re-classify, add artifacts | Reasoner |
| S3 Architecture over-engineered | Simplify, re-review | Reasoner |
| S4 API schema invalid | Fix schema, re-validate | Executor |
| S5 CAP undeclared | Declare tradeoff, re-review | Executor |
| S6 Coverage <90% | Write more tests | Executor |
| S7 Review checklist fail | Fix items, re-review | Monitor |
| S8 Any gate fail | Block release, rework | Coordinator |

---

## Coverage Overview

| Capability | Status | Spec | Principle |
|:---|:---:|:---|:---|
| Requirement parsing | ✅ | S1 + change-control | P1, P4 |
| Architecture design | ✅ | S3 + safety | P2, P5 |
| API contract | ✅ | S4 + change-control | P3, P5 |
| Data modeling | ✅ | S5 + change-control | P2, P4 |
| TDD | ✅ | S6 | P4 |
| Code implementation | ✅ | S7 + safety | P1-P5 |
| Delivery audit | ✅ | S8 + safety | P4, P5 |
| Version iteration | ✅ | change-control | P3, P7 |
| Compatibility | ✅ | change-control | P3 |
| Minimal change | ✅ | change-control | P3 |
| Disaster recovery | ✅ | safety | P5, P6 |
| Agent collaboration | ✅ | AGENTS.md | P7 |
| AI execution engine | ✅ | EXECUTION.md | P1, P4, P6 |
| Infrastructure | ✅ | infra.md | P2, P5 |
| Deployment | ✅ | deployment.md | P3, P4, P5 |
| Metrics & improvement | ✅ | metrics.md | P4, P7 |

---

## Dependencies

→ **Core:** core/CLAUDE.md (7 principles), core/PROMPTS.md (10 constraints)
→ **Stages:** stages/S1-S8 (execution details)
→ **Specs:** specs/ (reference for complex scenarios)
→ **Agents:** governance/AGENTS.md (role assignments per stage)
