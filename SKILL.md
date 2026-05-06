---
name: daily-review
description: 个人日复盘。当用户说"复盘"、"今日复盘"、"日复盘"、"daily review"、或要求回顾当天做了什么、总结今天的工作时触发。采集飞书侧数据+Agent记忆文件+会议转录，经澄清轮后输出复盘云文档，同时更新OKR/项目多维表格和飞书任务。仅限个人DM使用。产出物为飞书云文档，存放在个人复盘文件夹中。
---

# 个人日复盘 Skill

## 使用场景

- **仅限个人DM**，不在群聊中使用
- 每天自动触发两次（cron）：
  - **18:20 UTC+8** — 主跑当日增量复盘
  - **9:30 UTC+8** — 检查昨日内容、补充遗漏、推送今日Todo卡片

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

采集以下数据（UTC+8时间范围）。**核心原则：存原文，不存摘要。** 周报需要从日报里拿到接近一手的数据，二次摘要会丢失关键细节。

**飞书侧：**

| 数据源 | 工具 | 参数 | 产出格式 |
|--------|------|------|----------|
| 消息 | feishu_im_user_search_messages | sender_ids=[owner], relative_time=today, sort_rule=create_time_asc, page_size=50, 翻页取全 | 按聊天对象分组，**保留原文引用**（`> "原文"`格式），非纯摘要 |
| 日程 | feishu_calendar_event instance_view | start/end覆盖当日, user_open_id=owner | 时间段、标题、参会人 |
| 会议转录 | feishu_fetch_doc | 从日程提取智能纪要/文字记录doc_id | **读取完整内容，提取关键决策+待办+结论**（非摘要），附链接 |
| 文档(新建) | feishu_search_doc_wiki search | create_time当日, creator_ids=[owner], sort_type=CREATE_TIME, page_size=20 | 文件名+链接 |
| 文档(编辑) | feishu_search_doc_wiki search | edit_time当日, sort_type=EDIT_TIME, page_size=20（不限定creator，捕获协作者编辑） | 文件名+链接 |
| 任务 | feishu_task_task list | page_size=50 | 状态变更 |

**Agent记忆侧：**

| 数据源 | 方式 | 采集内容 |
|--------|------|----------|
| Main Agent记忆 | 读取 workspace/memory/YYYY-MM-DD.md | 当日事件、决策、产出 |
| Subagent产出 | sessions_list + subagents list | 当日派出的子agent及其产出摘要 |

⚠️ 如果当日memory文件不存在，回退到 `sessions_list` + `sessions_history`（只读摘要，不读完整对话）。
⚠️ 当前只有main agent一个常驻agent，其记忆文件在 workspace/memory/YYYY-MM-DD.md。Subagent是临时派出，无独立记忆文件，通过sessions_list获取产出摘要。

**Agent记忆机制：**
Main Agent在AGENTS.md中已配置"每次启动读memory/每天结束时写memory"。日报skill读取 workspace/memory/YYYY-MM-DD.md 获取当日摘要。
Subagent是临时的，无独立记忆文件，通过 sessions_list 获取产出摘要。

owner_open_id 从 `references/config.md` 读取。首次使用需运行初始化流程（`references/setup.md`）。

### Step 2: 生成时间线草稿

按时间排序整合所有数据：
- 日程 → 时间段、标题、参会人、**附会议文档链接**（无文档的标注"⚠️无会议文档"）
- 消息 → 按聊天对象分组摘要，去噪（忽略/new/reset/纯表情/纯确认词）
- 文档 → 按创建/编辑时间列出，区分owner vs 协作者，**附文档链接**
- 任务 → 状态变更
- 会议转录 → 关键决策、待办提取
- Agent记忆 → 当日在各agent上的操作、产出、决策

⚠️ 日程有会议但没有智能纪要/文字记录时，在草稿中标注"⚠️无会议文档"，生成完报告后跟用户确认。

### Step 3: 澄清轮（仅手动触发时使用）

`feishu_ask_user_question` 发卡片，两个free-text问题：

1. **补充信息** — "有没有需要补充的？（浏览器、Codex、线下会议、行政等）"
2. **明日计划** — "明天打算做什么？有哪些todo？"

