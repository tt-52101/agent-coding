# AI_GOVERNANCE.md - AIGC-SDLC 工业化开发矩阵

> **适用范围**：本文件定义了本项目「AI 驱动、工业级生产、闭环治理」的最高执行标准。所有 AI 工具（如 Cursor、Claude Code、AutoGen）在介入开发前**必须强制阅读并遵循**此矩阵。

---

## 1. AI 驱动开发：全生命周期能力实施矩阵

本矩阵定义了 AI 在软件工程各个节点的准入与准出标准，作为「质量闸门」。

### 1.1 阶段与交付物总览

| 阶段 | AI 核心能力要求 | 执行标准 | 交付物 | 标准模板 |
|:---:|:---|:---|:---|:---|
| 1. 需求解析 | 语义解耦、约束提取、边界探测 | MECE 原则：需求互斥且完备；**反向约束**：定义「不做」什么 | `PRD.md`、`USER_STORY.json` | `PRD_TEMPLATE.md` |
| **1.5 变更管理**（横向） | **版本控制、变更追踪、影响传播、兼容性保障** | **版本号语义化(SemVer)；变更分级(P0-P3)；影响分析自动化；回滚方案强制** | `CHANGELOG.md`、`CHANGE_REQUEST.yaml`、`IMPACT_ANALYSIS.md`、`ROLLBACK_PLAN.md` | `CHANGELOG_TEMPLATE.md`、`IMPACT_ANALYSIS_TEMPLATE.md`、`ROLLBACK_PLAN_TEMPLATE.md` |
| 2. 架构设计 | 拓扑建模、伸缩逻辑设计、容错推演 | 高可用：7×24h 故障转移设计；弹性：计算与存储完全解耦 | `ARCHITECTURE.md`、`DEPLOY.yaml` | `ARCHITECTURE_TEMPLATE.md` |
| 3. 契约定义 | 协议选型（gRPC/REST）、幂等设计 | 版本化：API 强制 SemVer (Semantic Versioning)；契约化：OpenAPI 3.1 零歧义；**兼容性声明强制(Breaking/Non-Breaking)** | `API.yaml`、`SKILL.md`、`COMPATIBILITY_MATRIX.md` | `API_SPEC_TEMPLATE.md` |
| 4. 数据建模 | 范式平衡、分片策略、一致性评估 | CAP 取舍：明确最终一致性或强一致性；性能：核心 SQL 执行计划预测；**Schema 演进安全(向前+向后兼容)** | `DATABASE_DDL.sql`、`CONSISTENCY.md` | `DATA_MODEL_TEMPLATE.md` |
| 5. TDD 驱动 | 测试用例先验、边界值覆盖、压测模拟 | 红绿重构：先写必败测试；覆盖率：核心链路单元测试覆盖率 **≥ 90%**；**兼容性测试矩阵(v1→v2/v2→v1)** | `TEST_SPEC.js`、`STUB_API.go` | `TEST_SPEC_TEMPLATE.md` |
| 6. 代码实现 | 插件化编程、结构化日志、全链路追踪 | Clean Code：无硬编码，依赖注入；可观测性：OTel 强制埋点；**最小化改动原则(粒度量化+影响扫描)** | `SRC_CODE`、`DOCKERFILE`、`IMPACT_REPORT.json` | - |
| 7. 交付审计 | 自动化漏洞扫描、性能基准比对 | 安全：OWASP Top 10 防御注入；性能：P99 延迟达标校验；**回滚能力就绪检查+灰度发布管控** | `SECURITY_REPORT.md`、`BENCHMARK.log` | `AUDIT_REPORT_TEMPLATE.md` |

---

## 2. 核心设计规范能力矩阵（Technical Matrix）

针对分布式、一致性、高性能及扩缩容的高标准要求，AI 必须满足以下技术实现手段：

| 维度 | AI 执行标准 | 实施手段 |
|:---|:---|:---|
| 分布式架构 | 必须具备服务发现、配置中心、分布式追踪 | 采用 Sidecar 模式，解耦业务逻辑与基础设施 |
| 数据一致性 | 跨服务操作强制使用 Saga/TCC；单库采用乐观锁 | 写入操作必须具备幂等性（基于 `x-request-id`） |
| 高性能 | 缓存命中率预估、无锁并发模型、I/O 多路复用 | 引入多级缓存；使用异步消息队列（Kafka/RabbitMQ）削峰 |
| 7×24 无故障 | 自愈能力设计：存活探针 + 自动重启 + 熔断降级 | 实施「断路器」模式，定义 Fallback 降级逻辑 |
| 动态扩缩容 | 无状态服务设计；冷热数据自动迁移 | 基于 K8s HPA，绑定自定义指标（如：并发连接数） |
| 可插拔扩展 | 采用微内核 + 插件架构；接口遵循开闭原则 | 使用策略模式或适配器模式处理第三方集成 |

