# CONTRACTS.md — Engineering Contracts

> **Skill:** SK-GOV-CONTRACT | **Layer:** L3 Governance | **Load:** Contract verification, compliance audits only
> **Principles:** P4 (Goal-Driven — verifiable contracts), P7 (Communication — explicit declarations)

---

## Contract Categories

### Stage Contracts (S1-S8)

| # | Contract | Stage | Key Fields | Principle |
|:---|:---|:---|:---|:---|
| 1 | Requirement Contract | S1 | REQ-ID, priority, negative constraints, acceptance criteria | P1, P4 |
| 2 | Architecture Contract | S3 | Topology, scaling signals, fault tolerance, SPOF analysis | P2, P5 |
| 3 | API Contract | S4 | OpenAPI 3.1, idempotency, error matrix, versioning | P3, P5 |
| 4 | Data Contract | S5 | CAP tradeoff, DDL, indexes, consistency strategy | P2, P4 |
| 5 | Test Contract | S6 | Three-color paths, coverage ≥90%, CI integration | P4 |
| 6 | Code Contract | S7 | Lint 0, type-check 0, DI, OTel, structured errors | P2, P5 |
| 7 | Audit Contract | S8 | OWASP 0-high, P99 baseline, rollback tested | P4, P5 |

### Cross-Cutting Contracts (L2)

| # | Contract | Layer | Key Fields | Principle |
|:---|:---|:---|:---|:---|
| 8 | Version Contract | L2 | SemVer, Breaking declaration, compatibility matrix | P3, P7 |
| 9 | Change Contract | L2 | P0-P3 priority, impact level, rollback SLA | P3, P4 |
| 10 | Compatibility Contract | L2 | Breaking/Non-Breaking, sunset timeline, migration path | P3 |
| 11 | Minimal Change Contract | L2 | ≤20 files/PR, impact level, anti-pattern scan | P2, P3 |
| 12 | Safety Contract | L2 | Zero secrets, zero SQLi, grayscale release | P5 |

### Governance Contracts (L3)

| # | Contract | Layer | Key Fields | Principle |
|:---|:---|:---|:---|:---|
| 13 | Rollback Contract | L3 | Plan exists, tested, SLA met | P4 |
| 14 | Agent Collaboration Contract | L3 | Role definition, message protocol, state sync | P7 |
| 15 | Retrospective Contract | L3 | Metrics collected, root cause found, knowledge extracted | P4 |
| 16 | Deployment Contract | L3 | Strategy selected, checklist passed, tracing enabled | P4 |
| 17 | Infrastructure Contract | L3 | Env isolated, containerized, config validated | P5 |

---

## Contract Verification

| Verification | When | How |
|:---|:---|:---|
| Pre-merge | Every PR | CI pipeline checks applicable contracts |
| Pre-release | S8 audit | Full contract verification |
| On-demand | Manual trigger | `/contract_verify` command |

### Verification Matrix

| Stage | Contracts Verified | Gate |
|:---|:---|:---|
| S1 → S2 | #1 (Requirement) | PRD complete |
| S2 → S3 | #9 (Change) | Impact assessed |
| S3 → S4 | #2 (Architecture) | Topology approved |
| S4 → S5 | #3 (API) | Schema validated |
| S5 → S6 | #4 (Data) | DDL + CAP declared |
| S6 → S7 | #5 (Test) | Coverage ≥90% |
| S7 → S8 | #6 (Code) | Review passed |
| S8 → Release | #7 (Audit) + #13 (Rollback) | All gates pass |
| S9 → Plan Update | #15 (Retrospective) | Metrics + knowledge + improvement |
| Deploy → Monitor | #16 (Deployment) | Strategy + checklist + tracing |
| Infra → Deploy | #17 (Infrastructure) | Env + container + config |

---

## Dependencies

→ **Core:** core/PROMPTS.md (C01-C10 constraints)
→ **Specs:** specs/change-control.md (contracts #8-11)
→ **Specs:** specs/safety-core.md + specs/safety-advanced.md (contract #12)
