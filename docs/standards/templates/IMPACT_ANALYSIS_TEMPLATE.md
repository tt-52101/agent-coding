# IMPACT_ANALYSIS_TEMPLATE.md - 变更影响分析报告模板

> **适用阶段**：所有阶段（每次需求变更时产出）
> **产出物标识**：`IMPACT_ANALYSIS.md`
> **关联文件**：`CHANGE_REQUEST.yaml`、`MINIMAL_CHANGE.md`
> **强制程度**：P0/P1 级别变更 **强制**；P2/P3 级别 **建议**

---

# 影响分析报告

## 1. 基本信息

| 字段 | 内容 |
|:---|:---|
| **报告 ID** | `IMPACT-{YYYYMMDD}-{NNN}` |
| **关联 CR-ID** | `CR-{YYYYMMDD}-{NNN}` |
| **关联 REQ-ID** | `REQ-{MODULE}-{NNN}.{FROM_VERSION} → {TO_VERSION}` |
| **变更类型** | `MAJOR` / `MINOR` / `PATCH` |
| **变更级别** | `P0-Critical` / `P1-Major` / `P2-Minor` / `P3-Trivial` |
| **分析时间** | `YYYY-MM-DDTHH:mm:ssZ` |
| **分析 Agent** | `{agent-id}` |
| **分析版本** | `v1.0` |

---

## 2. 变更摘要

### 2.1 变更概述

> 用 2-3 句话简要描述本次变更的内容、目的和范围。

{在此填写变更概述}

### 2.2 变更目标

| 目标 ID | 目标描述 | 对应 REQ 条目 |
|:---|:---|:---|
| OBJ-1 | {目标描述} | `REQ-{ID}-{NNN}` |
| OBJ-2 | {目标描述} | `REQ-{ID}-{NNN}` |

---

## 3. 影响范围分析

### 3.1 代码层面影响

#### 文件变更清单

| # | 文件路径 | 变更类型 | 新增行 | 删除行 | 修改函数/类 | 变更原因 |
|:---:|:---|:---:|:---:|:---:|:---|:---|
| 1 | `{path/to/file.java}` | MODIFY / ADD / DELETE | {N} | {N} | `{funcName()}` | {原因} |
| 2 | `{path/to/file.java}` | MODIFY / ADD / DELETE | {N} | {N} | `{funcName()}` | {原因} |

**统计汇总**：
- 总文件数：{N} 个（新增 {N} / 修改 {N} / 删除 {N}）
- 总代码行数：+{N} / -{N}（净增/减 {N} 行）
- 涉及函数/方法：{N} 个
- 涉及模块：{N} 个

#### 调用链影响 (Call Graph Impact)

| 被修改的函数 | 上游调用者 | 调用类型 | 影响评估 |
|:---|:---|:---|:---|:---|
| `{Class.method()}` | `{CallerA.method()}` | DIRECT | 返回值结构变化，需适配 |
| `{Class.method()}` | `{CallerB.method()}` | INDIRECT (via X) | 无直接影响 |
| `{Class.method()}` | `{Reflection/Dynamic}` | REFLECTION | ⚠️ 可能存在隐式调用 |

### 3.2 接口层面影响

#### API 变更清单

| API 路径 | HTTP 方法 | 变更类型 | 兼容性 | 详细说明 |
|:---|:---|:---|:---|:---:|:---|
| `{api/path}` | POST/GET/PUT/DELETE | ADD/MODIFY/REMOVE | ✅ Compatible / ❌ Breaking | {说明} |

**兼容性声明**：

| 声明项 | 结果 | 说明 |
|:---|:---|:---:|:---|
| 是否存在 Breaking Change | Yes / No | {如有，列出详情} |
| 向后兼容性保证 | ✅ / ❌ | {旧客户端能否正常工作} |
| 向前兼容性保证 | ✅ / ❌ | {新客户端调用旧服务是否安全} |

#### 请求/响应变更详情

**对于每个发生变化的 API**：

