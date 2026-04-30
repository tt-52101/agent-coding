# AIGC-SDLC Standards v2 — Skill Tree Index

> **Design principles:** Skill Tree · Structured · Atomic · 7 Behavioral Principles
> **Architecture goals:** AI-Driven · Industrial-Grade · Closed-Loop Governance · Deliverable
> **Token optimization:** 77K total → 3.3K~15K per task (80%~96% saved) with layered L0 + safety-core

---

## Directory Structure

```
standards-v2/
├── README.md                    ← You are here
│
├── core/                        ← L0: Layered loading (3.3K~7.3K tokens)
│   ├── CLAUDE.md                # SK-ROOT: 7 behavioral principles (root skill tree) ~1.8K
│   ├── PROMPTS.md               # SK-CORE-EXEC: 8-stage atomic prompts + 10 constraints ~1.5K
│   ├── ROUTER.md                # SK-CORE-ROUTE: Context routing table + L0 loading strategy ~1K
│   ├── EXECUTION.md             # SK-CORE-EXEC-ENGINE: AI state machine + tools + REWORK ~2.5K [L0-B]
│   └── TOKEN_BUDGET.md          # SK-CORE-BUDGET: Hard/soft limits + cost estimates + optimization ~1.5K [L0-C]
│
├── stages/                      ← L1: Per-stage (loaded on demand, ~2K each)
│   ├── S1-requirement.md        # SK-S1-*: Requirement parsing (Perceptor)
│   ├── S2-change.md             # SK-S2-*: Change assessment (Reasoner)
│   ├── S3-architecture.md       # SK-S3-*: Architecture design (Reasoner)
│   ├── S4-api.md                # SK-S4-*: API contract definition (Executor)
│   ├── S5-data.md               # SK-S5-*: Data modeling (Executor)
│   ├── S6-tdd.md                # SK-S6-*: Test-driven development (Executor)
│   ├── S7-code.md               # SK-S7-*: Code implementation + 37-item review (Executor)
│   ├── S8-audit.md              # SK-S8-*: Delivery audit (Monitor)
│   └── S9-retrospective.md      # SK-S9-*: Retrospective + knowledge update (Reflector)
│
├── specs/                       ← L2: Reference (loaded for complex scenarios)
│   ├── change-control.md        # SK-SPEC-CC: Versioning + compatibility + minimal change ~0.8K
│   ├── safety-core.md           # SK-SPEC-SF-CORE: AI constraints + error handling ~1.5K [always for coding]
│   ├── safety-advanced.md       # SK-SPEC-SF-ADV: Change control + rollback + disaster recovery ~2.7K [complex only]
│   ├── cross-cutting.md         # SK-SPEC-CX: Changelog + impact analysis + rollback templates ~0.9K
│   ├── infra.md                 # SK-SPEC-INFRA: Environment + containerization + K8s + config ~2.5K
│   ├── deployment.md            # SK-SPEC-DEPLOY: Blue-green/canary/rolling + checklist + tracing ~2.8K
│   └── metrics.md               # SK-SPEC-METRICS: DORA + AI performance + dashboards + SLA ~1.8K
│
└── governance/                  ← L3: Governance (loaded for reviews/audits)
    ├── GOVERNANCE.md             # SK-GOV-MATRIX: SDLC stage matrix + PDCA loop + quality gates
    ├── CONTRACTS.md              # SK-GOV-CONTRACT: 17 contract categories + verification matrix
    └── AGENTS.md                 # SK-GOV-AGENTS: 7 agent roles + stage-role mapping + protocol
```

---

## 4大架构目标验证

### 1. AI驱动 (AI-Driven)

