---
name: daily-review
description: 个人日复盘。当用户说"复盘"、"今日复盘"、"日复盘"、"daily review"、或要求回顾当天做了什么、总结今天的工作时触发。采集飞书侧数据+Agent记忆文件+会议转录，经澄清轮后输出复盘云文档，同时更新OKR/项目多维表格和飞书任务。仅限个人DM使用。产出物为飞书云文档，存放在个人复盘文件夹中。
---

# 个人日复盘 Skill

## 使用场景

- **仅限个人DM**，不在群聊中使用
- 每天自动触发两次（cron）：
  - **18:00 UTC+8** — 主跑当日增量复盘
  - **10:00 UTC+8** — 检查昨日内容，补充遗漏

## 完整流程

```
Step0 去重+探测 → 已有当日记录？→ Step0a 补充/更新 → 无记录？→ Step0b 探测
Step0b 有内容？→ Step1-10（完整流程） → 无内容？→ 只在复盘日历标记休息日 → 结束
Step1 采集 → Step2 草稿 → Step3 澄清 → Step4 核查 → Step5 整合 → Step6 云文档 → Step7 飞书任务 → Step8 多维表格 → Step9 复盘日历 → Step10 cron追加
```

### Step 0: 去重 + 探测

**去重检查（每次运行先做）：**
1. `feishu_bitable_app_table_record list` 查复盘日历表，filter: 日期标题=当天日期
2. 如已有当日记录 → **Step0a: 更新模式**
   - 读取已有复盘云文档内容（`feishu_fetch_doc`）
   - 比对本次采集的数据与已有内容，判断是否有新增/删改
   - 有新增 → 用 `feishu_update_doc append` 补充到已有文档
   - 无新增 → 只更新多维表格进度，不重写文档
   - 不重复创建飞书任务
3. 如无当日记录 → **Step0b: 探测模式**

**探测检查（快速，~5秒）：**

| 检查项 | 工具 | 判断标准 |
|--------|------|----------|
| 有飞书消息吗？ | feishu_im_user_search_messages | sender_ids=[owner], relative_time=today, page_size=5 → 实质性消息≥3条？ |
| 有日程吗？ | feishu_calendar_event | 当天有≥1个日程？ |
| 有文档编辑吗？ | feishu_search_doc_wiki | 当天有≥1个创建/编辑文档？ |
| 有agent记忆吗？ | 检查memory/YYYY-MM-DD.md是否存在 | 有当日记忆文件？ |

**判断规则：**
- 任一检查项有实质内容 → **有内容** → 进入Step 1完整流程
- 所有检查项全部为零 → **无内容** → 只在复盘日历插入一条记录（状态=休息日🛌），不创建云文档

⚠️ 周末加班/请假有产出但飞书无数据时，用户手动说"复盘"触发完整流程，澄清轮口述补充。

### Step 1: 自动数据采集（并行）

采集以下数据（UTC+8时间范围）：

**飞书侧：**

| 数据源 | 工具 | 参数 |
|--------|------|------|
| 消息 | feishu_im_user_search_messages | sender_ids=[owner], relative_time=today, sort_rule=create_time_asc, page_size=50, 翻页取全 |
| 日程 | feishu_calendar_event instance_view | start/end覆盖当日, user_open_id=owner |
| 文档 | feishu_search_doc_wiki search | create_time当日, sort_type=EDIT_TIME, page_size=20 |
| 任务 | feishu_task_task list | page_size=50 |
| 会议转录 | feishu_fetch_doc | 从日程提取智能纪要/文字记录doc_id，读取内容摘要 |

**Agent记忆侧（替代sessions_history，更高效）：**

| 数据源 | 方式 | 采集内容 |
|--------|------|----------|
| Main Agent记忆 | 读取 workspace/memory/YYYY-MM-DD.md | 当日事件、决策、产出 |
| Subagent产出 | sessions_list + subagents list | 当日派出的子agent及其产出摘要 |

⚠️ 如果当日memory文件不存在，回退到 `sessions_list` + `sessions_history`（只读摘要，不读完整对话）。
⚠️ 当前只有main agent一个常驻agent，其记忆文件在 workspace/memory/YYYY-MM-DD.md。Subagent是临时派出，无独立记忆文件，通过sessions_list获取产出摘要。

