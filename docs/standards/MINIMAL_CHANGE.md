# MINIMAL_CHANGE.md - 最小化改动原则规范

> **定位**：系统化定义"最小化改动"的判定标准、执行约束、回滚保障机制
> **适用范围**：所有 AI Agent 的代码生成/修改/重构操作必须强制遵循
> **关联文件**：[AI_CONSTRAINTS.md](./AI_CONSTRAINTS.md)、[VERSION_ITERATION.md](./VERSION_ITERATION.md)
> **版本**：v1.0
> **生效日期**：2026-04-29

---

## 1. 核心原则

### 1.1 改动最小化公理

> **每一次代码变更，应当只修改解决当前问题所必需的最小代码集合**
>
> **推论 1**：如果一行代码的改动能解决问题，不要改两行
> **推论 2**：如果一个函数的改动能解决问题，不要改两个函数
> **推论 3**：如果一个文件的改动能解决问题，不要改两个文件
> **推论 4**：如果一个模块的改动能解决问题，不要跨模块改动

### 1.2 改动粒度金字塔

```
           ┌─────────────────────┐
           │   单行修改 (1 line)  │ ← 最优：只改一行解决
           ├─────────────────────┤
           │  单函数修改 (1 func) │ ← 推荐：只改一个函数
           ├─────────────────────┤
           │  单文件修改 (1 file) │ ← 可接受：只改一个文件
           ├─────────────────────┤
           │ 多文件联动 (N files)│ ← 需审批：需说明联动理由
           ├─────────────────────┤
           │ 跨模块修改 (N module)│ ← 需架构评审：影响多个模块
           └─────────────────────┘
                    粒度递增 → 风险递增 → 审批要求递增
```

### 1.3 改动决策流程

```mermaid
flowchart TD
    A[收到改动需求] --> B{能否单行修复?}
    
    B -->|是| C[执行单行修改]
    B -->|否| D{能否单函数修复?}
    
    D -->|是| E[执行单函数修改]
    D -->|否| F{能否单文件修复?}
    
    F -->|是| G[执行单文件修改]
    F -->|否| H{是否跨文件必要?}
    
    H -->|否| I[重新设计方案<br/>降低改动范围]
    H -->|是| J{涉及几个文件?}
    
    J -->|≤3 个| K[多文件联动<br/>需 Code Review]
    J -->|4-10 个| L[较大改动<br/>需 TL 审批]
    J -->|>10 个| M[大规模改动<br/>必须拆分 PR<br/>+ 架构师 Review]
    
    C --> N[生成影响报告]
    E --> N
    G --> N
    K --> N
    L --> N
    I --> A
    
    N --> O{影响范围可接受?}
    O -->|是| P[提交变更]
    O -->|否| Q[缩小范围或拆分]
    Q --> A
```

---

## 2. 改动范围界定标准

### 2.1 改动类型分类与硬性限制

| 类型 | 定义 | 文件上限 | 行数/文件上限 | 函数上限 | 模块上限 | 审批要求 |
|:---|:---|:---:|:---:|:---:|:---:|:---|
| **Hotfix** | 紧急 Bug 修复（生产故障） | 3 | 50 | 5 | 1 | On-call 值班人 |
| **BugFix** | 一般 Bug 修复 | 5 | 100 | 8 | 1 | 组内 Reviewer |
| **Feature** | 新功能开发（小型） | 10 | 200 | 15 | 2 | Code Review + TL |
| **Enhance** | 功能增强/优化 | 15 | 300 | 20 | 2 | Code Review + TL |
| **Refactor** | 重构优化 | 不限但需拆 PR | 500/PR | 不限 | 3 | 架构师 Review |
| **Breaking** | 不兼容变更 | 不限但需拆 PR | 500/PR | 不限 | ≥3 | 架构委员会 |

### 2.2 全局改动限制配置

```yaml
change_governance:
  global_limits:
    max_files_per_pr: 20          # 单个 PR 最大修改文件数（超限必须拆分）
    max_lines_added_per_file: 500 # 单文件最大新增行数
    max_lines_removed_per_file: 500 # 单文件最大删除行数
    max_functions_changed: 20     # 单次修改最大涉及函数数
    max_modules_touched: 3        # 单次修改最大涉及模块数
    max_pr_size_kb: 1024          # 单个 PR 最大 diff 大小（KB）
  
  exceed_action:
    soft_limit_ratio: 0.8         # 达到 80% 时发出 WARNING
    hard_limit_action: "MUST_SPLIT_PR"  # 超限时必须拆分为多个 PR
  
  split_requirements:
    min_pr_count: 2               # 拆分后的最少 PR 数量
    each_pr_must_have:            # 每个 PR 必须包含
      - "独立的 CHANGELOG 条目"
      - "独立的影响分析"
      - "独立的测试覆盖"
      - "可独立回滚的能力"
```

