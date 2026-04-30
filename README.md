# agent-coding

实现「**AI 驱动、工业级生产、闭环治理**」的目标，设计并实现规范化的文档体系，将其提炼为一套 **《AIGC-SDLC 工业化开发矩阵》**。

> **当前版本**：v4.0 | **规范体系**：standards-v2（4层技能树原子化架构） | **总文件数**：15 个 | **最后更新**：2026-04-30

---

## 项目治理标准

> **所有协作者（人类与 AI Agent）在介入任何开发任务前，必须强制阅读并遵循以下文档**

### 📜 standards-v2 规范体系（15 份 — 技能树·结构化·原子化·7大行为原则）

#### L0 核心层 — 每次必加载 (~3.7K tokens)

| # | 文档 | Skill ID | 定位 | 一句话说明 |
|:---:|:---|:---|:---|:---|
| ⭐ | [CLAUDE.md](./docs/standards-v2/core/CLAUDE.md) | SK-ROOT | **7大行为原则根技能树** | P1-P7原则定义 + 技能依赖映射 |
| ⭐ | [PROMPTS.md](./docs/standards-v2/core/PROMPTS.md) | SK-CORE-EXEC | **8阶段原子化指令集** | 10项硬约束 + 8阶段TRIGGER/DO/OUTPUT/CHECK |
| ⭐ | [ROUTER.md](./docs/standards-v2/core/ROUTER.md) | SK-CORE-ROUTE | **技能路由表** | 按任务类型+技能ID决定加载哪些文档 |

#### L1 阶段层 — 按任务按需加载 (~2K per stage)

| 阶段 | 文档 | Skill ID | 角色 | 原则绑定 |
|:---|:---|:---|:---|:---|
| S1 需求解析 | [S1-requirement.md](./docs/standards-v2/stages/S1-requirement.md) | SK-S1-* | Perceptor | P1,P2,P4,P7 |
| S2 变更评估 | [S2-change.md](./docs/standards-v2/stages/S2-change.md) | SK-S2-* | Reasoner | P1,P3,P4 |
| S3 架构设计 | [S3-architecture.md](./docs/standards-v2/stages/S3-architecture.md) | SK-S3-* | Reasoner | P1,P2,P5 |
| S4 API契约 | [S4-api.md](./docs/standards-v2/stages/S4-api.md) | SK-S4-* | Executor | P1,P3,P5,P7 |
| S5 数据建模 | [S5-data.md](./docs/standards-v2/stages/S5-data.md) | SK-S5-* | Executor | P2,P4,P5 |
| S6 TDD驱动 | [S6-tdd.md](./docs/standards-v2/stages/S6-tdd.md) | SK-S6-* | Executor | P1,P2,P4 |
| S7 代码实现 | [S7-code.md](./docs/standards-v2/stages/S7-code.md) | SK-S7-* | Executor | P1-P5 |
| S8 交付审计 | [S8-audit.md](./docs/standards-v2/stages/S8-audit.md) | SK-S8-* | Monitor | P3,P4,P5,P7 |

#### L2 规范参考层 — 复杂场景加载 (~3K)

| 文档 | Skill ID | 定位 | 原则绑定 |
|:---|:---|:---|:---|
| [change-control.md](./docs/standards-v2/specs/change-control.md) | SK-SPEC-CC | 版本编号+兼容性+最小改动+DDL迁移 | P3,P4,P7 |
| [safety.md](./docs/standards-v2/specs/safety.md) | SK-SPEC-SF | AI行为约束+灾备方案 | P5,P6 |
| [cross-cutting.md](./docs/standards-v2/specs/cross-cutting.md) | SK-SPEC-CX | Changelog+影响分析+回滚预案模板 | P4,P7 |

#### L3 治理层 — 架构评审/合规审计加载 (~4K)

