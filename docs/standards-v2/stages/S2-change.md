# S2: Change Assessment

> **Skill:** SK-S2-01 (impact classify) + SK-S2-02 (scope control)
> **Layer:** L1 | **Role:** Reasoner | **Trigger:** "modify" / "fix" / "change" / "修改" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P1 Think Before Acting | Classify impact before acting; don't assume "small fix" |
| P3 Surgical Changes | Every changed line traces to user request; ≤20 files/PR |
| P4 Goal-Driven | P0/P1 require rollback plan before proceeding |

---

## Atomic Process

```
1. CLASSIFY  → Impact level: ISOLATED | LOCAL | REGIONAL | GLOBAL
2. PRIORITY  → P0(urgent) / P1(important) / P2(normal) / P3(opt)
3. ARTIFACTS → Determine required deliverables by priority+impact matrix
```

### Impact Classification

| Level | Scope | Example |
|:---|:---|:---|
| ISOLATED | 1 file, no external dependency | Fix typo, adjust constant |
| LOCAL | ≤5 files, same module | Add field to one service |
| REGIONAL | >5 files, cross-module | Change shared library API |
| GLOBAL | Cross-service or schema change | DDL migration, API contract change |

### Artifact Matrix

| Priority + Impact | Impact Analysis | Rollback Plan | Compatibility Check |
|:---|:---|:---|:---|
| P0/P1 + GLOBAL | **Mandatory** | **Mandatory** | **Mandatory** |
| P0/P1 + REGIONAL | **Mandatory** | **Mandatory** | Recommended |
| P2 + REGIONAL | Recommended | Recommended | Optional |
| P3 + ISOLATED/LOCAL | Optional | Optional | Optional |

---

## Output Template

```yaml
change_assessment:
  change_id: CHG-{NNN}
  impact_level: ISOLATED|LOCAL|REGIONAL|GLOBAL
  priority: P0|P1|P2|P3
  changed_files: [list]
  affected_services: [list]
  breaking_change: true|false
  rollback_required: true|false

  impact_analysis:
    call_graph_changes: [list]
    data_flow_changes: [list]
    downstream_consumers: [list]

  required_artifacts:
    impact_analysis: mandatory|recommended|optional
    rollback_plan: mandatory|recommended|optional
    compatibility_check: mandatory|recommended|optional
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| Changed files | ≤20 per PR | SK-S2-02 |
| Impact classification | Accurate | SK-S2-01 |
| Breaking change declared | 100% if applicable | SK-S2-02 |
| Rollback plan | Present for P0/P1 | SK-S2-02 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| "Small fix" touching 30 files | P3 | Split into multiple PRs |
| Undeclared breaking change | P3 | Always mark explicitly |
| Skipping impact analysis for "simple" changes | P1 | Always classify first |
| GLOBAL impact not escalated | P1 | Stop and propose splitting |

---

## Dependencies

→ **Next stage:** stages/S7-code.md (implement the change)
→ **Reference:** specs/change-control.md (full versioning + compatibility rules)
→ **Reference:** specs/cross-cutting.md (impact analysis + rollback templates)