### 2.3 特殊场景的改动豁免

以下场景**不受常规改动范围限制**，但仍需遵循最小化原则：

| 豁免场景 | 豁免条件 | 额外要求 |
|:---|:---|:---|
| **安全漏洞修复 (CVE)** | 有正式 CVE 编号或安全团队确认 | 可快速合入，事后补全文档 |
| **数据恢复操作** | 生产数据异常需要紧急修复 | 必须有 DBA 在场，操作全程录屏 |
| **框架/基础库升级** | 依赖官方安全补丁或重要 bug fix | 必须有完整的回归测试 |
| **代码规范化批量修正** | 仅格式/lint/注释变更 | 必须 isolate 为独立 PR，不混入业务逻辑 |

---

## 3. 改动前预检机制

### 3.1 AI 强制执行的预检清单

在开始任何代码修改之前，AI Agent **必须**完成以下预检：

#### Step 1: 变更目标确认

```
□ 本次改动要解决的具体问题是什么？（对应 REQ-ID / Issue-ID / Ticket-ID）
□ 问题根因是什么？（不是现象，而是根本原因）
□ 是否存在更小的改动方案能达到同样效果？（至少思考 2 种替代方案）
□ 这个改动是否在当前需求范围内？（防止需求蔓延 scope creep）
```

#### Step 2: 变更边界确认

```
□ 哪些文件/函数/接口**明确不需要**修改？列出清单。
□ 哪些已有的测试用例**不能被破坏**？列出关键 TC-ID。
□ 哪些配置项/环境变量**不受影响**？
□ 哪些下游服务/消费者**不感知此变更**？
```

#### Step 3: 影响面初步评估

```
□ 修改的函数/方法被哪些上游调用者依赖？（搜索调用图）
□ 修改的字段/DTO 是否流向其他服务、缓存、消息队列？
□ 是否引入了新的第三方依赖？版本号是什么？
□ 是否需要数据库 Schema 变更？（DDL/DML）
□ 是否需要配置项变更？（新增/修改/删除配置）
□ 是否影响定时任务/Cron Job？
□ 是否影响监控告警规则？
```

### 3.2 替代方案评估表

AI Agent 在确定最终方案前，**必须**填写此表：

| 方案 | 改动文件数 | 改动行数 | 影响范围 | 风险等级 | 推荐度 |
|:---|:---:|---:|:---|:---:|:---:|
| 方案 A：直接修改 XX | ? | ? | ? | ? | ⭐⭐⭐⭐⭐ |
| 方案 B：通过扩展点适配 | ? | ? | ? | ? | ⭐⭐⭐⭐ |
| 方案 C：使用 Feature Flag | ? | ? | ? | ? | ⭐⭐⭐ |
| （选择推荐度最高的方案作为最终方案） | | | | | |

---

## 4. 改动后扫描机制

### 4.1 自动化扫描检查清单

代码修改完成后、提交前，AI Agent **必须**运行：

#### 代码层面扫描

```
□ 调用图分析 (Call Graph Analysis):
  - 修改了哪些函数？这些函数被谁调用？
  - 上游调用者是否会受到返回值变化的影响？
  - 是否有反射调用或动态代理可能受影响？

□ 数据流分析 (Data Flow Analysis):
  - 修改了哪些字段/DTO/Model？
  - 这些字段流向了哪些 API 响应、DB 列、缓存 Key、消息体？
  - 字段类型/含义的变化是否会导致序列化/反序列化问题？

□ 配置扫描 (Config Scan):
  - 是否新增了环境变量或配置项？
  - 新增配置是否有默认值？
  - 各环境（dev/staging/prod）的配置是否已同步？

□ 依赖扫描 (Dependency Scan):
  - package.json / pom.xml / go.mod 是否有变化？
  - 新增/升级的依赖是否有已知漏洞？
  - 依赖版本范围是否合理（锁定 vs 范围）？

□ 测试影响扫描 (Test Impact Scan):
  - 哪些现有测试用例可能因本次变更而失败？
  - 是否需要新增测试用例？数量多少？
  - 测试覆盖率变化是多少？
```

