# ROLLBACK_PLAN_TEMPLATE.md - 回滚预案模板

> **适用阶段**：交付审计阶段 / 发布前 Gate 检查
> **产出物标识**：`ROLLBACK_PLAN.md`（或 `ROLLBACK_PLAN.sql` / `ROLLBACK_PLAN.sh`）
> **关联文件**：`CHANGE_REQUEST.yaml`、`IMPACT_ANALYSIS.md`
> **强制程度**：P0/P1 级别变更 **强制**；P2 级别 **强烈建议**

---

# 回滚预案

## 1. 基本信息

| 字段 | 内容 |
|:---|:---|
| **预案 ID** | `ROLLBACK-{YYYYMMDD}-{NNN}` |
| **关联变更 ID** | `CHG-{YYYYMMDD}-{NNN}` |
| **关联 CR-ID** | `CR-{YYYYMMDD}-{NNN}` |
| **关联 REQ-ID** | `REQ-{MODULE}-{NNN}.{VERSION}` |
| **预案版本** | `v1.0` |
| **创建时间** | `YYYY-MM-DDTHH:mm:ssZ` |
| **预案作者** | `{agent-id / 人工姓名}` |
| **变更级别** | `P0-Critical` / `P1-Major` / `P2-Minor` / `P3-Trivial` |
| **审核状态** | `DRAFT` / `REVIEWING` / `VERIFIED` / `APPROVED` |
| **测试环境验证** | ☐ 未验证 / ✅ 已通过 / ❌ 验证失败 |

---

## 2. 变更概述

> 简要描述本次变更做了什么，以便回滚执行者快速理解上下文。

**变更摘要**：{一句话描述变更内容}

**变更范围**：
- 涉及文件：{N} 个
- 涉及服务：{列表}
- 涉及数据库：{是/否，哪些表}
- 涉及配置：{是/否，哪些配置项}

---

## 3. 触发条件

满足以下**任一条件**时，立即触发回滚：

### 3.1 自动触发条件（监控告警）

| # | 条件描述 | 监控指标 | 阈值 | 持续时间 | 严重度 |
|:---:|:---|:---|:---|:---:|:---:|
| T1 | {条件描述} | {指标名} | > {阈值} | {持续时间} | 🔴 Critical |
| T2 | {条件描述} | {指标名} | > {阈值} | {持续时间} | 🟠 Warning |
| T3 | {条件描述} | {指标名} | < {阈值} | {持续时间} | 🔴 Critical |
| T4 | {条件描述} | {指标名} | 突增 {倍数} | {持续时间} | 🟠 Warning |

**常用参考阈值**：

| 场景 | 指标 | 正常基线 | 告警阈值 | 严重阈值 |
|:---|:---|:---|:---|:---|
| API 可用性 | 成功率 | ≥ 99.9% | < 99% | < 95% |
| API 延迟 | P99 | < 200ms | > 500ms | > 2000ms |
| 错误率 | 5xx 比例 | < 0.1% | > 1% | > 5% |
| 业务核心指标 | {如登录成功率} | ≥ 99% | < 95% | < 90% |

### 3.2 手动触发条件

| # | 触发场景 | 触发人 | 判断依据 |
|:---:|:---|:---|:---|
| M1 | 产品/运营反馈严重问题 | 产品经理 | 用户大量投诉 / 核心业务受阻 |
| M2 | 技术负责人判断风险过高 | Tech Lead | 发现潜在的数据一致性问题 |
| M3 | 安全事件 | 安全团队 | 发现漏洞利用迹象 |
| M4 | 上级指令 | CTO/管理层 | 业务决策需要回退 |

---

## 4. 回滚步骤

### 4.1 回滚步骤总览

| 步骤 | 操作名称 | 预计耗时 | 累计耗时 | 负责人 | 前置依赖 |
|:---:|:---|:---:|---:|---|:---|
| Step 1 | {操作名} | {时间} | {累计} | {角色} | 无 |
| Step 2 | {操作名} | {时间} | {累计} | {角色} | Step 1 完成 |
| Step 3 | {操作名} | {时间} | {累计} | {角色} | Step 2 完成 |
| ... | ... | ... | ... | ... | ... |

