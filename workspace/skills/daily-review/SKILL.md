---
name: daily-review
description: 个人日复盘。当用户说"复盘"、"今日复盘"、"日复盘"、"daily review"、或要求回顾当天做了什么、总结今天的工作时触发。采集飞书侧数据（消息、日程、文档、任务），生成时间线草稿，经过一轮澄清后输出完整复盘云文档（含时间线+业务线汇总+复盘洞察+明日todo）。产出物为飞书云文档，标题以日期命名，存放在个人复盘文件夹中。
---

# 个人日复盘 Skill

## 流程

### Step 1: 自动数据采集

并行采集以下飞书侧当日数据（用 UTC+8 时间范围）：

1. **消息** — `feishu_im_user_search_messages`，sender_ids=[owner_open_id]，relative_time=today，page_size=50，sort_rule=create_time_asc。翻页取全。
2. **日程** — `feishu_calendar_event` action=instance_view，start_time/end_time 覆盖当日，user_open_id=owner。
3. **文档** — `feishu_search_doc_wiki` action=search，filter: create_time 当日范围，sort_type=EDIT_TIME，page_size=20。
4. **任务** — `feishu_task_task` action=list，page_size=50。

owner_open_id 从 AGENTS.md 读取（当前: `ou_09a66f8f740a74d20369671da437aa06`）。

### Step 2: 生成时间线草稿

将采集到的数据按时间排序，生成一份初步时间线文本草稿：
- 日程按时间段列出（含标题、参会人）
- 消息按时间排列，按聊天对象分组，摘要每条内容（去噪：/new、表情、纯回复"可以"等无实质内容的消息忽略）
- 文档按创建/编辑时间列出（标注是否为owner创建）
- 任务列出状态变更

### Step 3: 澄清轮（飞书卡片交互）

用 `feishu_ask_user_question` 发一张卡片，包含两个问题：

1. **补充信息** — "以下是你今天飞书侧的活动概览，有没有需要补充的？（浏览器操作、Codex、线下会议、行政等）" → free-text input (options=[])
2. **明日计划** — "明天你打算做什么？有哪些明确的todo？" → free-text input (options=[])

收到用户回复后进入 Step 4。

### Step 4: 真实性核查

对用户口述内容中可能存在语音转文字错误的关键词做联网核查：
- 专有名词、产品名、工具名（如 Graphify、Codex 等）→ `web_search` 验证
- 明显不通顺的词（如"拓展屋"→"拓展坞"）→ 根据上下文推断并确认

核查后列出修正项，向用户确认。

### Step 5: 整合 + 分类

将草稿 + 用户补充 + 核查修正整合，生成完整复盘内容，按以下结构组织：

```
标题：YYYY-MM-DD 个人日复盘

## 📅 今日日程
列出当日所有日程（标题、时间段、参会人）

## 🕐 时间线（详细）
按时间顺序，逐时段描述做了什么。尽量详细，覆盖全天。

## 📊 按业务线汇总
按业务线归类（如：Loona Deskmate—Slack功能、Loona Deskmate—产品需求、Wiki知识库、牛马一号迭代、调研探索、行政等）
每条业务线下列出具体事项。

## 🔍 复盘洞察
- 今日时间分配分析
- 推进了什么、卡在哪里
- 需要跟进的遗留问题
- 从今日工作中发现的趋势或教训

## ✅ 明日 Todo
基于今日遗留 + 用户口述的明日计划，生成编号的todo列表
```

### Step 6: 输出云文档

用 `feishu_create_doc` 创建飞书云文档：
- title: `YYYY-MM-DD 个人日复盘`
- folder_token: 从 references/config.md 读取
- markdown: Step 5 生成的完整内容

创建成功后，将文档链接发给用户。

## 数据采集注意事项

- 消息搜索可能跨多个聊天（p2p/group），需按 chat_name/chat_partner 分组展示
- 消息内容要去噪：忽略 /new、/reset、纯表情、纯确认词
- 文档搜索要区分 owner 创建 vs 协作者创建
- 语音转文字的常见错误要主动核查并修正

## 配置

存放位置和个人复盘文件夹的 folder_token 在 `references/config.md` 中配置。如果 folder_token 为空，先提示用户在飞书云盘创建"个人复盘"文件夹并提供 token。