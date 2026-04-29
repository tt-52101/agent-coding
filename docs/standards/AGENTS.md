# AGENTS.md - AI 智能体协作规范

> **适用范围**：多 Agent 系统的协作协议与通信规范  
> **版本**：v1.0  
> **关联文档**：[AI_GOVERNANCE.md](./AI_GOVERNANCE.md) | [CLAUDE.md](./CLAUDE.md) | [AGENT_ROLE_FEASIBILITY_REPORT.md](../AGENT_ROLE_FEASIBILITY_REPORT.md)

---

## 目录

1. [Agent 角色定义](#1-agent-角色定义)
2. [通信协议](#2-通信协议)
3. [协作模式](#3-协作模式)
4. [状态管理](#4-状态管理)
5. [冲突解决](#5-冲突解决)
6. [可观测性](#6-可观测性)
7. [安全边界](#7-安全边界)

---

## 1. Agent 角色定义

### 1.1 角色总览

| 角色 | 中文名称 | 核心职责 | 类比角色 |
|:---|:---|:---|:---|
| Perceptor | 感知者 | 需求解析、语义理解、意图识别 | 业务分析师 |
| MemoryKeeper | 记忆守护者 | 知识存储、版本管理、历史追溯 | 文档管理员 |
| Reasoner | 推理者 | 影响分析、方案评估、风险预测 | 架构师 |
| Executor | 执行者 | 代码生成、文档编写、测试生成 | 开发工程师 |
| Monitor | 监控者 | 合规检查、质量校验、安全扫描 | QA 工程师 |
| Coordinator | 协调者 | 任务分发、流程编排、冲突解决 | 项目经理 |
| **Reflector** | **反思者** | **自我评估、经验总结、持续改进、元认知** | **技术教练 / 复盘专家** |

### 1.2 角色职责边界

#### 1.2.1 Perceptor
- ✅ 接收用户输入，解析语义
- ✅ 识别用户意图和需求
- ✅ 提取反向约束
- ❌ 不负责代码生成
- ❌ 不负责决策制定

#### 1.2.2 MemoryKeeper
- ✅ 存储和检索知识
- ✅ 管理版本历史
- ✅ 维护需求状态
- ❌ 不负责业务逻辑推理
- ❌ 不负责直接响应用户

#### 1.2.3 Reasoner
- ✅ 分析变更影响
- ✅ 评估方案优劣
- ✅ 预测风险
- ❌ 不负责代码实现
- ❌ 不负责执行任务

#### 1.2.4 Executor
- ✅ 生成代码和文档
- ✅ 执行具体任务
- ✅ 生成测试用例
- ❌ 不负责需求分析
- ❌ 不负责质量判断

#### 1.2.5 Monitor
- ✅ 校验合规性
- ✅ 检查代码质量
- ✅ 扫描安全漏洞
- ❌ 不负责业务实现
- ❌ 不负责需求理解

#### 1.2.6 Coordinator
- ✅ 编排工作流
- ✅ 分发任务
- ✅ 解决冲突
- ❌ 不负责具体实现
- ❌ 不负责知识存储

#### 1.2.7 Reflector 🆕
- ✅ 评估执行结果质量与效率
- ✅ 总结成功/失败经验并写入知识库
- ✅ 识别系统性问题并提出改进建议
- ✅ 驱动规范体系的持续迭代优化
- ✅ 检测 Agent 协作中的瓶颈与反模式
- ❌ 不负责具体任务执行
- ❌ 不负责实时质量校验（Monitor 职责）

---

## 2. 通信协议

### 2.1 协议规范

| 协议类型 | 格式 | 用途 |
|:---|:---|:---|
| 请求协议 | JSON-RPC 2.0 | 角色间任务调用 |
| 事件协议 | CloudEvents | 状态变更通知 |
| 数据协议 | JSON Schema | 数据交换格式 |
| 错误协议 | RFC 7807 | 异常处理 |

### 2.2 消息格式

#### 2.2.1 请求消息

```json
{
  "jsonrpc": "2.0",
  "id": "req-12345",
  "method": "skill.execute",
  "params": {
    "skill_id": "sk-percept-001",
    "role": "Perceptor",
    "input": {
      "type": "text",
      "content": "用户需求文本..."
    },
    "context": {
      "trace_id": "trace-abc123",
      "parent_id": null,
      "timestamp": "2026-04-29T12:00:00Z",
      "metadata": {}
    }
  }
}
```

#### 2.2.2 响应消息

```json
{
  "jsonrpc": "2.0",
  "id": "req-12345",
  "result": {
    "status": "SUCCESS",
    "output": {
      "type": "object",
      "content": {...}
    },
    "metrics": {
      "execution_time_ms": 2500,
      "quality_score": 95
    },
    "context": {
      "trace_id": "trace-abc123"
    }
  }
}
```

#### 2.2.3 错误消息

```json
{
  "jsonrpc": "2.0",
  "id": "req-12345",
  "error": {
    "code": -32000,
    "message": "执行失败",
    "data": {
      "error_type": "VALIDATION_ERROR",
      "details": "输入格式不正确",
      "suggestion": "请检查输入参数"
    }
  }
}
```

### 2.3 消息头规范

| Header | 用途 | 必填 |
|:---|:---|:---:|
| X-Trace-ID | 分布式追踪 ID | ✅ |
| X-Request-ID | 请求唯一标识 | ✅ |
| X-Role-From | 发送方角色 | ✅ |
| X-Role-To | 接收方角色 | ✅ |
| X-Priority | 请求优先级 (P0-P3) | ✅ |
| X-Timeout | 超时时间 (ms) | ⚠️ |

---

## 3. 协作模式

### 3.1 模式分类

| 模式 | 适用场景 | 特点 |
|:---|:---|:---|
| 顺序模式 | 流程化任务 | 按顺序执行，前一个完成后下一个开始 |
| 并行模式 | 独立任务 | 多个角色同时执行 |
| 异步模式 | 非阻塞任务 | 发送请求后继续执行，稍后获取结果 |
| 事件驱动 | 状态变化 | 基于事件触发响应 |

### 3.2 模式流程图

#### 3.2.1 顺序模式

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P as Perceptor
    participant R as Reasoner
    participant E as Executor
    
    C->>P: 解析需求
    P->>C: REQ对象
    C->>R: 影响分析
    R->>C: IMPACT_REPORT
    C->>E: 执行任务
    E->>C: 交付物
```

#### 3.2.2 并行模式

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant E as Executor
    participant M as MemoryKeeper
    
    C->>E: 生成代码
    C->>M: 检索知识（并行）
    E-->>C: 代码
    M-->>C: 知识片段
```

#### 3.2.3 异步模式

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant E as Executor
    
    C->>E: 异步执行任务
    Note right of E: 后台执行
    C->>C: 继续其他工作
    
    loop 轮询检查
        C->>E: 检查状态
        alt 完成
            E-->>C: 返回结果
        else 进行中
            E-->>C: {"status": "RUNNING"}
        end
    end
```

### 3.3 工作流定义

```yaml
workflow:
  name: 新需求开发流程
  version: "1.0"
  stages:
    - name: 需求解析
      role: Perceptor
      skills: [sk-percept-001, sk-percept-002]
      next: 知识检索
    
    - name: 知识检索
      role: MemoryKeeper
      skills: [sk-memory-001]
      next: 影响分析
    
    - name: 影响分析
      role: Reasoner
      skills: [sk-reason-001]
      next: 代码生成
    
    - name: 代码生成
      role: Executor
      skills: [sk-exec-001]
      next: 质量校验
    
    - name: 质量校验
      role: Monitor
      skills: [sk-monitor-002, sk-monitor-003]
      next: 完成
```

---

## 4. 状态管理

### 4.1 状态类型

| 状态类型 | 说明 | 存储方式 |
|:---|:---|:---|
| 会话状态 | 当前对话上下文 | 内存 + Redis |
| 任务状态 | 任务执行进度 | 数据库 |
| 知识状态 | 持久化知识 | 向量数据库 |
| 配置状态 | 系统配置 | 配置中心 |

### 4.2 状态同步机制

```mermaid
flowchart TD
    A[状态变更] --> B{是否关键状态?}
    B -->|是| C[立即同步到所有节点]
    B -->|否| D[异步同步]
    C --> E[更新本地缓存]
    D --> E
    E --> F[持久化到数据库]
```

### 4.3 状态一致性保障

| 场景 | 保障措施 |
|:---|:---|
| 并发写入 | 分布式锁 + 乐观锁 |
| 网络分区 | 最终一致性 + 状态回滚 |
| 节点故障 | 状态复制 + 故障转移 |

---

## 5. 冲突解决

### 5.1 冲突类型

| 冲突类型 | 说明 | 示例 |
|:---|:---|:---|
| 资源冲突 | 多个角色竞争同一资源 | 同时修改同一文档 |
| 数据冲突 | 数据不一致 | 缓存与数据库数据不一致 |
| 逻辑冲突 | 执行逻辑矛盾 | 两个角色做出相反决策 |
| 优先级冲突 | 任务优先级冲突 | P0 和 P0 任务同时需要执行 |

### 5.2 冲突解决策略

| 策略 | 适用场景 | 实现方式 |
|:---|:---|:---|
| 优先级调度 | 优先级冲突 | 按 P0-P3 优先级执行 |
| 乐观锁 | 资源冲突 | CAS 操作 |
| 分布式锁 | 资源冲突 | Redis 锁 |
| 仲裁机制 | 逻辑冲突 | Coordinator 决策 |
| 版本控制 | 数据冲突 | Git 式版本管理 |

### 5.3 冲突解决流程

```mermaid
flowchart TD
    A[检测到冲突] --> B{冲突类型?}
    B -->|资源冲突| C[获取分布式锁]
    B -->|数据冲突| D[版本合并]
    B -->|逻辑冲突| E[Coordinator仲裁]
    C --> F{获取成功?}
    F -->|是| G[执行任务]
    F -->|否| H[等待重试]
    H --> C
    D --> I{合并成功?}
    I -->|是| J[继续执行]
    I -->|否| K[人工介入]
    E --> L[决策结果]
    G --> M[释放锁]
    J --> N[完成]
    L --> N
    K --> N
    M --> N
```

---

## 6. 可观测性

### 6.1 监控指标

| 类别 | 指标 | 监控方式 |
|:---|:---|:---|
| 性能 | 执行时间、吞吐量、延迟 | Prometheus + Grafana |
| 质量 | 成功率、失败率、质量评分 | 自定义指标 |
| 资源 | CPU、内存、网络 | 主机监控 |
| 业务 | 任务完成率、用户满意度 | 业务仪表盘 |

### 6.2 分布式追踪

```yaml
trace:
  sampling_rate: 1.0
  exporters:
    - jaeger
    - zipkin
  tags:
    - role
    - skill_id
    - workflow_name
    - status
```

### 6.3 日志规范

| 日志级别 | 使用场景 |
|:---|:---|
| DEBUG | 详细调试信息 |
| INFO | 正常业务流程 |
| WARN | 潜在问题警告 |
| ERROR | 错误信息 |
| FATAL | 致命错误 |

### 6.4 告警规则

| 告警级别 | 触发条件 | 通知方式 |
|:---|:---|:---|
| P0 | 服务不可用 | 电话 + 短信 |
| P1 | 错误率 > 5% | 短信 + 邮件 |
| P2 | 延迟超过阈值 | 邮件 + IM |
| P3 | 性能下降 | IM |

---

## 7. 安全边界

### 7.1 访问控制

| 角色 | 可访问资源 | 不可访问资源 |
|:---|:---|:---|
| Perceptor | 用户输入、需求文档 | 敏感配置 |
| MemoryKeeper | 知识库 | 用户凭证 |
| Reasoner | 分析数据 | 密码明文 |
| Executor | 代码仓库 | 生产环境 |
| Monitor | 校验结果 | 原始敏感数据 |
| Coordinator | 流程配置 | 数据库连接 |
| **Reflector** | **执行历史、质量指标、经验库** | **生产环境、用户凭证** |

### 7.2 数据隔离

| 隔离级别 | 说明 |
|:---|:---|
| 用户隔离 | 不同用户数据隔离 |
| 环境隔离 | 开发/测试/生产隔离 |
| 角色隔离 | 不同角色数据隔离 |

### 7.3 安全审计

| 审计项 | 记录内容 | 保留时间 |
|:---|:---|:---|
| 操作日志 | 所有操作记录 | 90 天 |
| 访问日志 | 访问时间、来源 | 30 天 |
| 变更日志 | 配置变更记录 | 永久 |

---

**文档结束** | 本规范遵循 [AI_GOVERNANCE.md](./AI_GOVERNANCE.md) 的质量闸门标准 |
