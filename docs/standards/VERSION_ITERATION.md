# VERSION_ITERATION.md - 需求版本迭代管理规范

> **定位**：填补 AI_GOVERNANCE.md 在需求变更、版本演进、变更传播方面的能力空白
> **适用范围**：所有 AI Agent 在处理需求变更、版本迭代时必须强制遵循
> **关联文件**：[AI_GOVERNANCE.md](./AI_GOVERNANCE.md)、[ENGINEERING_CONTRACTS.md](./ENGINEERING_CONTRACTS.md)、[AI_CONSTRAINTS.md](./AI_CONSTRAINTS.md)
> **版本**：v1.0
> **生效日期**：2026-04-29

---

## 1. 版本号语义化体系

### 1.1 需求版本号格式

```
REQ-{模块缩写}-{序号}.{MAJOR}.{MINOR}.{PATCH}
```

**字段说明**：

| 字段 | 格式 | 示例 | 说明 |
|:---|:---|:---|:---|
| 模块缩写 | 3-4位大写字母 | `AUTH` / `ORDER` / `PAYM` | 业务模块标识 |
| 序号 | 3位数字，从001递增 | `001` / `002` | 同模块内需求顺序 |
| MAJOR | 整数 | `1` | 需求重构或方向性变更 |
| MINOR | 整数 | `2` | 新增功能点或验收标准调整 |
| PATCH | 整数 | `0` | 文案修正、错别字修复 |

**完整示例**：
- `REQ-AUTH-001.1.0.0` — 初始版本
- `REQ-AUTH-001.1.1.0` — 新增手机号登录功能点
- `REQ-AUTH-001.1.1.1` — 修正登录接口描述文案
- `REQ-AUTH-001.2.0.0` — 登录模块整体重构（支持多因素认证）

### 1.2 版本号递增规则

| 变更场景 | 版本动作 | 示例 |
|:---|:---|:---|
| 需求目标/方向发生根本性变化 | MAJOR + 1, MINOR=0, PATCH=0 | `1.1.3` → `2.0.0` |
| 新增功能点、调整验收标准 | MINOR + 1, PATCH=0 | `1.1.0` → `1.2.0` |
| 文案修正、格式调整、注释更新 | PATCH + 1 | `1.1.0` → `1.1.1` |

### 1.3 关联文档版本联动规则

当 REQ 版本升级时，以下文档**必须**同步升级或评估是否需要升级：

| REQ 变更类型 | ARCH 版本动作 | API 版本动作 | DDL 版本动作 | TEST 版本动作 |
|:---|:---|:---|:---|:---|
| **MAJOR ↑** | 必须 REVIEW 并升级 | 必须 REVIEW 并升级 | 必须 MIGRATE（可能需数据迁移脚本） | 必须 REWRITE |
| **MINOR ↑** | 建议 UPDATE | 必须 UPDATE | 建议 ALTER（加列/索引） | 必须 UPDATE |
| **PATCH ↑** | 无需变动 | 无需变动 | 无需变动 | 无需变动 |

> **AI 强制校验**：执行任何文档版本升级前，必须检查关联文档的版本依赖关系，确保无循环依赖或版本倒挂。

---

## 2. 变更控制流程 (Change Control Process)

### 2.1 变更分级标准

| 级别 | 定义 | 审批人 | 观察期 | 回滚方案要求 |
|:---|:---|:---|:---|:---|
| **P0-Critical** | 影响线上核心链路、涉及数据结构变更、涉及安全漏洞修复 | CTO + 架构委员会（≥ 2人审批） | 72h 灰度观察 | 必须提供并测试验证 |
| **P1-Major** | 新功能上线、API 接口变更、配置项新增/删除 | 技术负责人 + 安全审核 | 24h 灰度观察 | 必须提供 |
| **P2-Minor** | Bug 修复、性能优化、日志优化 | 组内 Reviewer（≥ 1人） | 即时发布（监控 2h） | 建议提供 |
| **P3-Trivial** | 文档更新、注释修改、代码格式化 | 自助提交（CI 自动检查） | 即时发布 | 无需 |

### 2.2 变更申请模板 (CR - Change Request)

每次需求变更必须产出 `CHANGE_REQUEST.yaml`：