**总预计回滚时间**: ≤ {SLA 承诺时间}（P0: 5min / P1: 15min / P2: 30min）

### 4.2 详细回滚步骤

---

#### Step 1: {步骤名称}（预计 {耗时}）

**操作类型**：CODE_REVERT / CONFIG_RESTORE / DDL_ROLLBACK / DATA_RESTORE / SERVICE_RESTART

**前置条件**：
- [ ] {条件 1}
- [ ] {条件 2}

**执行命令/操作**：

```bash
# 在此填写具体的回滚命令
# 示例（代码回滚）:
git revert <commit-hash> --no-edit
git push origin main

# 示例（K8s 重启）:
kubectl rollout restart deployment/{service-name} -n {namespace}

# 示例（配置恢复）:
kubectl create configmap {name} --from-file={backup-file} -o yaml --dry-run=client | kubectl apply -f -
```

**验证方法**：
- [ ] {验证点 1}
- [ ] {验证点 2}

**失败处理**：
- 如果此步失败：{备选方案或应急联系人}

**截图/日志留存位置**：{路径或链接}

---

#### Step 2: {步骤名称}（预计 {耗时}）

（格式同 Step 1）

---

#### Step 3: {步骤名称}（预计 {耗时}）

（格式同 Step 1）

---

#### ... (按需添加更多步骤)

---

### 4.3 特殊场景回滚脚本

#### 4.3.1 数据库回滚 SQL

```sql
-- ============================================
-- 回滚 SQL: {描述}
-- 预案 ID: ROLLBACK-{YYYYMMDD}-{NNN}
-- 执行环境: {Production / Staging}
-- 执行前备份: 是/否，备份位置: {路径}
-- ============================================

-- 开启事务（确保原子性）
BEGIN;

-- Step 1: 回滚 DDL 变更
-- 示例: ALTER TABLE {table} DROP COLUMN IF EXISTS {column};
{回滚 DDL 语句};

-- Step 2: 回滚数据修正（如适用）
-- 示例: UPDATE {table} SET {column} = {old_value} WHERE {condition};
{回滚 DML 语句};

-- Step 3: 验证数据一致性
-- SELECT COUNT(*) FROM {table} WHERE {condition};
{验证查询};

-- 确认无误后提交
-- COMMIT;
-- 如有问题回滚事务
-- ROLLBACK;
```

> **⚠️ 重要提醒**：
> - 生产环境执行前必须在 Staging 环境完整演练
> - 大表操作必须使用 Online DDL 工具（gh-ost / pt-osc）
> - 涉及数据删除/修正时，先 SELECT 确认影响行数
> - DBA 必须在场监督

#### 4.3.2 配置回滚脚本

```bash
#!/bin/bash
# ============================================
# 配置回滚脚本
# 预案 ID: ROLLBACK-{YYYYMMDD}-{NNN}
# ============================================

set -euo pipefail

NAMESPACE="production"
CONFIGMAP_NAME="{configmap-name}"
BACKUP_FILE="./config-backup-${TIMESTAMP}.yaml"

echo "[$(date)] 开始配置回滚..."

# 1. 从备份恢复 ConfigMap
echo "[$(date)] 恢复 ConfigMap: ${CONFIGMAP_NAME}"
kubectl create configmap "${CONFIGMAPMAP_NAME}" \
    --from-file="${BACKUP_FILE}" \
    -n "${NAMESPACE}" \
    -o yaml --dry-run=client | kubectl apply -f -

# 2. 重启关联 Pod 使配置生效
echo "[$(date)] 重启服务 Pod..."
kubectl rollout restart deployment/{service-name} -n "${NAMESPACE}"

# 3. 等待 Pod 就绪
echo "[$(date)] 等待 Pod 就绪..."
kubectl rollout status deployment/{service-name} -n "${NAMESPACE}" --timeout=120s

# 4. 验证配置已生效
echo "[$(date)] 验证配置..."
kubectl get configmap ${CONFIGMAP_NAME} -n ${NAMESPACE} -o yaml

echo "[$(date)] 配置回滚完成!"
```

#### 4.3.3 一键回滚脚本（组合）