#### 兼容性层面扫描

```
□ API 兼容性:
  - 请求参数是否有增删改？（对照 VERSION_COMPATIBILITY.md 第 1.2 节矩阵）
  - 响应结构是否有变化？
  - 错误码是否有变化？
  
□ 数据兼容性:
  - DDL 变更是否符合 Online DDL 要求？
  - 新增字段是否有 DEFAULT 值？
  - 数据迁移脚本是否幂等？
  
□ 配置兼容性:
  - 删除配置项是否会影响旧版本启动？
  - 配置格式变更是否有兼容加载逻辑？
```

### 4.2 影响报告输出格式

每次改动必须产出 `IMPACT_REPORT.json`：

```json
{
  "report_id": "IMPACT-20260429-001",
  "generated_at": "2026-04-29T12:00:00Z",
  "agent_id": "ai-agent-coder-v2",
  "change_id": "CHG-20260429-001",
  "req_id": "REQ-AUTH-001.1.1.0",

  "change_summary": {
    "type": "FEATURE",
    "description": "用户登录增加验证码校验",
    "files_changed_count": 2,
    "lines_added": 40,
    "lines_removed": 3,
    "functions_modified": ["AuthController.login", "AuthService.verifyCaptcha"]
  },

  "file_details": [
    {
      "path": "src/controller/AuthController.java",
      "change_type": "MODIFY",
      "lines_added": 15,
      "lines_removed": 3,
      "functions_touched": ["login"],
      "reason": "增加 captcha 参数接收和校验逻辑"
    },
    {
      "path": "src/service/AuthService.java",
      "change_type": "MODIFY",
      "lines_added": 25,
      "lines_removed": 0,
      "functions_touched": ["verifyCaptcha", "new verifyCaptchaRateLimit"],
      "reason": "新增验证码校验服务和频率限制"
    }
  ],

  "cascade_impact": {
    "upstream_callers": [
      { "file": "LoginApiTest.java", "type": "TEST", "impact": "需扩展测试场景" },
      { "file": "MobileClient.java", "type": "CLIENT_SDK", "impact": "需同步更新" },
      { "file": "AdminDashboard.js", "type": "FRONTEND", "impact": "可能需要调整登录表单" }
    ],
    "downstream_dependencies": [
      { "component": "CaptchaService", "type": "INTERNAL_SERVICE", "impact": "新增依赖" },
      { "component": "RedisTemplate", "type": "CACHE", "impact": "存储验证码和频率限制" }
    ],
    "config_changes": [
      { "key": "captcha.enabled", "action": "ADD", "default": "true" },
      { "key": "captcha.expire-seconds", "action": "ADD", "default": "300" },
      { "key": "captcha.rate-limit.max-per-minute", "action": "ADD", "default": "3" }
    ],
    "dependency_changes": [],
    "ddl_changes": []
  },

  "test_impact": {
    "existing_tests_affected": ["TC-AUTH-001", "TC-AUTH-002"],
    "new_tests_required": [
      "TC-AUTH-CAPTCHA-001: 正常验证码校验通过",
      "TC-AUTH-CAPTCHA-002: 验证码错误时返回正确错误码",
      "TC-AUTH-CAPTCHA-003: 验证码过期时提示重新获取",
      "TC-AUTH-CAPTCHA-004: 超过频率限制时返回 429"
    ],
    "coverage_change": "+12.3%"
  },

  "compatibility_assessment": {
    "breaking_change": false,
    "backward_compatible": true,
    "forward_compatible": true,
    "api_changes": [
      {
        "endpoint": "POST /api/v1/auth/login",
        "change_type": "REQUEST_ENHANCEMENT",
        "detail": "新增可选字段 captcha_code",
        "compatible": true
      }
    ]
  },

  "risk_assessment": {
    "overall_level": "LOW",
    "risks": [
      {
        "item": "Redis 不可用时验证码功能降级",
        "probability": "LOW",
        "impact": "MEDIUM",
        "mitigation": "CaptchaService 设置熔断，降级为无验证码登录 + 告警"
      },
      {
        "item": "验证码服务响应慢导致登录超时",
        "probability": "LOW",
        "impact": "MEDIUM",
        "mitigation": "设置验证码校验超时时间 2s，超时跳过验证码"
      }
    ]
  },

  "rollback_readiness": {
    "ready": true,
    "rollback_type": "CODE_REVERT",
    "rollback_steps": [
      "git revert <commit-hash>",
      "无需 DDL 回滚（无数据库变更）",
      "无需配置回滚（新配置均有默认值）"
    ],
    "max_recovery_time_seconds": 120,
    "data_recovery_required": false
  },

  "recommendation": {
    "action": "PROCEED",
    "confidence": 92,
    "conditions": [
      "TC-AUTH-CAPTCHA-001~004 全部通过",
      "Redis 依赖可用性确认"
    ]
  }
}
```

