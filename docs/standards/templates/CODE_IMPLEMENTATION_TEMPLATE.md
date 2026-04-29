# CODE_IMPLEMENTATION_TEMPLATE.md - 代码实现阶段模板

> **适用阶段**：代码实现阶段（阶段6）  
> **产出物标识**：`SRC_CODE/`、`DOCKERFILE`、`IMPLEMENTATION_REPORT.md`  
> **关联文件**：[MINIMAL_CHANGE.md](../MINIMAL_CHANGE.md) | [AI_CODE_REVIEW_CHECKLIST.md](./AI_CODE_REVIEW_CHECKLIST.md) | [TEST_SPEC_TEMPLATE.md](./TEST_SPEC_TEMPLATE.md)  
> **强制程度**：**强制** — 所有代码实现必须遵循本模板

---

## 1. 实现基本信息

| 字段 | 值 |
|:---|:---|
| 需求编号 | REQ-XXX |
| 关联架构文档 | ARCHITECTURE.md |
| 关联 API 契约 | API.yaml |
| 关联数据模型 | DATABASE_DDL.sql |
| 关联测试规范 | TEST_SPEC.js |
| 实现者 | Agent/人工 |
| AI 模型 | Claude 3 Opus / GPT-4 / CodeX |
| 改动等级 | ISOLATED / LOCAL / GLOBAL |

---

## 2. 改动前预检 (MINIMAL-CHECK)

> 遵循 [MINIMAL_CHANGE.md](../MINIMAL_CHANGE.md) §8 `[MINIMAL-CHECK]` 指令

| 预检项 | 结果 | 说明 |
|:---|:---|:---|
| 改动范围评估 | ☐ | ISOLATED / LOCAL / REGIONAL / GLOBAL |
| 多方案对比 | ☐ | 至少评估 2 个方案，选择最小改动 |
| 依赖影响分析 | ☐ | 列出受影响的模块/服务 |
| 回滚可行性 | ☐ | 确认回滚路径存在 |
| 兼容性声明 | ☐ | Breaking / Non-Breaking |

---

## 3. 代码实现规范

### 3.1 代码结构要求

| 规范项 | 要求 | 校验方式 |
|:---|:---|:---|
| 目录结构 | 遵循 Clean Architecture 分层 | Lint + 人工 |
| 依赖注入 | 所有依赖通过 DI 容器注入 | 代码审查 |
| 配置管理 | 环境变量 / 配置中心，禁止硬编码 | 静态分析 |
| 错误处理 | 统一错误码 + 结构化错误响应 | 代码审查 |
| 日志规范 | OTel 埋点 + 结构化 JSON 日志 | Lint + 代码审查 |

### 3.2 代码质量标准

| 指标 | 目标值 | 校验方式 |
|:---|:---|:---|
| 函数长度 | ≤ 50 行 | Lint 规则 |
| 圈复杂度 | ≤ 10 | Lint 规则 |
| 嵌套深度 | ≤ 4 层 | Lint 规则 |
| 参数数量 | ≤ 5 个 | Lint 规则 |
| 测试覆盖率 | 核心链路 ≥ 90% | 覆盖率工具 |
| Lint 通过率 | 100% | CI 自动 |
| 类型检查 | 零错误 | CI 自动 |

### 3.3 安全编码要求

| 要求 | 说明 | 校验方式 |
|:---|:---|:---|
| 输入校验 | 所有外部输入必须校验 | SAST + 代码审查 |
| 输出转义 | 所有输出必须转义 | SAST + 代码审查 |
| 参数化查询 | 禁止 SQL 拼接 | SAST |
| 密钥管理 | 禁止硬编码，使用 Vault/KMS | Gitleaks |
| 最小权限 | 服务账号最小权限原则 | 代码审查 |

---

## 4. 改动后扫描 (SCOPE-SCAN)

> 遵循 [MINIMAL_CHANGE.md](../MINIMAL_CHANGE.md) §8 `[SCOPE-SCAN]` 指令

| 扫描项 | 结果 | 说明 |
|:---|:---|:---|
| Call Graph 变更 | ☐ | 列出受影响的调用链 |
| Data Flow 变更 | ☐ | 列出受影响的数据流 |
| 影响等级评定 | ☐ | ISOLATED / LOCAL / REGIONAL / GLOBAL |
| 反模式检测 | ☐ | [ANTI-PATTERN-DETECT] 结果 |
| 改动文件数 | ☐ | ≤ 20 文件/PR |

---

## 5. AI 代码审查 (AI_CODE_REVIEW_CHECKLIST)

> 遵循 [AI_CODE_REVIEW_CHECKLIST.md](./AI_CODE_REVIEW_CHECKLIST.md)

| 审查类别 | 审查项数 | 通过数 | 失败数 |
|:---|:---|:---|:---|
| A 类 — AI 专属项 | 14 | ☐ | ☐ |
| B 类 — 通用质量项 | 18 | ☐ | ☐ |
| C 类 — 业务逻辑项 | 5 | ☐ | ☐ |

---

## 6. 交付物清单

| 交付物 | 路径 | 状态 |
|:---|:---|:---|
| 源代码 | `src/` | ☐ |
| 单元测试 | `tests/unit/` | ☐ |
| 集成测试 | `tests/integration/` | ☐ |
| Dockerfile | `Dockerfile` | ☐ |
| 配置文件 | `config/` | ☐ |
| 迁移脚本 | `migrations/` | ☐ |
| 实现报告 | `IMPLEMENTATION_REPORT.md` | ☐ |

---

## 7. 质量闸门检查清单

| # | 检查项 | 通过标准 | 结果 |
|:---:|:---|:---|:---:|
| 1 | 编译通过 | 零错误零警告 | ☐ |
| 2 | 单元测试通过 | 100% 通过 | ☐ |
| 3 | 测试覆盖率达标 | 核心链路 ≥ 90% | ☐ |
| 4 | Lint 通过 | 零警告 | ☐ |
| 5 | 类型检查通过 | 零错误 | ☐ |
| 6 | 安全扫描通过 | 零高危漏洞 | ☐ |
| 7 | 改动范围合规 | ≤ 20 文件/PR | ☐ |
| 8 | 反模式检测通过 | 零反模式 | ☐ |
| 9 | AI 代码审查通过 | A/B/C 类全部 PASS | ☐ |
| 10 | 兼容性校验通过 | 无未声明 Breaking | ☐ |
| 11 | 回滚预案就绪 | P0/P1 必须有 | ☐ |
| 12 | OTel 埋点完整 | 关键路径全覆盖 | ☐ |

---

**文档结束** | 本模板遵循 [MINIMAL_CHANGE.md](../MINIMAL_CHANGE.md) 的最小化改动原则和 [AI_CONSTRAINTS.md](../AI_CONSTRAINTS.md) 的安全护栏标准 |
