# Context Router — 按需加载路由表

> **定位**：AI 根据当前任务类型，动态决定加载哪些详细规范文档  
> **Token 节省目标**：从全量 ~77K token 降至按需 ~5K-15K token  
> **使用方式**：先加载 AI_EXECUTION_PROMPTS.md（~2K），再根据路由表按需加载  

---

## 1. 路由规则总览

| 任务类型 | 必须加载(Load) | 可选加载(Optional) | 预估Token |
|:---|:---|:---|:---|
| 新需求解析 | PRD_TEMPLATE | VERSION_ITERATION §1-§3 | ~3K |
| 代码修改 | MINIMAL_CHANGE §4,§8 | IMPACT_ANALYSIS_TEMPLATE, ROLLBACK_PLAN_TEMPLATE | ~6K |
| 新API开发 | API_SPEC_TEMPLATE | VERSION_COMPATIBILITY §2-§4 | ~4K |
| 数据库变更 | DATA_MODEL_TEMPLATE | VERSION_COMPATIBILITY §5 | ~3K |
| 写测试 | TEST_SPEC_TEMPLATE | - | ~2K |
| 发布上线 | AUDIT_REPORT_TEMPLATE, DISASTER_RECOVERY | ROLLBACK_PLAN_TEMPLATE, CHANGELOG_TEMPLATE | ~10K |
| 安全审计 | AI_CONSTRAINTS §4-§6, AI_CODE_REVIEW_CHECKLIST | ENGINEERING_CONTRACTS §10-§11 | ~8K |
| 架构评审 | ARCHITECTURE_TEMPLATE, AGENTS | DISASTER_RECOVERY §2 | ~8K |
| 全流程开发 | 全部模板（按阶段顺序加载） | - | ~25K(分批) |

---

## 2. 详细路由表

### 2.1 路由：需求解析

```
TRIGGER: 用户说 "新需求" / "需求分析" / "PRD" / "功能设计"

MUST_LOAD:
  ✅ docs/standards/templates/PRD_TEMPLATE.md        (~1,290t)
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.1      (~300t)

OPTIONAL:
  ⚡ docs/standards/VERSION_ITERATION.md §1-§3       (~2,000t) — 如需分配REQ-ID
  ⚡ docs/standards/ENGINEERING_CONTRACTS.md §1-§2   (~800t) — 如需了解契约结构

TOTAL: ~1,600t (must) ~4,400t (with optional)
```

### 2.2 路由：代码修改

```
TRIGGER: 用户说 "改代码" / "修bug" / "重构" / "修改"

MUST_LOAD:
  ✅ docs/standards/MINIMAL_CHANGE.md §4,§8           (~3,500t) — 影响分析+指令集
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.2,§3.7 (~600t)
  ✅ docs/standards/templates/AI_CODE_REVIEW_CHECKLIST.md (~2,022t)

OPTIONAL:
  ⚡ docs/standards/templates/IMPACT_ANALYSIS_TEMPLATE.md (~3,174t) — GLOBAL级变更
  ⚡ docs/standards/templates/ROLLBACK_PLAN_TEMPLATE.md  (~5,280t) — P0/P1变更
  ⚡ docs/standards/VERSION_COMPATIBILITY.md §8          (~1,500t) — 兼容性检查

TOTAL: ~6,100t (must) ~16,000t (full optional)
```

### 2.3 路由：API 开发

```
TRIGGER: 用户说 "写接口" / "API" / "REST" / "gRPC"

MUST_LOAD:
  ✅ docs/standards/templates/API_SPEC_TEMPLATE.md     (~2,625t)
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.4       (~300t)

OPTIONAL:
  ⚡ docs/standards/VERSION_COMPATIBILITY.md §2-§4    (~3,600t) — SemVer+兼容性声明
  ⚡ docs/standards/ENGINEERING_CONTRACTS.md §3        (~600t) — API契约细节

TOTAL: ~2,900t (must) ~7,100t (with optional)
```

### 2.4 路由：数据库操作

```
TRIGGER: 用户说 "建表" / "DDL" / "数据库" / "数据模型"

MUST_LOAD:
  ✅ docs/standards/templates/DATA_MODEL_TEMPLATE.md   (~1,656t)
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.5       (~300t)

OPTIONAL:
  ⚡ docs/standards/VERSION_COMPATIBILITY.md §5        (~1,800t) — Schema演进
  ⚡ docs/standards/DISASTER_RECOVERY.md §4             (~1,200t) — 备份策略

TOTAL: ~2,000t (must) ~5,000t (with optional)
```

### 2.5 路由：测试生成

```
TRIGGER: 用户说 "写测试" / "TDD" / "用例" / "覆盖率"

MUST_LOAD:
  ✅ docs/standards/templates/TEST_SPEC_TEMPLATE.md    (~1,962t)
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.6       (~200t)

OPTIONAL: 无

TOTAL: ~2,200t
```

### 2.6 路由：发布上线

