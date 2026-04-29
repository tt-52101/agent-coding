# ENGINEERING_CONTRACTS.md - 软件工程全生命周期契约详细设计

> **定位**：本文件为 [AI_GOVERNANCE.md](./AI_GOVERNANCE.md) 的落地执行细则，定义了各阶段交付物的**标准化结构与约束**。

---

## 1. 需求解析契约（Requirement Contract）

**产出物**：`PRD.md` / `USER_STORY.json`

**AI 校验逻辑**：必须包含「反向约束」（Negative Constraints），即明确系统**不执行**的行为。

### 契约结构要求

| 字段 | 要求 |
|:---|:---|
| **原子化需求 ID** | `REQ-XXX` 格式，例：`REQ-001` |
| **验收标准 (AC)** | 必须是可测试的布尔逻辑（Given-When-Then） |
| **反向约束 (Constraints)** | 禁止项：列出业务逻辑的红线（如：用户不可自删审计日志） |
| **性能界限** | 明确单次请求的最大并发处理能力 |
| **关联依赖** | 明确本需求对其他现有功能的破坏性影响 |

---

## 2. 架构设计契约（Architecture Contract）

**产出物**：`ARCHITECTURE.md`

**AI 校验逻辑**：必须包含分布式状态管理说明及伸缩信号定义。

### 契约结构要求

#### 状态属性

- 明确服务是否为 **Stateless**。如果是 **Stateful**，必须说明状态同步机制（如 Raft/Paxos）。

#### 伸缩契约（Scaling）

| 类型 | 说明 |
|:---|:---|
| **扩容指标** | 指定 HPA 触发参数（如：`Custom Metric: mq_lag > 5000`） |
| **缩容保护** | 说明在缩容时如何处理长连接排空 |

#### 容错矩阵

- **熔断方案**：针对每个下游依赖定义的 Fallback 逻辑（返回 Mock 数据、报错或重试）

---

## 3. 契约定义契约（Interface Contract）

**产出物**：`API.yaml`（OpenAPI 3.1）

**AI 校验逻辑**：所有写操作接口**必须强制**包含幂等性 Header 定义。

### 契约结构要求

#### 全局 Header

| Header | 用途 |
|:---|:---|
| `X-Idempotency-Key` | 唯一请求标识 |
| `X-Trace-Id` | 链路追踪 ID |

#### 错误代码矩阵

- 必须区分 `4xx`（客户端错误）和 `5xx`（系统重试策略）
- 数据版本：`x-version: "v1.x"` 强制语义化

---

## 4. 数据建模契约（Data Contract）

**产出物**：`DATABASE_DDL.sql` / `CONSISTENCY.md`

**AI 校验逻辑**：禁止使用外键约束，强制逻辑一致性方案。

### 契约结构要求

#### 元数据字段

每个表**强制包含**以下字段：

| 字段 | 类型 | 用途 |
|:---|:---|:---|
| `id` | — | 主键 |
| `created_at` | — | 创建时间 |
| `updated_at` | — | 更新时间 |
| `is_deleted` | — | 软删除标记 |
| `version` | — | 乐观锁版本号 |

#### 一致性描述

- 涉及跨库写操作时，必须在 `CONSISTENCY.md` 中标注：`Saga-Type: [Forward / Backward]`

#### 性能预期

- 标注每个核心 Query 的预期执行时间及覆盖的索引名称

---

## 5. TDD 驱动契约（Test Contract）

**产出物**：`TEST_SPEC.js`（或对应语言测试文件）

**AI 校验逻辑**：先于业务逻辑生成，且**必须**包含「极端边界」测试（Chaos Testing）。

### 契约结构要求

#### 红绿检查点

- 必须提供 `mock_environment.setup()` 逻辑

#### 测试覆盖矩阵

| 测试路径 | 说明 |
|:---|:---|
| **Happy Path** | 正常业务流程 |
| **Exception Path** | 包含 `401`、`403`、`500` 等异常处理断言 |
| **Distributed Path** | 模拟网络延迟或超时后的幂等重试结果 |

---

## 6. 代码实施契约（Implementation Contract）

**产出物**：`SRC_CODE`