⚠️ 卡片回复是异步的，不要轮询，等待用户回复消息到达。
⚠️ 仅用户手动说"复盘"时发卡片。18:00 cron 和 10:00 cron 自动触发时都不发卡片。

### Step 4: 真实性核查

用户口述中语音转文字错误核查：
- 专有名词 → `web_search` 验证（如Graphify/Codex）
- 不通顺词 → 上下文推断（如"拓展屋"→"拓展坞")
- 常见对照表见 references/config.md

### Step 5: 整合 + 按项目线分类

草稿+用户补充+核查修正整合。**日报是周报的一手数据源，内容必须详细，不能只写摘要。** 按以下结构组织：

```
## 📅 今日日程
日程表（含会议相关文档链接：智能纪要+文字记录）

## 📎 会议
每场会议独立一段：
- 链接：智能纪要 + 文字记录
- 关键决策：从转录中提取（非摘要，原文引用决策点）
- 待办/分工：谁做什么
- 🎯 关联项目：标注归入哪条项目线

## 💬 关键对话
按项目线分组，保留原文引用（`> "原文"` 格式）：
- 与谁聊了什么
- 做了什么决策
- 每条关键对话标 🎯 项目线

## 📄 今日创建/修改的文档
Owner+协作者，全部附链接

## 🕐 时间线（详细）
按时间逐段描述，有细节不跳空

## 📊 按业务线汇总
从以上三个来源（会议/对话/文档）聚合：
- 每个项目线一段
- 具体到可回溯的原文细节
- 不是摘要的摘要

## 🔍 复盘洞察
- 时间分配、推进情况、遗留问题、趋势/教训

## ✅ 明日 Todo
编号todo列表
```

⚠️ 会议和关键对话是周报的核心数据来源。没有原文引用的日报 → 周报只剩空壳。

### Step 6: 输出云文档

`feishu_create_doc` 创建：
- title: `YYYY-MM-DD 个人日复盘`
- folder_token: 从 config.md 读取
- markdown: Step5完整内容

⚠️ 飞书文档创建是异步的，刚创建后编辑API不可用。复杂修复用 `overwrite` 重建（见 Step 10 编辑策略决策表）。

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

### Step 10: 后续补充与格式修复

复盘文档创建后如有补充或格式问题：

**补充新内容（少量）：** 用 `feishu_update_doc append` 追到文档末尾

**格式修复（复杂）：** `replace_all` 增量修补容易越改越乱 → 直接 `overwrite` 重建整个文档。先 `feishu_fetch_doc` 获取完整内容，修正后完整覆盖。

**编辑策略决策表：**

| 场景 | 策略 | 原因 |
|------|------|------|
| 追加一两段新内容 | `append` | 增量安全 |
| 替换明确的一处文字 | `replace_all` + 精确定位 | 单点修改 |
| 多处格式混乱/重复嵌套 | `overwrite` 重建 | 增量修补会越改越乱 |
| 会议文档从⚠️变成实际链接 | `replace_all` | 精确替换 |
| 时间线补充1-2个新事件 | `append` | 明确位置 |
| **增量追加累计超过3段或>500字** | **`overwrite` 重建** | **append只适合小补丁。多次、多段append会导致章节重复（多遍"时间线（续）"、"关键对话（续）"、"明日Todo"），结构混乱不可读。一旦当日已append超过3段，下次补充必须fetch全量→合并整理→overwrite整个文档** |

⚠️ 飞书文档创建后可能异步未完成，立即编辑可能失败。如 `append` 报错 → 稍后 `overwrite` 重建。
⚠️ `overwrite` 前一定要先 `feishu_fetch_doc` 获取最新内容。
⚠️ **append是毒药，不是补药**：只适用于单次1-2段小补充。当日累计append超过3段或500字后，继续append必然导致"时间线（续）""关键对话（续）""明日Todo"等多轮重复——此时必须fetch→merge→overwrite。不能在顶层加一个"## 时间线（续）"就收工，要按原有章节结构归入正文。

## Cron 自动触发

**每天两次：**