| 能力 | 文档 | 机制 |
|:---|:---|:---|
| AI自主决策 | [EXECUTION.md](core/EXECUTION.md) | 状态机(IDLE→ANALYZING→EXECUTING→REVIEWING→DONE) + Stop/Ask/Escalate决策树 |
| AI工具调用 | [EXECUTION.md](core/EXECUTION.md) §3 | 8个标准工具(file_read/write/search/execute/diff/check/validate/scan) |
| AI自我修正 | [EXECUTION.md](core/EXECUTION.md) §4 | REWORK循环：最多3次重试→自动升级 |
| AI记忆机制 | [EXECUTION.md](core/EXECUTION.md) §5 | 短期记忆(In-context) + 长期记忆(.knowledge/) |
| 反幻觉检查 | [PROMPTS.md](core/PROMPTS.md) §Anti-Hallucination | 6个检查点：imports/config/APIs/codes/abstractions/features |

### 2. 工业级生产实施 (Industrial-Grade)

| 能力 | 文档 | 机制 |
|:---|:---|:---|
| 环境隔离 | [infra.md](specs/infra.md) §1 | 5级环境(Local→Dev→Test→Staging→Prod) + 数据隔离规则 |
| 容器化标准 | [infra.md](specs/infra.md) §2 | Dockerfile 6项标准 + K8s 5项标准 |
| 配置管理 | [infra.md](specs/infra.md) §3 | 4层配置优先级 + Secret轮换 + 启动验证 |
| 容量规划 | [infra.md](specs/infra.md) §4 | 节点数公式 + 4维扩缩容信号 |
| 部署策略 | [deployment.md](specs/deployment.md) §1-3 | 4种策略(蓝绿/金丝雀/滚动/重建) + 决策树 |
| 上线Checklist | [deployment.md](specs/deployment.md) §4 | 基础设施7项 + 应用7项 + 沟通4项 |
| 全链路追踪 | [deployment.md](specs/deployment.md) §5 | Trace→Span结构 + 5个必需标签 |

### 3. 系统链路闭环治理 (Closed-Loop Governance)

```
┌─────────────────────────────────────────────────────────────────────┐
│                         PDCA 闭环                                   │
│                                                                     │
│   Plan (S1-S3) ──→ Do (S4-S7) ──→ Check (S8) ──→ Act (S9)        │
│        ▲                                              │             │
│        └──────────────────────────────────────────────┘             │
│                      Feedback loop                                  │
│                                                                     │
│   S1 PRD ──→ S2 Impact ──→ S3 Architecture ──→ S4 API ──→ S5 DDL  │
│     │           │              │                │          │        │
│     ▼           ▼              ▼                ▼          ▼        │
│   Gate 1      Gate 2         Gate 3          Gate 4    Gate 5      │
│                                                                     │
│   S6 TDD ──→ S7 Code ──→ S8 Audit ──→ S9 Retrospective            │
│     │          │           │              │                         │
│     ▼          ▼           ▼              ▼                         │
│   Gate 6     Gate 7      Gate 8        Knowledge Update             │
│                                                                     │
│   Quality Gate Chain:                                               │
│   [PASS] → Next Stage  |  [FAIL] → REWORK (max 3) → ESCALATE       │
└─────────────────────────────────────────────────────────────────────┘
```

| 闭环要素 | 文档 | 机制 |
|:---|:---|:---|
| 8阶段闸门链 | [GOVERNANCE.md](governance/GOVERNANCE.md) | Gate In → Execute → Gate Out → [PASS/FAIL] |
| PDCA循环 | [GOVERNANCE.md](governance/GOVERNANCE.md) §PDCA | Plan→Do→Check→Act→Feedback→Plan |
| 事后复盘 | [S9-retrospective.md](stages/S9-retrospective.md) | 5-Why根因分析 + 知识提取 + 改进提案 |
| 度量体系 | [metrics.md](specs/metrics.md) | DORA四象限 + AI性能6指标 + 3层Dashboard |
| 持续改进 | [metrics.md](specs/metrics.md) §4 | Measure→Analyze→Propose→Implement→Verify |
| 知识沉淀 | [S9-retrospective.md](stages/S9-retrospective.md) §3 | Error patterns + Solutions + Feedback → .knowledge/ |