### 4.3 影响等级自动评定

基于扫描结果，自动评定影响等级：

| 评分维度 | 权重 | LOW(1) | MEDIUM(2) | HIGH(3) | CRITICAL(4) |
|:---|:---:|:---:|:---:|:---:|:---:|
| 文件改动数量 | 20% | ≤ 3 | 4-7 | 8-15 | > 15 |
| 跨模块影响 | 25% | 0 个模块 | 1-2 个模块 | 3 个模块 | > 3 个模块 |
| 上游调用者数量 | 20% | ≤ 3 个 | 4-10 个 | 11-30 个 | > 30 个 |
| Breaking Change | 25% | 无 | 无 | 有（内部） | 有（对外API） |
| 数据变更风险 | 10% | 无 DDL 变更 | 加列(带默认值) | 改类型/加索引 | 删列/删表 |

**综合评分 = Σ(各维度分数 × 权重)**

| 综合分数 | 影响等级 | 处置措施 |
|:---|:---:|:---|:---|
| 1.0 ~ 1.5 | **ISOLATED** | 自助提交 + CI 检查 |
| 1.6 ~ 2.0 | **LOCAL** | 组内 Code Review |
| 2.1 ~ 2.8 | **CROSS-DOMAIN** | 技术负责人审批 + 协调 |
| 2.9 ~ 4.0 | **GLOBAL** | 架构委员会评审 + 全量回归 |

---

## 5. 回滚保障机制

### 5.1 回滚方案分级要求

| 变更类型 | 回滚方案要求 | 回滚验证要求 | 审核标准 |
|:---|:---|:---|:---|
| **纯代码变更** | Git Revert Commit Hash（可直接 revert 的干净 commit） | 在测试环境执行 revert 并验证 | Revert 后所有测试通过 |
| **配置变更** | 旧配置备份 + 一键回滚脚本 | 在 Staging 环境执行回滚并验证 | ≤ 5 分钟完成回滚 |
| **DDL 变更（加列）** | 回滚 SQL（ALTER TABLE DROP COLUMN） | 在测试环境执行回滚 SQL 并验证 | 回滚 SQL 已跑通，数据一致 |
| **DDL 变更（改类型）** | 逆向迁移脚本（含数据还原） | 在测试环境完整演练正向+逆向迁移 | 数据一致性 100% 校验通过 |
| **数据修正 (DML)** | 修正前数据快照 + 还原脚本 | 使用备份环境还原验证 | 快照完整性已确认 |
| **依赖升级** | 旧版本 Lock 文件备份（package-lock.json 等） | 恢复旧版本后编译+测试通过 | 无残留引用 |
| **多组件组合变更** | 分步回滚剧本（含顺序和依赖关系） | 端到端回滚演练 | 每步均可独立回滚 |

### 5.2 回滚预案模板

每次 P0/P1 级变更必须产出 `ROLLBACK_PLAN.md`：

```markdown
# 回滚预案

## 基本信息
- **变更 ID**: CHG-20260429-001
- **关联 REQ**: REQ-AUTH-001.1.1.0
- **预案版本**: v1.0
- **创建时间**: 2026-04-29T10:00:00Z
- **预案作者**: ai-agent-coder-v2
- **审核状态**: ✅ 已通过测试环境验证

## 触发条件（满足任一即触发回滚）

| 条件 | 阈值 | 持续时间 | 严重度 |
|:---|:---|:---|:---|:---|
| 接口错误率 | > 5% | 5 分钟 | 🔴 Critical |
| P99 延迟 | > 2s（基准 < 200ms） | 10 分钟 | 🔴 Critical |
| 登录成功率 | 下降超过 10% | 5 分钟 | 🔴 Critical |
| 异常日志量 | 突增 3 倍以上 | 3 分钟 | 🟠 Warning |
| 业务告警 | 登录相关告警触发 | 即时 | 🔴 Critical |
| 人工判断 | 运研/产品确认需要回滚 | - | 🟡 Manual |

## 回滚步骤

### Step 1: 代码回滚（预计 30 秒）

```bash
# 确认要回滚的 commit
git log --oneline -10

