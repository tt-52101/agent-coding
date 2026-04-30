# PROMPTS.md — Atomic Execution Layer

> **Skill:** SK-CORE-EXEC | **Layer:** L0 | **Load:** Every task | **Budget:** ~1.5K tokens
> **Depends:** SK-ROOT (CLAUDE.md) | **Principles:** P1-P7 (all active)

---

## Hard Constraints (Always Active)

```
C01  ≤20 files/PR              C06  OTel trace+span on service boundary
C02  Core test coverage ≥90%   C07  Breaking changes must declare explicitly
C03  Zero secrets/SQLi         C08  No God Class / circular deps / magic numbers
C04  POST/PUT idempotent       C09  P0/P1 → rollback plan required
C05  DI container only         C10  AI code → 37-item review (A/B/C)
```

| Constraint | Principle | Skill |
|:---|:---|:---|
| C01 ≤20 files/PR | P3 Surgical | SK-S2-02 |
| C02 Coverage ≥90% | P4 Goal-Driven | SK-S6-01 |
| C03 Zero secrets/SQLi | P5 Security | SK-S5-02 |
| C04 Idempotent | P5 Security | SK-S4-01 |
| C05 DI only | P5 Security | SK-S7-02 |
| C06 OTel | P5 Security | SK-S7-02 |
| C07 Breaking declared | P3 Surgical | SK-S2-02 |
| C08 No anti-patterns | P2 Simplicity | SK-S7-03 |
| C09 Rollback plan | P4 Goal-Driven | SK-S8-01 |
| C10 37-item review | P1 Think First | SK-S7-01 |

---

## 8-Stage Atomic Prompts

### S1: Parse Requirement
```
TRIGGER: "new feature" / "requirement" / "需求"
SKILL:   SK-S1-01 (ambiguity) + SK-S1-02 (criteria) + SK-S1-03 (structured output)
DO:      Extract REQs → negative constraints → user stories → flag ambiguities
OUTPUT:  PRD.md + USER_STORY.json
CHECK:   MECE ≥90%, ambiguity ≥95%
→ stages/S1-requirement.md
```

### S2: Assess Change
```
TRIGGER: "modify" / "fix" / "change" / "修改"
SKILL:   SK-S2-01 (impact classify) + SK-S2-02 (scope control)
DO:      Classify ISOLATED|LOCAL|REGIONAL|GLOBAL → P0-P3 → rollback if P0/P1
OUTPUT:  IMPACT_REPORT.json
CHECK:   Every changed line traces to user request
→ stages/S2-change.md
```

### S3: Design Architecture
```
TRIGGER: "architecture" / "design" / "架构"
SKILL:   SK-S3-01 (minimal architecture)
DO:      Topology(Mermaid) → per-service specs → scaling signal → fault tolerance
OUTPUT:  ARCHITECTURE.md + DEPLOY.yaml
CHECK:   No single point of failure in critical path
→ stages/S3-architecture.md
```

### S4: Define API
```
TRIGGER: "API" / "endpoint" / "接口"
SKILL:   SK-S4-01 (API security + idempotency)
DO:      OpenAPI 3.1 → idempotency headers → error matrix → version in URL
OUTPUT:  API.yaml
CHECK:   Schema validates, no orphaned refs
→ stages/S4-api.md
```

### S5: Model Data
```
TRIGGER: "database" / "DDL" / "数据"
SKILL:   SK-S5-01 (minimal schema) + SK-S5-02 (data security)
DO:      CAP tradeoff → PK(UUID/Snowflake) → UTC timestamps → soft delete → indexes
OUTPUT:  DATABASE_DDL.sql + CONSISTENCY.md
CHECK:   No SELECT *, all WHERE indexed
→ stages/S5-data.md
```

### S6: Generate Tests
```
TRIGGER: "test" / "TDD" / "用例"
SKILL:   SK-S6-01 (TDD cycle)
DO:      Happy(≥3) + Exception(≥1/type) + Edge(null/empty/max/zero/neg) → ≥90%
OUTPUT:  TEST_SPEC.{js|py|go}
CHECK:   One clear assertion per test
→ stages/S6-tdd.md
```

### S7: Implement Code
```
TRIGGER: "write code" / "implement" / "写代码"
SKILL:   SK-S7-01 (anti-hallucination) + SK-S7-02 (minimal code) + SK-S7-03 (scope scan) + SK-S7-04 (review)
PRE:     MINIMAL-CHECK (scope → minimal approach → compatibility)
CODE:    fn≤50 lines, cyclomatic≤10, DI, OTel, structured errors, JSON logs
POST:    SCOPE-SCAN (call graph → data flow → anti-patterns) → 37-item review
OUTPUT:  src/ + tests/
CHECK:   Lint 0, type-check 0, tests pass
→ stages/S7-code.md
```

### S8: Audit Release
```
TRIGGER: "release" / "deploy" / "发布"
SKILL:   SK-S8-01 (gate verification) + SK-S8-02 (OWASP audit)
DO:      OWASP zero high → P99 baseline → no undeclared Breaking → rollback tested → docs updated
OUTPUT:  SECURITY_REPORT.md + BENCHMARK.log
CHECK:   All gates pass before merge
→ stages/S8-audit.md
```

---

## Decision Tree

```
New requirement? → S1    Modify code? → S2+S7    New API? → S4
Database change? → S5    Write tests? → S6       Release? → S8
Uncertain? → ROUTER.md
```

---

## Anti-Hallucination Checkpoints

| Check | Pass if | Principle |
|:---|:---|:---|
| Imports exist? | Every import resolves to real package | P1 |
| Config keys real? | Every key in schema or .env.example | P1 |
| APIs exist? | Every called function exists in codebase | P1 |
| Error codes valid? | Every code matches ERROR_CODE_MATRIX | P1 |
| No invented abstractions? | No interfaces without real need | P2 |
| No speculative features? | Nothing beyond what was requested | P2 |

**Any fail → STOP. Report. Don't deliver.**
