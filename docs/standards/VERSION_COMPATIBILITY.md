# VERSION_COMPATIBILITY.md - 功能版本兼容性方案规范

> **定位**：定义 Semantic Versioning 完整规则、兼容性保障机制、多版本共存策略
> **适用范围**：所有对外发布的 API、DDL、SDK、配置变更必须强制遵循
> **关联文件**：[AI_GOVERNANCE.md](./AI_GOVERNANCE.md)、[VERSION_ITERATION.md](./VERSION_ITERATION.md)、[API_SPEC_TEMPLATE.md](./templates/API_SPEC_TEMPLATE.md)
> **版本**：v1.0
> **生效日期**：2026-04-29

---

## 1. Semantic Versioning 完整定义

### 1.1 版本号格式规范

采用 [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) 标准，格式为：

```
{MAJOR}.{MINOR}.{PATCH}-{PRERELEASE}+{BUILD}
```

| 组成部分 | 格式 | 示例 | 说明 |
|:---|:---|:---|:---|
| MAJOR | 非负整数 | `1`, `2` | 不兼容的 API 变更 |
| MINOR | 非负整数 | `0`, `3` | 向下兼容的功能新增 |
| PATCH | 非负整数 | `0`, `7` | 向下兼容的问题修正 |
| PRERELEASE | 点分隔标识符 | `alpha.1`, `rc.2` | 预发布版本（可选） |
| BUILD | 点分隔标识符 | `20260429`, `exp.sha.5114f85` | 构建元数据（可选） |

**完整示例**：
- `2.1.0` — 正式发布，MAJOR=2, MINOR=1, PATCH=0
- `1.0.0-alpha.1` — 第一个 alpha 预发布版
- `1.0.0-rc.1+build.123` — 候选发布版 + 构建信息

### 1.2 版本升级触发条件矩阵

#### API 层

| 变更类型 | MAJOR ↑ | MINOR ↑ | PATCH ↑ | 示例 |
|:---|:---|:---|:---|:---|
| **路径变更** | ✅ | ❌ | ❌ | `/api/v1/users` → `/api/v2/members` |
| **HTTP 方法变更** | ✅ | ❌ | ❌ | POST 创建 → PUT 创建 |
| **必填参数变可选** | ✅ | ❌ | ❌ | 校验逻辑变化可能导致行为差异 |
| **可选参数变必填** | ✅ | ❌ | ❌ | 旧客户端不传此参数会报错 |
| **删除接口** | ✅ | ❌ | ❌ | 移除端点 |
| **删除响应字段** | ✅ | ❌ | ❌ | 依赖该字段的客户端会出错 |
| **修改参数名** | ✅ | ❌ | ❌ | 字段重命名 |
| **修改参数类型** | ✅ | ❌ | ❌ | 类型转换可能失败 |
| **修改错误码含义** | ✅ | ❌ | ❌ | 错误处理逻辑变化 |
| **新增接口** | ❌ | ✅ | ❌ | 新增端点 |
| **新增请求字段（可选）** | ❌ | ✅ | ❌ | 新增可选参数 |
| **新增响应字段** | ❌ | ✅ | ❌ | 新增返回字段 |
| **新增请求头（可选）** | ❌ | ✅ | ❌ | 新增可选 Header |
| **Bug 修复（行为不变）** | ❌ | ❌ | ✅ | 修复计算错误 |
| **文档/注释更新** | ❌ | ❌ | ✅ | 文案修正 |
| **性能优化（行为不变）** | ❌ | ❌ | ✅ | 查询优化 |

#### DDL 层