# 执行 revert（保留历史记录）
git revert <commit-hash> --no-edit

# 推送到远程触发 CI/CD
git push origin main
```

**验证**: CI 流水线通过，新 Pod 启动成功

### Step 2: 服务重启（预计 60 秒）

```bash
# K8s 滚动重启（确保零停机）
kubectl rollout restart deployment/auth-service -n production

# 等待所有 Pod Ready
kubectl rollout status deployment/auth-service -n production --timeout=120s
```

**验证**: 所有 Pod 状态为 Running 且 Ready

### Step 3: 配置回滚（如需要，预计 10 秒）

```bash
# 如有配置变更，恢复备份
kubectl create configmap auth-config --from-file=config-backup.yaml -o yaml --dry-run=client | kubectl apply -f -

# 重启使配置生效
kubectl rollout restart deployment/auth-service -n production
```

**验证**: 配置项已恢复到变更前值

### Step 4: 数据回滚（如需要，预计 2-5 分钟）

```sql
-- 如果有 DDL 变更：
ALTER TABLE users DROP COLUMN IF EXISTS captcha_verified;

-- 如果有数据修正：
-- 从快照恢复（已在 Step 0 中准备好）
-- 或执行逆向 DML 脚本
```

**验证**: 数据抽样校验（100 条随机样本一致）

### Step 5: 观察确认（预计 10 分钟）

```bash
# 监控核心指标恢复情况
# - 错误率降至 < 0.1%
# - P99 延迟恢复正常
# - 登录成功率恢复至基线
```

**验证**: 所有指标连续 10 分钟正常

## 总预计回滚时间

| 步骤 | 预计耗时 | 累计 |
|:---|:---:|:---:|
| Step 1: 代码回滚 | 30s (含CI) | 30s |
| Step 2: 服务重启 | 60s | 90s |
| Step 3: 配置回滚 | 10s | 100s |
| Step 4: 数据回滚 | 0s (本次无) | 100s |
| Step 5: 观察确认 | 600s | 700s (~12分钟) |

**最大回滚时间承诺**: ≤ 15 分钟

## 应急联系人

| 角色 | 姓名 | 联系方式 | 职责 |
|:---|:---|:---|:---|
| On-Call | [值班人员] | [电话/Slack] | 执行回滚操作 |
| 技术负责人 | [TL] | [电话/Slack] | 决策审批 |
| DBA | [DBA] | [电话/Slack] | 数据回滚支持 |
| SRE | [SRE] | [电话/Slack] | 基础设施支持 |

## 回滚后动作

- [ ] 更新变更状态为 ROLLED_BACK
- [ ] 记录回滚原因和时间
- [ ] 生成事故报告（如果影响了用户）
- [ ] 安排 Root Cause Analysis (RCA) 会议
- [ ] 修复问题后重新走发布流程
```

### 5.3 回滚能力前置检查

在发布前，**必须**确认回滚能力就绪：

```
=== 回滚就绪检查 ===
□ 回滚方案文档已编写完成
□ 回滚方案已在测试环境完整演练通过
□ Git commit 结构清晰，可安全 revert（无 squash / force push）
□ 如有 DDL 变更，回滚 SQL 已编写并在测试库验证
□ 如有数据变更，变更前快照已创建
□ 配置变更前的备份已保存
□ 回滚所需权限已确认（K8s/DB/Git 均有权限）
□ 应急联系人已知晓并在线
□ 最大回滚时间在 SLA 承诺范围内（P0: ≤ 5min, P1: ≤ 15min, P2: ≤ 30min）
```

---

## 6. 改动审计日志

### 6.1 强制记录字段

每次改动必须写入审计日志（结构化 JSON 格式）：