### 4. 实施交付 (Deliverable)

| 能力 | 文档 | 机制 |
|:---|:---|:---|
| 端到端Trace | [deployment.md](specs/deployment.md) §5 | deploy-{version}-{timestamp} Trace + 6个Span |
| 交付物清单 | 每阶段OUTPUT | PRD + Impact Report + Architecture + API + DDL + Tests + Code + Audit + Retro |
| 验收标准 | [S1](stages/S1-requirement.md) + [S8](stages/S8-audit.md) | S1定义acceptance criteria → S8验证全部满足 |
| 自动回滚 | [deployment.md](specs/deployment.md) §6 | 4种自动触发 + 7步回滚流程 |
| SLA承诺 | [metrics.md](specs/metrics.md) §5 | P0/P1/P2/P3 四级Lead Time/Review Time/Deploy Time/Rollback Time |

---

## Skill Tree Navigation

```
┌─────────────────────────────────────────────────────────────────────┐
│                      SK-ROOT: 7 Behavioral Principles               │
│                                                                     │
│  P1 Think First ──┬── SK-S1-01 (ambiguity detection)               │
│                   ├── SK-S2-01 (impact classification)              │
│                   └── SK-S7-01 (anti-hallucination)                 │
│                                                                     │
│  P2 Simplicity ───┬── SK-S3-01 (minimal architecture)              │
│                   ├── SK-S5-01 (minimal schema)                     │
│                   └── SK-S7-02 (minimal code)                       │
│                                                                     │
│  P3 Surgical ─────┬── SK-S2-02 (scope control)                     │
│                   └── SK-S7-03 (scope scan)                         │
│                                                                     │
│  P4 Goal-Driven ──┬── SK-S1-02 (acceptance criteria)               │
│                   ├── SK-S6-01 (TDD cycle)                          │
│                   └── SK-S8-01 (gate verification)                  │
│                                                                     │
│  P5 Security ─────┬── SK-S4-01 (API security)                      │
│                   ├── SK-S5-02 (data security)                      │
│                   └── SK-S8-02 (OWASP audit)                        │
│                                                                     │
│  P6 Know Limits ──┴── SK-CORE-LIMIT (limit awareness)              │
│                                                                     │
│  P7 Communication ┬── SK-S1-03 (structured PRD)                    │
│                   └── SK-S7-04 (structured review)                  │
├─────────────────────────────────────────────────────────────────────┤
│                     L1 STAGE SKILLS (Per Task)                       │
│                                                                     │
│  S1: SK-S1-01 + SK-S1-02 + SK-S1-03  (Perceptor)                  │
│  S2: SK-S2-01 + SK-S2-02              (Reasoner)                   │
│  S3: SK-S3-01                          (Reasoner)                   │
│  S4: SK-S4-01                          (Executor)                   │
│  S5: SK-S5-01 + SK-S5-02              (Executor)                   │
│  S6: SK-S6-01                          (Executor)                   │
│  S7: SK-S7-01 + SK-S7-02 + SK-S7-03 + SK-S7-04 (Executor)        │
│  S8: SK-S8-01 + SK-S8-02              (Monitor)                    │
│  S9: SK-S9-01 + SK-S9-02 + SK-S9-03   (Reflector)                  │
├─────────────────────────────────────────────────────────────────────┤
│                     L2 SPEC SKILLS (Complex Scenarios)               │
│                                                                     │
│  SK-SPEC-CC    → change-control.md  (MemoryKeeper)                 │
│  SK-SPEC-SF-CORE → safety-core.md   (Monitor)                      │
│  SK-SPEC-SF-ADV → safety-advanced.md (Monitor)                     │
│  SK-SPEC-CX    → cross-cutting.md   (All Roles)                    │
│  SK-SPEC-INFRA → infra.md           (Executor)                     │
│  SK-SPEC-DEPLOY→ deployment.md      (Executor)                     │
│  SK-SPEC-METRICS→ metrics.md        (Monitor/Reflector)            │
├─────────────────────────────────────────────────────────────────────┤
│                     L3 GOVERNANCE SKILLS (Reviews/Audits)            │
│                                                                     │
│  SK-GOV-MATRIX    → GOVERNANCE.md  (Coordinator)                   │
│  SK-GOV-CONTRACT  → CONTRACTS.md   (Monitor)                       │
│  SK-GOV-AGENTS    → AGENTS.md      (Coordinator)                   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Quick Start

### For AI Agents (First Time)
```
① Load core/CLAUDE.md + core/PROMPTS.md + core/EXECUTION.md (~5.7K tokens)
② Identify task type from trigger words
③ Load matching stage file from stages/
④ Use core/ROUTER.md if uncertain what to load
⑤ Follow EXECUTION.md state machine: IDLE → ANALYZING → EXECUTING → REVIEWING → DONE
```

### For Humans (Reading)
```
① Start with core/CLAUDE.md (7 principles, 2 min read)
② Read your stage file (e.g., stages/S7-code.md for coding)
③ Reference specs/ only when you hit complex scenarios
④ governance/ is for architecture reviews and compliance audits
```

---

## Document Structure Convention

Every document follows this atomic structure:

```
# Title
> Skill: SK-{ID} | Layer: L{N} | Role: {Agent} | Budget: ~{N}K

