# S1: Requirement Parsing

> **Skill:** SK-S1-01 (ambiguity) + SK-S1-02 (criteria) + SK-S1-03 (structured output)
> **Layer:** L1 | **Role:** Perceptor | **Trigger:** "new feature" / "requirement" / "需求" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P1 Think Before Acting | Don't assume intent → ask if ambiguous; flag all ambiguities |
| P2 Simplicity First | No gold-plating → only what was asked |
| P4 Goal-Driven | Every REQ must have verifiable acceptance criteria |
| P7 Communication | Structured YAML output, not prose |

---

## Atomic Process

```
1. EXTRACT  → Functional requirements → assign REQ-{NNN} IDs
2. CONSTRAIN→ Negative constraints → "system will NOT do X"
3. DECOMPOSE→ User stories → As a [role] / I want [action] / So that [value]
4. FLAG     → Ambiguities → output clarification questions, don't guess
```

---

## Output Template

```yaml
requirement:
  id: REQ-{NNN}
  version: v0.1.0
  priority: P0|P1|P2|P3
  title: [one-line summary]

  functional_requirements:
    - id: FR-001
      description: [what system does]
      acceptance_criteria: [verifiable condition]

  negative_constraints:
    - id: NC-001
      description: [what system will NOT do]
      rationale: [why]

  user_stories:
    - as_a: [role]
      i_want: [action]
      so_that: [value]
      acceptance: [criteria]

  ambiguities:
    - question: [what's unclear]
      options: [possible interpretations]
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| MECE completeness | ≥90% | SK-S1-01 |
| Ambiguity detection | ≥95% | SK-S1-01 |
| Negative constraints | ≥1 per requirement | SK-S1-02 |
| User story format | 100% compliant | SK-S1-03 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Assuming user meant X without asking | P1 | Ask, don't guess |
| Skipping negative constraints | P4 | Mandatory ≥1 per REQ |
| Vague acceptance criteria | P4 | Must be verifiable |
| One giant requirement | P2 | Split into atomic REQs |

---

## Dependencies

→ **Next stage:** stages/S2-change.md (if modifying) or stages/S3-architecture.md (if new)
→ **Reference:** specs/change-control.md §1-3 (version numbering for requirements)
