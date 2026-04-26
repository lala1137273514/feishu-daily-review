# Feishu Wiki Templates

## Frontmatter 字段体系

每个 wiki 页面顶部都有 YAML frontmatter，包含元数据字段。不同目录类型的页面有不同的专有字段。

### 通用字段（所有页面必须包含）

| 字段 | 含义 | 取值 |
|------|------|------|
| `title` | 页面标题 | 字符串 |
| `type` | 页面类型 | source / concept / capability / scenario / synthesis / entity / dataset |
| `tags` | 内容标签 | 数组 |
| `version` | 本页内容版本号 | v1 / v2 / ... |
| `status` | 内容状态 | current / deprecated / planned / draft |
| `last_reviewed` | 上次确认内容准确性的日期 | YYYY-MM-DD |

### Source 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `source_doc_token` | 原文文档token | 用于 feishu_drive_file get_meta 查询原文是否更新 |
| `source_modified_at` | ingest时原文最后修改时间 | **必须是 ISO 8601 完整格式含时分秒**（如 `2026-04-26T11:53:10Z`），禁止只写日期 |
| `source_type` | 原文类型 | docx / sheet / bitable / wiki |
| `source_folder_token` | 原文所在文件夹token | 用于文件夹覆盖率检查，识别未收录的新文档 |
| `ingest_version` | 快照版本号 | v1 / v2 / ...，每次re-ingest递增 |

> ⚠️ `raw` 字段已废弃，新 source 页不再写入。旧页面中的 `raw` 字段保留不删。

### Concept 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `derived_from` | 从哪些source提炼 | source页token列表，用于反向追溯影响范围 |
| `supersedes` | 被此页替代的旧页 | 旧concept页token（可选，仅版本替代时使用） |
| `scope` | 属于哪个版本范围 | v1.0 / v1.1 / 未排期 |

### Capability 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `derived_from` | 从哪些source提炼 | source页token列表 |
| `scope` | 属于哪个版本范围 | v1.0 / v1.1 / planned / 未排期 |

### Scenario 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `derived_from` | 从哪些source提炼 | source页token列表 |
| `scope` | 属于哪个版本范围 | v1.0 / v1.1 |

### Synthesis 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `compares` | 对比涉及的页面 | 涉及的所有source/concept/capability页token列表 |
| `sources` | 原始资料 | source页token列表（兼容旧格式） |

### Entity 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| — | 无专有字段 | 实体信息很少变化，通用字段即可 |

### Dataset 页专有字段

| 字段 | 含义 | 说明 |
|------|------|------|
| `source_table_token` | 原始表格token | bitable token，用于查询数据是否更新 |
| `record_count` | 快照时记录数 | 用于对比数据是否有增删 |

---

## Source Page Template

```markdown
---

title: 原文标题
type: source
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
source_doc_token: 原文token
source_modified_at: YYYY-MM-DDTHH:MM:SS+08:00
source_type: docx
source_folder_token: 原文所在文件夹token
ingest_version: v1

---

<callout emoji="📌" background-color="light-blue">
这是基于原始资料整理出的 source 页，采用飞书云文档原生格式呈现，便于后续协作与补充。
</callout>

## 版本记录
- v1 (YYYY-MM-DD): 初次 ingest

## 定义 / 摘要
用 3-5 句写清这篇资料讲什么、属于什么范围、它的核心约束是什么。

## 关键事实 / 详细说明
- 事实 1
- 事实 2
- 事实 3

## 关联
- capabilities/某能力 — 关系说明
- concepts/某概念 — 关系说明
- scenarios/某场景 — 关系说明

## 开放问题
- 待核验问题 1
- 待补充问题 2
```

## Capability Page Template

```markdown
---

title: 能力名称
type: capability
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
derived_from: [source页token1, source页token2]
scope: v1.0

---

<callout emoji="🧠" background-color="light-green">
这是从 source 文档中抽象出的能力页，强调 Agent 在某场景下能做什么、不能做什么、如何安全地做。
</callout>

## 定义 / 摘要
一句话说明能力边界与作用。

## 子能力
1. 子能力1 — 说明
2. 子能力2 — 说明

## 规则约束
- 这个能力覆盖哪些动作
- 哪些动作受权限/API/工具限制
- 用户表达不清时如何处理
- 风险任务何时要确认

## 关联
- sources/对应资料
- concepts/相关概念
- scenarios/相关场景

## 开放问题
- 后续还要验证或补齐的点
```

## Concept Page Template

```markdown
---

title: 概念名称
type: concept
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
derived_from: [source页token1, source页token2]
scope: v1.0
supersedes: []  # 如果替代了旧版本概念页，填旧页token

---

## 定义 / 摘要
一句话说明这个概念是什么。

## 关键事实 / 详细说明
- 规则 1
- 规则 2
- 规则 3

## 关联
- capabilities/对应能力
- scenarios/对应场景
- sources/来源资料

## 开放问题
- 待核验或待补充的点
```

## Scenario Page Template

