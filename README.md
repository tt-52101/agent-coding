# agent-coding

实现「**AI 驱动、工业级生产、闭环治理**」的目标，设计并实现规范化的文档体系，将其提炼为一套 **《AIGC-SDLC 工业化开发矩阵》**。

> **当前版本**：v2.0 | **规范文件总数**：24 个（9 核心规范 + 11 模板 + 2 架构报告 + 1 快速上手） | **总内容量**：11,500+ 行 | **最后更新**：2026-04-29

---

## 项目治理标准

> **所有协作者（人类与 AI Agent）在介入任何开发任务前，必须强制阅读并遵循以下文档**

### 📜 核心规范（9 份 — 必读）

| # | 文档 | 定位 | 一句话说明 |
|:---:|:---|:---|:---|
| 1 | [AI_GOVERNANCE.md](./docs/standards/AI_GOVERNANCE.md) | **最高执行标准** | 定义 8 阶段 SDLC 全生命周期的准入/准出质量闸门 |
| 2 | [ENGINEERING_CONTRACTS.md](./docs/standards/ENGINEERING_CONTRACTS.md) | **落地执行细则** | 14 类契约的标准化结构与 AI 自动校验规则 |
| 3 | [AI_CONSTRAINTS.md](./docs/standards/AI_CONSTRAINTS.md) | **执行约束规范** | AI 行为边界、安全护栏、变更控制与回滚保障约束 |
| 4 | [VERSION_ITERATION.md](./docs/standards/VERSION_ITERATION.md) | **需求版本迭代管理** | SemVer 版本号体系、P0-P3 变更分级、需求状态机、影响分析 |
| 5 | [VERSION_COMPATIBILITY.md](./docs/standards/VERSION_COMPATIBILITY.md) | **功能版本兼容性方案** | Breaking/Non-Breaking 声明、向后/向前兼容策略、多版本共存架构 |
| 6 | [MINIMAL_CHANGE.md](./docs/standards/MINIMAL_CHANGE.md) | **最小化改动原则** | 改动粒度量化、影响扫描、回滚保障、反模式检测 |
| 7 | [AGENTS.md](./docs/standards/AGENTS.md) | **AI Agent（智能体）协作规范** | 7 角色定义、通信协议、协作模式、状态管理、冲突解决 |
| 8 | [CLAUDE.md](./docs/standards/CLAUDE.md) | **Claude 智能体执行规范** | Claude 3 Opus/Sonnet 能力边界、技能映射、质量闸门、故障降级 |
| 9 | [DISASTER_RECOVERY.md](./docs/standards/DISASTER_RECOVERY.md) | **灾备能力方案** | RPO/RTO 标准、多活架构、数据备份、故障切换、灾备演练 |

### 📋 阶段模板（11 份 — 按阶段使用）

| 阶段 | 对应模板 | 强制程度 |
|:---|:---|:---:|
| 1 / 1.5 需求解析 & 变更管理 | [PRD_TEMPLATE.md](./docs/standards/templates/PRD_TEMPLATE.md) · [CHANGELOG_TEMPLATE.md](./docs/standards/templates/CHANGELOG_TEMPLATE.md) | **强制** |
| 2 架构设计 | [ARCHITECTURE_TEMPLATE.md](./docs/standards/templates/ARCHITECTURE_TEMPLATE.md) | **强制** |
| 3 契约定义 | [API_SPEC_TEMPLATE.md](./docs/standards/templates/API_SPEC_TEMPLATE.md) | **强制** |
| 4 数据建模 | [DATA_MODEL_TEMPLATE.md](./docs/standards/templates/DATA_MODEL_TEMPLATE.md) | **强制** |
| 5 TDD 驱动 | [TEST_SPEC_TEMPLATE.md](./docs/standards/templates/TEST_SPEC_TEMPLATE.md) | **强制** |
| 6 代码实现 | [CODE_IMPLEMENTATION_TEMPLATE.md](./docs/standards/templates/CODE_IMPLEMENTATION_TEMPLATE.md) · [AI_CODE_REVIEW_CHECKLIST.md](./docs/standards/templates/AI_CODE_REVIEW_CHECKLIST.md) | **强制** |
| 7 交付审计 | [AUDIT_REPORT_TEMPLATE.md](./docs/standards/templates/AUDIT_REPORT_TEMPLATE.md) | **强制** |
| **横切关注点** (变更/影响/回滚) | [IMPACT_ANALYSIS_TEMPLATE.md](./docs/standards/templates/IMPACT_ANALYSIS_TEMPLATE.md) · [ROLLBACK_PLAN_TEMPLATE.md](./docs/standards/templates/ROLLBACK_PLAN_TEMPLATE.md) | P0/P1 **强制** |