| 文档 | Skill ID | 定位 | 原则绑定 |
|:---|:---|:---|:---|
| [GOVERNANCE.md](./docs/standards-v2/governance/GOVERNANCE.md) | SK-GOV-MATRIX | SDLC阶段矩阵+质量闸门链 | P1,P4 |
| [CONTRACTS.md](./docs/standards-v2/governance/CONTRACTS.md) | SK-GOV-CONTRACT | 14类工程契约+验证矩阵 | P4,P7 |
| [AGENTS.md](./docs/standards-v2/governance/AGENTS.md) | SK-GOV-AGENTS | 7角色+阶段-角色映射+协作协议 | P6,P7 |

---

## 🧠 AI 执行优化 — 技能树分层加载体系

> **问题**：v1全量24个文档 ~77K token，导致 Token 饥荒
> **方案**：技能树分层加载，从 77K → 按需 2K~15K，**节省 68%~96% Token**

### 4层技能树架构

```
┌─────────────────────────────────────────────────────────────────────┐
│  L0 CORE — SK-ROOT + SK-CORE-EXEC + SK-CORE-ROUTE (~3.7K tokens)  │
│  ├── CLAUDE.md    7大行为原则(P1-P7) + 技能依赖图                    │
│  ├── PROMPTS.md   10项硬约束 + 8阶段原子化指令 + 反幻觉检查点        │
│  └── ROUTER.md    技能路由表 + 加载算法 + 反模式检测                 │
├─────────────────────────────────────────────────────────────────────┤
│  L1 STAGES — SK-S{1-8}-* (按任务加载1个, ~2K tokens)                │
│  ├── S1 Perceptor   需求解析 → PRD + 用户故事 + 歧义标记            │
│  ├── S2 Reasoner    变更评估 → 影响分级 + 优先级 + 制品矩阵         │
│  ├── S3 Reasoner    架构设计 → 拓扑 + 伸缩 + 容错                   │
│  ├── S4 Executor    API契约 → OpenAPI 3.1 + 幂等 + 版本化          │
│  ├── S5 Executor    数据建模 → CAP取舍 + DDL + 一致性声明           │
│  ├── S6 Executor    TDD驱动 → 三色路径 + ≥90%覆盖                  │
│  ├── S7 Executor    代码实现 → MINIMAL-CHECK + 37项审查             │
│  └── S8 Monitor     交付审计 → OWASP + P99 + 回滚验证              │
├─────────────────────────────────────────────────────────────────────┤
│  L2 SPECS — SK-SPEC-* (复杂场景, ~3K tokens)                        │
│  ├── change-control.md  SemVer + P0-P3 + 兼容性 + 最小改动 + DDL    │
│  ├── safety.md          AI约束5条硬边界 + 灾备4级 + 备份策略         │
│  └── cross-cutting.md   Changelog + 影响分析 + 回滚预案 模板        │
├─────────────────────────────────────────────────────────────────────┤
│  L3 GOVERNANCE — SK-GOV-* (评审/审计, ~4K tokens)                   │
│  ├── GOVERNANCE.md      8阶段矩阵 + 闸门链 + 覆盖总览               │
│  ├── CONTRACTS.md       14类契约 + 验证矩阵 + 原则映射              │
│  └── AGENTS.md          7角色 + 阶段-角色映射 + JSON-RPC协议        │
└─────────────────────────────────────────────────────────────────────┘
```

### Token 节省对比

| 场景 | v1全量 | v2分层 | 节省 | 加载技能 |
|:---|:---:|:---:|:---:|:---|
| 写一个简单函数 | ~77K | **~6K** | **92%** | SK-ROOT + SK-CORE-EXEC + SK-S7-* |
| 开发一个新API | ~77K | **~3K** | **96%** | + SK-S4-* |
| 修复一个Bug | ~77K | **~6K** | **92%** | + SK-S2-* + SK-S7-* |
| 发布一个版本 | ~77K | **~5K** | **94%** | + SK-S8-* + SK-SPEC-SF |
| 全流程需求到交付 | ~77K | **~25K** | **68%** | All SK-S-* (分批) |

