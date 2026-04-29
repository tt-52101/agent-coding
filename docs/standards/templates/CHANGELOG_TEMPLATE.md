# CHANGELOG_TEMPLATE.md - 变更日志模板

> **适用阶段**：所有阶段（每次版本迭代时产出）
> **产出物标识**：`CHANGELOG.md`
> **关联文件**：`CHANGE_REQUEST.yaml`、`VERSION_ITERATION.md`
> **格式标准**：[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)

---

## Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- （待发布的变更项）

### Changed
- （待发布的变更项）

### Deprecated
- （待废弃的项）

### Removed
- （待移除的项）

### Fixed
- （待修复的问题）

### Security
- （安全相关变更）

---

## [{version}] - {YYYY-MM-DD}

### Added
- New features for `{REQ-ID}`: {简述新增功能} ({Issue/PR #})
- 新增接口 ` {HTTP_METHOD} {API_PATH}` — {功能描述}
- 数据库表 `{table_name}` 新增字段 `{column_name}`
- 配置项新增: `{config_key}` (默认值: `{default_value}`)

### Changed
- {描述现有功能的行为变化，需保持向后兼容}
- 接口 `{API_PATH}` 请求体新增可选字段 `{field_name}`
- 配置项 `{config_key}` 默认值从 `{old_value}` 调整为 `{new_value}`

### Deprecated
- {以下功能将在未来版本移除}
- 接口 `{API_PATH}` 已标记废弃，请使用 `{replacement_api}` 替代
  - 废弃版本: {deprecated_since_version}
  - 计划移除日期: {sunset_date}

### Removed
- {以下功能已在本版本移去 —— Breaking Change}
- 移除了接口 `{API_PATH}` (Breaking)
- 移除了数据库表 `{table_name}` 的 `{column_name}` 列 (Breaking)

### Fixed
- 修复了 {bug 描述} ({Issue #})
- 修复了 {接口名称} 在 {场景下} 的错误行为

### Security
- {安全补丁描述}
- 修复了 {CVE 编号或安全问题描述}

---

## [{previous_version}] - {YYYY-MM-DD}

... (历史版本记录)

---

## 版本索引

| 版本 | 日期 | 变更类型 | 关联 REQ | Breaking Change |
|:---|:---|:---|:---|:---:|
| {version} | {date} | Feature/Fix/... | {REQ-ID} | Yes / No |
| ... | ... | ... | ... | ... |

---

## 分类标签使用说明

| 标签 | 含义 | 使用场景 |
|:---|:---|:---|
| **Added** | 新增功能 | 新接口、新字段、新特性、新配置 |
| **Changed** | 现有功能变更 | 行为变化、参数调整（必须保持向后兼容） |
| **Deprecated** | 已废弃但未移除 | 即将移除的功能，**必须**标注替代方案和日落日期 |
| **Removed** | 已移除的功能 | 不兼容删除（**必须**升 MAJOR 版本号） |
| **Fixed** | Bug 修复 | 问题修复、缺陷纠正 |
| **Security** | 安全相关 | 安全补丁、漏洞修复、加固措施 |

---

## AI 自动生成规则

当 AI Agent 执行 `[CHANGELOG-GEN]` 指令时：

1. 对比当前版本与上一版本的代码差异（git diff）
2. 分析差异内容并自动分类到对应标签下
3. 检测是否包含 Breaking Change：
   - 若有 → 确认 MAJOR 版本号已递增 → 在 Removed 部分详细说明
   - 若无 → 归入 Changed 或 Added
4. 检测是否有 API/功能被废弃：
   - 若有 → 在 Deprecated 部分标注 sunset 日期和替代方案
5. 按 Keep a Changelog 格式输出条目
6. 更新版本索引表

---

## 质量闸门检查清单

- [ ] 格式符合 Keep a Changelog 1.1.0 规范
- [ ] 版本号符合 Semantic Versioning 2.0.0
- [ ] Breaking Change 时 MAJOR 版本号已递增
- [ ] Deprecated 项包含 sunset 日期和替代方案
- [ ] 每条记录可追溯到 REQ-ID / Issue / PR
- [ ] 版本索引表已同步更新
