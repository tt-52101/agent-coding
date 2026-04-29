# API_SPEC_TEMPLATE.md - API契约定义模板

> **适用阶段**：契约定义阶段（阶段3）
> **产出物标识**：`API.yaml`（OpenAPI 3.1）
> **关联文件**：`SKILL.md`

---

## 1. API基本信息

| 字段 | 内容 |
|:---|:---|
| **API ID** | `API-XXX` |
| **API名称** | [API所属服务/模块] |
| **版本** | `v1.x`（强制语义化版本） |
| **协议** | `REST` / `gRPC` / `GraphQL` |
| **基础路径** | `/api/v1/[service]` |
| **关联需求** | `REQ-XXX` |
| **创建时间** | `YYYY-MM-DD` |

---

## 2. 全局Header定义

| Header名称 | 必填 | 类型 | 用途 | 示例值 |
|:---|:---|:---|:---|:---|
| `X-Idempotency-Key` | 写操作必填 | string | 唯一请求标识，确保幂等性 | `uuid-v4` |
| `X-Trace-Id` | 必填 | string | 链路追踪ID | `trace-uuid` |
| `X-Version` | 必填 | string | API版本 | `v1.0` |
| `Authorization` | 安全接口必填 | string | 认证令牌 | `Bearer xxx` |
| `Content-Type` | 必填 | string | 请求体格式 | `application/json` |

---

## 3. 错误代码矩阵

### 3.1 客户端错误（4xx）

| 错误码 | 错误类型 | 描述 | 处理建议 |
|:---|:---|:---|:---|
| 400 | `BAD_REQUEST` | 请求参数错误 | 检查请求参数格式 |
| 401 | `UNAUTHORIZED` | 未授权 | 重新登录获取令牌 |
| 403 | `FORBIDDEN` | 禁止访问 | 检查权限配置 |
| 404 | `NOT_FOUND` | 资源不存在 | 确认资源ID是否正确 |
| 409 | `CONFLICT` | 资源冲突 | 使用幂等键重试 |
| 422 | `UNPROCESSABLE_ENTITY` | 请求体验证失败 | 检查字段约束 |
| 429 | `TOO_MANY_REQUESTS` | 请求过于频繁 | 稍后重试或联系管理员 |

### 3.2 服务端错误（5xx）

| 错误码 | 错误类型 | 描述 | 处理建议 |
|:---|:---|:---|:---|
| 500 | `INTERNAL_ERROR` | 系统内部错误 | 记录日志，通知运维 |
| 502 | `BAD_GATEWAY` | 网关错误 | 重试或联系管理员 |
| 503 | `SERVICE_UNAVAILABLE` | 服务不可用 | 稍后重试 |
| 504 | `GATEWAY_TIMEOUT` | 网关超时 | 增加超时时间或重试 |

### 3.3 错误响应格式

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "错误描述信息",
    "requestId": "请求追踪ID",
    "timestamp": "YYYY-MM-DDTHH:mm:ssZ",
    "details": {
      "field": "具体错误字段（可选）",
      "suggestion": "处理建议（可选）"
    }
  }
}
```

---

## 4. API接口定义

### 4.1 接口清单

| API路径 | HTTP方法 | 所属模块 | 功能描述 | 是否幂等 |
|:---|:---|:---|:---|:---|
| `/api/v1/[resource]` | GET | [模块] | 查询资源列表 | - |
| `/api/v1/[resource]/{id}` | GET | [模块] | 查询单个资源 | - |
| `/api/v1/[resource]` | POST | [模块] | 创建资源 | 是（需X-Idempotency-Key） |
| `/api/v1/[resource]/{id}` | PUT | [模块] | 更新资源 | 是（需X-Idempotency-Key） |
| `/api/v1/[resource]/{id}` | DELETE | [模块] | 删除资源 | 是（需X-Idempotency-Key） |

### 4.2 接口详细定义示例

#### POST /api/v1/users - 创建用户

**请求体**：
```json
{
  "username": {
    "type": "string",
    "minLength": 3,
    "maxLength": 50,
    "required": true,
    "description": "用户名"
  },
  "email": {
    "type": "string",
    "format": "email",
    "required": true,
    "description": "邮箱地址"
  },
  "password": {
    "type": "string",
    "minLength": 8,
    "required": true,
    "description": "密码（最小8位）"
  }
}
```

**成功响应**（201 Created）：
```json
{
  "data": {
    "id": "user-uuid",
    "username": "string",
    "email": "string",
    "createdAt": "YYYY-MM-DDTHH:mm:ssZ"
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "YYYY-MM-DDTHH:mm:ssZ"
  }
}
```

---

## 5. 幂等性设计

| 操作类型 | 幂等键来源 | 有效期 | 处理策略 |
|:---|:---|:---|:---|
| POST创建 | `X-Idempotency-Key` | 24小时 | 缓存请求结果，相同key返回相同结果 |
| PUT更新 | `X-Idempotency-Key` | 24小时 | 确保更新操作可重复执行 |
| DELETE删除 | `X-Idempotency-Key` | 24小时 | 确保删除操作幂等 |

---

## 6. 安全约束

| 约束类型 | 描述 |
|:---|:---|
| **认证要求** | [哪些接口需要认证] |
| **权限要求** | [接口访问权限说明] |
| **速率限制** | [QPS限制说明] |
| **IP白名单** | [是否启用IP白名单] |

---

## 7. OpenAPI规范示例

```yaml
openapi: 3.1.0
info:
  title: [API名称]
  version: [版本号]
  description: [API描述]
servers:
  - url: https://api.example.com/v1
paths:
  /users:
    post:
      summary: 创建用户
      operationId: createUser
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserCreate'
      responses:
        '201':
          description: 创建成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
components:
  schemas:
    UserCreate:
      type: object
      properties:
        username:
          type: string
        email:
          type: string
          format: email
      required:
        - username
        - email
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
```

---

## 8. 质量闸门检查清单

- [ ] 所有写操作接口包含幂等性Header定义
- [ ] 错误代码矩阵完整（4xx/5xx）
- [ ] API版本语义化（v1.x）
- [ ] OpenAPI 3.1规范格式正确
- [ ] 安全约束已定义
- [ ] 接口文档完整