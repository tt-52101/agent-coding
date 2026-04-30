# S5: Data Modeling

> **Skill:** SK-S5-01 (minimal schema) + SK-S5-02 (data security)
> **Layer:** L1 | **Role:** Executor | **Trigger:** "database" / "DDL" / "数据" | **Budget:** ~2K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P2 Simplicity First | Don't over-normalize if simple works; no "just in case" indexes |
| P5 Security | Parameterized queries 100%; no SELECT *; UTC timestamps |
| P4 Goal-Driven | CAP tradeoff must be explicit, not implicit |

---

## Atomic Process

```
1. CAP       → Declare CP (strong) or AP (eventual) tradeoff
2. PK        → UUID v4 or Snowflake ID (no auto-increment in distributed)
3. TIMESTAMP → UTC ISO8601, created_at + updated_at mandatory
4. SOFT_DEL  → deleted_at IS NOT NULL pattern
5. INDEX     → Composite ≤5 columns, only for actual query patterns
```

---

## Output Template

```sql
CREATE TABLE {table_name} (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  -- business columns
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deleted_at  TIMESTAMPTZ          -- soft delete
);

-- Indexes (only for actual query patterns)
CREATE INDEX idx_{table}_{columns} ON {table_name} ({columns});
```

### Consistency Declaration

```yaml
consistency:
  cap_tradeoff: CP|AP
  replication: synchronous|asynchronous
  saga_pattern: choreography|orchestration|none
  online_ddl: gh-ost|pt-online-schema-change|native
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| No SELECT * | 100% | SK-S5-02 |
| All WHERE clauses indexed | 100% | SK-S5-01 |
| CAP tradeoff declared | 100% | SK-S5-01 |
| Soft delete on user-facing tables | 100% | SK-S5-01 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Indexing every column "for performance" | P2 | Only index actual query patterns |
| Auto-increment ID in distributed systems | P5 | Use UUID/Snowflake |
| Storing local timestamps instead of UTC | P5 | Always UTC ISO8601 |
| Implicit CAP tradeoff | P4 | Must declare explicitly |

---

## Dependencies

→ **Next stage:** stages/S6-tdd.md (write tests for data layer)
→ **Reference:** specs/change-control.md §5 (DDL migration versioning)