```yaml
change_request:
  cr_id: "CR-20260429-001"
  req_id: "REQ-AUTH-001"
  req_version_from: "1.0.0"
  req_version_to: "1.1.0"
  change_type: MINOR  # MAJOR / MINOR / PATCH
  priority: P1        # P0 / P1 / P2 / P3

  change_summary: "新增手机号+验证码登录方式"

  change_details:
    - item: "新增 SMS 验证码发送接口"
      affected_files:
        - "src/controller/AuthController.java"
        - "src/service/SmsService.java"
    - item: "用户表新增 phone 字段"
      affected_files:
        - "sql/V1.1__add_phone_column.sql"
    - item: "登录接口增加 sms_login 模式"
      affected_files:
        - "api/auth.yaml"

  impact_analysis:
    breaking_change: false
    affected_apis:
      - path: "POST /api/v1/auth/login"
        impact: "请求体新增 login_type 字段（可选）"
      - path: "POST /api/v1/auth/sms/send"
        impact: "全新接口，无兼容问题"
    affected_ddl:
      - table: "users"
        change: "ADD COLUMN phone VARCHAR(20) DEFAULT NULL"
        online_ddl_required: true  # 大表需要 Online DDL 工具
    affected_tests:
      - "TC-AUTH-001 至 TC-AUTH-005 需扩展 SMS 场景"
      - "新增 TC-AUTH-SMS-001 至 TC-AUTH-SMS-005"
    affected_config:
      - "sms.provider=aliyun"
      - "sms.template_code=SMS_123456"
    downstream_services:
      - service: "user-service"
        impact: "需要适配新的登录模式"
      - service: "risk-control"
        impact: "需要识别短信登录的风险特征"

  rollback_plan:
    ready: true
    steps:
      - "回滚 SQL: ALTER TABLE users DROP COLUMN phone;"
      - "回滚代码: git revert <commit-hash>"
      - "回滚配置: 恢复配置文件备份"
    tested: true          # 回滚方案已在测试环境验证
    max_recovery_time: "5min"  # 最大恢复时间

  reviewer:
    - name: "tech-lead"
      role: "技术负责人"
      decision: null     # APPROVED / REJECTED / null(待审)
      comment: null
    - name: "security-reviewer"
      role: "安全审核"
      decision: null
      comment: null

  status: PENDING       # PENDING / APPROVED / REJECTED / DEPLOYING / DEPLOYED / ROLLED_BACK
  created_at: "2026-04-29T10:00:00Z"
  updated_at: "2026-04-29T10:00:00Z"
```

### 2.3 变更审批工作流

```mermaid
flowchart TD
    A[发起变更申请] --> B{自动预检}
    B -->|通过| C[生成影响分析报告]
    B -->|不通过| D[返回补充信息]
    D --> A
    
    C --> E{变更级别?}
    
    E -->|P0| F[架构委员会评审<br/>CTO + ≥2 架构师]
    E -->|P1| G[技术负责人 + 安全部审核]
    E -->|P2| H[组内 Code Review]
    E -->|P3| I[CI 自动检查]
    
    F --> J{审批结果?}
    G --> J
    H --> J
    I --> J
    
    J -->|APPROVED| K[进入发布队列]
    J -->|REJECTED| L[记录拒绝原因<br/>可修订后重新提交]
    L --> A
    
    K --> M[执行灰度发布]
    M --> N{观察期监控}
    N -->|指标正常| O[全量发布]
    N -->|指标异常| P[触发回滚]
    P --> Q[执行回滚计划]
    Q --> R[生成事故报告]
    
    O --> S[标记为 DEPLOYED]
```

---

## 3. 变更影响分析矩阵 (Impact Analysis Matrix)

### 3.1 AI 强制执行的扫描检查清单

在执行任何变更前，AI Agent **必须**运行以下自动化检查：

#### 改动前预检 (Pre-change Checklist)

```
□ 确认变更目标：本次变更要解决的具体问题是什么？（对应 REQ-ID）
□ 确认变更边界：哪些文件/函数/接口**不需要**修改？
□ 确认变更级别：P0/P1/P2/P3 分级是否正确？
□ 确认已有测试：是否存在会被此改动破坏的现有测试用例？
□ 确认依赖影响：是否有其他团队/系统依赖被变更的部分？
```

#### 改动后扫描 (Post-change Scan)

