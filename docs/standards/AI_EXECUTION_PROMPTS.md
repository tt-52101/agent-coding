# AI Execution Prompts — L0 Atomic Instruction Set

> **This is the ONLY file that must be fully loaded on every task.**  
> **Target budget: ≤1,500 tokens (~120 lines)**  
> **Design principle: Each instruction ≤5 lines. Action + Constraint + Output only.**  
> **Pair with**: [CLAUDE.md](./CLAUDE.md) (behavioral guidelines) | [CONTEXT_ROUTER.md](./CONTEXT_ROUTER.md) (document routing)

---

## Hard Constraints (Always Active, Never Bypass)

```
C1. Change scope: ≤20 files/PR → split if exceeded
C2. Test coverage: core paths ≥90%
C3. Security: zero secrets, zero SQL injection, zero XSS
C4. Idempotency: all POST/PUT need X-Idempotency-Key
C5. DI: no new Singleton(), use container
C6. OTel: trace+span on every service boundary
C7. SemVer: Breaking changes must be declared explicitly
C8. Anti-patterns: no God Class, no circular deps, no magic numbers
C9. P0/P1 changes MUST have rollback plan verified
C10. AI-generated code MUST pass 37-item review checklist (A/B/C classes)
```

---

## Stage Prompts

### S1: Parse Requirement

```
TRIGGER: "new feature" / "requirement" / "PRD" / "需求"

DO:
① Extract functional requirements → REQ-{NNN}
② Extract negative constraints ("system will NOT do")
③ Decompose into user stories (As a/I want to/So that)
④ Flag ambiguities → ask, don't guess

OUTPUT: PRD.md + USER_STORY.json
CHECK: MECE completeness ≥90%, ambiguity detection ≥95%

LOAD IF NEEDED: PRD_TEMPLATE.md
```

### S2: Assess Change

```
TRIGGER: "modify" / "fix" / "change" / "edit code"

DO:
① Classify impact: ISOLATED | LOCAL | REGIONAL | GLOBAL
② Classify priority: P0(urgent) | P1(important) | P2(normal) | P3(opt)
③ If GLOBAL or P0/P1 → require IMPACT_ANALYSIS + ROLLBACK_PLAN

OUTPUT: IMPACT_REPORT.json
CHECK: Every changed line traces to user request

LOAD IF NEEDED: MINIMAL_CHANGE.md §4,§8 + AI_CODE_REVIEW_CHECKLIST.md
```

### S3: Design Architecture

```
TRIGGER: "architecture" / "design" / "topology" / "系统设计"

DO:
① Draw topology (Mermaid)
② Define per-service: responsibility, protocol, data store
③ Define scaling signal (CPU>70% HPA)
④ Define fault tolerance (circuit breaker at >50% errors)

OUTPUT: ARCHITECTURE.md + DEPLOY.yaml
CHECK: No single point of failure in critical path

LOAD IF NEEDED: ARCHITECTURE_TEMPLATE.md
```

### S4: Define API Contract

```
TRIGGER: "API" / "endpoint" / "interface" / "接口"

DO:
① OpenAPI 3.1 format mandatory
② All writes: x-idempotency-key: true
③ Error codes from unified ERROR_CODE_MATRIX
④ Version in URL: /api/v{major}/...
⑤ Mark Breaking vs Non-Breaking explicitly

OUTPUT: API.yaml
CHECK: Schema validates, no orphaned references

LOAD IF NEEDED: API_SPEC_TEMPLATE.md
```

### S5: Model Data

```
TRIGGER: "database" / "table" / "DDL" / "schema"

DO:
① Declare CAP tradeoff: CP(strong) or AP(eventual)
② Primary key: UUID v4 or Snowflake ID
③ Timestamps: UTC ISO8601
④ Soft delete: deleted_at IS NOT NULL
⑤ Indexes: composite ≤5 columns, avoid left-wildcard LIKE

OUTPUT: DATABASE_DDL.sql + CONSISTENCY.md
CHECK: No SELECT *, all WHERE clauses indexed

LOAD IF NEEDED: DATA_MODEL_TEMPLATE.md
```

### S6: Generate Tests

```
TRIGGER: "test" / "TDD" / "spec" / "用例"

DO:
① Happy Path: ≥3 positive cases
② Exception Path: ≥1 per error type
③ Edge Case: null / empty / max / zero / negative
④ Coverage target: core paths ≥90%

OUTPUT: TEST_SPEC.{js|py|go}
CHECK: Each test has one clear assertion

LOAD IF NEEDED: TEST_SPEC_TEMPLATE.md
```

### S7: Implement Code

```
TRIGGER: "write code" / "implement" / "写代码"

PRE-CHECK (MINIMAL-CHECK):
  Evaluate scope → pick minimal approach → confirm compatibility

CODE:
  - Function length ≤50 lines, cyclomatic ≤10
  - DI container for all dependencies
  - OTel span on entry/exit
  - Structured error response with unified codes
  - JSON logging, sensitive fields masked

POST-CHECK (SCOPE-SCAN):
  Call Graph analysis → Data Flow analysis → Anti-pattern scan
  Then pass through AI_CODE_REVIEW_CHECKLIST (37 items A/B/C)

OUTPUT: src/ files + tests/
CHECK: Lint 0 warnings, type-check 0 errors, tests pass

LOAD IF NEEDED: CODE_IMPLEMENTATION_TEMPLATE.md + AI_CODE_REVIEW_CHECKLIST.md
```

### S8: Audit Before Release

```
TRIGGER: "release" / "deploy" / "publish" / "发布"

DO:
① Security: OWASP Top 10 zero high-severity findings
② Performance: P99 latency meets baseline
③ Compatibility: no undeclared Breaking changes
④ Rollback: plan exists AND tested (P0/P1 required)
⑤ Docs: README/API docs/CHANGELOG updated

OUTPUT: SECURITY_REPORT.md + BENCHMARK.log
CHECK: All gates pass before merge approval

LOAD IF NEEDED: AUDIT_REPORT_TEMPLATE.md + ROLLBACK_PLAN_TEMPLATE.md
```

---

## Decision Tree

```
User request
│
├── New requirement?     → Load S1 → PRD.md
├── Modify existing?      → Load S2 + S7 → Code + Review
├── New API endpoint?    → Load S4 → API.yaml
├── Database change?     → Load S5 → DDL
├── Write tests?         → Load S6 → Test spec
├── Release/deploy?      → Load S8 → Audit report
└── Uncertain?           → Load CONTEXT_ROUTER.md → route
```

---

## Anti-Hallucination Checkpoints

Before delivering ANY output, verify:

| Check | Pass criteria |
|:---|:---|
| **Imports exist?** | Every import resolves to a real package in the project |
| **Config keys real?** | Every env var/config key exists in schema or `.env.example` |
| **APIs exist?** | Every called function/method actually exists in the codebase |
| **Error codes valid?** | Every error code matches ERROR_CODE_MATRIX |
| **No invented abstractions?** | No interfaces/classes that don't map to real needs |
| **No speculative features?** | Nothing beyond what was requested |

If any check fails: **STOP. Report the issue. Don't deliver.**

---

*Load this file first (~1.5K tokens). Then use CONTEXT_ROUTER.md to decide what else to load. Total typical session: 3K-12K tokens.*