---

## 快速开始

### 🚀 按角色选择入口

#### 我是 AI Agent（首次接入项目）

```
阅读顺序：
① AI_GOVERNANCE.md §1（了解 8 阶段矩阵）
② AI_CONSTRAINTS.md §1-§3（理解行为边界）
③ 对应阶段的 Template（按需查阅）
```

#### 我要发起新需求

```
操作路径：
① 阅读 VERSION_ITERATION.md §1（分配 REQ-ID 和初始版本号）
② 填写 PRD_TEMPLATE.md（含反向约束和验收标准）
③ 提交 CHANGE_REQUEST.yaml（P0-P3 分级）
④ 进入架构评审流程
```

#### 我要修改已有代码

```
操作路径：
① 执行 [MINIMAL-CHECK] 指令（MINIMAL_CHANGE.md §8）
   → 评估改动范围，选择最小化方案
② 执行 [SCOPE-SCAN] 指令（改动后扫描）
   → 输出 IMPACT_REPORT.json
③ 填写 ROLLBACK_PLAN_TEMPLATE.md（如 P0/P1）
④ 提交 Code Review
```

#### 我要发布新版本

```
操作路径：
① 执行 [COMPAT-CHECK] 指令（VERSION_COMPATIBILITY.md §8）
   → 判定 SemVer 版本号、声明 Breaking/Non-Breaking
② 填写 CHANGELOG_TEMPLATE.md（Keep a Changelog 格式）
③ 执行灰度发布（AI_CONSTRAINTS.md §10.4 四阶段策略）
④ 完成交付审计（AUDIT_REPORT_TEMPLATE.md）
```

### 🔁 TDD 协同工作流

本项目遵循 [AI_GOVERNANCE.md](./docs/standards/AI_GOVERNANCE.md) 第 5 阶段（TDD 驱动）规范：