```
接口: {METHOD} {path}
├── 请求体变更:
│   ├── [+ 新增] field_new: {type} (可选, 默认值: {default})
│   ├── [- 移除] field_old: {type} ← Breaking Change!
│   └── [~ 修改] field_changed: {old_type} → {new_type}
├── 响应体变更:
│   ├── [+ 新增] response_field_new: {type}
│   ├── [- 移除] response_field_old: {type} ← Breaking Change!
│   └── [~ 修改] response_field_changed: {type}
└── 错误码变更:
    ├── [+ 新增] ERR_CODE_NEW: {含义}
    └── [- 移除] ERR_CODE_OLD: {含义} ← Breaking Change!
```

### 3.3 数据层面影响

#### DDL / Schema 变更清单

| 数据库对象 | 对象类型 | 变更类型 | Online DDL | 兼容性 | 详细 SQL |
|:---|:---|:---|:---|:---:|:---|:---|
| `{table_name}` | TABLE | ADD_COLUMN / DROP_COLUMN / MODIFY / ADD_INDEX | Yes / No | ✅ / ❌ | `{SQL}` |

**数据一致性评估**：

| 评估项 | 结果 | 说明 |
|:---|:---:|:---|
| 是否需要数据迁移脚本 | Yes / No | {说明迁移范围和数据量} |
| 迁移预估耗时 | {时间} | {基于数据量估算} |
| 是否需要停机维护 | Yes / No | {如需要，预计窗口} |
| 回滚 SQL 已准备 | ✅ / ❌ | {回滚复杂度评估} |

#### 缓存 Key 影响

| 缓存层 | Key 模式 | 影响说明 | 处理策略 |
|:---|:---|:---|:---|:---|
| Redis | `user:{id}:profile` | 新增字段需要更新缓存结构 | 设置新 version 后缀或主动失效 |

### 3.4 服务层面影响

| 服务名称 | 影响程度 | 影响说明 | 需要的动作 | 负责人/团队 |
|:---|:---:|:---|:---|:---|:---|
| `{service-a}` | HIGH / MEDIUM / LOW | {具体影响描述} | {需要对方做什么} | @{team} |
| `{service-b}` | HIGH / MEDIUM / LOW | {具体影响描述} | {需要对方做什么} | @{team} |
| `{service-c}` | NONE | 无影响 | 无需动作 | - |

**下游消费者通知状态**：

| 消费者 | 通知方式 | 通知时间 | 确认收到 | 备注 |
|:---|:---|:---|:---|:---:|:---|
| `{consumer}` | Email / Slack / 工单 | {datetime} | ✅ / ⏳ / ❌ | {备注} |

### 3.5 配置与环境影响

| 环境 | 配置变更 | 变更类型 | 默认值 | 影响的服务 |
|:---|:---|:---|:---|:---|
| All | `{config.key}` | ADD / MODIFY / REMOVE | `{default}` | `{service-list}` |
| Production | `{config.key}` | ADD / MODIFY / REMOVE | `{default}` | `{service-list}` |

### 3.6 测试影响

#### 受影响的现有测试用例

| 测试用例 ID | 测试名称 | 影响类型 | 需要的操作 |
|:---|:---|:---|:---|:---|
| `TC-{XXX}-{NNN}` | `{测试名}` | MUST_UPDATE / MAY_FAIL | {更新断言 / 更新 Mock / 重新设计} |

#### 需要新增的测试用例

| 测试用例 ID | 测试名称 | 测试类型 | 覆盖场景 | 优先级 |
|:---|:---|:---|:---|:---|:---:|
| `TC-{XXX}-NEW-{NNN}` | `{测试名}` | UNIT / INTEG | E2E | P0 / P1 / P2 |

---

## 4. 风险评估

### 4.1 技术风险矩阵

