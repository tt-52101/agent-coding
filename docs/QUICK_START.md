# Quick Start — AIGC-SDLC 工业化开发矩阵快速上手指南

> **适用对象**：首次接触本规范体系的开发者 / AI Agent  
> **预计耗时**：30 分钟  
> **目标**：通过一个完整的「用户注册」需求，演示从需求解析到交付审计的全流程

---

## 0. 前置准备

| 准备项 | 说明 |
|:---|:---|
| 阅读核心规范 | 至少阅读 AI_GOVERNANCE.md §1 和 AI_CONSTRAINTS.md §1-§3 |
| 安装工具链 | Git + Node.js 20+ + Docker |
| 启用 Pre-commit | `pre-commit install` |

---

## 1. 需求解析（阶段1）

### 示例需求

> "实现用户注册功能，支持邮箱和手机号注册，注册后发送验证码"

### 操作步骤

```
① 分配 REQ-ID：REQ-001
② 分配初始版本号：v0.1.0
③ 填写 PRD_TEMPLATE.md
④ 提取反向约束
```

### 产出物

- `PRD.md` — 包含功能需求清单、反向约束、用户故事
- `USER_STORY.json` — 结构化用户故事

### 反向约束示例

| 约束 | 说明 |
|:---|:---|
| 不支持第三方登录 | 仅邮箱/手机号 |
| 不收集非必要信息 | 仅用户名+密码+联系方式 |
| 密码不明文存储 | 必须使用 bcrypt |

---

## 2. 变更管理（阶段1.5）

### 操作步骤

```
① 填写 CHANGE_REQUEST.yaml（P2 级别 — 新功能）
② 评估影响范围（ISOLATED — 新增模块）
③ 无需 IMPACT_ANALYSIS（P2 级别建议但不强制）
```

### 产出物

- `CHANGE_REQUEST.yaml`

---

## 3. 架构设计（阶段2）

### 操作步骤

```
① 填写 ARCHITECTURE_TEMPLATE.md
② 设计系统拓扑图
③ 定义伸缩契约和容错矩阵
```

### 产出物

- `ARCHITECTURE.md`
- `DEPLOY.yaml`

### 关键决策

| 决策 | 选择 | 理由 |
|:---|:---|:---|
| 架构风格 | 微服务 | 独立部署、独立扩展 |
| 通信协议 | gRPC + REST | 内部 gRPC，外部 REST |
| 数据库 | PostgreSQL | ACID + JSON 支持 |

---

## 4. 契约定义（阶段3）

### 操作步骤

```
① 填写 API_SPEC_TEMPLATE.md
② 定义 OpenAPI 3.1 规范
③ 定义幂等性 Header
④ 声明兼容性：Non-Breaking（新增 API）
```

### 产出物

- `API.yaml`

### API 示例

```yaml
/api/v1/users/register:
  post:
    summary: 用户注册
    x-idempotency-key: true
    requestBody:
      type: object
      properties:
        username: { type: string }
        email: { type: string, format: email }
        phone: { type: string }
        password: { type: string, format: password }
    responses:
      201: { description: 注册成功 }
      409: { description: 用户已存在 }
```

---

## 5. 数据建模（阶段4）

### 操作步骤

```
① 填写 DATA_MODEL_TEMPLATE.md
② 设计 users 表
③ 定义 CAP 取舍：CP（一致性优先）
④ 设计索引
```

### 产出物

- `DATABASE_DDL.sql`
- `CONSISTENCY.md`

---

## 6. TDD 驱动（阶段5）

### 操作步骤

```
① 填写 TEST_SPEC_TEMPLATE.md
② 先写必败测试（Red）
③ 覆盖三色路径：Happy / Exception / Edge Case
④ 目标覆盖率 ≥ 90%
```

### 产出物

- `TEST_SPEC.js`

### 测试用例示例

| 路径 | 用例 | 预期结果 |
|:---|:---|:---|
| Happy | 邮箱注册成功 | 201 + 验证码发送 |
| Happy | 手机号注册成功 | 201 + 验证码发送 |
| Exception | 重复邮箱注册 | 409 |
| Exception | 无效邮箱格式 | 400 |
| Edge Case | 密码最短长度 | 400 |

---

## 7. 代码实现（阶段6）

### 操作步骤

```
① 执行 [MINIMAL-CHECK] — 评估改动范围
② 编写代码（遵循 CODE_IMPLEMENTATION_TEMPLATE.md）
③ 执行 [SCOPE-SCAN] — 改动后扫描
④ 执行 [ANTI-PATTERN-DETECT] — 反模式检测
⑤ 填写 AI_CODE_REVIEW_CHECKLIST.md
```

### 产出物

- `src/` — 源代码
- `tests/` — 测试代码
- `Dockerfile`

---

## 8. 交付审计（阶段7）

### 操作步骤

```
① 填写 AUDIT_REPORT_TEMPLATE.md
② 安全扫描（OWASP Top 10）
③ 性能基准测试（P99 < 200ms）
④ 兼容性校验（[COMPAT-CHECK]）
⑤ 回滚就绪检查（[ROLLBACK-VERIFY]）
```

### 产出物

- `SECURITY_REPORT.md`
- `BENCHMARK.log`

---

## 9. 版本发布

### 操作步骤

```
① 执行 [SEMVER-AUTO] — 自动建议版本号 v0.1.0 → v0.1.0（新功能，Non-Breaking）
② 填写 CHANGELOG_TEMPLATE.md
③ 灰度发布（4 阶段策略）
④ 完成交付审计
```

---

## 全流程产出物总览

| 阶段 | 产出物 | 模板 |
|:---|:---|:---|
| 1 需求解析 | PRD.md, USER_STORY.json | PRD_TEMPLATE.md |
| 1.5 变更管理 | CHANGE_REQUEST.yaml | CHANGELOG_TEMPLATE.md |
| 2 架构设计 | ARCHITECTURE.md, DEPLOY.yaml | ARCHITECTURE_TEMPLATE.md |
| 3 契约定义 | API.yaml | API_SPEC_TEMPLATE.md |
| 4 数据建模 | DATABASE_DDL.sql, CONSISTENCY.md | DATA_MODEL_TEMPLATE.md |
| 5 TDD驱动 | TEST_SPEC.js | TEST_SPEC_TEMPLATE.md |
| 6 代码实现 | src/, tests/, Dockerfile | CODE_IMPLEMENTATION_TEMPLATE.md |
| 7 交付审计 | SECURITY_REPORT.md, BENCHMARK.log | AUDIT_REPORT_TEMPLATE.md |

---

**指南结束** | 本指南覆盖了 SDLC 全流程的 8 个阶段，每个阶段都有明确的操作步骤和产出物 |