**AI 校验逻辑**：遵循「单一职责」与「开闭原则」，**强制** OTel 埋点。

### 契约结构要求

| 规范 | 要求 |
|:---|:---|
| **埋点规范** | 每一个 Controller 或 Service 入口必须包含 `span.start()` |
| **依赖注入** | 禁止直接实例化核心业务类，必须通过 DI 容器 |
| **注释契约** | 关键算法复杂度标注（`O(n)`），且必须注明本段代码所属的 `REQ-ID` |

---

## 7. 交付审计契约（Audit Contract）

**产出物**：`SECURITY_REPORT.md` / `BENCHMARK.log`

**AI 校验逻辑**：所有漏洞必须分级（High/Medium/Low），**P99 延迟未达标禁止合并 PR**。

### 契约结构要求

| 类型 | 说明 |
|:---|:---|
| **性能基准** | 提供 10/100/1000 并发下的 Latency 曲线图链接或数据表 |
| **扫描摘要** | 自动汇总依赖库的安全版本对比 |

---

## 8. 指令执行契约（Instruction Execution）

当 AI 接收到 `/contract_verify` 指令时，**必须按照以下逻辑自检**：

| 步骤 | 动作 |
|:---:|:---|
| **核对** | 检查当前文件是否满足上述所有【契约结构要求】 |
| **阻断** | 若缺少核心字段（如 DDL 中缺少 `version`），AI **必须拒绝下一步生成**，并给出具体的契约偏离警告 |

---

## 9. 变更管理契约（Change Management Contract） 🆕

> **定位**：填补需求/架构/API/DDL 任一变更时的标准化管控空白
> **关联规范**：[VERSION_ITERATION.md](./VERSION_ITERATION.md)、[MINIMAL_CHANGE.md](./MINIMAL_CHANGE.md)

**产出物**：`CHANGE_REQUEST.yaml`、`CHANGELOG.md`、`IMPACT_ANALYSIS.md`

**AI 校验逻辑**：每次代码/文档变更必须经过影响分析、分级审批、回滚保障三道闸门。

### 契约结构要求

#### 变更申请 (CHANGE_REQUEST.yaml) 必填字段

| 字段 | 要求 |
|:---|:---|
| `cr_id` | 唯一标识：`CR-{YYYYMMDD}-{NNN}` |
| `req_id` + 版本范围 | 关联需求及版本变动（如 `REQ-AUTH-001.1.0.0 → 1.1.0.0`） |
| `change_type` | `MAJOR` / `MINOR` / `PATCH`（严格按 SemVer 规则判定） |
| `priority` | `P0-Critical` / `P1-Major` / `P2-Minor` / `P3-Trivial` |
| `impact_analysis.breaking_change` | 必须显式声明 `true` 或 `false` |
| `impact_analysis.affected_apis` | 受影响的 API 清单（含路径和兼容性说明） |
| `impact_analysis.affected_ddl` | 受影响的数据库对象清单（含 Online DDL 标记） |
| `rollback_plan.ready` | 回滚方案是否就绪的布尔值 |
| `rollback_plan.tested` | 回滚方案是否已在测试环境验证 |

#### 影响分析 (IMPACT_ANALYSIS.md) 必填章节

| 章节 | 要求 |
|:---|:---|
| 影响等级评定 | 必须输出 ISOLATED / LOCAL / CROSS-DOMAIN / GLOBAL 四级之一 |
| 代码层面影响 | 文件变更清单 + 调用链影响 + 数据流影响 |
| 接口层面影响 | API 兼容性声明（Breaking / Non-Breaking） |
| 数据层面影响 | DDL 兼容性评估 + 缓存 Key 影响 |
| 风险矩阵 | 至少包含概率、影响、缓解措施三个维度 |

---

## 10. 版本兼容性契约 (Version Compatibility Contract) 🆕

> **定位**：确保所有对外发布的变更具备完整的兼容性保障
> **关联规范**：[VERSION_COMPATIBILITY.md](./VERSION_COMPATIBILITY.md)

**产出物**：`COMPATIBILITY_MATRIX.md`、Release Notes（嵌入 CHANGELOG.md）