| 变更类型 | MAJOR ↑ | MINOR ↑ | PATCH ↑ | 兼容性要求 |
|:---|:---|:---|:---|:---|
| **删除列** | ✅ | ❌ | ❌ | 在线查询可能报错 |
| **修改列类型（不兼容）** | ✅ | ❌ | ❌ | INT → VARCHAR 数据截断风险 |
| **修改列名** | ✅ | ❌ | ❌ | ORM 映射失效 |
| **删除表** | ✅ | ❌ | ❌ | 引用该表的代码全部失效 |
| **修改主键** | ✅ | ❌ | ❌ | 关联关系破坏 |
| **新增列（带 DEFAULT NOT NULL）** | ❌ | ✅ | ❌ | 向后兼容 |
| **新增列（可 NULL，无 DEFAULT）** | ⚠️ 视情况 | ✅ | ❌ | 旧代码可能有 NULL 问题 |
| **新增索引** | ❌ | ✅ | ❌ | 写入性能影响但功能兼容 |
| **修改列默认值** | ⚠️ 视情况 | ✅ | ❌ | 影响新行插入行为 |
| **修改列注释** | ❌ | ❌ | ✅ | 纯元数据变更 |
| **修改表注释** | ❌ | ❌ | ✅ | 纯元数据变更 |

> **⚠️ 注意**：DDL 的 MAJOR/MINOR 判定需结合业务场景——如果新列对旧查询无影响则为 MINOR，如果旧代码因 NULL 值报错则应视为 MAJOR。

#### SDK / Client Library 层

| 变更类型 | MAJOR ↑ | MINOR ↑ | PATCH ↑ |
|:---|:---|:---|:---|
| 删除公开类/接口/方法 | ✅ | ❌ | ❌ |
| 修改方法签名（参数数量/类型/顺序） | ✅ | ❌ | ❌ |
| 修改公开类继承关系 | ✅ | ❌ | ❌ |
| 修改异常类型（抛出新的 checked exception） | ✅ | ❌ | ❌ |
| 新增公开类/接口/方法 | ❌ | ✅ | ❌ |
| 新增可选配置项 | ❌ | ✅ | ❌ |
| 内部实现重构（公开接口不变） | ❌ | ❌ | ✅ |
| Bug 修复 | ❌ | ❌ | ✅ |

### 1.3 版本号递增决策树

```mermaid
flowchart TD
    A[准备发布新版本] --> B{本次变更是否<br/>影响现有客户端?}
    
    B -->|是 - 不兼容| C[MAJOR + 1]
    B -->|否 - 兼容| D{是否新增了<br/>公开可见的功能?}
    
    D -->|是| E[MINOR + 1]
    D -->|否| F{是否仅修复了 Bug?}
    
    F -->|是| G[PATCH + 1]
    F -->|否| H[无需发版<br/>或仅内部重构]
    
    C --> I[生成 Breaking Change 报告]
    E --> J[生成 Release Notes]
    G --> J
    
    I --> K[通知所有下游消费者]
    J --> L[更新 CHANGELOG]
```

---

## 2. 兼容性声明强制要求

### 2.1 Release Notes 标准结构

每个版本的发布必须包含以下声明：

```yaml
release_note:
  version: "1.2.0"
  previous_version: "1.1.0"
  release_date: "2026-04-29"
  release_type: STABLE  # STABLE / BETA / ALPHA / RC

  compatibility:
    type: NON_BREAKING  # BREAKING / NON_BREAKING
    semver_action: MINOR  # MAJOR / MINOR / PATCH
    
    breaking_changes: []  # Breaking Change 清单（type=BREAKING 时非空）
      # - description: "登录接口移除 password 参数"
      #   affected_apis:
      #     - "POST /api/v1/auth/login"
      #   migration_required: true
      #   migration_guide: "/docs/migration/1.1-to-1.2.md"
    
    deprecated_items:  # 本次废弃的 API/功能列表
      - item: "POST /api/v1/auth/legacy-login"
        since_version: "1.2.0"
        removal_target_version: "2.0.0"
        removal_date: "2026-10-01"
        replacement: "POST /api/v1/auth/sms/login"
        reason: "安全升级，支持多因素认证"

    new_features:  # 新增功能清单
      - feature: "短信验证码登录"
        apis:
          - "POST /api/v1/auth/sms/send"
          - "POST /api/v1/auth/sms/verify"
        docs: "/docs/features/sms-login.md"

    bug_fixes:  # Bug 修复清单
      - fix: "修复登录超时时间配置未生效 (#123)"
        severity: HIGH

  client_compatibility:
    minimum_client_version: "1.0.0"       # 最低兼容客户端版本
    recommended_client_version: "1.2.0"    # 推荐客户端版本
    deprecated_client_versions:            # 即将不再支持的客户端版本
      - version: "< 1.0.0"
        sunset_date: "2026-07-01"
  
  migration_guide: "/docs/migration/1.1-to-1.2.md"  # 迁移指南路径
  
  testing_summary:
    compatibility_test_passed: true
    backward_compat_test_result: "PASS"    # PASS / FAIL / N/A
    forward_compat_test_result: "PASS"     # PASS / FAIL / N/A
    test_coverage: "92%"
```