```bash
#!/bin/bash
# ============================================
# 一键回滚脚本
# 预案 ID: ROLLBACK-{YYYYMMDD}-{NNN}
# 预计总耗时: ≤ {N} 分钟
# ============================================

set -euo pipefail

ROLLBACK_ID="ROLLBACK-{YYYYMMDD}-{NNN}"
LOG_FILE="/var/log/rollback-${ROLLBACK_ID}-$(date +%Y%m%d-%H%M%S).log"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

error_exit() {
    log "❌ ERROR: $*"
    log "⚠️ 回滚中断于 Step ${CURRENT_STEP}，请联系应急联系人！"
    exit 1
}

# ============================================================
# Step 1: 代码回滚
# ============================================================
CURRENT_STEP=1
log "=== Step 1/${TOTAL_STEPS}: 代码回滚 ==="
cd /path/to/repo || error_exit "无法进入项目目录"

# 确认当前分支和状态
git status || error_exit "Git 状态异常"
git checkout main || error_exit "切换 main 分支失败"

# 执行 revert
COMMIT_TO_REVERT="{commit-hash}"
log "正在 revert commit: ${COMMIT_TO_REVERT}"
git revert "${COMMIT_TO_REVERT}" --no-edit || error_exit "Git revert 失败"
git push origin main || error_exit "Git push 失败"

log "✅ Step 1 完成: 代码已回滚"

# ============================================================
# Step 2: 服务重启
# ============================================================
CURRENT_STEP=2
log "=== Step 2/${TOTAL_STEPS}: 服务重启 ==="

kubectl rollout restart deployment/{service} -n production \
    || error_exit "K8s 重启失败"

kubectl rollout status deployment/{service} -n production --timeout=120s \
    || error_exit "Pod 启动超时"

log "✅ Step 2 完成: 服务已重启"

# ============================================================
# Step 3: 数据库回滚（如需要）
# ============================================================
# CURRENT_STEP=3
# log "=== Step 3/${TOTAL_STEPS}: 数据库回滚 ==="
# mysql -h ${DB_HOST} -u ${DB_USER} -p${DB_PASS} ${DB_NAME} < ./rollback.sql \
#     || error_exit "数据库回滚失败"
# log "✅ Step 3 完成: 数据库已回滚"

# ============================================================
# Step 4: 配置回滚（如需要）
# ============================================================
# CURRENT_STEP=4
# ...

# ============================================================
# Step N: 观察确认
# ============================================================
CURRENT_STEP=N
log "=== Step ${TOTAL_STEPS}/${TOTAL_STEPS}: 观察确认 ==="

log "等待 60 秒让服务稳定..."
sleep 60

log "执行健康检查..."
# 在此添加健康检查命令

log "==========================================="
log "✅✅✅ 回滚全部完成! ✅✅✅"
log "总耗时: $(($(date +%s) - START_TIME)) 秒"
log "日志文件: ${LOG_FILE}"
log "==========================================="
```

---

## 5. 回滚后验证

### 5.1 功能验证清单

| # | 验证项 | 验证方法 | 预期结果 | 实际结果 | 状态 |
|:---:|:---|:---|:---|:---|:---:|
| V1 | {验证项} | {如何验证} | {预期} | {待填} | ☐ |
| V2 | {验证项} | {如何验证} | {预期} | {待填} | ☐ |
| V3 | {验证项} | {如何验证} | {预期} | {待填} | ☐ |

### 5.2 指标恢复确认

| 指标 | 回滚前（异常值） | 回滚后（应恢复正常） | 恢复确认 |
|:---|:---|:---|:---|:---|
| {指标名} | {异常值} | {正常范围} | ☐ 已恢复 |
| {指标名} | {异常值} | {正常范围} | ☐ 已恢复 |
| {指标名} | {异常值} | {正常范围} | ☐ 已恢复 |

### 5.3 观察期要求

| 项目 | 要求 |
|:---|:---|
| 最短观察时间 | {N} 分钟（P0: 10min / P1: 30min / P2: 60min） |
| 采样频率 | 每 {N} 秒检查一次核心指标 |
| 连续正常标准 | 所有核心指标连续 {N} 次采样均在正常范围内 |