**AI 校验逻辑**：发布前必须完成 SemVer 正确性校验 + Breaking Change 声明 + 向后/向前兼容测试。

### 契约结构要求

#### 兼容性矩阵 (COMPATIBILITY_MATRIX.md) 必填字段

| 字段 | 要求 |
|:---|:---|
| `version` + `previous_version` | 当前版本与上一版本号 |
| `compatibility.type` | `BREAKING` 或 `NON_BREAKING`（强制二选一） |
| `breaking_changes` 列表 | type=BREAKING 时非空，每项含描述+影响API+迁移指南 |
| `deprecated_items` 列表 | 废弃项含 sunset 日期和替代方案 |
| `client_compatibility.minimum_client_version` | 最低兼容客户端版本 |
| `migration_guide` | 迁移指南文档链接（Breaking 时必填） |
| `testing_summary` | 兼容性测试通过状态及覆盖率 |

#### SemVer 自动校验规则

| 场景 | MAJOR ↑ 条件 | MINOR ↑ 条件 | PATCH ↑ 条件 |
|:---|:---|:---|:---|
| API 路径/方法变更 | ✅ 强制 | ❌ 禁止 | ❌ 禁止 |
| API 新增端点/可选参数 | ❌ 禁止 | ✅ 正确 | ⚠️ 可接受但推荐 MINOR |
| API 删除端点/响应字段 | ✅ 强制 | ❌ 禁止 | ❌ 禁止 |
| DDL 删除列/改类型(不兼容) | ✅ 强制 | ❌ 禁止 | ❌ 禁止 |
| DDL 新增列(DEFAULT NOT NULL) | ❌ 禁止 | ✅ 正确 | ⚠️ 可接受 |
| Bug 修复(行为不变) | ❌ 禁止 | ❌ 禁止 | ✅ 正确 |

> **AI 强制校验**：若检测到 Breaking Change 但版本号未升 MAJOR → **拒绝发布**并输出警告。

---

## 11. 最小化改动契约 (Minimal Change Contract) 🆕

> **定位**：将模糊的"最小化改动原则"量化为可执行的硬性约束
> **关联规范**：[MINIMAL_CHANGE.md](./MINIMAL_CHANGE.md)

**产出物**：`IMPACT_REPORT.json`、回滚预案

**AI 校验逻辑**：每次代码修改前进行预检，修改后进行扫描，确保改动粒度在可控范围内。

### 契约结构要求

#### 改动范围硬约束

| 约束项 | 上限值 | 超限处置 |
|:---|:---:|:---|
| 单 PR 修改文件数 | 20 个 | 必须 SPLIT_PR |
| 单文件新增行数 | 500 行 | 必须 SPLIT_PR 或拆分函数 |
| 单文件删除行数 | 500 行 | 同上 |
| 单次涉及模块数 | 3 个 | 必须说明跨模块必要性 |
| 单次涉及函数数 | 20 个 | 考虑重构降低耦合 |
| 单个 PR diff 大小 | 1 MB | 必须 SPLIT_PR |

#### IMPACT_REPORT.json 必填字段

| 字段类别 | 必填字段 |
|:---|:---|
| 基本信息 | `change_id`, `req_id`, `change_summary.type`, `files_changed_count` |
| 级联影响 | `cascade_impact.upstream_callers`, `downstream_dependencies`, `config_changes` |
| 兼容性 | `compatibility_assessment.breaking_change`, `backward_compatible`, `forward_compatible` |
| 回滚就绪 | `rollback_readiness.ready`, `rollback_type`, `max_recovery_time_seconds` |
| 风险评估 | `risk_assessment.overall_level`, `risks[].mitigation` |

#### 反模式检测清单

AI 在提交前**必须**检测以下反模式：

| 反模式 | 严重度 | 检测方法 | 触发动作 |
|:---|:---:|:---|:---|
| 大爆炸式提交 (>20文件) | 🔴 | 统计 diff 文件数 | **拒绝提交** |
| 顺手牵羊式改动 | 🔴 | 分析 commit 中无关变更 | **拒绝提交** |
| 无回滚准备 (P0/P1) | 🔴 | 检查 ROLLBACK_PLAN 存在性 | **阻断发布** |
| 无测试改动 | 🟠 | 对比代码变更 vs 测试变更 | WARNING |
| 全局搜索替换 | 🟠 | 检测批量文本替换操作 | WARNING + 要求确认 |