### 2.2 Breaking Change 强制声明规则

当发布包含 Breaking Change 时，**必须**满足：

| 要求 | 说明 | 违规后果 |
|:---|:---|:---|
| MAJOR 版本号已递增 | 如从 `1.x` 升至 `2.x` | AI 必须拒绝发布 |
| breaking_changes 列表非空 | 每项 Breaking Change 有详细描述 | AI 必须拒绝发布 |
| migration_guide 已编写 | 提供迁移指南文档 | 发布阻塞 |
| 废弃公告已提前 ≥ 90 天 | 对于已存在的 API 移除 | 发布阻塞 |
| 下游消费者已通知 | 通过邮件/Slack/工单系统 | 记录违规 |
| 兼容性测试通过 | v1 客户端调用 v2 服务有明确处理 | 测试不通过则阻塞 |

### 2.3 Non-Breaking Change 声明要求

即使是非破坏性变更，也必须声明：

```yaml
compatibility_assertion:
  type: NON_BREAKING
  assertion_reason:
    - "新增接口不影响现有接口行为"
    - "新增字段均为可选，旧客户端忽略即可"
    - "DDL 新增列带有 DEFAULT 值"
  verified_by:
    - "单元测试全量通过 (覆盖率 92%)"
    - "集成测试向后兼容验证通过"
    - "旧版 SDK 调用新版服务回归测试通过"
```

---

## 3. 向后兼容性保障 (Backward Compatibility)

### 3.1 核心原则

> **旧客户端必须能够继续使用新版本的服务，无需任何修改**

### 3.2 API 层兼容策略矩阵

| 策略模式 | 适用场景 | 实施方式 | 复杂度 |
|:---|:---|:---|:---|
| **URL 版本路由** | API 结构性变更（路径、方法、参数模型大改） | `/api/v1/resource` 与 `/api/v2/resource` 并存运行 | 中 |
| **Content Negotiation** | 响应格式差异或字段模型调整 | `Accept: application/vnd.api.v2+json` 头协商 | 中 |
| **Feature Flag** | 渐进式功能发布、灰度上线 | 按 user_id / tenant_id / percentage 灰度开关 | 低 |
| **Adapter Pattern** | 内部重构但对外契约不变 | 新旧实现通过适配器统一对外接口 | 高 |
| **Default Value 兼容** | 新增可选参数 | 新参数带合理默认值，旧请求不传时使用默认值 | 低 |
| **宽松解析 (Lenient Parsing)** | 响应体新增字段 | 客户端 JSON 解析器忽略未知字段 | 低 |

### 3.3 URL 版本路由架构设计

```mermaid
graph LR
    subgraph Clients
        C1[Client v1]
        C2[Client v2]
    end
    
    subgraph Gateway[API Gateway]
        GW[路由层]
        GW -->|/api/v1/**| RV1[v1 Router]
        GW -->|/api/v2/**| RV2[v2 Router]
    end
    
    subgraph Services
        S1[Service V1 Instance]
        S2[Service V2 Instance]
        DB[(Shared Database)]
    end
    
    C1 -->|Accept: v1| GW
    C2 -->|Accept: v2| GW
    RV1 --> S1
    RV2 --> S2
    S1 --> DB
    S2 --> DB
    S2 -->|Legacy Adapter| S1
```