| 时间 | 任务 | 说明 |
|------|------|------|
| 18:20 UTC+8 | 主跑当日复盘 | Step0-10完整流程，不发卡片（直接用采集数据），完成后通知用户 |
| 9:30 UTC+8 | 检查昨日复盘 + 推送今日Todo卡片 | 1. 检查昨日复盘有遗漏→低风险直接修+通知；高风险操作执行后卡片通知。2. 读昨日复盘文档提取Todo列表→拼interactive卡片推给用户（可补充修改）。3. 附昨日会议文档链接 |

⚠️ 18:00 cron时不发澄清卡片，直接生成。用户后续可手动说"复盘补充XX"来追加。

**9:30检查模式操作策略：**

| 发现类型 | 处理方式 | 示例 |
|----------|----------|------|
| 新增文档/链接 | 直接 append 到复盘文档，附在文本通知中 | PRD飞书云文档版 |
| 格式问题（残留文字等） | 直接 overwrite 或 replace 修复，附在文本通知中 | ⚠️文字残留 |
| 会议文档已出 | 直接 replace_all 替换标注，附在文本通知中 | ⚠️→实际链接 |
| 高风险操作（删项目等） | 先执行操作，再以**卡片**通知用户（含操作详情+确认/撤销按钮） | 删除项目记录 |

⚠️ 原则：所有操作都直接执行。低风险→文本通知；高风险→执行后以卡片通知用户，用户可按需撤销。

**9:30检查完整输出（两步）：**

第一步 — 文本通知：简短汇报检查结果+做了什么操作（1-2句话）

第二步 — **今日Todo卡片**（interactive）：
- 从昨日复盘文档提取"✅ 明日Todo"列表
- 格式：飞书interactive卡片，蓝色header"🦞 今日重点Todo | {日期}"
- 内容：Todo列表（编号、支持markdown超链接）+ 昨日复盘文档链接 + 昨日会议文档链接
- 底部：note提示文字"💡 回复此消息可补充或修改今日todo"
- ⚠️ 不设applink跳转按钮（跳转不稳定），用文字提示引导回复

**发送策略（含降级）：**
- 优先：`feishu_im_user_message` 以用户身份发interactive卡片（需OAuth授权）
- 降级：如失败→`message(action=send)` 以bot身份发interactive卡片

## 数据采集注意事项

- 消息按 chat_name/chat_partner 分组，**保留原文引用**（`> "原文"`格式），非摘要
- 会议转录必须读取完整内容提取决策点，不只是贴链接
- 每条数据标注 🎯 所属项目线，周报按此归入对应章节
- 文档区分 owner 创建 vs 协作者创建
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

## 补充内容的联动更新规则

当用户在日报/周报已生成后补充新的工作内容时（如"XX日期其实做了YY"），不能只更新单个文档，必须联动检查：

### 去重优先

更新任何文档前必须先做去重检查：

| 更新目标 | 去重检查 | 工具 |
|----------|----------|------|
| 日报 | 读目标日期的复盘文档内容，确认补充内容是否已存在 | feishu_fetch_doc |
| 周报 | 查周报日历表 target_date 周范围，确认是否已有周报 | feishu_bitable_app_table_record list |
| OKR表/项目表 | 读当前进度字段，确认是否已有相同描述 | feishu_bitable_app_table_record list |

### 更新范围（必须联动，不能只改一处）

```
补充内容 →
  ├─ ① 对应日期的复盘文档（日报）← 按Step10编辑策略决策表执行
  ├─ ② 对应日期的复盘日历表记录（如有变化）
  ├─ ③ 如果该日期在本周范围内 → 检查周报日历表
  │   ├─ 已有周报记录 → 更新周报云文档（append/overwrite按场景）
  │   └─ 无周报记录 → 暂不处理（周报cron会统一生成）
  └─ ④ 相关OKR/项目/进度日志表（按Step8逻辑）
```

### 周报去重与更新策略

当联动到周报时，必须严格执行以下流程：

```
1. feishu_bitable_app_table_record list 查周报日历表
2. 如果有本周记录：
   a. feishu_fetch_doc 读取已有周报
   b. 与已有内容比对 → 有没有新增？
   c. 有新增 → 按量级选择策略（append少/overwrite多→参考日报Step10决策表）
   d. 无新增 → 跳过，不修改周报
   e. 更新周报日历表中的「本周摘要」和「工作天数」（如有变化）
3. 如果无本周记录：
   → 不主动创建周报（只有用户明确说"生成周报"或cron触发时才创建）
```