| 风险 ID | 风险描述 | 概率 | 影响 | 风险等级 | 缓解措施 | 负责人 |
|:---|:---|:---|:---:|:---|:---:|:---|:---|
| RSK-001 | {风险描述} | High/Med/Low | High/Med/Low | 🔴🟠🟡 | {缓解措施} | @{owner} |
| RSK-002 | {风险描述} | High/Med/Low | High/Med/Low | 🔴🟠🟡 | {缓解措施} | @{owner} |

### 4.2 业务风险

| 风险 | 说明 | 应对方案 |
|:---|:---|:---|
| {业务风险} | {对用户/收入的影响} | {降级方案 / 回滚预案} |

---

## 5. 影响等级评定

### 5.1 评分明细

| 维度 | 权重 | 实际值 | 分数(1-4) | 加权分 |
|:---|:---:|:---:|:---:|:---:|
| 文件改动数量 | 20% | {N} 个 | {score} | {weighted} |
| 跨模块影响 | 25% | {N} 个模块 | {score} | {weighted} |
| 上游调用者数量 | 20% | {N} 个 | {score} | {weighted} |
| Breaking Change | 25% | Yes/No | {score} | {weighted} |
| 数据变更风险 | 10% | Low/Med/High | {score} | {weighted} |
| **综合评分** | **100%** | | | **{total}/4.0** |

### 5.2 影响等级结论

| 综合分数 | 影响等级 | 处置措施 | 审批要求 |
|:---|:---:|:---|:---|
| 1.0 ~ 1.5 | **ISOLATED** | 自助提交 + CI 检查 | CI 自动 |
| 1.6 ~ 2.0 | **LOCAL** | 组内 Code Review | 组内 Reviewer |
| 2.1 ~ 2.8 | **CROSS-DOMAIN** | 技术负责人审批 + 协调 | TL + 对方 TL |
| 2.9 ~ 4.0 | **GLOBAL** | 架构委员会评审 + 全量回归 | 架构委员会 |

> **本次评定结果**: **{ISOLATED / LOCAL / CROSS-DOMAIN / GLOBAL}** （综合得分: {score}）

---

## 6. 结论与建议

### 6.1 最终建议

| 建议选项 | 说明 | 选择 |
|:---|:---|:---:|
| **PROCEED** | 影响可控，可以继续推进发布流程 | ☐ |
| **SPLIT_CR** | 影响面过大，建议拆分为多个独立 CR | ☐ |
| **ESCALATE** | 存在重大风险，需要升级处理 | ☐ |
| **BLOCK** | 存在阻断性问题，不建议继续 | ☐ |

> **推荐操作**: **{PROCEED / SPLIT_CR / ESCALATE / BLOCK}**

### 6.2 前置条件（选择 PROCEED 时）

- [ ] 所有高风险项已有缓解措施
- [ ] 下游消费者已通知确认
- [ ] 回滚预案已完成并通过验证
- [ ] 测试用例已准备就绪
- [ ] 审批人已签字确认

### 6.3 补充说明

{其他需要补充的信息、特殊注意事项等}

---

## 附录

### A. 完整文件 Diff 摘要

（此处可附上关键文件的 diff 摘要或链接到 PR）

### B. 相关文档索引

| 文档 | 链接/路径 |
|:---|:---|
| 变更申请 | `{path/to/CR.yaml}` |
| 回滚预案 | `{path/to/ROLLBACK_PLAN.md}` |
| 兼容性矩阵 | `{path/to/COMPATIBILITY_MATRIX.md}` |
| 变更日志 | `{path/to/CHANGELOG.md}` |

---

## 质量闸门检查清单

- [ ] 基本信息（第 1 节）所有字段已填充
- [ ] 代码层面影响（第 3.1 节）文件清单完整
- [ ] 接口层面影响（第 3.2 节）兼容性已判定
- [ ] 数据层面影响（第 3.3 节）DDL 变更已评估
- [ ] 服务层面影响（第 3.4 节）下游已识别
- [ ] 风险评估（第 4 节）风险矩阵完整
- [ ] 影响等级（第 5 节）评分合理且有依据
- [ ] 结论明确且建议可执行
- [ ] Breaking Change 已正确标识（如有）
