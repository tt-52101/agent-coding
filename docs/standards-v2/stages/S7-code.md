# S7: Code Implementation

> **Skill:** SK-S7-01 (anti-hallucination) + SK-S7-02 (minimal code) + SK-S7-03 (scope scan) + SK-S7-04 (review)
> **Layer:** L1 | **Role:** Executor | **Trigger:** "write code" / "implement" / "写代码" | **Budget:** ~3K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P1 Think Before Acting | Anti-hallucination: verify all imports/calls/configs exist |
| P2 Simplicity First | Minimum code that solves the problem; nothing speculative |
| P3 Surgical Changes | Touch only what you must; SCOPE-SCAN after coding |
| P5 Security | Zero hardcoded secrets, parameterized queries, DI, OTel |
| P4 Goal-Driven | Tests must pass before delivery |

---

## Atomic Process

```
1. PRE-CHECK  → MINIMAL-CHECK (scope → minimal approach → compatibility)
2. CODE       → Write code following coding standards
3. POST-CHECK → SCOPE-SCAN (call graph → data flow → anti-patterns)
4. REVIEW     → 37-item AI code review (A/B/C classes)
```

---

## Coding Standards

| Rule | Enforce | Principle |
|:---|:---|:---|
| Function length | ≤50 lines | P2 |
| Cyclomatic complexity | ≤10 | P2 |
| Dependencies | DI container, no `new Singleton()` | P5 |
| Observability | OTel span on entry/exit | P5 |
| Error handling | Unified error codes, structured response | P7 |
| Logging | Structured JSON, sensitive fields masked | P5 |
| Security | Zero hardcoded secrets, parameterized queries | P5 |

---

## AI Code Review Checklist (37 Items)

### A-Class: AI-Specific (14 items) — SK-S7-01

| # | Check | Pass if |
|:---|:---|:---|
| A1 | No hallucinated imports | Every import resolves |
| A2 | No hallucinated config keys | Every key in schema |
| A3 | No hallucinated function calls | Every call exists |
| A4 | No hallucinated error codes | Every code in matrix |
| A5 | No invented algorithms | Logic is correct |
| A6 | No hardcoded secrets | Gitleaks passes |
| A7 | No SQL injection | 100% parameterized |
| A8 | No XSS | Output encoded |
| A9 | No unsafe deserialization | Whitelist enforced |
| A10 | No weak crypto | Current standards only |
| A11 | Requirements understood | Matches PRD |
| A12 | Edge cases covered | Matches TEST_SPEC |
| A13 | Follows project conventions | Matches ARCHITECTURE |
| A14 | No architecture conflicts | Matches topology |

### B-Class: Quality (18 items) — SK-S7-02 + SK-S7-03

| # | Check | Pass if |
|:---|:---|:---|
| B1-B5 | Compile/Lint/Type/Null/Leak | Zero errors |
| B6-B10 | Fn length/Cyclomatic/DI/OTel/CleanCode | All compliant |
| B11-B14 | API/Idempotency/ErrorCodes/DDL | All match contracts |
| B15-B18 | File count/No unnecessary refactor/Anti-patterns/Impact level | All within limits |

### C-Class: Business (5 items) — SK-S7-04

| # | Check | Pass if |
|:---|:---|:---|
| C1 | PRD acceptance criteria met | 100% |
| C2 | Negative constraints obeyed | Zero violations |
| C3 | Compatibility verified | No undeclared Breaking |
| C4 | Rollback plan ready | P0/P1 must have |
| C5 | Grayscale strategy defined | P0/P1 must have |

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| Lint warnings | 0 | SK-S7-02 |
| Type errors | 0 | SK-S7-02 |
| Tests pass | 100% | SK-S7-02 |
| Review checklist | All A/B/C pass | SK-S7-04 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Adding "flexibility" that wasn't requested | P2 | Remove, deliver only what was asked |
| Refactoring adjacent code "while you're here" | P3 | Only touch what's needed |
| Over-engineering error handling for impossible scenarios | P2 | Handle only documented error types |
| God Class / circular deps / magic numbers | P2 | Refactor within scope |

---

## Dependencies

→ **Next stage:** stages/S8-audit.md (delivery audit)
→ **Reference:** specs/safety-core.md (AI behavioral constraints)
→ **Reference:** specs/cross-cutting.md (impact analysis template)