⚠️ **严禁不经去重直接创建新周报**。同一个周范围只允许一条周报记录+一份周报云文档。
⚠️ 发现已有周报时必须读取、比对、增量更新，不能直接 feishu_create_doc 新建。

## 配置

运行时配置存储在 `references/config.md`（本地文件，不提交到 GitHub）。模板见 `references/config.template.md`。

### 配置项说明

| 配置项 | 必填 | 说明 | 被使用的步骤 |
|--------|:---:|------|-------------|
| `folder_token` | ✅ | 复盘云文档存放的飞书文件夹 token | Step 6（创建云文档） |
| `storage_type` | ✅ | 存储类型：`my_space` / `specified_folder` / `new_folder` | Step 6 |
| `bitable_app_token` | ✅ | 追踪多维表格的 app token | Step 8（更新多维表格）、Step 9（复盘日历） |
| `bitable_url` | - | 多维表格链接（方便调试） | - |
| `table_review_calendar` | ✅ | 复盘日历表 ID | Step 0（去重）、Step 9 |
| `table_okr` | ✅ | OKR 表 ID | Step 8 |
| `table_projects` | ✅ | 项目表 ID | Step 8 |
| `table_progress_log` | ✅ | 进度日志表 ID | Step 8 |
| `table_weekly_review` | ✅ | 周报日历表 ID（周报skill共用） | 周报 skill |
| `open_id` | ✅ | Owner 飞书 Open ID（从消息上下文获取） | Step 1（数据采集所有飞书调用） |
| `timezone` | ✅ | 时区，默认 `Asia/Shanghai` | Step 1（时间范围计算） |
| `morning_cron` | ✅ | 早间检查时间，默认 `9:30` | Cron 章节 |
| `evening_cron` | ✅ | 晚间复盘时间，默认 `18:00` | Cron 章节 |
| `skip_weekend` | ✅ | 周末行为：`true` / `false` / `saturday_only` | Cron 章节 |
| `corrections` | - | 语音转文字常见错误对照表 | Step 4（真实性核查） |

### 配置示例

```yaml
folder_token: "U0H3fNGXol8I2EdYfXwccLNxnRe"
storage_type: "specified_folder"
bitable_app_token: "EdlPbzsTwaMgANspA1mcbs6ynxe"
table_review_calendar: "tbluAmesj88FBnoj"
table_okr: "tblrCJermiV3VkvW"
table_projects: "tblyUnKMEfy3I7Kf"
table_progress_log: "tblKkZp4I91EpYrL"
table_weekly_review: "{{TABLE_WEEKLY_REVIEW}}"
open_id: "ou_09a66f8f740a74d20369671da437aa06"
timezone: "Asia/Shanghai"
morning_cron: "9:30"
evening_cron: "18:00"
skip_weekend: "false"
corrections:
  - wrong: "拓展屋"
    correct: "拓展坞"
```

⚠️ 上述示例中的 token/open_id 均为虚构示意，实际使用需通过初始化流程生成。

### 初始化生成配置

首次使用运行 `references/setup.md` 中的初始化流程：
1. Agent 发送引导卡片收集用户信息
2. Agent 自动创建多维表格（四张表）
3. 自动写入 `references/config.md`

每次 `config.md` 被删除后，重复上述流程即可迁移到新用户。

## 数据隐私

⚠️ 此skill设计为可公开发布。**绝不**在以下文件中包含敏感信息：`SKILL.md`、`references/setup.md`、`references/config.template.md`。

敏感信息（open_id、token、真实姓名等）仅存放在本地 `references/config.md` 和 `memory/` 目录中，这些文件加入 `.gitignore`，不提交。

初始化流程见 `references/setup.md`。

## 延伸规划

此skill是日报层。向上一级为：
- **周报skill** — 从7天日报中聚合，围绕OKR+项目维度写周进度（`weekly-review/SKILL.md`）
- **月报skill** — 从4周周报中聚合，围绕追踪文档写月度总结

追踪文档（OKR+项目维度）是日报→周报→月报的**统一锚点**，所有复盘都围绕它展开。