### 使用方式

```
① AI 启动 → 加载 L0 层（CLAUDE.md + PROMPTS.md + ROUTER.md）
② 识别任务类型 → 查路由表按技能ID加载对应 L1 阶段文档
③ 执行任务 → 遵循 Principle Bindings + Atomic Process + Quality Gate
④ 复杂场景 → 按需加载 L2 Specs（影响分析/兼容性/灾备）
⑤ 架构评审 → 加载 L3 Governance（闸门链/契约验证/角色协作）
```

---

## 快速开始

### 🚀 按角色选择入口

#### 我是 AI Agent（首次接入项目）

```
阅读顺序：
① core/CLAUDE.md（7大行为原则 — 根技能树）
② core/PROMPTS.md（8阶段原子化指令 + 10项硬约束）
③ core/ROUTER.md（按任务类型路由到对应阶段文档）
④ 按需加载 stages/S{N}-*.md（执行具体阶段）
```

#### 我要发起新需求

```
操作路径：
① 加载 stages/S1-requirement.md（SK-S1-* 技能）
② Extract REQs → Negative Constraints → User Stories → Flag Ambiguities
③ 输出 PRD.md + USER_STORY.json
④ 参考 specs/change-control.md §1（SemVer版本号分配）
```

#### 我要修改已有代码

```
操作路径：
① 加载 stages/S2-change.md（SK-S2-* 技能）
② Classify ISOLATED|LOCAL|REGIONAL|GLOBAL → P0-P3
③ 加载 stages/S7-code.md（SK-S7-* 技能）
④ MINIMAL-CHECK → CODE → SCOPE-SCAN → 37-item Review
⑤ 参考 specs/cross-cutting.md（影响分析+回滚预案模板）
```

#### 我要发布新版本

```
操作路径：
① 加载 stages/S8-audit.md（SK-S8-* 技能）
② OWASP → P99 → Breaking Check → Rollback Test → Docs Update
③ 参考 specs/safety.md（灾备等级）+ specs/change-control.md（回滚SLA）
④ 输出 SECURITY_REPORT.md + BENCHMARK.log
```

---

## 文档目录结构

```
agent-coding/
├── README.md                              # 本文件 — 项目门户索引
├── .github/workflows/quality-gate.yml     # CI/CD 质量闸门 Pipeline
├── .pre-commit-config.yaml                # Pre-commit Hook 配置
├── docs/
│   ├── EVALUATION_REPORT.md               # 规范体系全量深度评测报告
│   ├── DEEP_ANALYSIS_REPORT.md            # 全量深度分析评测报告
│   ├── AGENT_ROLE_FEASIBILITY_REPORT.md   # Agent Role 拆分方案可行性报告
│   ├── AGENT_SKILLS_DESIGN.md             # Agent Skills 技能拆分与整合方案
│   ├── QUICK_START.md                     # 快速上手指南
│   │
│   ├── standards-v2/                      # ★ v4.0 规范体系（技能树·原子化）
│   │   ├── README.md                      # 技能树导航索引
│   │   ├── core/                          # L0 核心层（每次必加载）
│   │   │   ├── CLAUDE.md                  # SK-ROOT: 7大行为原则根技能树
│   │   │   ├── PROMPTS.md                 # SK-CORE-EXEC: 8阶段原子化指令+10约束
│   │   │   └── ROUTER.md                  # SK-CORE-ROUTE: 技能路由表
│   │   ├── stages/                        # L1 阶段层（按任务加载）
│   │   │   ├── S1-requirement.md          # SK-S1-*: 需求解析 (Perceptor)
│   │   │   ├── S2-change.md               # SK-S2-*: 变更评估 (Reasoner)
│   │   │   ├── S3-architecture.md         # SK-S3-*: 架构设计 (Reasoner)
│   │   │   ├── S4-api.md                  # SK-S4-*: API契约 (Executor)
│   │   │   ├── S5-data.md                 # SK-S5-*: 数据建模 (Executor)
│   │   │   ├── S6-tdd.md                  # SK-S6-*: TDD驱动 (Executor)
│   │   │   ├── S7-code.md                 # SK-S7-*: 代码实现+37项审查 (Executor)
│   │   │   └── S8-audit.md                # SK-S8-*: 交付审计 (Monitor)
│   │   ├── specs/                         # L2 规范参考层（复杂场景）
│   │   │   ├── change-control.md          # SK-SPEC-CC: 版本+兼容+最小改动
│   │   │   ├── safety.md                  # SK-SPEC-SF: AI约束+灾备
│   │   │   └── cross-cutting.md           # SK-SPEC-CX: 横切模板
│   │   └── governance/                    # L3 治理层（评审/审计）
│   │       ├── GOVERNANCE.md              # SK-GOV-MATRIX: SDLC矩阵+闸门链
│   │       ├── CONTRACTS.md               # SK-GOV-CONTRACT: 14类契约
│   │       └── AGENTS.md                  # SK-GOV-AGENTS: 7角色+协作协议
│   │
│   └── standards/                         # v1 规范体系（已归档，参考用）
│       ├── ...                            # 10份核心规范 + 11份模板
│       └── templates/                     # 阶段文档模板
```