**Agent记忆机制：**
Main Agent在AGENTS.md中已配置"每次启动读memory/每天结束时写memory"。日报skill读取 workspace/memory/YYYY-MM-DD.md 获取当日摘要。
Subagent是临时的，无独立记忆文件，通过 sessions_list 获取产出摘要。

owner_open_id 从 config.md 读取（当前: `ou_09a66f8f740a74d20369671da437aa06`）

### Step 2: 生成时间线草稿

按时间排序整合所有数据：
- 日程 → 时间段、标题、参会人、**附会议文档链接**（无文档的标注"⚠️无会议文档"）
- 消息 → 按聊天对象分组摘要，去噪（忽略/new/reset/纯表情/纯确认词）
- 文档 → 按创建/编辑时间列出，区分owner vs 协作者，**附文档链接**
- 任务 → 状态变更
- 会议转录 → 关键决策、待办提取
- Agent记忆 → 当日在各agent上的操作、产出、决策

⚠️ 日程有会议但没有智能纪要/文字记录时，在草稿中标注"⚠️无会议文档"，生成完报告后跟用户确认。

### Step 3: 澄清轮（飞书卡片）

`feishu_ask_user_question` 发卡片，两个free-text问题：

1. **补充信息** — "有没有需要补充的？（浏览器、Codex、线下会议、行政等）"
2. **明日计划** — "明天打算做什么？有哪些todo？"

⚠️ 卡片回复是异步的，不要轮询，等待用户回复消息到达。
⚠️ 18:00 cron自动触发时不发卡片，直接用采集数据生成。10:00检查时如需补充则发卡片。

### Step 4: 真实性核查

用户口述中语音转文字错误核查：
- 专有名词 → `web_search` 验证（如Graphify/Codex）
- 不通顺词 → 上下文推断（如"拓展屋"→"拓展坞")
- 常见对照表见 references/config.md

### Step 5: 整合 + 分类

草稿+用户补充+核查修正整合，按以下结构：

```
## 📅 今日日程
（含相关文档列：智能纪要+文字记录+需求文档链接，无文档的标注⚠️）

## 📎 会议文档链接
每场会议的文档链接，无文档的标注"⚠️无会议文档"

## 📄 今日创建/修改的文档
Owner+协作者，全部附链接

## 🕐 时间线（详细）
逐时段描述，尽量详细

## 📊 按业务线汇总
按业务归类，每条具体事项

## 🔍 复盘洞察
- 时间分配、推进情况、遗留问题、趋势/教训

## ✅ 明日 Todo
编号todo列表
```

### Step 6: 输出云文档

`feishu_create_doc` 创建：
- title: `YYYY-MM-DD 个人日复盘`
- folder_token: 从 config.md 读取
- markdown: Step5完整内容

⚠️ 飞书文档创建是异步的，刚创建后编辑API不可用。追加内容用Step10 cron延迟处理。

### Step 7: 创建飞书任务

`feishu_task_task create` 逐条创建明日todo：
- summary / due(明天截止) / current_user_id=owner

⚠️ 去重：检查当日已有记录时，不重复创建飞书任务。

### Step 8: 更新OKR与项目追踪多维表格

从复盘中提取内容，更新多维表格（config.md中的bitable配置）：

**OKR表（tblrCJermiV3VkvW）：**
1. `list` 获取所有KR
2. 遍历每个KR，匹配复盘业务线汇总中的相关条目
3. `update` 更新「当前进度」「最近更新」「状态」
4. 检测风险关键词（"延期"/"大概率延期"/"卡在"），状态改为延期⚠️
5. **KR闭环/更新提醒：** 如判断某KR形成了闭环或需要更新进度，提醒用户确认，并建议用户在飞书OKR页面中追加KR进度