**路由规则示例**：

```yaml
# API Gateway 路由配置
routes:
  - path: "/api/v1/*"
    backend: "service-v1"
    headers:
      X-API-Version: "1.x"
    deprecated: false
    
  - path: "/api/v2/*"
    backend: "service-v2"
    headers:
      X-API-Version: "2.x"
    deprecated: false
    
  # 废弃路由（返回 410 Gone）
  - path: "/api/legacy/*"
    backend: null
    status_code: 410
    response_body:
      error:
        code: "API_GONE"
        message: "This API has been removed. Please migrate to v2."
        docs_url: "/docs/migration/legacy-to-v2"
    deprecated: true
    sunset_date: "2026-07-01"
```

### 3.4 废弃策略 (Deprecation Policy)

#### 日落时间线 (Sunset Timeline)

```
T+0d   ┃ 发布新版本，标记旧版接口为 @Deprecated
        ┃ 同时在响应头增加 Warning: 299 - "Deprecated"
        ┃ 更新文档标注 "Deprecated since vX.Y"
        │
T+30d  ┃ 发送首次废弃通知给下游消费者
        ┃ （邮件/Slack 公告 + 工单通知）
        │
T+90d  ┃ 日志级别提升为 WARN（每个调用打一条）
        ┃ 发送二次提醒："将在 T+180d 移除"
        │
T+180d ┃ 返回 HTTP 410 Gone 或自定义 Deprecated 头
        ┃ Response Header: Sunset: Sat, 01 Oct 2026 00:00:00 GMT
        ┃ Response Header: Deprecation: true, version="1.0"
        │
T+270d ┃ 正式移除旧版本（需提前 30 天最终公告）
        ┃ 清理路由规则和代码
        ┃ 归档文档到 /docs/archived/
```

#### 废弃响应格式

```json
{
  "error": {
    "code": "DEPRECATED_API",
    "message": "This API version is deprecated and will be removed on 2026-10-01",
    "sunset": "2026-10-01T00:00:00Z",
    "alternative": {
      "url": "/api/v2/users",
      "method": "GET",
      "migration_guide": "https://docs.example.com/migration/v1-to-v2"
    },
    "requestId": "trace-uuid",
    "timestamp": "2026-04-29T12:00:00Z"
  }
}
```

---

## 4. 向前兼容性设计 (Forward Compatibility)

### 4.1 核心原则

> **当前版本的客户端应当能够容忍未来版本引入的变化**

### 4.2 设计原则与反模式

| 原则 | ✅ 正确做法 | ❌ 反模式 |
|:---|:---|:---|
| **宽松输入严格输出** | 接收端容忍未知字段，发送端只发送已知字段 | 严格校验请求体 schema，未知字段直接 400 |
| **默认值防御** | 新增配置项/字段必须有合理默认值 | 新增必填项导致旧配置启动失败 |
| **Schema 演进安全** | DDL 加列使用 `DEFAULT NOT NULL` | 加可空列导致 SELECT * 代码出现 NPE |
| **协议缓冲兼容** | Protobuf/Thrift 字段编号永不回收 | 复用已删除的字段编号导致数据混乱 |
| **枚举扩展安全** | 新增枚举值作为独立 case 处理 | switch/case 无 default 分支，新值导致异常 |

### 4.3 未知字段处理规范

#### JSON API 场景

```javascript
// ✅ 正确：未知字段透传存储（推荐）
function processRequest(body) {
  const { knownField1, knownField2, ...unknownFields } = body;
  
  processKnownFields({ knownField1, knownField2 });
  
  if (Object.keys(unknownFields).length > 0) {
    storeUnknownFields(unknownFields); // 存储以备后续使用
    logInfo(`Received unknown fields: ${Object.keys(unknownFields).join(', ')}`);
  }
}

// ✅ 可接受：静默忽略未知字段（简单场景）
function processRequestSimple(body) {
  const data = pick(body, ['field1', 'field2', 'field3']); // 只提取已知字段
  return process(data);
}

// ❌ 错误：严格 schema 校验导致未来版本失败
function badProcess(body) {
  const schema = { field1: 'string', field2: 'number' }; // 固定 schema
  const result = strictValidate(body, schema); // 未来新增字段会导致 400
  return process(result);
}
```