---

## 12. 灰度发布契约 (Canary Release Contract) 🆕

> **定位**：生产环境变更必须经过灰度验证，降低上线风险
> **产出物**：`CANARY_PLAN.yaml`

**AI 校验逻辑**：P0/P1 级别变更必须附带灰度计划，否则禁止直接全量发布。

### 契约结构要求

| 字段 | 要求 |
|:---|:---|
| `canary_id` | 唯一标识 |
| `change_id` | 关联的变更 ID |
| `stages[]` | 灰度阶段数组（至少 2 阶段） |
| 每阶段 `traffic_percentage` | 流量比例（递增） |
| 每阶段 `duration_minutes` | 持续时间 |
| 每阶段 `success_criteria` | 成功指标（错误率、延迟等阈值） |
| 每阶段 `rollback_trigger` | 回滚触发条件 |
| `full_release_condition` | 全量发布的条件 |
| `emergency_contacts` | 应急联系人列表 |

---

## 13. 配置管理契约 (Config Management Contract) 🆕

> **定位**：确保配置变更有迹可循、可审计、可回滚
> **产出物**：`CONFIG_DIFF.md`

**AI 校验逻辑**：配置项变更必须经过差异对比和审批。

### 契约结构要求

| 字段 | 要求 |
|:---|:---|
| `config_id` | 唯一标识 |
| `environment` | 目标环境（dev/staging/prod） |
| `changes[]` | 变更配置项列表 |
| 每项 `key` + `old_value` + `new_value` + `change_type` | 完整前后对比 |
| `sensitive_flag` | 是否为敏感配置（密码/密钥/Token） |
| `rollback_snapshot` | 变更前的配置备份 |
| `approval_record` | 审批记录 |

---

## 14. AI Agent 协作契约 (Agent Collaboration Contract) 🆕

> **定位**：定义多 Agent 系统的协作协议与通信规范
> **关联规范**：[AGENTS.md](./AGENTS.md)、[CLAUDE.md](./CLAUDE.md)

**产出物**：`AGENT_WORKFLOW.yaml`、`COMMUNICATION_LOG.json`

**AI 校验逻辑**：Agent 间通信必须遵循统一协议，协作流程必须可追溯、可审计。

### 契约结构要求

#### Agent 角色定义契约

| 字段 | 要求 |
|:---|:---|
| `role_id` | 唯一标识：`role-{NAME}` |
| `role_name` | 角色名称（Perceptor/MemoryKeeper/Reasoner/Executor/Monitor/Coordinator） |
| `capabilities[]` | 角色具备的技能列表 |
| `required_models[]` | 支持的 AI 模型列表 |
| `quality_gates[]` | 质量校验指标 |

#### 消息通信契约

| 字段 | 要求 |
|:---|:---|
| `message_id` | 唯一标识：`msg-{UUID}` |
| `trace_id` | 分布式追踪 ID |
| `from_role` | 发送方角色 |
| `to_role` | 接收方角色 |
| `priority` | `P0` / `P1` / `P2` / `P3` |
| `method` | 调用方法名 |
| `params` | 参数对象（JSON） |
| `timestamp` | 发送时间 |
| `timeout_ms` | 超时时间 |

#### 响应消息契约

| 字段 | 要求 |
|:---|:---|
| `status` | `SUCCESS` / `FAILED` / `TIMEOUT` |
| `result` | 结果数据（成功时） |
| `error` | 错误信息（失败时） |
| `metrics.execution_time_ms` | 执行耗时 |
| `metrics.quality_score` | 质量评分 |

#### 工作流定义契约

| 字段 | 要求 |
|:---|:---|
| `workflow_id` | 唯一标识 |
| `name` | 工作流名称 |
| `version` | 版本号 |
| `stages[]` | 阶段数组 |
| 每阶段 `name` + `role` + `skills[]` + `next` | 阶段配置 |
| `error_handling` | 错误处理策略 |
