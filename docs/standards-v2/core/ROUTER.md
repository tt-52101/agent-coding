# ROUTER.md — Context Routing Layer

> **Skill:** SK-CORE-ROUTE | **Layer:** L0 | **Load:** On uncertainty | **Budget:** ~1K tokens
> **Depends:** SK-ROOT, SK-CORE-EXEC, SK-CORE-BUDGET | **Principles:** P1 (Think First), P2 (Simplicity)

---

## L0 Layered Loading

```
Base Load (L0-A): Every task
  ├── core/CLAUDE.md (~1.8K)
  └── core/PROMPTS.md (~1.5K)
  Total: ~3.3K

Execution Load (L0-B): Coding/execution tasks
  └── core/EXECUTION.md (~2.5K)
  Total: ~5.8K

Governance Load (L0-C): Reviews/audits
  └── core/TOKEN_BUDGET.md (~1.5K)
  Total: ~4.8K
```

| Task Type | L0-A | L0-B | L0-C | Total L0 |
|:---|:---:|:---:|:---:|:---:|
| Simple query / explain | ✅ | — | — | **~3.3K** |
| Coding / implementation | ✅ | ✅ | — | **~5.8K** |
| Review / audit | ✅ | — | ✅ | **~4.8K** |
| Full audit / complex task | ✅ | ✅ | ✅ | **~7.3K** |

---

## Routing Table

| Task | Must Load | Optional (if complex) | Skills | Tokens |
|:---|:---|:---|:---|:---:|
| New requirement | stages/S1-requirement.md | specs/change-control.md §1-3 | SK-S1-* | ~3K |
| Modify code | stages/S2-change.md + stages/S7-code.md | specs/safety-core.md, specs/cross-cutting.md | SK-S2-*, SK-S7-* | ~4.5K |
| New API | stages/S4-api.md | specs/change-control.md §2-4 | SK-S4-01 | ~3K |
| Database change | stages/S5-data.md | specs/change-control.md §5 | SK-S5-* | ~3K |
| Write tests | stages/S6-tdd.md | — | SK-S6-01 | ~2K |
| Release | stages/S8-audit.md | specs/safety-advanced.md, specs/cross-cutting.md | SK-S8-* | ~5.5K |
| Security audit | specs/safety-core.md + specs/safety-advanced.md + stages/S7-code.md#review | governance/CONTRACTS.md §10-12 | SK-S5-02, SK-S8-02 | ~6K |
| Architecture review | stages/S3-architecture.md + governance/AGENTS.md | specs/safety-advanced.md §2 | SK-S3-01 | ~6K |
| Full lifecycle | All stages (sequential) | All specs | All SK-S* | ~25K |
| Retrospective | stages/S9-retrospective.md | specs/metrics.md | SK-S9-* | ~4K |
| Infra design | specs/infra.md | specs/safety-advanced.md §2 | SK-SPEC-INFRA | ~3K |
| Deploy strategy | specs/deployment.md | specs/infra.md, specs/safety-advanced.md | SK-SPEC-DEPLOY | ~4K |
| Metrics review | specs/metrics.md | stages/S9-retrospective.md | SK-SPEC-METRICS | ~2K |

---

## Safety Loading Strategy

```
IF impact_level == "ISOLATED" OR impact_level == "LOCAL":
    LOAD: specs/safety-core.md only (~1.5K)
ELSE IF priority == "P0" OR priority == "P1":
    LOAD: specs/safety-core.md + specs/safety-advanced.md (~4.2K)
ELSE IF task_type == "release" OR task_type == "deploy":
    LOAD: specs/safety-core.md + specs/safety-advanced.md (~4.2K)
ELSE:
    LOAD: specs/safety-core.md (~1.5K)
```

---

## Loading Algorithm

```
1. ALWAYS:  core/CLAUDE.md + core/PROMPTS.md (~3.3K tokens) [L0-A]
2. MATCH:   Identify task type from trigger words → load 1 stage file
3. L0-B:    If coding/execution task → load core/EXECUTION.md (+2.5K)
4. L0-C:    If review/audit task → load core/TOKEN_BUDGET.md (+1.5K)
5. SAFETY:  Load safety-core.md (always) + safety-advanced.md (if complex)
6. UPGRADE: If impact >= REGIONAL or priority >= P1 → load specs/cross-cutting.md
7. ESCALATE: If architecture review → load governance/
8. NEVER:   Load everything at once
```

---

## Anti-Pattern: Over-Loading

| Signal | Problem | Fix |
|:---|:---|:---|
| Loaded >15K for simple CRUD | Over-loaded | Re-route using this table |
| Loaded specs + governance for a bug fix | Mismatched scope | Load only S2+S7 + safety-core |
| Loaded all 8 stage files | Full load | Load per stage sequentially |
| Loaded safety-advanced for ISOLATED change | Too granular | Use safety-core only |
| Loaded EXECUTION.md for simple query | Unnecessary | L0-A only |

---

## Skill-Based Routing

```
SK-S1-* → stages/S1-requirement.md
SK-S2-* → stages/S2-change.md
SK-S3-* → stages/S3-architecture.md
SK-S4-* → stages/S4-api.md
SK-S5-* → stages/S5-data.md
SK-S6-* → stages/S6-tdd.md
SK-S7-* → stages/S7-code.md
SK-S8-* → stages/S8-audit.md
SK-S9-* → stages/S9-retrospective.md
SK-SPEC-CC → specs/change-control.md
SK-SPEC-SF-CORE → specs/safety-core.md
SK-SPEC-SF-ADV → specs/safety-advanced.md
SK-SPEC-CX → specs/cross-cutting.md
SK-SPEC-INFRA → specs/infra.md
SK-SPEC-DEPLOY → specs/deployment.md
SK-SPEC-METRICS → specs/metrics.md
SK-GOV-* → governance/
SK-CORE-BUDGET → core/TOKEN_BUDGET.md
```