#### DDL Schema 演进安全

```sql
-- ✅ 正确：加列带 DEFAULT NOT NULL（向前+向后兼容）
ALTER TABLE users 
ADD COLUMN phone VARCHAR(20) NOT NULL DEFAULT '' 
COMMENT '手机号';

-- ✅ 正确：大表使用 Online DDL 工具
-- gh-ost: gh-ost --alter="ADD COLUMN phone VARCHAR(20) NOT NULL DEFAULT ''" ...
-- pt-osc: pt-online-schema-change --alter="ADD COLUMN ..." ...

-- ⚠️ 有条件可接受：加可空列（需确认业务代码能处理 NULL）
ALTER TABLE users 
ADD COLUMN nickname VARCHAR(50) DEFAULT NULL 
COMMENT '昵称';
-- 注意：必须检查所有 SELECT * 和 ORM 映射是否能处理 NULL

-- ❌ 错误：修改现有列类型（不兼容）
ALTER TABLE users MODIFY COLUMN age VARCHAR(10);  -- INT → VARCHAR
-- 应当：新增列 + 双写 + 数据迁移 + 切流
```

#### Protobuf/Thrift 兼容

```protobuf
// ✅ 正确：新增字段追加到末尾，编号递增
syntax = "proto3";
message User {
  int64 id = 1;           // 永不删除/修改
  string username = 2;    // 永不删除/修改
  string email = 3;       // 永不删除/修改
  string phone = 4;       // 新增字段：编号 4（下一个可用编号）
  // 注意：编号 5 被预留，不可复用
  reserved 5;
  reserved "deprecated_field";
}

// ❌ 错误：复用已删除的编号
// message User {
//   int64 id = 1;
//   string new_field = 2;  // ❌ 编号 2 曾经属于 username，旧数据会被错误解析
// }
```

---

## 5. 多版本共存架构

### 5.1 共存周期管理

| 阶段 | 时长 | 操作 | 网关行为 | 服务状态 |
|:---|:---|:---|:---|:---|
| **并行期** | T ~ T+90d | v1/v2 同时提供服务 | 按版本头路由 | 两个版本 Pod 并行运行 |
| **迁移引导期** | T+90d ~ T+180d | 引导客户端升级 | v1 请求返回 Warning 头 | v1 维护模式（仅热修） |
| **日落警告期** | T+180d ~ T+270d | v1 返回 410 Gone | v1 路由到 fallback 页面 | v1 进入 Read-Only（如适用） |
| **清理期** | T+270d+ | 移除 v1 代码和路由 | v1 路由返回 404 | v1 Pod 缩容至 0 |

### 5.2 数据库版本兼容策略

| 场景 | 策略 | 推荐工具 | 兼容性保证 |
|:---|:---|:---|:---|
| **小表加列 (< 100万行)** | 直接 ALTER TABLE | MySQL原生DDL | 使用 DEFAULT NOT NULL |
| **大表加列 (≥ 100万行)** | Online DDL | gh-ost / pt-osc | 无锁、低影响 |
| **改列类型** | 新列 + 双写 + 迁移 | 应用层脚本 | 双写期间两列同步 |
| **加索引（大表）** | Online DDL | gh-ost / pt-osc | 避免锁表 |
| **分库分表变更** | 双写 + 数据校验 + 切流 | 自研/开源工具 | 灰度切流 |
| **删列/删表** | 先确认无引用 → 再执行 | 脚本 + 回滚预案 | 提前 ≥ 90天通知 |

#### 双写迁移流程（改列类型示例）

