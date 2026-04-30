# TOKEN_BUDGET.md — Token Budget Control

> **Skill:** SK-CORE-BUDGET | **Layer:** L0 | **Load:** Every task | **Budget:** ~1.5K tokens
> **Principles:** P2 (Simplicity — minimize waste), P4 (Goal-Driven — measurable limits)

---

## L0 Layered Loading Strategy

```
L0-A Minimal (~3.3K): Every task
  ├── CLAUDE.md (1.8K) — 7 principles
  └── PROMPTS.md Minimal (1.5K) — Hard Constraints + Decision Tree only

L0-B Execution (+2.5K): Coding/execution tasks
  ├── EXECUTION.md (2.5K) — State machine + Tools + REWORK loop

L0-C Governance (+1.5K): Reviews/audits
  └── GOVERNANCE.md Summary (1.5K) — Stage matrix + Gate chain only
```

| Task Type | Load L0-A | Load L0-B | Load L0-C | Total L0 |
|:---|:---:|:---:|:---:|:---:|
| Simple query ("what does this do?") | ✅ | — | — | **~3.3K** |
| Coding task | ✅ | ✅ | — | **~5.8K** |
| Architecture review | ✅ | — | ✅ | **~4.8K** |
| Full audit | ✅ | ✅ | ✅ | **~7.3K** |

---

## Safety Layered Loading

```
Safety-Core (~1.5K): Every coding/execution task
  ├── §1 AI Behavioral Constraints
  ├── §2 Error Handling & Self-Check
  └── §3 Constraint Violation Handling

Safety-Advanced (+2.7K): Complex scenarios (release/audit/disaster recovery)
  ├── §4 Change Control Constraints
  ├── §5 Rollback Assurance
  ├── §6 Disaster Recovery
  └── §7 Audit & Logging
```

| Scenario | Load Core | Load Advanced | Total Safety |
|:---|:---:|:---:|:---:|
| Regular coding | ✅ | — | **~1.5K** |
| PR review | ✅ | — | **~1.5K** |
| Release planning | ✅ | ✅ | **~4.2K** |
| Security audit | ✅ | ✅ | **~4.2K** |
| Disaster recovery drill | — | ✅ | **~2.7K** |

---

## Hard Limits

| Limit | Value | Action When Exceeded |
|:---|:---:|:---|
| Per interaction max | 20,000 tokens | **Halt** — require human approval to continue |
| Per task max (incl. retries) | 50,000 tokens | **Halt** — escalate to human |
| Per day max | 200,000 tokens | **Halt** — daily budget exhausted |
| L0 Core max | 7,300 tokens | If exceeded → review L0 loading strategy |
| Loaded docs max | 15,000 tokens | If exceeded → unload non-essential docs |

## Soft Limits (Warnings)

| Limit | Value | Action |
|:---|:---:|:---|
| Per interaction warn | 15,000 tokens | ⚠️ Warn user — suggest splitting task |
| Per task warn | 40,000 tokens | ⚠️ Warn user — review if all stages necessary |
| Rework count warn | 2 retries | ⚠️ Suggest human takeover before 3rd retry |
| Conversation length warn | 5 rounds | ⚠️ Suggest summarizing context |

---

## Optimization Rules

### Rule 1: L0 Loading Optimization

```
IF task_type == "query" OR task_type == "explain":
    LOAD: L0-A only
ELSE IF task_type == "code" OR task_type == "implement":
    LOAD: L0-A + L0-B
ELSE IF task_type == "review" OR task_type == "audit":
    LOAD: L0-A + L0-C
ELSE:
    LOAD: L0-A + L0-B + L0-C
```

### Rule 2: Safety Loading Optimization

```
IF impact_level == "ISOLATED" OR impact_level == "LOCAL":
    LOAD: safety-core.md only
ELSE IF priority == "P0" OR priority == "P1":
    LOAD: safety-core.md + safety-advanced.md
ELSE IF task_type == "release" OR task_type == "deploy":
    LOAD: safety-core.md + safety-advanced.md
ELSE:
    LOAD: safety-core.md
```