## Principle Bindings          ← Which of P1-P7 apply, with specific enforcement
## Atomic Process              ← Numbered steps, each step is self-contained
## Output Template             ← YAML/SQL/JSON template for structured output
## Quality Gate                ← Measurable checks with skill IDs
## Anti-Patterns               ← Table: Anti-Pattern | Violates | Fix
## Dependencies                ← Links to upstream/downstream documents
```

---

## Token Budget Per Layer

| Layer | Files | Skills | Total Tokens | Load Frequency |
|:---|:---:|:---|:---:|:---|
| L0-A Minimal | 2 | SK-ROOT, SK-CORE-EXEC | ~3.3K | **Every task** |
| L0-B Execution | +1 | SK-CORE-EXEC-ENGINE | +2.5K | Coding/execution |
| L0-C Governance | +1 | SK-CORE-BUDGET | +1.5K | Reviews/audits |
| L1 Stages | 1 per task | SK-S{N}-* | ~2K | Per task type |
| L2 Specs | 0-2 | SK-SPEC-* | ~1.5K-3K | Complex scenarios |
| L3 Governance | 0-3 | SK-GOV-* | ~4K | Reviews/audits |
| **Typical session** | 4-6 | 5-9 skills | **~6K-10K** | vs 77K full load |

### Optimized Token Budget (After Layered Loading)

| Scenario | L0 Load | L1 Load | L2 Load | Total System | User+AI | **Total** | vs v1 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Simple query | L0-A (3.3K) | — | — | 3.3K | 2K | **5.3K** | **93% saved** |
| Bug fix (ISOLATED) | L0-A+B (5.8K) | S2+S7 (2.8K) | safety-core (1.5K) | 10.1K | 5K | **15.1K** | **80% saved** |
| New API | L0-A+B (5.8K) | S4 (0.8K) | — | 6.6K | 5K | **11.6K** | **85% saved** |
| Release (P0) | L0-A+B+C (7.3K) | S8 (1.2K) | safety-adv (2.7K) | 11.2K | 5K | **16.2K** | **79% saved** |
| Full lifecycle | L0-A+B (5.8K) | All S1-S9 (~18K) | As needed (~8K) | ~32K | ~20K | **~52K** | **92% saved** |

---

## Principle Coverage Matrix

| Principle | L0 Core | L1 Stages | L2 Specs | L3 Gov |
|:---|:---:|:---:|:---:|:---:|
| P1 Think Before Acting | CLAUDE.md, EXECUTION.md | S1,S2,S4,S6,S7,S9 | safety | GOVERNANCE |
| P2 Simplicity First | CLAUDE.md | S3,S5,S6,S7,S9 | change-control, infra | CONTRACTS |
| P3 Surgical Changes | CLAUDE.md | S2,S4,S7,S8,S9 | change-control, deployment | CONTRACTS |
| P4 Goal-Driven | CLAUDE.md, EXECUTION.md | S1,S2,S5,S6,S7,S8,S9 | cross-cutting, metrics | GOVERNANCE |
| P5 Security | CLAUDE.md, EXECUTION.md | S3,S4,S5,S7,S8 | safety, infra | CONTRACTS |
| P6 Know Your Limits | CLAUDE.md, EXECUTION.md | S9 | safety | AGENTS |
| P7 Communication | CLAUDE.md | S1,S4,S7,S8,S9 | cross-cutting, metrics | CONTRACTS,AGENTS |

---

## Migration from v1

| v1 File | v2 Location | Skill ID | Change |
|:---|:---|:---|:---|
| AI_EXECUTION_PROMPTS.md | core/PROMPTS.md | SK-CORE-EXEC | Compressed, principle-mapped |
| CONTEXT_ROUTER.md | core/ROUTER.md | SK-CORE-ROUTE | Skill-based routing added |
| CLAUDE.md (284 lines) | core/CLAUDE.md | SK-ROOT | Rewritten as root skill tree + Anti-patterns |
| — | core/EXECUTION.md | SK-CORE-EXEC-ENGINE | **NEW**: AI state machine + decision tree + tools |
| PRD_TEMPLATE.md | stages/S1-requirement.md | SK-S1-* | Merged prompt + template + principles |
| MINIMAL_CHANGE.md §4,§8 | stages/S2-change.md | SK-S2-* | Extracted core rules only |
| ARCHITECTURE_TEMPLATE.md | stages/S3-architecture.md | SK-S3-* | Merged prompt + template + principles |
| API_SPEC_TEMPLATE.md | stages/S4-api.md | SK-S4-* | Merged prompt + template + principles |
| DATA_MODEL_TEMPLATE.md | stages/S5-data.md | SK-S5-* | Merged prompt + template + principles |
| TEST_SPEC_TEMPLATE.md | stages/S6-tdd.md | SK-S6-* | Merged prompt + template + principles |
| CODE_IMPLEMENTATION + AI_REVIEW | stages/S7-code.md | SK-S7-* | Merged all code-stage docs + principles |
| AUDIT_REPORT_TEMPLATE.md | stages/S8-audit.md | SK-S8-* | Merged prompt + template + principles |
| — | stages/S9-retrospective.md | SK-S9-* | **NEW**: PDCA-Act + knowledge update |
| VERSION_ITERATION + COMPAT + MINIMAL | specs/change-control.md | SK-SPEC-CC | Merged by domain + principles |
| AI_CONSTRAINTS | specs/safety-core.md | SK-SPEC-SF-CORE | AI constraints + error handling |
| DISASTER_RECOVERY | specs/safety-advanced.md | SK-SPEC-SF-ADV | Change control + rollback + disaster recovery |
| CHANGELOG + IMPACT + ROLLBACK | specs/cross-cutting.md | SK-SPEC-CX | Merged by domain + principles |
| — | specs/infra.md | SK-SPEC-INFRA | **NEW**: Environment + container + K8s + config |
| — | specs/deployment.md | SK-SPEC-DEPLOY | **NEW**: Deploy strategies + checklist + tracing |
| — | specs/metrics.md | SK-SPEC-METRICS | **NEW**: DORA + AI metrics + dashboards + SLA |
| AI_GOVERNANCE.md | governance/GOVERNANCE.md | SK-GOV-MATRIX | Core rules + PDCA loop + principle coverage |
| ENGINEERING_CONTRACTS.md | governance/CONTRACTS.md | SK-GOV-CONTRACT | 17 contracts + verification matrix |
| AGENTS.md | governance/AGENTS.md | SK-GOV-AGENTS | 7 roles + skill mapping + stage-role matrix |