```mermaid
sequenceDiagram
    participant App as 应用服务
    participant DB as 数据库
    
    Note over App,DB: Phase 1: 准备
    App->>DB: ALTER TABLE t ADD COLUMN new_col TYPE (DEFAULT ...)
    
    Note over App,DB: Phase 2: 双写
    App->>DB: INSERT/UPDATE 同时写 old_col 和 new_col
    App->>DB: 后台任务回填历史数据 old_col → new_col
    
    Note over App,DB: Phase 3: 校验
    App->>DB: 对比 old_col 和 new_col 数据一致性
    DB-->>App: 校验通过
    
    Note over App,DB: Phase 4: 切读
    App->>App: 代码改为读取 new_col
    App->>DB: 灰度发布（先 1% → 10% → 50% → 100%）
    
    Note over App,DB: Phase 5: 清理
    App->>DB: 确认稳定运行 7 天
    App->>DB: ALTER TABLE t DROP COLUMN old_col
```

### 5.3 配置文件版本兼容

| 配置变更类型 | 兼容策略 | 示例 |
|:---|:---|:---|
| **新增配置项（带默认值）** | 向后兼容 | `new_feature.enabled: false` |
| **删除配置项** | 启动时 WARN，忽略未知配置 | 旧配置文件中多余项不报错 |
| **重命名配置项** | 双向兼容期 | 同时读取新旧名称，WARN 旧名称 |
| **修改配置值格式** | 版本化配置 | `config_format_version: 2` |

#### 配置兼容加载示例

```python
# ✅ 正确：配置加载兼容设计
def load_config(config_path):
    raw = yaml.safe_load(open(config_path))
    
    config = Config()
    
    # 新配置名优先，旧配置名降级（兼容过渡期）
    config.database_host = raw.get('database.host') or raw.get('db_host', 'localhost')
    config.database_port = raw.get('database.port') or raw.get('db_port', 3306)
    
    # 新增配置项带默认值
    config.connection_pool_size = raw.get('database.pool_size', 10)
    config.query_timeout_ms = raw.get('database.query_timeout', 3000)
    
    # 检测废弃配置并告警
    deprecated_keys = ['db_host', 'db_port']
    for key in deprecated_keys:
        if key in raw:
            logger.warning(f"Config '{key}' is deprecated, use 'database.{key.replace('db_', '')}' instead")
    
    # 检测未知配置（不报错，仅记录）
    known_keys = {'database', 'server', 'logging'}
    for section in raw:
        if section not in known_keys:
            logger.info(f"Unknown config section '{section}', will be ignored")
    
    return config
```

---

## 6. 兼容性测试矩阵

### 6.1 强制覆盖的测试场景

| 测试场景 | v1 Client → v2 Service | v2 Client → v1 Service | v2 Client → v2 Service | 优先级 |
|:---|:---|:---|:---|:---|
| **正常请求（标准字段）** | ✅ 必须通过 | ✅ 必须通过 | ✅ 必须通过 | P0 |
| **含新字段的请求** | ✅ 忽略新字段正常处理 | ⚠️ 可能降级（缺少新字段走默认逻辑） | ✅ 正常处理 | P0 |
| **缺少新字段的请求** | ✅ 正常（使用默认值） | ✅ 正常（v1 本身就没有该字段） | ⚠️ 校验可能失败（如果新字段被标为 required） | P0 |
| **废弃接口调用** | ✅ 正常响应(+Deprecation Warning) | ✅ 正常（如果是 v1 接口） | ⚠️ 410 Gone | P1 |
| **大量并发请求** | ✅ 性能在阈值内 | ✅ 性能在阈值内 | ✅ 性能在阈值内 | P0 |
| **网络超时/重试** | ✅ 幂等重试成功 | ✅ 幂等重试成功 | ✅ 幂等重试成功 | P0 |
| **异常输入（边界值）** | ✅ 返回正确错误码 | ✅ 返回正确错误码 | ✅ 返回正确错误码 | P1 |

### 6.2 兼容性自动化检查点 (Compatibility Gates)

每次 CI/CD 发布流水线中，**必须**包含以下自动化检查：