```json
{
  "audit_version": "1.0",
  "timestamp": "2026-04-29T12:00:00Z",
  "event_type": "CODE_CHANGE",

  "agent_info": {
    "agent_id": "ai-agent-coder-v2",
    "agent_version": "2.1.0",
    "session_id": "sess-abc123"
  },

  "change_identity": {
    "change_id": "CHG-20260429-001",
    "cr_id": "CR-20260429-001",
    "req_id": "REQ-AUTH-001.1.1.0",
    "commit_hash": "a1b2c3d4e5f6..."
  },

  "change_metadata": {
    "type": "FEATURE",
    "priority": "P1",
    "branch": "feature/REQ-AUTH-001-sms-login",
    "target_branch": "main"
  },

  "scope_metrics": {
    "files_touched": 2,
    "files_added": 0,
    "files_deleted": 0,
    "files_modified": 2,
    "lines_added": 40,
    "lines_removed": 3,
    "lines_changed": 43,
    "functions_modified": 3,
    "modules_touched": 1,
    "packages_touched": 2
  },

  "impact_assessment": {
    "impact_level": "LOCAL",
    "impact_score": 1.8,
    "breaking_change": false,
    "backward_compatible": true,
    "forward_compatible": true
  },

  "rollback_info": {
    "rollback_ready": true,
    "rollback_plan_id": "ROLLBACK-20260429-001",
    "max_recovery_time_seconds": 120,
    "data_recovery_required": false
  },

  "review_info": {
    "reviewer": "human-reviewer",
    "approval_status": "APPROVED",
    "approved_at": "2026-04-29T11:50:00Z",
    "review_comments": "Looks good, captcha rate limit is reasonable"
  },

  "deploy_info": {
    "deploy_environment": "staging",
    "deploy_status": "SUCCESS",
    "deployed_at": "2026-04-29T12:05:00Z",
    "ci_pipeline_id": "pipeline-789"
  }
}
```

### 6.2 统计指标（用于持续改进）

| 指标 | 目标值 | 度量方式 | 用途 |
|:---|:---:|:---|:---|
| 平均改动文件数/PR | < 5 | `files_touched` 均值 | 衡量改动粒度 |
| 平均改动行数/PR | < 200 | `lines_changed` 均值 | 衡量改动规模 |
| 单函数平均改动行数 | < 30 | `lines_changed / functions_modified` | 衡量函数级粒度 |
| 回滚准备率 | 100% | `rollback_ready = true` 的比例 | 衡量风险意识 |
| 影响分析准确率 | > 95% | 实际影响 vs 预测影响的匹配度 | 衡量 AI 分析能力 |
| 超限 PR 占比 | < 5% | 超过 `max_files_per_pr` 的 PR 比例 | 衡量规范遵循度 |
| 平均回滚时间 | < 10min | `max_recovery_time_seconds` 均值 | 衡量应急能力 |

### 6.3 审计日志保留策略

| 日志类型 | 保留期限 | 存储位置 |
|:---|:---|:---|
| 改动审计日志 | 365 天 | 对象存储（冷存储归档） |
| 回滚操作日志 | 730 天 | 对象存储（长期留存） |
| 影响分析报告 | 180 天 | 文档系统 |
| 聚合统计报表 | 永久 | BI 系统 |

---

## 7. 常见反模式 (Anti-Patterns)

### 7.1 禁止的改动模式

| 反模式 | 描述 | 正确做法 | 严重度 |
|:---|:---|:---|:---:|
| **大爆炸式提交** | 一个 PR 包含 50+ 文件、数千行变动 | 拆分为多个独立 PR，每个有单一目标 | 🔴 禁止 |
| **顺手牵羊式改动** | 修 Bug A 时顺便改了无关的功能 B | 只改与目标相关的代码，其他另开 PR | 🔴 禁止 |
| **全局搜索替换** | 在整个项目范围内做文本替换（如重命名变量） | 使用 IDE 的 Rename Refactor 功能，限定作用域 | 🟠 警告 |
| **删除未理解代码** | 看到"无用"代码就直接删除 | 先确认是否有隐藏的调用方（反射/RPC/定时任务） | 🔴 禁止 |
| **无测试改动** | 修改了生产代码但不更新/新增测试 | 同步更新受影响的测试用例 | 🔴 禁止 |
| **隐式行为变更** | 修改了函数内部逻辑但不更新接口文档/注释 | 同步更新所有相关文档 | 🟠 警告 |
| **忽略默认值** | 新增配置项/数据库列不带默认值 | 所有新增项必须有合理的默认值 | 🔴 禁止 |
| **无回滚准备** | 直接发布生产而不准备回滚方案 | 发布前必须产出并验证回滚预案 | 🔴 禁止 |

### 7.2 改动合理性自检问答