### Rule 3: Retry Caching

```
ON Gate FAIL:
    1. Cache all currently loaded docs
    2. Fix identified issues
    3. Re-run Quality Gate using cached docs
    4. DO NOT reload docs unless fix requires different stage
```

### Rule 4: Conversation Summarization

```
IF conversation_rounds > 3:
    1. Summarize all previous rounds into 200-token summary
    2. Replace full conversation history with summary
    3. Keep only current round's full context
```

### Rule 5: Output Conciseness

```
DEFAULT output_mode: "concise"
  - Code: Only changed lines + brief explanation
  - Docs: Structured YAML/JSON, no prose
  - Analysis: Tables + bullet points, no paragraphs

VERBOSE output_mode: Used only when explicitly requested
```

---

## Cost Estimates

### Pricing (Claude 3.5 Sonnet, CNY)

| Type | Price per 1M tokens |
|:---|:---:|
| Input | ¥21.00 |
| Output | ¥63.00 |

### Scenario Costs

| Scenario | Tokens | Input Cost | Output Cost | **Total Cost** |
|:---|:---:|:---:|:---:|:---:|
| Simple query | 5,000 | ¥0.11 | ¥0.19 | **¥0.30** |
| Bug fix (ISOLATED) | 15,000 | ¥0.32 | ¥0.57 | **¥0.89** |
| New API development | 20,000 | ¥0.42 | ¥0.76 | **¥1.18** |
| Full lifecycle (8 stages) | 120,000 | ¥2.52 | ¥4.54 | **¥7.06** |
| Architecture review | 25,000 | ¥0.53 | ¥0.95 | **¥1.48** |
| Security audit | 30,000 | ¥0.63 | ¥1.13 | **¥1.76** |

### Monthly Budget Projections

| Usage Level | Tasks/Week | Monthly Tokens | Monthly Cost (CNY) |
|:---|:---:|:---:|:---:|
| Light | 10 simple | ~200K | **~¥8** |
| Moderate | 5 full lifecycle | ~2.4M | **~¥140** |
| Heavy | 10 full + 20 simple | ~6M | **~¥350** |
| Enterprise | 50 full + 100 simple | ~30M | **~¥1,750** |

> **ROI Reference:** Mid-level engineer monthly salary ¥15K-30K. AI assistant cost < 2% of salary for 10x productivity gain.

---

## Token Monitoring

### Per-Task Log

```yaml
token_usage:
  task_id: TASK-{UUID}
  timestamp: YYYY-MM-DDTHH:mm:ssZ
  
  loaded_docs:
    - doc: core/CLAUDE.md
      tokens: 1800
    - doc: core/PROMPTS.md
      tokens: 1500
    # ... etc
  
  total_system_prompt: 5800
  user_input: 500
  ai_reasoning: 2000
  ai_output: 3000
  
  total_interaction: 11300
  cumulative_task: 11300
  
  optimization_applied:
    - l0_layered_loading: true
    - safety_core_only: true
    - conversation_summary: false
```

### Budget Alert Thresholds

| Level | Condition | Action |
|:---|:---|:---|
| 🟢 Normal | < 50% daily budget | Continue normally |
| 🟡 Warning | 50%-80% daily budget | Suggest optimization |
| 🟠 Critical | 80%-100% daily budget | Require approval for each new task |
| 🔴 Exhausted | >= 100% daily budget | **Halt** — daily budget exhausted |

---

## Dependencies

→ **Core:** core/CLAUDE.md (P2 Simplicity — minimize waste)
→ **Core:** core/PROMPTS.md (C01 ≤20 files — scope control)
→ **Core:** core/EXECUTION.md (REWORK loop — retry counting)
→ **Core:** core/ROUTER.md (loading algorithm — doc selection)