```
=== Semantic Versioning 检查 ===
□ 当前版本号符合 SemVer 2.0.0 格式
□ 相较上一版本，版本号方向正确（不会倒退）
□ Breaking Change 清单非空时，MAJOR 版本号已递增
□ Non-Breaking 变更时，MAJOR 版本号未递增

=== 向后兼容性检查 ===
□ 所有废弃 API 已标注 sunset 日期
□ 废弃 API 的日落期 ≥ 90 天（强制移除除外）
□ 新增 DDL 字段带有 DEFAULT 值（NOT NULL 或合理的 NULL）
□ 移除的 API 在网关层返回 410 Gone（而非 404 Not Found）

=== 向前兼容性检查 ===
□ JSON 解析器配置为宽松模式（忽略未知字段）
□ Protobuf/Thrift 无字段编号复用
□ 枚举 switch 包含 default 分支
□ 新增配置项均有默认值

=== 文档完整性检查 ===
□ Release Notes 包含完整的 Added/Changed/Deprecated/Removed 分类
□ Breaking Change 时 migration_guide 链接有效
□ COMPATIBILITY_MATRIX.md 已更新
□ CHANGELOG.md 条目与实际变更一致
```

### 6.3 兼容性测试报告模板

```markdown
# 兼容性测试报告

## 基本信息
- **版本**: 1.2.0
- **测试日期**: 2026-04-29
- **测试环境**: Staging
- **测试 Agent**: ai-test-agent-v2

## 测试结果汇总

| 测试维度 | 用例数 | 通过 | 失败 | 通过率 |
|:---|:---|:---|:---|:---:|
| v1→v2 向后兼容 | 25 | 24 | 1 | 96% |
| v2→v1 向前兼容 | 18 | 18 | 0 | 100% |
| v2→v2 全量回归 | 42 | 42 | 0 | 100% |
| **合计** | **85** | **84** | **1** | **98.8%** |

## 失败用例详情

| 用例ID | 场景 | 预期 | 实际 | 严重度 | 状态 |
|:---|:---|:---|:---|:---|:---|:---|
| COMPAT-V1V2-015 | v1客户端传新字段phone | 忽略phone正常返回 | phone字段被写入数据库 | Medium | FIXING |

## 结论

- **兼容性评级**: ✅ CONDITIONAL_PASS（1 个 Medium 问题待修复）
- **建议操作**: 修复 COMPAT-V1V2-015 后可发布
- **Breaking Change**: 否
```

---

## 7. SDK / Client 版本适配管理

### 7.1 SDK 版本矩阵

维护一份官方支持的客户端版本矩阵：

```yaml
sdk_compatibility_matrix:
  sdk_name: "example-client-sdk"
  sdk_language: "java"
  current_version: "2.1.0"

  server_support_matrix:
    server_version: "2.x":
      min_sdk_version: "2.0.0"
      recommended_sdk: "2.1.0"
      deprecated_sdks:
        - version: "< 2.0.0"
          reason: "不支持新的认证方式"
          sunset: "2026-06-01"
    
    server_version: "1.x":  # 旧版服务器（维护模式）
      min_sdk_version: "1.0.0"
      recommended_sdk: "1.5.0"
      notes: "仅支持安全补丁，不再添加新功能"

  sdk_release_history:
    - version: "2.1.0"
      date: "2026-04-29"
      compatible_servers: ["2.x"]
      changes:
        - "新增 SmsLoginClient"
        - "修复连接池泄漏问题"
      breaking: false
    
    - version: "2.0.0"
      date: "2026-01-15"
      compatible_servers: ["2.x"]
      changes:
        - "重构认证模块"
        - "移除 LegacyAuthClient（Breaking）"
      breaking: true
      migration_from: "1.5.0"
```

### 7.2 客户端适配指南

为下游消费者提供标准的适配指南：

