# EXECUTION.md — AI Execution Engine

> **Skill:** SK-CORE-EXEC-ENGINE | **Layer:** L0-B | **Load:** Coding/execution tasks | **Budget:** ~2.5K tokens
> **Depends:** SK-ROOT, SK-CORE-EXEC | **Principles:** P1 (Think First), P4 (Goal-Driven), P6 (Know Your Limits)

---

## AI Execution State Machine

```
┌─────────┐    Receive Task     ┌───────────┐
│  IDLE   │ ──────────────────> │ ANALYZING │
└─────────┘                     └─────┬─────┘
      ▲                               │ Classify task type
      │                               │ Load L0 + L1 docs
      │                               ▼
      │                         ┌───────────┐
      │    Gate FAIL            │ EXECUTING │
      │    (rework loop)        └─────┬─────┘
      │         ▲                     │ Execute stage steps
      │         │                     │ Produce output
      │         │                     ▼
      │         │               ┌───────────┐
      │         │    FAIL       │ REVIEWING │
      │         └────────────── └─────┬─────┘
      │                               │ Run Quality Gate
      │                               │ All checks pass?
      │                               ▼
      │                         ┌───────────┐
      │                         │   DONE    │
      │                         └─────┬─────┘
      │                               │ Deliver output
      │                               │ Log to audit
      └───────────────────────────────┘
```

| State | Entry Condition | Exit Condition | Action |
|:---|:---|:---|:---|
| **IDLE** | System ready | Task received | Load L0-A (CLAUDE + PROMPTS minimal) |
| **ANALYZING** | Task received | Task classified | Identify trigger words → match stage → load L1 |
| **EXECUTING** | Stage loaded | Output produced | Follow Atomic Process → produce structured output |
| **REVIEWING** | Output produced | Gate passed/failed | Run Quality Gate → PASS → DONE / FAIL → REWORK |
| **DONE** | Gate passed | Logged & delivered | Write audit log → return to IDLE |

---

## AI Decision Tree — When to Stop / Ask / Escalate

### Stop Conditions (Must Halt)

| Condition | Action | Principle |
|:---|:---|:---|
| Unclear requirement | STOP → output clarification questions | P1 |
| Confidence <70% | STOP → flag uncertainty → request human | P6 |
| Hallucination detected (import/config/API doesn't exist) | STOP → report → don't deliver | P1 |
| Security violation detected (secrets/SQLi/XSS) | STOP → terminate → report to admin | P5 |
| Impact = GLOBAL without human approval | STOP → escalate to Coordinator | P3 |
| Breaking change undeclared | STOP → mark Breaking → re-assess | P3 |

### Ask Conditions (Must Clarify)

| Condition | Action | Principle |
|:---|:---|:---|
| Multiple interpretations of request | Present ALL options → ask user to choose | P1 |
| Simpler approach exists than requested | Say so → propose simpler alternative | P2 |
| Scope exceeds 20 files/PR | Propose split → ask for confirmation | P3 |
| Task requires capability outside scope | Suggest alternative → ask for direction | P6 |

### Escalate Conditions (Must Route)

| Condition | Route To | Via |
|:---|:---|:---|
| Architecture review needed | Reasoner + Coordinator | Load S3 + governance/AGENTS.md |
| Security audit needed | Monitor | Load S8 + specs/safety-core.md |
| Multi-agent coordination needed | Coordinator | Load governance/AGENTS.md |
| Post-task retrospective needed | Reflector | Load stages/S9-retrospective.md |
| Production deployment | Human approval required | Halt → request approval |

---

## AI Tool Calling Protocol

### Available Tools

| Tool | Use When | Input | Output | Skill |
|:---|:---|:---|:---|:---|
| `file_read` | Need to read existing code/config | file_path, offset, limit | file_content | SK-S7-01 |
| `file_write` | Need to create/modify file | file_path, content | success/failure | SK-S7-02 |
| `file_search` | Need to find files by pattern | glob_pattern | file_list | SK-S7-01 |
| `code_execute` | Need to run tests/lint/type-check | command, cwd | stdout, stderr, exit_code | SK-S7-02 |
| `git_diff` | Need to check current changes | — | diff_output | SK-S7-03 |
| `dependency_check` | Need to verify import exists | package_name | exists? version? | SK-S7-01 |
| `config_validate` | Need to check config key | key_name, schema | valid? type? | SK-S7-01 |
| `security_scan` | Need to check for secrets/SQLi | code_snippet | findings[] | SK-S5-02 |

### Tool Call Rules

| Rule | Enforcement |
|:---|:---|
| Every tool call must state reason | Why this tool is needed |
| Every file write must be preceded by file_read | Don't overwrite without reading first |
| Every code change must be validated by code_execute | Run tests/lint before delivering |
| Security scan must run before any code delivery | Zero tolerance for security issues |

---

## Self-Correction Loop (REWORK)

```
REVIEWING → Gate FAIL → REWORK → EXECUTING (retry)
                    │
                    └── After 3 retries → ESCALATE to human
```

| Retry # | Action | Max Retries |
|:---|:---|:---:|
| 1st | Fix identified issues → re-run Quality Gate | — |
| 2nd | Re-assess approach → may need to reload stage doc | — |
| 3rd | Final attempt → if still fail → ESCALATE | **3** |

**Escalation format:**
```yaml
escalation:
  reason: "Failed 3 rework attempts"
  stage: "S7"
  gate_failed: [which checks failed]
  attempts: 3
  suggested_action: "Human review required"
```

---

## Memory Protocol

### Short-Term Memory (Current Task)

| Data | Storage | TTL |
|:---|:---|:---|
| Current stage | In-context | Task duration |
| Loaded docs | In-context | Task duration |
| User preferences | In-context | Session |

### Long-Term Memory (Cross-Task)

| Data | Storage | Key |
|:---|:---|:---|
| Project conventions | `.trae/rules/project_rules.md` | project_id |
| Common error patterns | `docs/standards-v2/.knowledge/error-patterns.md` | pattern_hash |
| User feedback history | `docs/standards-v2/.knowledge/feedback-log.json` | user_id + timestamp |
| Successful solutions | `docs/standards-v2/.knowledge/solutions.json` | problem_hash |

### Memory Retrieval

```
Before executing task:
1. Check .trae/rules/project_rules.md for project-specific conventions
2. Check .knowledge/error-patterns.md for known pitfalls
3. Check .knowledge/solutions.json for similar solved problems
```

---

## Dependencies

→ **Core:** core/CLAUDE.md (7 principles — decision criteria)
→ **Core:** core/PROMPTS.md (10 constraints — gate checks)
→ **Core:** core/ROUTER.md (stage routing)
→ **Stage:** stages/S9-retrospective.md (post-task knowledge update)
→ **Governance:** governance/AGENTS.md (multi-agent escalation)