```
□ 调用图分析(Call Graph)：修改的函数被哪些上游调用者依赖？
□ 数据流分析(Data Flow)：修改的字段/DTO 是否流向其他服务/存储？
□ 配置检查(Config)：是否引入了新的环境变量或配置项？
□ 依赖检查(Dependency)：是否新增或升级了第三方库？
□ 测试覆盖(Test)：是否需要新增/修改单元测试和集成测试？
□ 文档同步(Document)：PRD/API/ARCH 文档是否需要同步更新？
□ 安全扫描(Security)：新代码是否存在注入/XSS/权限等安全隐患？
```

#### 影响面量化评估

```
□ 受影响的微服务数量：____ 个
□ 受影响的 API 接口数量：____ 个
□ 受影响的数据库表数量：____ 个
□ 受影响的测试用例数量：____ 个
□ 受影响的配置文件数量：____ 个
□ 下游消费者通知状态：☐已通知 ☐无需通知 ☐待通知
```

### 3.2 影响等级评定矩阵

| 影响等级 | 判定条件 | 处置措施 | 审批要求 |
|:---|:---|:---|:---|
| **全局影响 (GLOBAL)** | ≥ 3 个微服务受影响 或 涉及核心公共组件 | 必须召开架构评审会 + 全量回归测试 | 架构委员会 |
| **跨域影响 (CROSS-DOMAIN)** | 2 个微服务受影响 或 涉及共享数据库 | 技术负责人审批 + 跨域协调会议 | 技术负责人 + 对方 TL |
| **局部影响 (LOCAL)** | 仅单服务内部变更（不含公共库） | 组内 Code Review 即可 | 组内 Reviewer |
| **无级联影响 (ISOLATED)** | 仅工具类/测试/文档变更 | 自助提交 + CI 检查 | CI 自动 |

### 3.3 影响分析报告输出格式

每次变更必须产出 `IMPACT_ANALYSIS.md`：

```markdown
# 影响分析报告

## 基本信息
- **CR-ID**: CR-20260429-001
- **REQ-ID**: REQ-AUTH-001.1.0.0 → 1.1.0.0
- **变更类型**: MINOR
- **分析时间**: 2026-04-29T12:00:00Z
- **分析 Agent**: ai-agent-coder-v2

## 变更摘要
[简要描述本次变更的内容]

## 影响范围

### 代码层面
| 文件路径 | 变更类型 | 影响说明 |
|:---|:---|:---|

### 接口层面
| API 路径 | 变更类型 | 兼容性影响 |
|:---|:---|:---|

### 数据层面
| 数据库对象 | 变更类型 | 兼容性影响 |
|:---|:---|:---|

### 服务层面
| 服务名称 | 影响程度 | 需要的动作 |
|:---|:---|:---|

## 风险评估
| 风险项 | 概率 | 影响 | 缓解措施 |
|:---|:---|:---|:---|

## 结论
- **影响等级**: LOCAL / CROSS-DOMAIN / GLOBAL
- **建议操作**: PROCEED / SPLIT_CR / ESCALATE
- ** Breaking Change**: 是 / 否
```

---

## 4. 需求生命周期状态机

### 4.1 状态定义

| 状态 | 编码 | 说明 | 可转换到的状态 |
|:---|:---|:---|:---|
| **草稿** | `DRAFT` | 需求初稿，尚未提交评审 | REVIEWING |
| **评审中** | `REVIEWING` | 已提交，等待评审 | APPROVED, REJECTED |
| **已批准** | `APPROVED` | 评审通过，可以开始开发 | DEVELOPING, SUPERSEDED |
| **开发中** | `DEVELOPING` | 正在编码实现 | TESTING, REVIEWING(返回修改) |
| **测试中** | `TESTING` | 已提测，进行验证 | RELEASED, DEVELOPING(Bug修复) |
| **已发布** | `RELEASED` | 已上线运行 | DEPRECATED, SUPERSEDED |
| **已废弃** | `DEPRECATED` | 不再维护，保留归档 | (终态) |
| **被替代** | `SUPERSEDED` | 被新版本需求替代 | (终态) |
| **已拒绝** | `REJECTED` | 评审未通过 | DRAFT(重新修改) |

### 4.2 状态流转图