```markdown
# 从 v1 迁移到 v2 适配指南

## 快速迁移清单

- [ ] 1. 升级 SDK 到 ≥ 2.0.0
- [ ] 2. 替换 `LegacyAuthClient.login()` 为 `AuthClient.passwordLogin()`
- [ ] 3. 请求头增加 `X-API-Version: 2`
- [ ] 4. 处理新增的错误码 `AUTH_SMS_REQUIRED (4501)`
- [ ] 5. 更新响应模型（新增 `phone` 字段）

## 代码对比

### 登录接口
// v1 (已废弃)
LegacyAuthClient client = new LegacyAuthClient(config);
LoginResponse resp = client.login(username, password);

// v2 (推荐)
AuthClient client = new AuthClient.builder()
    .withConfig(config)
    .withApiVersion("2")
    .build();
LoginResponse resp = client.passwordLogin(username, password);
// 或使用短信登录
LoginResponse resp = client.smsLogin(phone, smsCode);
```

---

## 8. AI 执行指令集

### 指令：`[COMPAT-CHECK]`

> **触发时机**：每次发布前（CI/CD 流水线的 Gate 阶段）
>
> **执行逻辑**：
> 1. 解析当前版本 vs 上一版本的 diff
> 2. 自动分类变更（Added/Changed/Deprecated/Removed/Broken/Fixed）
> 3. 判定 SemVer 版本号是否正确递增
> 4. 检查 Breaking Change 是否有完整声明和迁移指南
> 5. 运行兼容性测试矩阵中的自动化用例
> 6. 输出兼容性测试报告
> 7. **任一 P0 检查项不通过则阻断发布**

### 指令：`[SEMVER-AUTO]`

> **触发时机**：完成代码变更后，自动建议下一版本号
>
> **执行逻辑**：
> 1. 扫描本次所有变更文件
> 2. 分析变更类型（对照第 1.2 节矩阵）
> 3. 输出建议版本号及理由
> 4. 若检测到 Breaking Change 但版本号未升 MAJOR，**发出警告**

### 指令：`[SUNSET-CHECK]`

> **触发时机**：标记任何 API/功能为 @Deprecated 时
>
> **执行逻辑**：
> 1. 检查是否已设置 sunset 日期
> 2. 确认是否有替代方案（replacement）
> 3. 检查替代方案是否已就绪
> 4. 生成废弃公告模板
> 5. 设置日历提醒（T+30d, T+90d, T+180d, T+270d）

---

## 9. 与其他规范的集成

### 9.1 与 VERSION_ITERATION.md 的集成

| 本规范章节 | 对应 VERSION_ITERATION 章节 | 关系 |
|:---|:---|:---|
| 第 1 节 (SemVer 定义) | 第 1.1 节 (需求版本号格式) | REQ 版本驱动 API/DDL/SDK 版本联动 |
| 第 2 节 (兼容性声明) | 第 2.2 节 (CR 模板) | CR 中必须包含兼容性断言 |
| 第 5 节 (多版本共存) | 第 4 节 (生命周期状态机) | v1 废弃 → SUPERSEDED → DEPRECATED |
| 第 6 节 (兼容性测试) | 第 3 节 (影响分析) | 影响分析必须包含兼容性评估 |

### 9.2 与 API_SPEC_TEMPLATE.md 的集成

在 [API_SPEC_TEMPLATE.md](./templates/API_SPEC_TEMPLATE.md) 中新增以下**强制章节**：

```markdown
## 9. 版本兼容性声明（COMPATIBILITY_MATRIX）

| 维度 | 声明内容 |
|:---|:---|
| **当前版本** | v1.2.0 |
| **上一版本** | v1.1.0 |
| **变更类型** | NON_BREAKING / BREAKING |
| **Breaking Changes** | [清单或 N/A] |
| **废弃接口** | [清单或 N/A] |
| **新增接口** | [清单或 N/A] |
| **Sunset 日程** | [日程表或 N/A] |
| **最低兼容客户端** | v1.0.0 |
| **迁移指南** | [链接] |
```

---

## 10. 版本历史

| 版本 | 日期 | 修改内容 | 作者 |
|:---|:---|:---|:---|
| v1.0 | 2026-04-29 | 初始版本，定义完整的版本兼容性管理体系 | System |