---

## 3. 标准化 AI 开发指令集（Prompt Workflow）

AI Agent 在开始任何任务前，**必须自检**以下指令逻辑：

### 指令：`[AI-SYNC-MATRIX]`

> **执行自检**：对照《AIGC-SDLC 矩阵》，检查当前 PRD 阶段是否已产出符合「反向约束」的需求文档。若核心文档（如 API 契约或 DDL）未达标，**严禁进入逻辑实现阶段**。

---

## 4. 落地实施清单（Implementation Checklist）

- [ ] **初始化**：将本矩阵放入项目根目录或 `.github/` 目录。
- [ ] **模板引用**：所有阶段产出物必须参照 `docs/standards/templates/` 目录下的标准模板生成。
- [ ] **自动化**：配置 GitHub Actions（如 `lint-docs.yml`），使用 AI 脚本检查交付物是否填充了矩阵要求的必填项。
- [ ] **强制引用**：在 Cursor 的 `.cursorrules` 或 IDE 的 System Prompt 中加入：「始终遵守 AI_GOVERNANCE.md 中的质量闸门标准」。

---

## 5. 标准化文档模板目录结构

```
docs/standards/
├── AI_GOVERNANCE.md                  # 最高执行标准
├── ENGINEERING_CONTRACTS.md          # 落地执行细则
├── AI_CONSTRAINTS.md                 # 执行约束规范
├── VERSION_ITERATION.md              # 🆕 需求版本迭代管理规范
├── VERSION_COMPATIBILITY.md          # 🆕 功能版本兼容性方案规范
├── MINIMAL_CHANGE.md                 # 🆕 最小化改动原则规范
├── AGENTS.md                         # 🆕 AI 智能体协作规范
├── CLAUDE.md                         # 🆕 Claude 智能体执行规范
├── DISASTER_RECOVERY.md              # 🆕 灾备能力方案
└── templates/                        # 阶段文档模板
    ├── PRD_TEMPLATE.md               # 需求解析模板
    ├── ARCHITECTURE_TEMPLATE.md      # 架构设计模板
    ├── API_SPEC_TEMPLATE.md          # API契约模板
    ├── DATA_MODEL_TEMPLATE.md        # 数据建模模板
    ├── TEST_SPEC_TEMPLATE.md         # TDD测试模板
    ├── AUDIT_REPORT_TEMPLATE.md      # 交付审计模板
    ├── CHANGELOG_TEMPLATE.md         # 🆕 变更日志模板
    ├── IMPACT_ANALYSIS_TEMPLATE.md   # 🆕 变更影响分析报告模板
    ├── ROLLBACK_PLAN_TEMPLATE.md     # 🆕 回滚预案模板
    └── AI_CODE_REVIEW_CHECKLIST.md   # 🆕 AI 生成代码审查清单
```

### 模板使用规范

| 模板名称 | 适用阶段 | 强制程度 |
|:---|:---|:---|
| `PRD_TEMPLATE.md` | 需求解析（阶段1） | **强制** |
| `CHANGELOG_TEMPLATE.md` | 变更管理（阶段1.5） | **强制** |
| `IMPACT_ANALYSIS_TEMPLATE.md` | 变更管理（阶段1.5） | **强制** (P0/P1) / 建议 (P2/P3) |
| `ROLLBACK_PLAN_TEMPLATE.md` | 变更管理（阶段1.5）/ 交付审计（阶段7） | **强制** (P0/P1) / 建议 (P2) |
| `ARCHITECTURE_TEMPLATE.md` | 架构设计（阶段2） | **强制** |
| `API_SPEC_TEMPLATE.md` | 契约定义（阶段3） | **强制** |
| `DATA_MODEL_TEMPLATE.md` | 数据建模（阶段4） | **强制** |
| `TEST_SPEC_TEMPLATE.md` | TDD驱动（阶段5） | **强制** |
| `AUDIT_REPORT_TEMPLATE.md` | 交付审计（阶段7） | **强制** |