```mermaid
stateDiagram-v2
    [*] --> DRAFT: 创建需求
    
    DRAFT --> REVIEWING: 提交评审
    
    REVIEWING --> APPROVED: 评审通过
    REVIEWING --> REJECTED: 评审拒绝
    REVIEWING --> DRAFT: 需要补充信息
    
    REJECTED --> DRAFT: 修订后重新提交
    
    APPROVED --> DEVELOPING: 开始开发
    APPROVED --> SUPERSEDED: 被新版本替代
    
    DEVELOPMENT --> TESTING: 开发完成提测
    DEVELOPMENT --> REVIEWING: 返回修改
    
    TESTING --> RELEASED: 测试通过上线
    TESTING --> DEVELOPMENT: Bug 返工
    
    RELEASED --> DEPRECATED: 进入废弃流程
    RELEASED --> SUPERSEDED: 被新版替代
    
    DEPRECATED --> [*]: 归档清理
    SUPERSEDED --> [*]: 归档清理
```

### 4.3 状态转换约束

| 转换路径 | 前置条件 | 必须产出物 | 附加约束 |
|:---|:---|:---|:---|
| DRAFT → REVIEWING | PRD 填写完整 | PRD.md 初稿 | 反向约束已填写 |
| REVIEWING → APPROVED | 所有评审者通过 | 评审记录 | 至少 2 人签字(P0/P1) |
| APPROVED → DEVELOPING | 有分配的开发者 | 任务拆分 | 关联到 Sprint |
| DEVELOPING → TESTING | 单元测试通过 | TEST_SPEC.js | 覆盖率 ≥ 90% |
| TESTING → RELEASED | 全部 TC 通过 | 发布包 + CHANGELOG | P0/P1 需灰度 |
| RELEASED → DEPRECATED | 替代方案就绪 | 废弃公告 | 日落期 ≥ 90 天 |

---

## 5. 变更日志规范 (CHANGELOG)

### 5.1 格式要求

每个需求的每次版本迭代必须维护 `CHANGELOG.md`：

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-04-29

### Added
- 新增手机号+验证码登录方式 (`REQ-AUTH-001`)
- 新增短信验证码发送接口 POST `/api/v1/auth/sms/send`
- 用户表新增 `phone` 字段

### Changed
- 登录接口 `POST /api/v1/auth/login` 请求体新增可选字段 `login_type`
- 认证策略工厂增加 SmsAuthHandler 实现

### Deprecated
- （无）

### Removed
- （无）

