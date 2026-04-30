# Change Control Spec

> **Skill:** SK-SPEC-CC | **Layer:** L2 Reference | **Load:** When versioning/compatibility/minimal-change decisions needed
> **Merged from:** VERSION_ITERATION.md + VERSION_COMPATIBILITY.md + MINIMAL_CHANGE.md (core rules only)
> **Principles:** P3 (Surgical), P4 (Goal-Driven), P7 (Communication)

---

## §1 Version Numbering (SemVer)

```
MAJOR.MINOR.PATCH
  │     │     └── Bug fixes, no API change
  │     └──────── New features, backward compatible
  └────────────── Breaking changes
```

| Bump | When | Declaration |
|:---|:---|:---|
| PATCH | Bug fix, no API change | Non-Breaking |
| MINOR | New endpoint, new response field | Non-Breaking |
| MAJOR | Remove endpoint, remove/change field, add required request field | **Breaking** |

---

## §2 Change Priority

| Level | Definition | Examples | Required Artifacts |
|:---|:---|:---|:---|
| P0 | Urgent: production down / data loss | Outage fix, security patch | Impact Analysis + Rollback Plan |
| P1 | Important: core feature broken | Payment failure, auth bypass | Impact Analysis + Rollback Plan |
| P2 | Normal: new feature / enhancement | Add export, improve UX | Changelog entry |
| P3 | Optimization: refactor / perf | Code cleanup, cache tuning | Changelog entry |

---

## §3 Compatibility Rules

| Change Type | Version Impact | Declaration |
|:---|:---|:---|
| Add endpoint | MINOR | Non-Breaking |
| Add field to response | MINOR | Non-Breaking |
| Remove endpoint | MAJOR | **Breaking** |
| Remove field from response | MAJOR | **Breaking** |
| Change field type | MAJOR | **Breaking** |
| Add required field to request | MAJOR | **Breaking** |

---

## §4 Minimal Change Rules

| Rule | Enforce |
|:---|:---|
| ≤20 files per PR | Split if exceeded |
| Impact levels | ISOLATED → LOCAL → REGIONAL → GLOBAL |
| Every changed line traces to user request | Zero speculative changes |
| 9 anti-patterns banned | God Class, circular deps, magic numbers, speculative code, unnecessary refactor, over-abstracted factory, premature optimization, copy-paste duplication, test-less code |

---

## §5 DDL Migration Versioning

| Rule | Enforce |
|:---|:---|
| Every DDL change is a numbered migration | V{NNN}__description.sql |
| Forward-only migrations | No editing existing migrations |
| Rollback via reverse migration | V{NNN}__description_rollback.sql |
| Online DDL for zero-downtime | gh-ost / pt-online-schema-change |

---

## Dependencies

→ **Used by:** stages/S2-change.md (impact classification)
→ **Used by:** stages/S4-api.md (API versioning)
→ **Used by:** stages/S5-data.md (DDL migration)
→ **Rollback SLA:** see specs/safety-advanced.md §5.3 (detailed rollback SLA by priority)
→ **Grayscale/Dependency/DocSync:** see specs/safety-advanced.md §4 (change control constraints)
→ **Templates:** specs/cross-cutting.md (impact analysis + rollback plan templates)