```
TRIGGER: 用户说 "发布" / "部署" / "上线" / "灰度"

MUST_LOAD:
  ✅ docs/standards/templates/AUDIT_REPORT_TEMPLATE.md  (~1,920t)
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.8       (~300t)
  ✅ docs/standards/AI_CONSTRAINTS.md §10              (~1,200t) — 灰度策略

OPTIONAL:
  ⚡ docs/standards/DISASTER_RECOVERY.md                 (~3,072t) — 灾备检查
  ⚡ docs/standards/templates/ROLLBACK_PLAN_TEMPLATE.md  (~5,280t) — 回滚验证
  ⚡ docs/standards/templates/CHANGELOG_TEMPLATE.md      (~1,530t) — 变更日志
  ⚡ docs/standards/VERSION_COMPATIBILITY.md §8          (~1,500t) — SemVer校验

TOTAL: ~3,400t (must) ~13,700t (full optional)
```

### 2.7 路由：安全与合规

```
TRIGGER: 用户说 "安全" / "漏洞" / "OWASP" / "审计" / "合规"

MUST_LOAD:
  ✅ docs/standards/AI_CONSTRAINTS.md §4-§6           (~2,300t)
  ✅ docs/standards/templates/AI_CODE_REVIEW_CHECKLIST.md (~2,022t)

OPTIONAL:
  ⚡ docs/standards/ENGINEERING_CONTRACTS.md §10-§11   (~1,500t) — 安全契约
  ⚡ docs/standards/DISASTER_RECOVERY.md §7             (~800t) — 监控告警

TOTAL: ~4,300t (must) ~6,600t (with optional)
```

### 2.8 路由：架构设计

```
TRIGGER: 用户说 "架构" / "拓扑" / "微服务" / "系统设计"

MUST_LOAD:
  ✅ docs/standards/templates/ARCHITECTURE_TEMPLATE.md   (~2,160t)
  ✅ docs/standards/AGENTS.md §1-§3                      (~1,500t) — 角色协作
  ✅ docs/standards/AI_EXECUTION_PROMPTS.md §3.3         (~400t)

OPTIONAL:
  ⚡ docs/standards/DISASTER_RECOVERY.md §2              (~1,200t) — 多活架构
  ⚡ docs/standards/VERSION_COMPATIBILITY.md §6          (~1,500t) — 多版本共存

TOTAL: ~4,100t (must) ~6,800t (with optional)
```

---

## 3. Token 预算对比

| 场景 | 全量加载 | 按需加载 | 节省比例 |
|:---|:---:|:---:|:---:|
| 写一个简单函数 | ~77,000t | ~6,100t | **92%** |
| 开发一个新API | ~77,000t | ~2,900t | **96%** |
| 修复一个bug | ~77,000t | ~6,100t | **92%** |
| 发布一个版本 | ~77,000t | ~3,400t | **96%** |
| 全流程需求到交付 | ~77,000t | ~25,000t(分批) | **68%** |

---

## 4. 加载优先级算法

```python
def select_context(task_type, impact_level, priority):
    base = ["AI_EXECUTION_PROMPTS.md"]  # 始终加载 (~2,000t)
    
    router = {
        "new_requirement": ["PRD_TEMPLATE"],
        "code_change": ["MINIMAL_CHANGE.md§4,§8", "AI_CODE_REVIEW_CHECKLIST"],
        "new_api": ["API_SPEC_TEMPLATE"],
        "database": ["DATA_MODEL_TEMPLATE"],
        "test": ["TEST_SPEC_TEMPLATE"],
        "release": ["AUDIT_REPORT_TEMPLATE", "AI_CONSTRAINTS§10"],
        "security": ["AI_CONSTRAINTS§4-§6", "AI_CODE_REVIEW_CHECKLIST"],
        "architecture": ["ARCHITECTURE_TEMPLATE", "AGENTS.md§1-§3"],
    }
    
    must_load = base + router.get(task_type, [])
    
    if impact_level in ["REGIONAL", "GLOBAL"]:
        must_load.append("IMPACT_ANALYSIS_TEMPLATE")
    
    if priority in ["P0", "P1"]:
        must_load.append("ROLLBACK_PLAN_TEMPLATE")
    
    return must_load
```

---

## 5. Anti-Pattern：过度加载检测

以下情况说明你加载了过多上下文：

| 信号 | 问题 | 解决方案 |
|:---|:---|:---|
| 加载了 >15K token 但只做简单CRUD | 过度加载 | 使用路由表重新选择 |
| 同时加载了 MINIMAL_CHANGE + ARCHITECTURE + DISASTER_RECOVERY | 场景不匹配 | 按实际任务类型筛选 |
| 加载了全部9个模板 | 全量加载 | 分阶段按需加载 |
| 加载了 VERSION_ITERATION 全文但只需分配ID | 粒度过粗 | 仅加载 §1 |

---

**本文件与 AI_EXECUTION_PROMPTS.md 配合使用，构成完整的分层加载体系。**