### Fixed
- 修复登录超时时间配置未生效的问题 (#123)

### Security
- 验证码增加频率限制（每分钟最多 3 次，每天最多 10 次）

---

## [1.0.0] - 2026-04-15

### Added
- 初始版本：用户名密码登录功能
```

### 5.2 分类标签说明

| 标签 | 含义 | 使用场景 |
|:---|:---|:---|
| `Added` | 新增功能 | 新接口、新字段、新特性 |
| `Changed` | 现有功能变更 | 行为变化、参数调整（兼容） |
| `Deprecated` | 已废弃但未移除 | 即将移除的功能，标注替代方案 |
| `Removed` | 已移除的功能 | 不兼容删除（Breaking Change） |
| `Fixed` | Bug 修复 | 问题修复 |
| `Security` | 安全相关 | 安全补丁、加固措施 |

---

## 6. 强制交付物清单

### 6.1 按变更级别要求的交付物

| 交付物 | P0-Critical | P1-Major | P2-Minor | P3-Trivial | 模板文件 |
|:---|:---|:---|:---|:---|:---|
| `CHANGELOG.md` | ✅ 强制 | ✅ 强制 | ✅ 强制 | ⚠️ 建议 | [CHANGELOG_TEMPLATE.md](./templates/CHANGELOG_TEMPLATE.md) |
| `CHANGE_REQUEST.yaml` | ✅ 强制 | ✅ 强制 | ✅ 强制 | ❌ 无需 | (见 2.2 节) |
| `IMPACT_ANALYSIS.md` | ✅ 强制 | ✅ 强制 | ⚠️ 建议 | ❌ 无需 | [IMPACT_ANALYSIS_TEMPLATE.md](./templates/IMPACT_ANALYSIS_TEMPLATE.md) |
| `ROLLBACK_PLAN.{sql\|sh\|md}` | ✅ 强制 | ✅ 强制 | ⚠️ 建议 | ❌ 无需 | [ROLLBACK_PLAN_TEMPLATE.md](./templates/ROLLBACK_PLAN_TEMPLATE.md) |
| `COMPATIBILITY_MATRIX.md` | ✅ 强制 | ✅ 强制（如有API/DDL变更） | ❌ 无需 | ❌ 无需 | 见 VERSION_COMPATIBILITY.md |

### 6.2 交付物完整性自检

AI Agent 在完成变更后，**必须**执行以下自检：

```
□ CHANGELOG.md 已按 Keep a Changelog 格式编写
□ CHANGE_REQUEST.yaml 所有必填字段已填充
□ IMPACT_ANALYSIS.md 包含完整的代码/接口/数据/服务四层分析
□ ROLLBACK_PLAN 已编写并在测试环境验证通过
□ 如有 Breaking Change，COMPATIBILITY_MATRIX 已声明
□ 所有交付物的 REQ-ID 和版本号一致
□ 变更相关的代码已提交并关联 CR-ID
```

---

## 7. 与现有规范的集成关系

### 7.1 与 AI_GOVERNANCE.md 的集成

本规范作为 **横向贯穿阶段**，嵌入原有 7 阶段生命周期：

| 原阶段 | 本规范介入点 | 强制动作 |
|:---|:---|:---|
| 1. 需求解析 | REQ 创建时 | 分配初始版本号 v1.0.0 |
| 2. 架构设计 | ARCH 产出生成时 | 关联 REQ 版本号 |
| 3. 契约定义 | API 产出生成时 | 检查 API 版本与 REQ 版本的联动 |
| 4. 数据建模 | DDL 产出生成时 | 评估 Schema 变更的兼容性 |
| 5. TDD驱动 | 测试用例设计时 | 标注测试覆盖的 REQ 版本 |
| 6. 代码实现 | 每次代码修改时 | 生成 CHANGE_REQUEST + IMPACT_ANALYSIS |
| 7. 交付审计 | 发布前最终检查 | 校验所有交付物版本一致性 |

### 7.2 与 ENGINEERING_CONTRACTS.md 的集成

本规范补充了以下缺失契约：

| 本规范章节 | 补充的契约 | 契约类型 |
|:---|:---|:---|
| 第 2 节 | 变更管理契约 (Change Management Contract) | 🆕 新增 |
| 第 3 节 | 影响分析契约 (Impact Analysis Contract) | 🆕 新增 |
| 第 4 节 | 生命周期管理契约 (Lifecycle Contract) | 🆕 新增 |

### 7.3 与 AI_CONSTRAINTS.md 的集成

本规范触发以下新增约束：

| 约束编号 | 约束名称 | 触发条件 |
|:---|:---|:---|
| BLIND-01 补充 | 变更传播约束 | REQ 版本升级时自动触发关联文档检查 |
| BLIND-02 补充 | 版本一致性约束 | 任意文档版本变更时触发交叉校验 |
| BLIND-03 补充 | 兼容性断言约束 | 发布前强制声明 Breaking/Non-Breaking |

---

## 8. AI 执行指令集

### 指令：`[VERSION-CHECK]`

> **触发时机**：AI Agent 准备修改任何已有需求/架构/API/DDL/Test 文档时
>
> **执行逻辑**：
> 1. 解析当前文件的版本号
> 2. 检查关联文档的版本号
> 3. 判断变更类型（MAJOR/MINOR/PATCH）
> 4. 生成交付物清单（CHANGELOG / CR / IMPACT / ROLLBACK）
> 5. 若版本存在冲突或倒挂，**拒绝执行**并输出警告

### 指令：`[IMPACT-SCAN]`

> **触发时机**：AI Agent 完成代码修改后、提交前
>
> **执行逻辑**：
> 1. 扫描所有改动的文件
> 2. 分析调用图和数据流
> 3. 评定影响等级（LOCAL/CROSS-DOMAIN/GLOBAL）
> 4. 输出 IMPACT_ANALYSIS.md
> 5. 若影响等级为 GLOBAL 且无架构师审批记录，**阻塞提交**

### 指令：`[CHANGELOG-GEN]`

> **触发时机**：每次变更完成后
>
> **执行逻辑**：
> 1. 对比变更前后差异
> 2. 自动分类（Added/Changed/Fixed/...）
> 3. 按 Keep a Changelog 格式生成条目
> 4. 更新 CHANGELOG.md

---

## 9. 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|:---|:---|:---|:---|
| v1.0 | 2026-04-29 | 初始版本，定义需求版本迭代完整管理体系 | System |
