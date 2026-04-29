# DATA_MODEL_TEMPLATE.md - 数据建模文档模板

> **适用阶段**：数据建模阶段（阶段4）
> **产出物标识**：`DATABASE_DDL.sql` / `CONSISTENCY.md`
> **关联文件**：`API.yaml`

---

## 1. 数据模型基本信息

| 字段 | 内容 |
|:---|:---|
| **模型ID** | `DM-XXX` |
| **所属模块** | [业务模块名称] |
| **数据库类型** | `MySQL` / `PostgreSQL` / `MongoDB` / `Redis` |
| **版本** | `v1.0` |
| **关联需求** | `REQ-XXX` |
| **关联API** | `API-XXX` |
| **创建时间** | `YYYY-MM-DD` |

---

## 2. CAP取舍说明

| 维度 | 选择 | 原因 |
|:---|:---|:---|
| **一致性** | [强一致性 / 最终一致性] | [说明取舍理由] |
| **可用性** | [高可用 / 牺牲部分可用性] | [说明取舍理由] |
| **分区容错** | [支持分区容错] | [说明取舍理由] |

---

## 3. 数据表设计

### 3.1 表清单

| 表名 | 存储引擎 | 字符集 | 说明 |
|:---|:---|:---|:---|
| `[表名]` | InnoDB / PostgreSQL | utf8mb4 | [表用途说明] |

### 3.2 表结构定义

#### 表：`[表名]`

| 字段名 | 类型 | 约束 | 默认值 | 说明 |
|:---|:---|:---|:---|:---|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | - | 主键ID |
| `created_at` | DATETIME | NOT NULL | CURRENT_TIMESTAMP | 创建时间 |
| `updated_at` | DATETIME | NOT NULL | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |
| `is_deleted` | TINYINT(1) | NOT NULL DEFAULT 0 | 0 | 软删除标记（0=未删除，1=已删除） |
| `version` | INT | NOT NULL DEFAULT 1 | 1 | 乐观锁版本号 |
| `[字段名]` | [类型] | [约束] | [默认值] | [字段说明] |

#### DDL示例

```sql
CREATE TABLE `[表名]` (
  `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `is_deleted` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '软删除标记',
  `version` INT NOT NULL DEFAULT 1 COMMENT '乐观锁版本号',
  `[字段名]` [类型] [约束] COMMENT '[字段说明]',
  PRIMARY KEY (`id`),
  INDEX `idx_[索引名]` (`[字段名]`),
  INDEX `idx_deleted` (`is_deleted`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='[表说明]';
```

---

## 4. 索引设计

| 索引名称 | 表名 | 索引字段 | 索引类型 | 用途 |
|:---|:---|:---|:---|:---|
| `idx_[索引名]` | `[表名]` | `[字段1], [字段2]` | BTREE | [查询优化场景] |
| `idx_unique_[字段]` | `[表名]` | `[字段]` | UNIQUE | [唯一性约束] |

---

## 5. 一致性方案（CONSISTENCY.md）

### 5.1 事务策略

| 场景 | 事务类型 | 隔离级别 | 说明 |
|:---|:---|:---|:---|
| [业务场景] | 本地事务 / 分布式事务 | READ COMMITTED / REPEATABLE READ | [说明] |

### 5.2 分布式事务方案

> **跨库写操作必须标注 Saga 类型**

| 事务场景 | Saga类型 | 协调器 | 说明 |
|:---|:---|:---|:---|
| [场景描述] | Forward / Backward | [Seata / TCC / 手动Saga] | [说明补偿策略] |

### 5.3 幂等性保障

| 操作类型 | 幂等键 | 存储位置 | 有效期 |
|:---|:---|:---|:---|
| [操作描述] | `x-request-id` / `业务唯一标识` | [Redis / 数据库表] | [时间范围] |

---

## 6. 性能预期

| Query名称 | SQL语句 | 预期执行时间 | 覆盖索引 |
|:---|:---|:---|:---|
| [查询描述] | `SELECT ... FROM ... WHERE ...` | < 50ms | `idx_[索引名]` |

---

## 7. 数据迁移与同步

### 7.1 数据同步策略

| 数据源 | 目标 | 同步方式 | 频率 |
|:---|:---|:---|:---|
| [源数据库] | [目标数据库] | 实时CDC / 定时任务 | 实时 / 每小时 |

### 7.2 数据归档策略

| 表名 | 归档条件 | 归档周期 | 存储位置 |
|:---|:---|:---|:---|
| `[表名]` | `created_at < 'YYYY-MM-DD'` | 每月 | [归档存储位置] |

---

## 8. 质量闸门检查清单

- [ ] 所有表包含强制元数据字段（id, created_at, updated_at, is_deleted, version）
- [ ] 禁止使用外键约束
- [ ] 跨库操作已定义Saga类型
- [ ] 核心Query已标注预期执行时间和索引
- [ ] 幂等性方案已设计
- [ ] CAP取舍已明确