AI Agent 在提交改动前，**必须**回答以下问题：

```
Q1: 这次改动能否用更少的代码实现？
   → 如果能，重新设计。

Q2: 我是否修改了"顺路看到"的不相关代码？
   → 如果是，撤销无关改动，另开 PR。

Q3: 我的改动是否让代码变得更简单了？
   → 如果改动增加了复杂度，重新审视必要性。

Q4: 如果这个改动出了问题，能在 15 分钟内回滚吗？
   → 如果不能，先完善回滚方案再提交。

Q5: 有人不看我的代码，仅看 Commit Message 就能理解我做了什么吗？
   → 如果不能，重写 Commit Message。

Q6: 这个改动是否可以在不改变现有测试的前提下通过？
   → 如果现有测试因此失败且属于合理失败，更新测试；否则审查改动合理性。
```

---

## 8. AI 执行指令集

### 指令：`[MINIMAL-CHECK]`

> **触发时机**：AI Agent 准备修改代码时（在写第一行代码之前）
>
> **执行逻辑**：
> 1. 分析需求，列出可能的改动方案（≥ 2 种）
> 2. 评估每种方案的改动范围（文件数、行数、影响面）
> 3. 选择改动最小的可行方案
> 4. 若最小方案仍超限（>10 文件或 >300 行），输出拆分建议
> 5. 输出改动边界声明（哪些不改）

### 指令：`[SCOPE-SCAN]`

> **触发时机**：代码修改完成后
>
> **执行逻辑**：
> 1. 扫描所有改动的文件
> 2. 生成 Call Graph 和 Data Flow 图
> 3. 识别级联影响（上游调用者、下游依赖、配置、测试）
> 4. 评定影响等级（ISOLATED/LOCAL/CROSS-DOMAIN/GLOBAL）
> 5. 输出 IMPACT_REPORT.json
> 6. 若影响等级为 GLOBAL 且缺少架构师审批记录，**阻塞提交**

### 指令：`[ROLLBACK-VERIFY]`

> **触发时机**：发布前 Gate 检查阶段
>
> **执行逻辑**：
> 1. 检查回滚预案是否存在且完整
> 2. 检查回滚方案是否已在测试环境验证
> 3. 检查回滚时间是否在 SLA 承诺范围内
> 4. 检查应急联系人是否在线
> 5. 任一条件不满足则**阻断发布**

### 指令：`[ANTI-PATTERN-DETECT]`

> **触发时机**：每次代码变更（实时检测）
>
> **执行逻辑**：
> 1. 对照第 7.1 节的反模式列表逐一检查
> 2. 检测到反模式立即发出警告
> 3. 对于 🔴 级别反模式，**拒绝执行**并给出修正建议
> 4. 记录检测结果到审计日志

---

## 9. 与其他规范的集成

### 9.1 与 AI_CONSTRAINTS.md 的集成

本规范补充以下约束：

| 本规范章节 | 对应 AI_CONSTRAINTS 章节 | 关系 |
|:---|:---|:---|
| 第 2 节 (改动范围界定) | 第 3.1.3 节 (代码修改约束) | 将模糊的"最小化改动原则"量化为具体数字 |
| 第 4 节 (改动后扫描) | 第 7.1 节 (输出验证清单) | 增加自动化扫描步骤 |
| 第 5 节 (回滚保障) | 第 5.2 节 (受限范围) | 将 DDL/配置变更纳入回滚强制要求 |
| 第 7 节 (反模式) | 第 5.3 节 (禁止范围) | 细化为具体的代码级反模式 |

### 9.2 与 VERSION_ITERATION.md 的集成

| 本规范章节 | 对应 VERSION_ITERATION 章节 | 关系 |
|:---|:---|:---|
| 第 3 节 (改动前预检) | 第 3.1 节 (预检清单) | 共享同一套预检体系 |
| 第 4 节 (影响报告) | 第 3.3 节 (影响分析报告) | IMPACT_REPORT 是 CR 的一部分 |
| 第 5 节 (回滚预案) | 第 2.2 节 (CR 模板 rollback_plan) | ROLLBACK_PLAN 是 CR 的必填附件 |
| 第 6 节 (审计日志) | 第 6 节 (审计日志) | 审计数据互通共享 |

---

## 10. 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|:---|:---|:---|:---|
| v1.0 | 2026-04-29 | 初始版本，定义最小化改动完整管控体系 | System |