---

## 治理闭环

本项目通过 **4层技能树治理结构** 实现闭环治理：

### 原则驱动的闸门链

```
SK-ROOT (7 Principles)
    │
    ├── P1 Think First ──→ SK-S1-01, SK-S2-01, SK-S7-01
    ├── P2 Simplicity ───→ SK-S3-01, SK-S5-01, SK-S7-02
    ├── P3 Surgical ─────→ SK-S2-02, SK-S7-03
    ├── P4 Goal-Driven ──→ SK-S1-02, SK-S6-01, SK-S8-01
    ├── P5 Security ─────→ SK-S4-01, SK-S5-02, SK-S8-02
    ├── P6 Know Limits ──→ SK-CORE-LIMIT
    └── P7 Communication ─→ SK-S1-03, SK-S7-04
         │
         ▼
    Stage Gate Chain:
    S1 → S2 → S3 → S4 → S5 → S6 → S7 → S8
    [PASS] → Next Stage  |  [FAIL] → Rework / Escalate
```

### 原则覆盖矩阵

| 原则 | L0 Core | L1 Stages | L2 Specs | L3 Gov |
|:---|:---:|:---:|:---:|:---:|
| P1 Think Before Acting | CLAUDE.md | S1,S2,S4,S6,S7 | safety | GOVERNANCE |
| P2 Simplicity First | CLAUDE.md | S3,S5,S6,S7 | change-control | CONTRACTS |
| P3 Surgical Changes | CLAUDE.md | S2,S4,S7,S8 | change-control | CONTRACTS |
| P4 Goal-Driven | CLAUDE.md | S1,S2,S5,S6,S7,S8 | cross-cutting | GOVERNANCE |
| P5 Security | CLAUDE.md | S3,S4,S5,S7,S8 | safety | CONTRACTS |
| P6 Know Your Limits | CLAUDE.md | — | safety | AGENTS |
| P7 Communication | CLAUDE.md | S1,S4,S7,S8 | cross-cutting | CONTRACTS,AGENTS |

---

## 能力覆盖总览