```markdown
---

title: 场景名称
type: scenario
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
derived_from: [source页token1]
scope: v1.0

---

## 定义 / 摘要
说明这个场景里用户在做什么，Agent 需要完成什么。

## 关键事实 / 详细说明
- 常见输入是什么
- 处理流程是什么
- 风险点在哪里
- 结果应该如何返回

## 关联
- capabilities/对应能力
- concepts/支撑概念
```

## Synthesis Page Template

```markdown
---

title: 对比标题
type: synthesis
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
compares: [涉及的页面token列表]
sources: [source页token列表]

---

## 定义 / 摴要
说明这个对比分析的核心结论。

## 重叠内容
两篇/多篇文档的共同部分。

## 关键差异
各文档独有的内容。

## 结论
综合判断。

## 关联
- sources/对应资料1
- sources/对应资料2
- concepts/相关概念

## 开放问题
- 对比中发现的待定事项
```

## Entity Page Template

```markdown
---

title: 实体名称
type: entity
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD

---

## 定义 / 摘要
这个外部实体是什么。

## 关键信息
- 产品/平台/组织的基本信息
- 与 Loona 的关系

## 关联
- sources/提及此实体的资料
```

## Dataset Page Template

```markdown
---

title: 数据集名称
type: dataset
tags: [标签1, 标签2]
version: v1
status: current
last_reviewed: YYYY-MM-DD
source_table_token: 原表格token
record_count: 数字

---

## 定义 / 摴要
这个数据集包含什么类型的结构化数据。

## 数据概览
- 记录数
- 主要字段
- 数据来源

## 关联
- sources/对应资料
- capabilities/使用此数据的能力
```

## Index Update Template

在现有 Index 条目格式基础上，每个条目增加版本和状态信息：

```markdown
## Sources（原始资料摘要）
- [页面标题](链接) — 一句话说明 `v1` `current`

## Concepts（概念）
- [页面标题](链接) — 一句话说明 `v1` `current` `scope: v1.0`

## Scenarios（场景）
- [页面标题](链接) — 一句话说明 `v1` `current` `scope: v1.0`

## Capabilities（能力）
- [页面标题](链接) — 一句话说明 `v1` `current` `scope: v1.0`

## Synthesis（综合对比）
- [页面标题](链接) — 一句话说明 `v1` `current`
```

## Log Update Template

```markdown
## [YYYY-MM-DD] ingest | 标题

- source:
  - 飞书文档链接或标题
  - source_doc_token: token
  - source_modified_at: 时间戳（ISO 8601 完整格式）
  - source_folder_token: 文件夹token
- new pages:
  - sources/xxx (token)
  - capabilities/xxx (token)
  - concepts/xxx (token)
  - scenarios/xxx (token)
- frontmatter tracking:
  - 所有source页已写入 source_doc_token / source_modified_at / source_folder_token
  - 所有非source页已写入 derived_from
- Folder Timestamps: 已更新（列出更新的文件夹路径）
- key findings:
  - 发现 1
  - 发现 2
- TODO:
  - 待处理事项 1
```

## Lint Log Template

```markdown
## [YYYY-MM-DD] lint | 时效性检查

- 状态A（原文有更新）: N 个
  - [source页标题] → 原文 [当前时间]，快照 [快照时间] → [仅更新时间 / 建议 re-ingest]
- 状态B（未收录）: N 个
  - [文件名] → 位于 [子目录名]
- 状态C（同名不同token）: N 个
  - [source页标题] → 旧token → 新token
- 状态D（无变化）: N 个
- 状态E（废弃）: N 个
- 状态F（旧版本）: N 个
- Folder Timestamps: 已更新 / 首次建立
- 修复操作:
  - [具体操作列表]
- TODO:
  - 待处理事项
```

## Folder Timestamps Template

在 Wiki Index 底部维护此区块，记录产品总文档文件夹（source_root）中每个文件夹的 modified_time 基线。用于 lint 的时间驱动逐层剪枝。

```markdown
## Folder Timestamps
- source_root (P7IwfC2U9lzngXdXgAqcej77nIb): 2026-04-26T11:25:10Z
  - 0产品探索期 (KlvXfl3xeldGOOdnqFecjOsSn9d): 2026-04-26T09:40:39Z
  - 1产品定义 (R22rfXFjUltaOqdRkSIcpaf5nWh): 2026-04-26T08:28:39Z
  - 2需求文档 (CBpAfjzdFlWy5ld0fqwcYAVInvh): 2026-04-26T11:25:10Z
    - 基础功能 (CehTfykm0lTqozdlo6WcdlEknQf): 2026-04-26T11:50:59Z
    - 语音交互 (HP5ifsUUxlRmK1dF7bjcqhdInQh): 2026-04-26T11:25:10Z
    ...
```

**更新时机**：每次 ingest / re-ingest / lint 完成后都必须更新。

**时间格式**：必须是 ISO 8601 完整格式含时分秒（如 `2026-04-26T11:25:10Z`），禁止只写日期。