---

## 6. 应急联系人与升级路径

### 6.1 应急联系人

| 角色 | 姓名/值班 | 联系方式 | 职责 | 可用时间 |
|:---|:---|:---|:---|:---|:---|
| **On-Call (一线)** | {姓名} | {电话/Slack} | 执行回滚操作 | 7×24 |
| **技术负责人** | {姓名} | {电话/Slack} | 决策审批 | 工作时间 |
| **DBA** | {姓名} | {电话/Slack} | 数据库回滚支持 | 需提前预约 |
| **SRE** | {姓名} | {电话/Slack} | 基础设施支持 | 7×24 |
| **安全团队** | {姓名} | {电话/Slack} | 安全事件响应 | 7×24 |
| **CTO** | {姓名} | {电话/Slack} | 最高决策 | 紧急情况 |

### 6.2 升级路径

```
Level 1: On-Call 自主处理（常规回滚）
    ↓ 超过 15 分钟未解决 or 不确定
Level 2: 升级到技术负责人（TL）
    ↓ TL 无法决策 or 影响范围扩大
Level 3: 升级到架构委员会 / CTO
    ↓ 涉及法律/公关/监管
Level 4: 升级到公司管理层 + 法务/PR 团队
```

---

## 7. 回滚后动作

回滚成功完成后，**必须**完成以下事项：

### 7.1 立即执行（回滚后 30 分钟内）

- [ ] 更新变更状态为 `ROLLED_BACK`
- [ ] 记录回滚实际执行时间和各步骤耗时
- [ ] 确认所有核心指标已恢复正常
- [ ] 通知所有相关人员回滚完成

### 7.2 短期跟进（回滚后 24 小时内）

- [ ] 编写事故报告（Incident Report），包含：
  - 回滚原因（根因分析）
  - 影响范围（受影响的用户/交易量）
  - 时间线（故障发现→响应→回滚→恢复）
  - 改进措施（防止再次发生）
- [ ] 安排 Root Cause Analysis (RCA) 会议
- [ ] 更新 IMPACT_ANALYSIS.md 和 CHANGELOG.md

### 7.3 长期改进（回滚后 1 周内）

- [ ] 修复导致回滚的根本问题
- [ ] 将修复后的版本重新走发布流程
- [ ] 更新预案模板（如果发现了预案中的不足）
- [ ] 进行复盘总结，沉淀经验

---

## 8. 预案审核记录

| 审核项 | 审核人 | 审核时间 | 结论 | 意见 |
|:---|:---|:---|:---|:---|:---|
| 预案完整性 | {姓名} | {时间} | PASS / FAIL | {意见} |
| 回滚步骤可行性 | {姓名} | {时间} | PASS / FAIL | {意见} |
| 测试环境验证通过 | {姓名} | {时间} | PASS / FAIL | {意见} |
| SLA 时间达标 | {姓名} | {时间} | PASS / FAIL | {意见} |
| 应急联系人确认 | {姓名} | {时间} | PASS / FAIL | {意见} |

---

## 质量闸门检查清单

### 发布前检查（Gate Check）

- [ ] 预案基本信息（第 1 节）完整准确
- [ ] 触发条件（第 3 节）清晰可量化
- [ ] 回滚步骤（第 4 节）详细可执行
- [ ] 回滚 SQL/脚本（第 4.3 节）已在测试环境验证通过
- [ ] 回滚后验证（第 5 节）覆盖核心功能和指标
- [ ] 应急联系人（第 6 节）已确认在线且知晓职责
- [ ] 总回滚时间在 SLA 承诺范围内
- [ ] 数据回滚场景已考虑（即使本次无 DDL 变更也需确认）
- [ ] 预案审核记录（第 8 节）全部 PASS

### 回滚后检查（Post-Rollback Check）

- [ ] 所有回滚步骤按顺序执行完毕
- [ ] 功能验证清单（第 5.1 节）全部通过
- [ ] 核心指标（第 5.2 节）恢复正常
- [ ] 观察期（第 5.3 节）平稳度过
- [ ] 回滚后动作（第 7 节）已安排