1. **先写必败测试** — 依据 `TEST_SPEC.js` 产出覆盖 Happy Path / Exception Path / Distributed Path 的测试用例
2. **红绿重构** — 验证测试由红转绿，确保核心链路单元测试覆盖率 ≥ **90%**
3. **兼容性验证** — 补充 v1→v2 / v2→v1 兼容性测试矩阵（[VERSION_COMPATIBILITY.md §6](./docs/standards/VERSION_COMPATIBILITY.md#6-兼容性测试矩阵)）
4. **边界压测** — 包含 Chaos Testing 极端边界场景（网络延迟 / 服务不可用 / 连接池耗尽）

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
│   └── standards/                         # 规范根目录
│       │
│       ├── 【核心规范】(9 份)
│       ├── AI_GOVERNANCE.md               # 最高执行标准 — 8阶段+技术矩阵+能力总览
│       ├── ENGINEERING_CONTRACTS.md       # 落地执行细则 — 14类契约定义
│       ├── AI_CONSTRAINTS.md              # 执行约束规范 — 12节行为护栏
│       ├── VERSION_ITERATION.md           # 需求版本迭代管理 — 变更控制全流程
│       ├── VERSION_COMPATIBILITY.md       # 功能版本兼容性方案 — SemVer/多版本共存
│       ├── MINIMAL_CHANGE.md              # 最小化改动原则 — 改动粒度/回滚保障
│       ├── AGENTS.md                      # AI Agent（智能体）协作规范 — 7角色+通信协议+协作模式
│       ├── CLAUDE.md                      # Claude 智能体执行规范 — 能力边界+技能映射+质量闸门
│       └── DISASTER_RECOVERY.md           # 灾备能力方案 — RPO/RTO+多活架构+故障切换
│
│       └── templates/                     # 阶段文档模板 (11 份)
│           ├── PRD_TEMPLATE.md            # 需求解析 — 含反向约束
│           ├── ARCHITECTURE_TEMPLATE.md   # 架构设计 — 含拓扑图/伸缩契约
│           ├── API_SPEC_TEMPLATE.md       # API契约 — OpenAPI 3.1 + 幂等设计
│           ├── DATA_MODEL_TEMPLATE.md     # 数据建模 — CAP取舍 + 元数据字段
│           ├── TEST_SPEC_TEMPLATE.md      # TDD测试 — 三色路径 + Chaos Testing
│           ├── CODE_IMPLEMENTATION_TEMPLATE.md # 代码实现 — 改动预检+质量标准+交付清单
│           ├── AI_CODE_REVIEW_CHECKLIST.md # AI代码审查 — A/B/C三类37项审查清单
│           ├── AUDIT_REPORT_TEMPLATE.md   # 交付审计 — OWASP + 性能基准
│           ├── CHANGELOG_TEMPLATE.md      # 变更日志 — Keep a Changelog 格式
│           ├── IMPACT_ANALYSIS_TEMPLATE.md# 影响分析 — 四层分析 + 加权评分
│           └── ROLLBACK_PLAN_TEMPLATE.md  # 回滚预案 — SQL/Bash/一键脚本
```

---

## 治理闭环

本项目通过 **五层治理结构** 实现闭环治理：

### 层次总览

| 层级 | 文档 | 核心作用 | 关键产出物 |
|:---|:---|:---|:---|
| **L1 总纲** | `AI_GOVERNANCE.md` | 定义 AI 在全生命周期各节点的准入/准出标准（质量闸门） | 8 阶段能力矩阵、12 维覆盖总览 |
| **L2 契约** | `ENGINEERING_CONTRACTS.md` | 规定各阶段交付物的标准化结构与 AI 校验规则 | 14 类契约定义、SemVer 校验表 |
| **L3 约束** | `AI_CONSTRAINTS.md` | AI 行为边界、安全护栏、变更控制与回滚保障 | 12 节约束规则、7 类回滚要求 |
| **L4 变更管理** | `VERSION_ITERATION.md` | 需求版本号、变更分级(P0-P3)、影响分析、状态机 | CR YAML、IMPACT_ANALYSIS、CHANGELOG |
| **L5 兼容性+改动** | `VERSION_COMPATIBILITY.md` + `MINIMAL_CHANGE.md` | 版本兼容性保障 + 最小化改动管控 | COMPATIBILITY_MATRIX、IMPACT_REPORT、ROLLBACK_PLAN |

### 规范间引用关系

```
AI_GOVERNANCE.md (总纲 L1)
    │
    ├──→ ENGINEERING_CONTRACTS.md (契约 L2)
    │       ├──→ VERSION_ITERATION.md (变更管理 L4)
    │       ├──→ VERSION_COMPATIBILITY.md (兼容性 L5)
    │       └──→ MINIMAL_CHANGE.md (改动管控 L5)
    │
    ├──→ AI_CONSTRAINTS.md (约束 L3)
    │       ├──→ VERSION_ITERATION.md (§10 变更控制)
    │       └──→ MINIMAL_CHANGE.md (§11 回滚保障)
    │
    └──→ 9 个 Templates (阶段产物 L0)
            (PRD / ARCH / API / DDL / TEST / AUDIT /
             CHANGELOG / IMPACT_ANALYSIS / ROLLBACK_PLAN)
```

---

## 能力覆盖总览

| 能力维度 | 覆盖状态 | 负责规范 | 关键指标 |
|:---|:---:|:---|:---|
| 需求解析与反向约束 | ✅ | GOV §1 + PRD_TEMPLATE | MECE 原则、反向约束清单 |
| **需求版本迭代管理** | ✅ 🆕 | VERSION_ITERATION | SemVer REQ-ID、9 状态机、P0-P3 分级 |
| 架构设计与容错推演 | ✅ | GOV §2 + ARCH_TEMPLATE | 7×24h 故障转移、HPA 伸缩信号 |
| 契约定义与幂等设计 | ✅ | GOV §3 + API_TEMPLATE | OpenAPI 3.1、X-Idempotency-Key |
| **功能版本兼容性保障** | ✅ 🆕 | VERSION_COMPATIBILITY | Breaking Change 声明、Sunset Timeline |
| 数据建模与一致性 | ✅ | GOV §4 + DDL_TEMPLATE | CAP 取舍、Saga 类型、Online DDL |
| TDD驱动与覆盖率 | ✅ | GOV §5 + TEST_TEMPLATE | ≥90% 覆盖率、Chaos Testing |
| **最小化改动与影响扫描** | ✅ 🆕 | MINIMAL_CHANGE | ≤20 文件/PR、ISOLATED~GLOBAL 4 级评定 |
| **变更控制与灰度发布** | ✅ 🆕 | AC §10 + EC §12 | 4 阶段灰度、依赖版本锁定 |
| **回滚保障机制** | ✅ 🆕 | AC §11 + MC §5 + ROLLBACK_TEMPLATE | 7 类回滚方案、≤15min SLA |
| 代码实施与可观测性 | ✅ | GOV §6 | OTel 埋点、DI 容器、Clean Code |
| 交付审计与安全扫描 | ✅ | GOV §7 + AUDIT_TEMPLATE | OWASP Top 10、P99 延迟达标 |

---

## AI 执行指令集速查

| 指令 | 触发时机 | 来源 | 动作摘要 |
|:---|:---|:---|:---|
| `[AI-SYNC-MATRIX]` | 任务开始前 | GOV §3 | 对照矩阵检查阶段准入条件 |
| `[VERSION-CHECK]` | 文档版本变更时 | VI §8 | 校验关联文档版本一致性 |
| `[COMPAT-CHECK]` | 发布前 Gate | VC §8 | 判定 SemVer + Breaking 声明 + 兼容测试 |
| `[SEMVER-AUTO]` | 代码变更完成后 | VC §8 | 自动建议下一版本号 |
| `[SUNSET-CHECK]` | 标记废弃时 | VC §8 | 检查 Sunset 日程完整性 |
| `[MINIMAL-CHECK]` | 代码修改前 | MC §8 | 多方案评估 + 选择最小改动 |
| `[SCOPE-SCAN]` | 代码修改后 | MC §8 | Call Graph + Data Flow + 影响等级评定 |
| `[ROLLBACK-VERIFY]` | 发布前 Gate | MC §8 | 回滚预案就绪性检查 |
| `[ANTI-PATTERN-DETECT]` | 每次代码变更 | MC §8 | 9 种反模式实时检测 |
| `[IMPACT-SCAN]` | 需求变更时 | VI §8 | 四层影响分析 + 报告输出 |
| `[CHANGELOG-GEN]` | 变更完成后 | VI §8 | Keep a Changelog 条目自动生成 |
| `/contract_verify` | 任意时刻 | EC §8 | 全量契约结构校验 |

---

## 评测与质量

- [完整评测报告](./docs/EVALUATION_REPORT.md) — 16 个文件逐份深度分析（含评分、一致性检测、改进建议）
- 规范体系整体评级：**A- (9.04/10)**
- 最新一次补充规范化建设：2026-04-29（新增 3 份核心规范 + 3 份模板 + 更新 3 份现有规范）

---

## 版本历史

| 版本 | 日期 | 变更内容 |
|:---|:---|:---|
| v2.0 | 2026-04-29 | **P0/P1全面改进**：新增DISASTER_RECOVERY.md（灾备方案）；新增AI_CODE_REVIEW_CHECKLIST.md（AI代码审查37项清单）；新增CODE_IMPLEMENTATION_TEMPLATE.md（阶段6模板）；新增QUICK_START.md（快速上手）；新增CI/CD Pipeline + Pre-commit Hook配置；新增Reflector（反思者）第7角色；修复5处术语不一致；更新GOV目录结构；更新EC契约数14类 |
| v1.3 | 2026-04-29 | 新增 AGENTS.md（AI 智能体协作规范）；新增 CLAUDE.md（Claude 智能体执行规范）；更新 AI_GOVERNANCE.md（新增智能体协作章节）；更新 ENGINEERING_CONTRACTS.md（新增 Agent 协作契约）；README 更新对齐 20 文件体系 |
| v1.2 | 2026-04-29 | 新增 AGENT_ROLE_FEASIBILITY_REPORT.md（6角色拆分方案）；新增 AGENT_SKILLS_DESIGN.md（22技能整合方案 + 多模型映射）；更新 README 对齐 18 文件体系 |
| v1.1 | 2026-04-29 | 新增 VERSION_ITERATION / VERSION_COMPATIBILITY / MINIMAL_CHANGE 三大核心规范；新增 CHANGELOG / IMPACT_ANALYSIS / ROLLBACK_PLAN 三个模板；更新 AI_GOVERNANCE / ENGINEERING_CONTRACTS / AI_CONSTRAINTS 三份现有规范；README 全面重写对齐 15 文件体系 |
| v1.0 | 2026-04-28 | 初始版本：AI_GOVERNANCE.md + ENGINEERING_CONTRACTS.md + 6 个基础模板 |
