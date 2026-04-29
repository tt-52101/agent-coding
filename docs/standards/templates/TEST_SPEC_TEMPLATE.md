# TEST_SPEC_TEMPLATE.md - TDD测试规范文档模板

> **适用阶段**：TDD驱动阶段（阶段5）
> **产出物标识**：`TEST_SPEC.js`（或对应语言测试文件）
> **关联文件**：`STUB_API.go`

---

## 1. 测试基本信息

| 字段 | 内容 |
|:---|:---|
| **测试ID** | `TEST-XXX` |
| **测试名称** | [测试套件名称] |
| **所属模块** | [业务模块] |
| **测试类型** | `单元测试` / `集成测试` / `接口测试` / `性能测试` |
| **关联需求** | `REQ-XXX` |
| **关联API** | `API-XXX` |
| **版本** | `v1.0` |
| **创建时间** | `YYYY-MM-DD` |

---

## 2. 测试环境配置

### 2.1 Mock环境设置

```javascript
// mock_environment.setup() 示例
const mockEnvironment = {
  setup: () => {
    // 初始化测试数据
    // 配置Mock服务
    // 设置环境变量
  },
  teardown: () => {
    // 清理测试数据
    // 关闭Mock服务
  }
};
```

### 2.2 测试依赖

| 依赖名称 | 版本 | 用途 |
|:---|:---|:---|
| [依赖名] | [版本号] | [测试框架/断言库/Mock工具] |

---

## 3. 测试覆盖矩阵

### 3.1 测试路径覆盖

| 测试路径 | 说明 | 覆盖需求 |
|:---|:---|:---|
| **Happy Path** | 正常业务流程，所有参数合法 | `REQ-XXX-001` |
| **Exception Path** | 异常场景（401/403/500等） | `REQ-XXX-002` |
| **Distributed Path** | 分布式场景（网络延迟、超时、幂等重试） | `REQ-XXX-003` |

### 3.2 边界值覆盖

| 边界类型 | 测试值 | 预期行为 |
|:---|:---|:---|
| **最小值** | [边界值] | [预期结果] |
| **最大值** | [边界值] | [预期结果] |
| **空值** | `null` / `""` | [预期结果] |
| **特殊字符** | `@#$%^&*` | [预期结果] |
| **超长输入** | [超过最大长度] | [预期结果] |

---

## 4. 测试用例设计

### 4.1 单元测试用例

| 测试用例ID | 测试名称 | 前置条件 | 测试步骤 | 预期结果 | 所属路径 |
|:---|:---|:---|:---|:---|:---|
| `TC-XXX-001` | [测试描述] | [条件] | [步骤1, 步骤2] | [预期] | Happy Path |
| `TC-XXX-002` | [测试描述] | [条件] | [步骤1, 步骤2] | [预期] | Exception Path |

### 4.2 集成测试用例

| 测试用例ID | 测试名称 | 测试场景 | 断言点 | 所属路径 |
|:---|:---|:---|:---|:---|
| `TC-XXX-INT-001` | [测试描述] | [场景描述] | [断言1, 断言2] | Distributed Path |

### 4.3 Chaos Testing（极端边界测试）

| 测试场景 | 模拟条件 | 预期行为 | 恢复策略 |
|:---|:---|:---|:---|
| **网络延迟** | 延迟 5000ms | 请求超时，触发重试机制 | 熔断降级 |
| **服务不可用** | 下游服务宕机 | 返回降级响应 | Fallback机制 |
| **数据库连接池耗尽** | 连接数达到上限 | 拒绝新请求 | 队列等待 |
| **消息队列堆积** | 消息积压 > 10000 | 触发扩容 | HPA自动扩容 |

---

## 5. 测试代码示例

### 5.1 单元测试

```javascript
describe('[模块名]', () => {
  beforeEach(() => {
    mockEnvironment.setup();
  });

  afterEach(() => {
    mockEnvironment.teardown();
  });

  test('TC-XXX-001 - [测试描述]', async () => {
    // Given
    const input = { /* 测试输入 */ };
    
    // When
    const result = await service.method(input);
    
    // Then
    expect(result).toBe(expectedValue);
    expect(result).toHaveProperty('property');
  });
});
```

### 5.2 接口测试

```javascript
describe('API测试', () => {
  test('POST /api/v1/users - 创建用户成功', async () => {
    const response = await request(app)
      .post('/api/v1/users')
      .set('X-Idempotency-Key', 'test-uuid')
      .send({ username: 'test', email: 'test@example.com' });
    
    expect(response.status).toBe(201);
    expect(response.body.data).toHaveProperty('id');
  });
});
```

---

## 6. 测试覆盖率要求

| 类型 | 覆盖率要求 |
|:---|:---|
| **单元测试** | ≥ 90%（核心链路） |
| **集成测试** | ≥ 80% |
| **接口测试** | 100%（所有API端点） |

---

## 7. 质量闸门检查清单

- [ ] 测试用例先于业务逻辑生成（TDD原则）
- [ ] 三色路径覆盖完整（Happy/Exception/Distributed）
- [ ] Chaos Testing场景已设计
- [ ] Mock环境已配置
- [ ] 单元测试覆盖率 ≥ 90%
- [ ] 断言明确且可验证