### 横向规范说明

以下规范为**横向贯穿所有阶段**的管控规范，不隶属于单一阶段：

| 规范文件 | 定位 | 触发场景 |
|:---|:---|:---|
| `VERSION_ITERATION.md` | 需求版本迭代全生命周期管理 | 任一阶段产物发生版本升级时触发 |
| `VERSION_COMPATIBILITY.md` | API/DDL/SDK 版本兼容性保障 | 阶段3（契约定义）、阶段7（交付发布）时强制执行 |
| `MINIMAL_CHANGE.md` | 最小化改动原则与回滚保障 | 阶段6（代码实现）时强制遵循，贯穿全流程 |

---

## 6. AI Agent（智能体）协作规范

### 6.1 角色定义

本项目采用多 Agent 协作架构，定义以下 6 个核心角色：

| 角色 | 中文名称 | 核心职责 | 参考文档 |
|:---|:---|:---|:---|
| Perceptor | 感知者 | 需求解析、语义理解、意图识别 | [AGENTS.md](./AGENTS.md) |
| MemoryKeeper | 记忆守护者 | 知识存储、版本管理、历史追溯 | [AGENTS.md](./AGENTS.md) |
| Reasoner | 推理者 | 影响分析、方案评估、风险预测 | [AGENTS.md](./AGENTS.md) |
| Executor | 执行者 | 代码生成、文档编写、测试生成 | [AGENTS.md](./AGENTS.md) |
| Monitor | 监控者 | 合规检查、质量校验、安全扫描 | [AGENTS.md](./AGENTS.md) |
| Coordinator | 协调者 | 任务分发、流程编排、冲突解决 | [AGENTS.md](./AGENTS.md) |

### 6.2 模型适配

针对不同 AI 模型，制定专属执行规范：

| 模型 | 适用角色 | 参考文档 |
|:---|:---|:---|
| Claude 3 Opus | Perceptor、Reasoner、Monitor | [CLAUDE.md](./CLAUDE.md) |
| Claude 3 Sonnet | MemoryKeeper、Executor、Coordinator | [CLAUDE.md](./CLAUDE.md) |
| CodeX / CodeLlama | Executor | - |
| GPT-4 | 通用角色 | - |

### 6.3 协作原则

1. **职责分离**：每个角色专注单一职责
2. **通信规范**：遵循 JSON-RPC 2.0 协议
3. **状态隔离**：角色间状态通过 MemoryKeeper 共享
4. **故障降级**：支持多模型切换

---

## 7. 总结

本规范旨在将 AI 辅助开发从「碎片化的代码生成」提升至「确定性的软件工程」。通过本矩阵的闭环治理，确保每一行由 AI 产出的代码都具备工业级的鲁棒性与可维护性。

### 核心能力覆盖总览

| 能力维度 | 覆盖状态 | 对应规范 |
|:---|:---:|:---|
| 需求解析与反向约束 | ✅ | AI_GOVERNANCE.md §1 + PRD_TEMPLATE |
| 架构设计与容错推演 | ✅ | AI_GOVERNANCE.md §2 + ARCHITECTURE_TEMPLATE |
| 契约定义与幂等设计 | ✅ | AI_GOVERNANCE.md §3 + API_SPEC_TEMPLATE |
| 数据建模与一致性 | ✅ | AI_GOVERNANCE.md §4 + DATA_MODEL_TEMPLATE |
| TDD驱动与覆盖率 | ✅ | AI_GOVERNANCE.md §5 + TEST_SPEC_TEMPLATE |
| 代码实现与可观测性 | ✅ | AI_GOVERNANCE.md §6 |
| 交付审计与安全扫描 | ✅ | AI_GOVERNANCE.md §7 + AUDIT_REPORT_TEMPLATE |
| **需求版本迭代管理** | ✅ 🆕 | VERSION_ITERATION.md |
| **功能版本兼容性保障** | ✅ 🆕 | VERSION_COMPATIBILITY.md |
| **最小化改动与回滚保障** | ✅ 🆕 | MINIMAL_CHANGE.md |
| **变更控制约束** | ✅ 🆕 | AI_CONSTRAINTS.md §10 |
| **回滚保障约束** | ✅ 🆕 | AI_CONSTRAINTS.md §11 |
| **AI Agent（智能体）协作** | ✅ 🆕 | AGENTS.md |
| **Claude 执行规范** | ✅ 🆕 | CLAUDE.md |