| 能力维度 | 覆盖状态 | 负责技能 | 关键指标 |
|:---|:---:|:---|:---|
| 需求解析与反向约束 | ✅ | SK-S1-* | MECE ≥90%, 歧义检测 ≥95% |
| 需求版本迭代管理 | ✅ | SK-SPEC-CC §1 | SemVer, P0-P3分级 |
| 变更评估与影响分析 | ✅ | SK-S2-* | ISOLATED~GLOBAL 4级, ≤20文件/PR |
| 架构设计与容错推演 | ✅ | SK-S3-* | 无单点故障, 100%容错定义 |
| API契约与幂等设计 | ✅ | SK-S4-* | OpenAPI 3.1, 100%幂等 |
| 功能版本兼容性保障 | ✅ | SK-SPEC-CC §3 | Breaking声明, Sunset Timeline |
| 数据建模与一致性 | ✅ | SK-S5-* | CAP声明, 无SELECT *, 软删除 |
| TDD驱动与覆盖率 | ✅ | SK-S6-* | 三色路径, ≥90%覆盖 |
| 代码实现与反幻觉 | ✅ | SK-S7-* | 37项A/B/C审查, 0 Lint |
| 最小化改动与影响扫描 | ✅ | SK-S7-03 | SCOPE-SCAN, 反模式检测 |
| 交付审计与安全扫描 | ✅ | SK-S8-* | OWASP 0-high, P99达标 |
| 灾备能力方案 | ✅ | SK-SPEC-SF §2 | L1-L4 4级灾备, AES-256 |
| AI行为约束 | ✅ | SK-SPEC-SF §1 | 5条硬边界, 灰度4阶段 |
| Agent协作规范 | ✅ | SK-GOV-AGENTS | 7角色, JSON-RPC 2.0 |

---

## 评测与质量

- [完整评测报告](./docs/EVALUATION_REPORT.md) — 16 个文件逐份深度分析（含评分、一致性检测、改进建议）
- [深度分析报告](./docs/DEEP_ANALYSIS_REPORT.md) — AIGC-SDLC工业化开发矩阵全量深度分析
- [Agent角色可行性报告](./docs/AGENT_ROLE_FEASIBILITY_REPORT.md) — 7角色拆分方案
- [Agent技能设计方案](./docs/AGENT_SKILLS_DESIGN.md) — 技能拆分与整合方案
- 规范体系整体评级：**A- (9.04/10)** → v4.0 技能树原子化重构

---

## 版本历史

| 版本 | 日期 | 变更内容 |
|:---|:---|:---|
| v4.0 | 2026-04-30 | **技能树原子化重构**：15份文档全面按技能树/结构化/原子化/7大行为原则规范化；引入SK-ID技能标识体系；每个文档统一结构（Principle Bindings→Atomic Process→Output Template→Quality Gate→Anti-Patterns→Dependencies）；原则覆盖矩阵贯穿4层；Anti-Patterns增加原则违反映射 |
| v3.0 | 2026-04-29 | **4层原子化架构**：创建standards-v2目录，L0-L3分层；CLAUDE.md重写为7行为原则；PROMPTS.md压缩至≤1.5K token；ROUTER.md路由表；8阶段S1-S8独立文档；3个specs合并文档；3个governance文档 |
| v2.2 | 2026-04-29 | **行为导向优化**：重写CLAUDE.md为7大行为原则，从284行压缩至151行；优化AI_EXECUTION_PROMPTS.md新增Anti-Hallucination Checkpoints |
| v2.1 | 2026-04-29 | **Token优化**：新增AI_EXECUTION_PROMPTS.md + CONTEXT_ROUTER.md；设计L0-L3四层分层加载架构 |
| v2.0 | 2026-04-29 | **P0/P1全面改进**：新增灾备方案+AI代码审查+CI/CD Pipeline+Reflector角色 |
| v1.3 | 2026-04-29 | 新增AGENTS.md + CLAUDE.md；更新GOV+EC对齐智能体协作 |
| v1.2 | 2026-04-29 | 新增Agent角色可行性报告+技能设计方案 |
| v1.1 | 2026-04-29 | 新增3大核心规范+3个模板；更新3份现有规范 |
| v1.0 | 2026-04-28 | 初始版本：AI_GOVERNANCE.md + ENGINEERING_CONTRACTS.md + 6个基础模板 |
