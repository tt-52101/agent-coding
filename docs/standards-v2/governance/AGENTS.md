# AGENTS.md — Agent Collaboration Spec

> **Skill:** SK-GOV-AGENTS | **Layer:** L3 Governance | **Load:** Multi-agent orchestration, architecture reviews only
> **Principles:** P7 (Communication — structured protocol), P6 (Know Your Limits — role boundaries)

---

## 7 Agent Roles

| Role | Chinese | Responsibility | Primary Skills | Trigger |
|:---|:---|:---|:---|:---|
| Perceptor | 感知者 | Parse requirements, extract constraints | SK-S1-* | User input |
| MemoryKeeper | 记忆守护者 | Version management, knowledge retrieval | SK-SPEC-CC | Need history |
| Reasoner | 推理者 | Impact analysis, risk assessment | SK-S2-*, SK-S3-* | Change/release decision |
| Executor | 执行者 | Code/doc/test generation | SK-S4-*, SK-S5-*, SK-S6-*, SK-S7-* | Task execution |
| Monitor | 监控者 | Compliance check, security scan | SK-S8-* | Quality gate |
| Coordinator | 协调者 | Task orchestration, conflict resolution | SK-GOV-* | Multi-role tasks |
| Reflector | 反思者 | Retrospective, experience extraction | SK-S9-* | Post-task |

---

## Stage-Role Mapping

| Stage | Primary Role | Supporting Roles |
|:---|:---|:---|
| S1 Requirement | Perceptor | MemoryKeeper (history) |
| S2 Change | Reasoner | MemoryKeeper (version), Monitor (compliance) |
| S3 Architecture | Reasoner | Coordinator (conflict resolution) |
| S4 API | Executor | Monitor (contract check) |
| S5 Data | Executor | MemoryKeeper (migration history) |
| S6 TDD | Executor | Monitor (coverage check) |
| S7 Code | Executor | Monitor (review), Reflector (patterns) |
| S8 Audit | Monitor | Coordinator (release decision) |
| S9 Retrospective | Reflector | MemoryKeeper (knowledge update) |

---

## Communication Protocol

| Aspect | Specification |
|:---|:---|
| Format | JSON-RPC 2.0 |
| Required headers | X-Trace-ID, X-Request-ID, X-Role-From, X-Role-To, X-Priority |
| Error format | RFC 7807 |
| Timeout | 30s default, 120s for code generation |

---

## Collaboration Modes

| Mode | Use When | Pattern | Example |
|:---|:---|:---|:---|
| Sequential | Stage-gated flow | A→B→C→D | S1→S3→S4→S5 |
| Parallel | Independent tasks | A+B (concurrent) | S4+S5 (API + Data) |
| Async | Non-blocking | A→B (callback) | S7 code → S8 audit |
| Event-driven | State changes | A publishes → B subscribes | Code merged → Audit triggered |

---

## Message Format

```json
{
  "jsonrpc": "2.0",
  "id": "req-{UUID}",
  "method": "skill.execute",
  "params": {
    "skill_id": "sk-{role}-{NNN}",
    "role": "Executor",
    "input": { },
    "context": { "trace_id": "trace-{UUID}" }
  }
}
```

---

## Dependencies

→ **Core:** core/CLAUDE.md (P6 Know Your Limits — role boundaries)
→ **Governance:** governance/GOVERNANCE.md (stage matrix for role assignment)
→ **Governance:** governance/CONTRACTS.md (#14 Agent Collaboration Contract)
