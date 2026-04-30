# S9: Retrospective & Knowledge Update

> **Skill:** SK-S9-01 (retrospective) + SK-S9-02 (knowledge extraction) + SK-S9-03 (continuous improvement)
> **Layer:** L1 | **Role:** Reflector | **Trigger:** Post-task / "review" / "复盘" / "retrospective" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P4 Goal-Driven | Measure what was planned vs what was delivered |
| P1 Think Before Acting | Analyze root causes, not symptoms |
| P7 Communication | Structured output: metrics + findings + actions |
| P6 Know Your Limits | Acknowledge what AI couldn't handle well |

---

## PDCA Closure — Act Phase

```
Plan (S1-S3) → Do (S4-S7) → Check (S8) → Act (S9)
                                    │
                                    └── Feedback loop → Update Plan
```

---

## Atomic Process

```
1. METRICS    → Collect quantitative data from S1-S8
2. ANALYZE    → Root cause analysis for deviations
3. EXTRACT    → Extract reusable knowledge (patterns, solutions, pitfalls)
4. UPDATE     → Update knowledge base + project rules
5. IMPROVE    → Propose process improvements for next iteration
```

---

## §1 Metrics Collection

### Delivery Metrics

| Metric | Source | Target | Actual | Delta |
|:---|:---|:---:|:---:|:---:|
| Requirements clarity | S1 | MECE ≥90% | [value] | [±] |
| Impact accuracy | S2 | Correct classification | [value] | [±] |
| Architecture SPOF | S3 | Zero in critical path | [value] | [±] |
| API schema validity | S4 | 100% valid | [value] | [±] |
| DDL consistency | S5 | CAP declared | [value] | [±] |
| Test coverage | S6 | ≥90% core paths | [value] | [±] |
| Review pass rate | S7 | All A/B/C pass | [value] | [±] |
| Security findings | S8 | Zero high-severity | [value] | [±] |
| Rollback SLA | S8 | P0≤5min / P1≤15min | [value] | [±] |

### Efficiency Metrics

| Metric | Calculation | Target |
|:---|:---|:---:|
| Rework rate | (Failed gates / Total gates) × 100% | ≤10% |
| Escalation rate | (Escalated tasks / Total tasks) × 100% | ≤5% |
| Token efficiency | (Actual tokens / Estimated tokens) × 100% | 80%-120% |
| Time to delivery | From S1 start to S8 approval | Per priority SLA |

---

## §2 Root Cause Analysis

### 5-Why Template

```
Problem: [What went wrong]
Why 1: [Immediate cause]
Why 2: [Underlying cause]
Why 3: [Systemic cause]
Why 4: [Process cause]
Why 5: [Root cause]

Fix: [Action to address root cause]
Prevention: [How to prevent recurrence]
```

### Common Deviation Patterns

| Pattern | Symptom | Root Cause | Fix |
|:---|:---|:---|:---|
| Requirements drift | Delivered ≠ Requested | S1 ambiguity not flagged | Strengthen SK-S1-01 |
| Scope creep | >20 files/PR | S2 impact underestimated | Enforce S2 artifact matrix |
| Coverage gap | <90% coverage | S6 edge cases missed | Add mandatory edge case review |
| Security leak | Secrets in code | S7 A6 skipped | Make security scan mandatory |
| Rollback failure | >SLA time | S5.1 plan not tested | Block release without tested plan |

---

## §3 Knowledge Extraction

### Error Pattern Template

```yaml
error_pattern:
  id: EP-{NNN}
  timestamp: YYYY-MM-DDTHH:mm:ssZ
  category: hallucination|scope_creep|security|compatibility|performance
  symptom: [what went wrong]
  root_cause: [why it happened]
  context: [stage, skill, task type]
  solution: [how it was fixed]
  prevention: [how to avoid next time]
  related_skills: [SK-IDs]
```

### Solution Template

```yaml
solution:
  id: SOL-{NNN}
  problem_hash: [hash of problem description]
  problem_type: [category]
  solution: [what worked]
  verification: [how success was measured]
  applicable_to: [task types, tech stacks]
```

### Knowledge Update Flow

```
S9 Retrospective
    │
    ├── Error patterns → .knowledge/error-patterns.md
    ├── Solutions → .knowledge/solutions.json
    ├── User feedback → .knowledge/feedback-log.json
    └── Project conventions → .trae/rules/project_rules.md
```

---

## §4 Continuous Improvement

### Improvement Proposal Template

```yaml
improvement:
  id: IMP-{NNN}
  based_on: S9-{NNN}
  target: [which doc/stage/skill to improve]
  current_state: [what's wrong now]
  proposed_change: [what to change]
  expected_benefit: [quantified if possible]
  risk: [what could go wrong]
  verification: [how to measure success]
```

### Improvement Categories

| Category | Scope | Example |
|:---|:---|:---|
| Process | Stage flow | "Add S2.5 design review for REGIONAL+ changes" |
| Skill | Skill definition | "Expand SK-S7-01 to check env vars" |
| Constraint | Hard constraint | "Lower C01 from 20 to 15 files/PR" |
| Template | Output template | "Add performance budget to ARCHITECTURE.md" |
| Tool | Tool calling | "Add `perf_benchmark` tool to tool list" |

---

## §5 Knowledge Base Structure

```
.knowledge/
├── error-patterns.md       # Categorized error patterns with prevention
├── solutions.json          # Problem → Solution mapping
├── feedback-log.json       # User feedback per task
└── project-rules.md        # Project-specific conventions (auto-updated)
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| All S1-S8 metrics collected | 100% | SK-S9-01 |
| Root cause identified for deviations | 100% of failures | SK-S9-01 |
| Knowledge extracted for reusable patterns | ≥1 per retrospective | SK-S9-02 |
| Improvement proposal created | ≥1 per retrospective | SK-S9-03 |
| Knowledge base updated | Within 24h of retrospective | SK-S9-02 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Blaming user for unclear requirements | P1 | Analyze why ambiguity wasn't detected in S1 |
| Skipping retrospective for "simple" tasks | P4 | Every task produces learnings |
| Vague improvement proposals | P7 | Must be quantified and verifiable |
| Not updating knowledge base | P4 | Knowledge decays if not maintained |

---

## Dependencies

→ **Upstream:** stages/S8-audit.md (audit results feed into S9 metrics)
→ **Core:** core/EXECUTION.md (memory protocol for knowledge storage)
→ **Governance:** governance/GOVERNANCE.md (PDCA loop closure)
→ **Output:** .knowledge/* (error patterns, solutions, feedback)