**项目表（tblyUnKMEfy3I7Kf）：**
1. `list` 获取所有项目
2. 遍历每个项目，匹配复盘相关条目
3. `update` 更新「当前进度」「最近更新」「状态」
4. **新增项目：** 复盘中出现不在多维表格的新项目 → 自动创建新记录
5. **删除项目：** 用户明确告知某项目不再推进 → 更新状态或删除记录
6. 项目变化来源：用户主动告知 + 数据分析发现

⚠️ OKR（Objective本身）不自动改动，用户主动告知才更新。
⚠️ KR和项目可以自动新增，但删除需用户确认。

**进度日志表（tblKkZp4I91EpYrL）：**
1. 为每个有进展的KR/项目 `create` 插入一条当日日志
2. 「关联OKR-KR」填入KR记录ID，「关联项目」填入项目记录ID
3. 标记风险（"延期风险"/"阻塞"/"无风险")

⚠️ 关联字段值是record_id数组（如["recvi0cKCW2Jjh"]）。

### Step 9: 更新复盘日历多维表格

`feishu_bitable_app_table_record create` 在复盘日历表（tbluAmesj88FBnoj）中插入当日记录：

| 字段 | 填值 |
|------|------|
| 日期标题 | YYYY-MM-DD |
| 状态 | 根据Step0探测结果选择：工作日✅/休息日🛌/请假📝/加班🔥 |
| 日期 | 当天日期timestamp |
| 复盘文档链接 | Step6创建的云文档链接（{link: URL, text: 标题}） |
| 工作摘要 | 从业务线汇总中提取一句话摘要 |
| OKR进度 | 根据追踪表更新后的整体状态：正常🟢/进行中🟡/风险🔴 |

⚠️ 超链接字段需传入 {"link": "URL", "text": "标题"} 格式。
⚠️ 去重：如已有当日记录，用 `update` 而非 `create`。

### Step 10: 后续追加（cron重试）

如Step6创建后需追加内容：
- 设cron 5-10分钟后 `feishu_update_doc append` 追加
- 成功后通知用户，失败则再设下一次重试

## Cron 自动触发

**每天两次：**

| 时间 | 任务 | 说明 |
|------|------|------|
| 18:00 UTC+8 | 主跑当日复盘 | Step0-10完整流程，不发卡片（直接用采集数据），完成后通知用户 |
| 10:00 UTC+8 | 检查昨日复盘 | 读取昨日复盘文档，检查是否有遗漏（新增的会议文档、任务状态变化等），需补充则发卡片询问 |

⚠️ 18:00 cron时不发澄清卡片，直接生成。用户后续可手动说"复盘补充XX"来追加。
⚠️ 10:00检查时如有遗漏，发卡片让用户确认补充内容。

## 数据采集注意事项

- 消息按 chat_name/chat_partner 分组，去噪
- 文档区分 owner 创建 vs 协作者创建
- 会议转录是重要数据源，Step1应自动拉取
- 无文档的会议标注"⚠️无会议文档"，生成完报告后跟用户确认
- 语音转文字错误主动核查并修正
- 文档链接必须附上
- Agent记忆优先读memory文件，回退读sessions_history摘要

## KR闭环与更新提醒机制

维护多维表格时，如果判断：
- KR形成了闭环（目标达成）→ 提醒用户确认是否闭环，建议在飞书OKR页面更新KR进度
- KR需要更新进度 → 建议用户在飞书OKR页面追加进度描述
- KR有延期风险 → 标记延期⚠️，提醒用户关注

提醒方式：复盘报告完成后，单独发一条消息列出需要确认/更新的KR。

## 项目新增与删改机制

- **新增：** 复盘数据中出现不在多维表格的项目 → 自动创建记录 + 关联对应KR
- **删改：** 用户主动告知某项目不再推进 → 标记状态或删除
- **OKR变动：** 用户主动告知，不自动改动Objective

## 配置

存放位置、folder_token、bitable配置在 `references/config.md` 中配置。

## 延伸规划

此skill是日报层。后续将延伸为：
- **周报skill** — 从7天日报中聚合，围绕追踪文档的OKR+项目维度写周进度
- **月报skill** — 从4周周报中聚合，围绕追踪文档写月度总结

追踪文档（OKR+项目维度）是日报→周报→月报的**统一锚点**，所有复盘都围绕它展开。