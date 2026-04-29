# 初始化设置

> 本文档面向新用户和开发者。首次使用日报Skill前必须完成以下设置流程。

## 一、权限矩阵

日报Skill需要的飞书权限及其降级方案：

### 只读权限（免审核，自动通过）

| 权限 Scope | 用途 | 失败影响 |
|-----------|------|----------|
| `im:message` | 读取用户的飞书消息 | 无法采集消息数据，只能靠口述补充 |
| `calendar:event:read` | 读取用户日程 | 无法采集日程/会议信息，跳过此数据源 |
| `drive:drive:read` | 搜索飞书文档 | 无法采集文档，跳过此数据源 |
| `doc:doc:read` | 读取文档内容（复盘文档、会议纪要） | 无法读取会议转录和历史复盘 |

### 写入权限（需用户手动审核）

| 权限 Scope | 用途 | 降级方案 |
|-----------|------|----------|
| `doc:doc:write` | 创建/编辑复盘云文档 | 降级为本地 Markdown 输出到 `output/` 目录 |
| `im:message:write` | 以用户身份发送交互卡片 | 降级为 bot 身份通过 `message` tool 发送 |
| `task:write` | 创建飞书任务 | 降级为仅在复盘文档中列出 Todo，不创建飞书任务 |
| `bitable:write` | 写入多维表格 | 降级为本地 CSV/JSON 文件追踪 |

⚠️ `task:write` 对应的飞书工具 `feishu_task_task` 默认在妙搭中被 deny，需要：
1. 前往妙搭管理后台 → 工具管理 → 从 deny 列表移除 `feishu_task_task` 相关工具
2. 或接受降级方案（只在文档里写 Todo）

### 需用户确认开启的其他能力

| 能力 | 工具 | 开启方式 |
|------|------|----------|
| 飞书任务 | `feishu_task_task`, `feishu_task_tasklist`, `feishu_task_comment`, `feishu_task_subtask` | 从 `tools.deny` 移除 |
| 多维表格视图 | `feishu_bitable_app_table_view` | 从 `tools.deny` 移除（非必须） |

开启方法：
```bash
# 查看当前 deny 列表
openclaw config get tools.deny --json

# 重新设置不含目标工具的数组
openclaw config set tools.deny '["..."]' --strict-json

# 重启生效
sh scripts/restart.sh
```

## 二、初始化流程

### 第一步：发送引导卡片

Agent 通过 `feishu_ask_user_question` 发送一张6题卡片，一次性收集：

1. **权限授权范围** — 全部 / 仅免审 / 自定义
2. **存储位置** — 我的空间 / 指定文件夹 / 新建
3. **OKR结构** — O和KR的自由描述
4. **当前活跃项目** — 项目名和关联OKR
5. **Cron时间** — 默认9:30+18:00 / 自定义
6. **周末行为** — 跳过 / 仅周六 / 照常

### 第二步：创建多维表格

Agent 自动创建一个多维表格 App，包含以下四张表：

**表1: 复盘日历（`review_calendar`）**

| 字段 | 类型 | 说明 |
|------|------|------|
| 日期标题 | 文本(1) | YYYY-MM-DD |
| 状态 | 单选(3) | 工作日✅/休息日🛌/请假📝/加班🔥 |
| 日期 | 日期(5) | 当天日期 |
| 复盘文档链接 | 超链接(15) | 复盘云文档链接 |
| 工作摘要 | 文本(1) | 一句话工作摘要 |
| OKR进度 | 单选(3) | 正常🟢/进行中🟡/风险🔴 |

**表2: OKR（`okr`）**

| 字段 | 类型 | 说明 |
|------|------|------|
| KR名称 | 文本(1) | 关键结果名称 |
| 所属Objective | 单选(3) | 按O分组 |
| KR描述 | 文本(1) | KR详细描述 |
| 权重 | 数字(2) | 百分比 |
| 截止日期 | 日期(5) | KR截止日期 |
| 当前进度 | 文本(1) | 最新进展描述 |
| 最近更新 | 日期(5) | 最后更新时间 |
| 状态 | 单选(3) | 正常🟢/进行中🟡/延期⚠️ |
| 关联项目 | 关联(18) | → 项目表 |

**表3: 项目（`projects`）**

| 字段 | 类型 | 说明 |
|------|------|------|
| 项目名称 | 文本(1) | 项目名称 |
| 描述 | 文本(1) | 项目简介 |
| 状态 | 单选(3) | 活跃/暂停/已完成 |
| 当前进度 | 文本(1) | 最新进展描述 |
| 最近更新 | 日期(5) | 最后更新时间 |
| 关联OKR | 关联(18) | → OKR表 |
| 相关文档 | 超链接(15) | 项目文档链接 |

**表4: 进度日志（`progress_log`）**

| 字段 | 类型 | 说明 |
|------|------|------|
| 日期 | 日期(5) | 日志日期 |
| 关联OKR-KR | 关联(18) | → OKR表 |
| 关联项目 | 关联(18) | → 项目表 |
| 进展描述 | 文本(1) | 当日进展 |
| 风险标记 | 单选(3) | 无风险/延期风险/阻塞 |

### 第三步：写入配置文件

将用户回答写入 `references/config.md`：

```markdown
# 配置

## 存储
- folder_token: {用户指定的文件夹token}
- storage_type: {my_space | specified_folder | new_folder}

## 多维表格
- bitable_app_token: {创建的bitable app token}
- bitable_url: {bitable链接}

## Owner
- open_id: {从飞书消息上下文获取}
- timezone: UTC+8

## 时间
- morning_cron: {用户选择的时间}
- evening_cron: 18:00
- skip_weekend: {true|false|saturday_only}
```

## 三、数据隐私

### 敏感信息清单

以下信息**绝不能**出现在提交到 GitHub 的文件中：

- ❌ 飞书 open_id、union_id、user_id
- ❌ 飞书文档/文件夹 token
- ❌ 多维表格 app_token
- ❌ 真实姓名、手机号、邮箱
- ❌ 任何包含 token/密钥的 URL

### 文件提交策略

| 文件 | 提交到 GitHub？ | 说明 |
|------|:---:|------|
| `SKILL.md` | ✅ | 纯逻辑流程，无敏感数据 |
| `references/setup.md` | ✅ | 初始化文档，含权限矩阵 |
| `references/config.template.md` | ✅ | 配置模板，全是占位符 |
| `references/config.md` | ❌ | 运行时配置，含真实token，加入 `.gitignore` |
| `references/name-map.md` | ❌ | 语音转文字对照表（可能含人名），本地维护 |

### 内存/记忆文件

- `memory/YYYY-MM-DD.md` — 仅本地存储，不提交
- `MEMORY.md` — 仅本地，不提交
- Agent 不会将敏感信息写回 skill 文件

### 多维表格隐私提醒

⚠️ 多维表格中的内容对**拥有链接的飞书用户**可见（取决于权限设置）。建议：
- 复盘日历/进度日志设置为"仅自己可见"
- OKR/项目表根据需要设置权限
- 如果存储敏感项目信息，使用本地降级方案

## 四、迁移说明

换人使用时只需以下步骤，无需修改代码：

1. 清空 `references/config.md`
2. 运行初始化流程（Agent 自动发送引导卡片）
3. 用户回答6个问题
4. Agent 自动创建多维表格 + 写入配置
5. 如有特殊权限需求，在第一步中选择"自定义"

完全零代码迁移。
