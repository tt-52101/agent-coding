# S4: API Contract Definition

> **Skill:** SK-S4-01 (API security + idempotency)
> **Layer:** L1 | **Role:** Executor | **Trigger:** "API" / "endpoint" / "接口" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P1 Think Before Acting | Don't invent endpoints that weren't asked for |
| P3 Surgical Changes | Breaking changes must be declared, not hidden |
| P5 Security | Idempotency keys on all writes; version in URL |
| P7 Communication | OpenAPI 3.1 format mandatory — machine-readable |

---

## Atomic Process

```
1. DEFINE     → OpenAPI 3.1 format, version in URL: /api/v{major}/...
2. IDEMPOTENT → All write operations: x-idempotency-key: true
3. ERRORS     → Error codes from unified ERROR_CODE_MATRIX
4. BREAKING   → Mark Breaking vs Non-Breaking explicitly
```

---

## Output Template

```yaml
openapi: "3.1.0"
info:
  title: [API Name]
  version: [SemVer]
paths:
  /api/v1/{resource}:
    post:
      x-idempotency-key: true
      summary: [one-line]
      requestBody: [schema ref]
      responses:
        "201": [success]
        "409": [conflict]
        "400": [validation error]
components:
  schemas: [type definitions]
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| Schema validates | 100% | SK-S4-01 |
| Idempotency on writes | 100% | SK-S4-01 |
| Error codes from matrix | 100% | SK-S4-01 |
| Breaking change declared | If applicable | SK-S4-01 |
| No orphaned references | 100% | SK-S4-01 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| REST endpoint doing RPC-style operations | P2 | One endpoint per action |
| Missing error response schemas | P7 | Define all error responses |
| Version in header instead of URL path | P5 | Use /api/v{major}/... |
| Undeclared breaking change | P3 | Always mark explicitly |

---

## Dependencies

→ **Next stage:** stages/S5-data.md (data model for API backing)
→ **Reference:** specs/change-control.md §2-4 (compatibility rules for API versioning)
